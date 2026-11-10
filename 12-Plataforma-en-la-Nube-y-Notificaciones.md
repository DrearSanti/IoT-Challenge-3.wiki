Esta página describe el tablero de control global en Ubidots, el apagado de la alarma física desde la nube y las notificaciones por Telegram.

## 1. Requisitos del enunciado y respuesta

| Requisito | Respuesta |
|---|---|
| Plataforma IoT basada en la nube | Ubidots, plan académico (STEM) [33] |
| Comunicación entre gateway y plataforma por MQTT | Cliente MQTT del gateway sobre TLS, puerto 8883 |
| Tablero consultable desde cualquier lugar de Colombia | Tablero de Ubidots, por navegador |
| Acceso restringido a usuarios autorizados | Cuenta de usuario de la plataforma |
| Valor actual, histórico reciente y alertas | Indicadores y gráficas de cada variable, `score_riesgo` y `alarma_nivel` |
| Recibir notificaciones ante cualquier eventualidad | Bot de Telegram |
| Desactivar alarmas físicas | Switch `alarma`, que el gateway convierte en un comando MQTT al nodo |

## 2. Conexión del gateway con Ubidots

| Elemento | Valor |
|---|---|
| Protocolo | MQTT sobre TLS |
| Puerto | 8883 |
| Autenticación | Token de la cuenta como usuario MQTT |
| Publicación | `/v1.6/devices/<dispositivo>` con QoS 1 |
| Suscripción | `/v1.6/devices/aeris/alarma/lv` (último valor del switch) |
| Servidor | `industrial.api.ubidots.com` |
| Certificados | Autoridades certificadoras del sistema operativo |

El TLS se aplica en este tramo porque es el que sale a internet: cifra los datos y el token, y verifica que el servidor es el de la plataforma [37].

## 3. Dispositivos y variables

El plan académico limita la cantidad de variables por dispositivo, así que los datos se reparten en dos:

| Dispositivo | Variables | Origen |
|---|---|---|
| `aeris` | `distancia`, `temperatura`, `humedad`, `presion`, `lux`, `evaporacion`, `score_riesgo`, `alarma_nivel` y el switch `alarma` | Agregado de cada ventana. `lux` es la irradiancia del panel multiplicada por 120 en el nodo |
| `aeris-ia` | `tasa_descenso_cm_h`, `horas_a_vacio`, `anomalia`, `residuo_z`, `recomendacion_ia` | Resultado de cada ciclo de IA |

Ubidots guarda números. Por eso la recomendación de la IA viaja en el contexto de la variable `recomendacion_ia`.

### 3.1 Cuota

El plan gratuito tiene un tope diario y por minuto de datos. Para respetarlo, el agregado y los resultados de la IA se suben cada 300 s y el reenvío de pendientes hace una pausa de 20 s entre mensajes.

El código y la guía de instalación asumen unos 4000 datos por día y unos 30 por minuto, con 10 variables por dispositivo; hay que confirmarlo en la cuenta. [COMPLETAR: límites que muestra la cuenta STEM del equipo].

## 4. Tablero global

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/ubidots-tablero-grafica.jpg?raw=true" width="700" alt="Tablero global de AERIS en Ubidots con dos indicadores y una gráfica"/>

*Figura 7. Tablero global en Ubidots el 9 de noviembre de 2026: dos indicadores con su último valor (20:52) y la gráfica histórica de varias variables.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/ubidots-tablero-variables.jpg?raw=true" width="700" alt="Indicadores de distancia al agua y temperatura en Ubidots"/>

*Figura 8. Indicadores de distancia al agua (32,48 cm) y temperatura (23,62 °C) en el tablero global.*

Contenido del tablero:

- Indicador y gráfica histórica de cada variable ambiental.
- Indicador de `score_riesgo` y de `alarma_nivel`.
- Predicción de la IA: tasa de descenso y horas a vacío.
- Texto de la recomendación de la IA.
- Switch de la alarma física.

