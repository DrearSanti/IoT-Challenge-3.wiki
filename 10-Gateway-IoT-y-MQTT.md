Esta página describe el Gateway IoT: el broker MQTT, los temas, los hilos de `gateway.py`, la base de datos SQLite, el procesamiento local y el mecanismo que evita perder datos cuando se cae internet.

## 1. Requisitos del enunciado y respuesta

| Requisito | Respuesta |
|---|---|
| Raspberry Pi como Gateway IoT | `gateway.py` corre como servicio `systemd` (`aeris-gateway.service`) |
| Los datos del dispositivo llegan al gateway por MQTT | Broker Mosquitto [31] en la Pi, puerto 1883, con usuario y clave |
| Almacenamiento en base de datos antes de la nube | SQLite [32], archivo `aeris.db` |
| Procesamiento local antes de la transferencia | Validación, mediana por ventana y agregado |
| El gateway se comunica con la plataforma por MQTT | Cliente MQTT sobre TLS hacia Ubidots, puerto 8883 |
| Transmisión en hilos independientes del principal | Cinco hilos; el hilo principal solo espera |

## 2. Broker MQTT local

Mosquitto se instala con `instalar.sh` y se configura con tres decisiones:

```
listener 1883 0.0.0.0
allow_anonymous false
password_file /etc/mosquitto/passwd
```

- Escucha en toda la red local (`0.0.0.0`) para que el Arduino pueda conectarse.
- No admite acceso anónimo. Cada cliente debe presentar usuario y clave, y Mosquitto guarda solo el hash de la clave, generado con `mosquitto_passwd`.
- No usa TLS en el tramo local. El tráfico va dentro de una WLAN con WPA2. Poner TLS en el Arduino exige gestionar certificados propios en el broker y en el microcontrolador; se dejó como trabajo futuro y se declara como limitación.

### 2.1 Temas

| Tema | Publica | Consume | QoS | Retenido |
|---|---|---|---|---|
| `aeris/<id>/telemetria` | Nodo | Gateway | 0 | No |
| `aeris/<id>/alerta` | Nodo | Gateway | 1 | Sí |
| `aeris/<id>/estado` | Nodo (y el broker, como *Last Will*) | Gateway | 1 | Sí |
| `aeris/<id>/cmd` | Gateway | Nodo | 1 | No |

El gateway se suscribe con comodín (`aeris/+/telemetria`, `aeris/+/alerta`, `aeris/+/estado`), así que acepta cualquier nodo sin cambiar la configuración. La justificación de cada QoS está en [[06-Diseño de Software]], sección 5.

## 3. Hilos del gateway

Python tiene hilos, así que en el gateway el requisito de "hilos independientes del hilo principal" se cumple de forma directa. El hilo principal arranca los demás y se queda esperando.

| Hilo | Qué hace | Cada cuánto |
|---|---|---|
| `paho-local` | Mantiene la conexión con Mosquitto y recibe telemetría, alertas y estado | Por evento |
| `paho-nube` | Mantiene la conexión con Ubidots y recibe los cambios del switch `alarma` | Por evento |
| `Procesamiento` | Calcula el agregado de la ventana, lo guarda y lo publica en la nube | 300 s |
| `Reenvio` | Publica los agregados que quedaron pendientes | 60 s |
| `IA` | Predicción, anomalías, recomendación, subida y notificación | 300 s |

Los dos primeros los crea la librería Paho [34] con `loop_start()`. Los otros tres se crean con `threading.Thread`.

### 3.1 Recursos compartidos

Varios hilos usan la misma base de datos y el mismo estado, así que hay dos cerrojos:

- `db_lock` protege cada acceso a SQLite. La conexión se abre con `check_same_thread=False` y el cerrojo garantiza que solo un hilo la use a la vez.
- `estado_lock` protege el diccionario `estado` (dispositivo actual, último riesgo, estado de la alarma en el nodo y en la nube).

En el nodo, los semáforos de FreeRTOS (`mtxDatos` y `mtxI2C`) resuelven el mismo problema: evitar que dos flujos de ejecución lean y escriban un dato a medias.

### 3.2 Tolerancia a fallos

- Las conexiones MQTT se abren con `connect_async` y se reconectan solas.
- El hilo de IA captura cualquier excepción de su ciclo; un error del proveedor del modelo no tumba el gateway.
- El servicio tiene `Restart=always` con 5 s de espera, y arranca después de la red y de Mosquitto.

## 4. Base de datos SQLite

Se eligió SQLite porque no necesita un servidor aparte, guarda todo en un archivo y viene con Python. Para un gateway con un solo escritor es suficiente.

```mermaid
erDiagram
    LECTURAS {
        int id PK
        real ts
        text dispositivo
        real temperatura
        real humedad
        real presion
        real distancia
        real luz
        real lux
        real vpd
        real evaporacion
        real score
        text riesgo
        int alarma_nivel
        int alarma_roja
        int valida
        int anomala
    }
    AGREGADOS {
        int id PK
        real ts
        text dispositivo
        int n
        text payload
        int enviado_nube
    }
    ALERTAS {
        int id PK
        real ts
        text dispositivo
        text json
    }
    IA {
        int id PK
        real ts
        text dispositivo
        real horas_a_vacio
        real tasa_cm_h
        real residuo_z
        int anomalia
        text recomendacion
    }
    LECTURAS ||--o{ AGREGADOS : "se resumen en"
    LECTURAS ||--o{ IA : "se analizan en"
```