El tablero global se actualiza cada 300 s y el local en segundos. El local le sirve a quien está en la zona y necesita el dato inmediato; el global, a quien decide desde otro lugar.

## 5. Apagar la alarma física desde la nube

```mermaid
sequenceDiagram
    actor A as Autoridad
    participant U as Ubidots
    participant G as Gateway
    participant M as Mosquitto
    participant N as Nodo
    A->>U: Switch alarma = 0
    U->>G: MQTT .../alarma/lv = 0
    G->>G: ¿El nodo ya está en ese estado?
    G->>M: aeris/id/cmd = alarmoff (QoS 1)
    M->>N: alarmoff
    N->>N: Si hay evento activo, apaga D9
    N->>M: telemetría con alarmaRoja = false
    M->>G: telemetría
    G->>U: alarma = 0 (confirma el estado real)
```

### 5.1 Qué significa el switch

El switch representa el permiso de la alarma: 1 es armada y 0 es silenciada. Si la alarma está sonando o no lo indican `alarma_nivel` y `score_riesgo`. En reposo el switch está en 1.

### 5.2 Reglas

- Silenciar solo funciona si hay un evento en curso. Sin evento, el nodo no se desarma.
- Cuando el evento silenciado termina, el nodo se rearma solo y el switch vuelve a 1.
- Si la alarma se silencia en el tablero local, el gateway actualiza el switch de la nube para que los dos tableros muestren lo mismo.
- El gateway no reenvía un comando si el nodo ya está en ese estado, para no crear un bucle entre la nube y el nodo.

## 6. Notificaciones por Telegram

El enunciado pide que las autoridades reciban notificaciones ante cualquier eventualidad. Un tablero solo sirve si alguien lo está mirando, mientras que una notificación llega al teléfono. Se eligió Telegram porque su API de bots es gratuita, funciona con una petición HTTPS y llega al teléfono de la autoridad sin instalar una aplicación propia [39].

| Evento | Origen | Mensaje |
|---|---|---|
| El nodo se desconecta | *Last Will* `offline` en `aeris/<id>/estado` | "el dispositivo se desconectó" |
| Alerta de riesgo | Mensaje en `aeris/<id>/alerta` con alarma de nivel, o cambio del riesgo a medio o alto | Riesgo, score y si hay alarma de nivel |
| Recomendación de la IA | Ciclo de IA con anomalía o vaciado estimado en menos de 24 h | Texto de la recomendación con la hora |

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/telegram-alertas.jpg?raw=true" width="700" alt="Avisos del bot AERIS Alertas en Telegram"/>

*Figura 9. Avisos de riesgo alto con alarma de nivel del nodo AERIS-20D0 en el chat del bot «AERIS Alertas».*

El aviso de desconexión está en la Figura 14 y el envío de una recomendación de la IA en la Figura 12, las dos en [[15-Configuración Experimental y Resultados]].

Si Telegram no está configurado o falla, la notificación queda en el registro del gateway y el resto del sistema sigue funcionando.

## 7. Comparación entre los dos tableros

| | Tablero local | Tablero global |
|---|---|---|
| Dónde corre | En el Arduino | En Ubidots |
| Desde dónde se ve | WLAN de la zona | Cualquier lugar con internet |
| Acceso | Usuario y clave (HTTP Basic) | Cuenta de la plataforma |
| Actualización | Segundos | 300 s |
| Dato | Lectura instantánea | Mediana de la ventana |
| Predicción y recomendación de IA | No | Sí |
| Apagar la alarma | Botón | Switch |
| Funciona sin internet | Sí | No |

## 8. Limitaciones

- El tablero global depende de la cuota del plan gratuito.
- El retraso de hasta 300 s lo hace inadecuado como único medio de alerta; por eso las alertas van por Telegram y en sitio.
- El bot envía a un solo chat. Para varias autoridades se usaría un grupo o una lista de destinatarios.
- Las notificaciones dependen de internet en el gateway. Sin internet, la alerta en sitio y el tablero local siguen funcionando.