| Tabla | Contenido | Para qué sirve |
|---|---|---|
| `lecturas` | Cada telemetría recibida, con `valida` (rango físico) y `anomala` (marcada por la IA) | Histórico completo y materia prima del análisis |
| `agregados` | Mediana de cada variable por ventana, cantidad de lecturas y `enviado_nube` | Lo que se sube a la nube y el control de qué falta subir |
| `alertas` | El JSON de cada alerta | Registro de eventos |
| `ia` | Tasa, horas a vacío, z del residuo, anomalía y texto de la recomendación | Registro de lo que la IA dijo y cuándo |

Las lecturas inválidas también se guardan, con `valida = 0`. No entran en los cálculos ni se suben, pero dejan registro de cuándo falló el sensor. Hay índices sobre `lecturas(ts)` y `agregados(enviado_nube)`, que son las dos consultas más frecuentes.

## 5. Procesamiento local antes de la nube

El procesamiento de cada ventana de 300 s tiene tres pasos:

1. Validación por rango físico. Se hace al recibir cada lectura. Una variable fuera de rango invalida la lectura completa.

| Variable | Rango válido |
|---|---|
| Distancia | 20 a 400 cm (zona útil del AJ-SR04M) |
| Temperatura | −10 a 60 °C |
| Humedad | 0 a 100 % |
| Presión | 500 a 1100 hPa |
| Lux | 0 a 200 000 |
| Evaporación | 0 a 100 % |
| VPD | 0 a 10 kPa |
| Score de riesgo | 0 a 100 |

2. Mediana por variable. El ultrasonido produce picos aislados, y un solo eco falso mueve un promedio pero no una mediana. Para `alarma_nivel` se usa "hubo alguna en la ventana", porque una alarma no se debe diluir.

3. Solo sube el agregado. Con telemetría cada 5 s hay unas 60 lecturas por ventana; a la nube va un solo punto por variable.

Las lecturas que la IA ya marcó como anómalas (`anomala = 1`) tampoco entran en la mediana.

Procesar en el borde reduce el tráfico y el consumo de la cuota de la plataforma, limpia los datos del tablero global y permite seguir analizando sin internet.

## 6. No perder datos: guardar, confirmar y reenviar

```mermaid
flowchart TD
    A["Fin de la ventana"] --> B["Calcular agregado"]
    B --> C["Guardar en agregados con enviado_nube = 0"]
    C --> D{"Hay conexión con la nube"}
    D -->|no| P["Queda pendiente"]
    D -->|sí| E["Publicar con QoS 1"]
    E --> F{"Llegó el PUBACK"}
    F -->|sí| G["enviado_nube = 1"]
    F -->|no| P
    P --> R["Hilo Reenvio, cada 60 s"]
    R --> D
```

- El agregado se guarda antes de enviarse. Si el gateway se apaga en ese instante, el dato ya está en disco.
- Se publica con QoS 1 y se espera la confirmación del broker (PUBACK). Solo entonces se marca como enviado.
- Si no hay nube, el hilo `Reenvio` lo intenta de nuevo más tarde, en orden, por lotes de 10 y con una pausa de 20 s entre uno y otro para no pasar el límite por minuto de la plataforma.
- Cada valor lleva su marca de tiempo original, así que un dato reenviado una hora después aparece en la gráfica a la hora en que se midió.

Este patrón se conoce como *store-and-forward*. Gracias a él, una caída de internet no deja huecos en el histórico global.

## 7. Comandos desde la nube hacia el nodo

El gateway también lleva órdenes en sentido contrario. Cuando la autoridad mueve el switch `alarma` en Ubidots, el hilo `paho-nube` lo recibe y publica `alarmon` o `alarmoff` en `aeris/<id>/cmd`. Dos cuidados evitan errores:

- Si el nodo ya está en el estado pedido, no se envía nada. Sin esta comprobación el cambio volvería del nodo a la nube y de la nube al nodo indefinidamente.
- El valor del switch en la nube se actualiza solo a partir del estado real que reporta el nodo (`alarmaRoja`), nunca desde el agregado de cada 300 s. Así una orden vieja no pisa una nueva.

El detalle y el significado del switch están en [[12-Plataforma en la Nube y Notificaciones]].

## 8. Configuración y seguridad

Toda la configuración está en `gateway/.env`, que no se versiona. El repositorio trae `.env.ejemplo` con los nombres de las variables y sin valores.

| Tramo | Protección |
|---|---|
| Nodo a Mosquitto | Usuario y clave; WLAN con WPA2; sin acceso anónimo |
| Gateway a Ubidots | MQTT sobre TLS (puerto 8883), con el token como usuario |
| Gateway a la API del modelo y a Telegram | HTTPS |
| Tokens y claves | Solo en `.env`, fuera del repositorio |

## 9. Simulador

`simular.py` publica en Mosquitto mensajes con el mismo formato del Arduino: un nivel que baja a ritmo constante con ruido y, opcionalmente, un pico al final. Sirve para probar el gateway y la IA sin el nodo y sin esperar horas. No debe ejecutarse con el nodo real conectado, porque mezclaría datos; por eso usa otro identificador (`AERIS-SIM0`).

La guía completa de instalación está en `gateway/RASPBERRY_SETUP.md`.
