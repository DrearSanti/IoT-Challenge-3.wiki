Esta página describe el tablero de control local: el servidor HTTP embebido en el nodo, sus rutas y el control de acceso. El tablero global está en [[12-Plataforma en la Nube y Notificaciones]].

## 1. Requisitos del enunciado y respuesta

| Requisito | Respuesta |
|---|---|
| Tablero alojado en un servidor web embebido, conectado a la WLAN de las autoridades | Servidor HTTP en el puerto 80 del Arduino UNO R4 WiFi; la página va en la flash |
| Acceso desde un navegador, en computador o teléfono | Página HTML única, sin instalar nada |
| Valor actual de las variables | Ruta `/data`, que el tablero consulta periódicamente |
| Histórico reciente | Ruta `/history` |
| Estado de las alertas | Anillo de riesgo, `scoreRiesgo`, `riesgo` y lista de alertas |
| Desactivar alarmas físicas | Botón «Apagar alarma» (`/alarmoff`) |
| Acceso restringido a usuarios autorizados | Autenticación HTTP Basic en todas las rutas |

## 2. Servidor HTTP cooperativo

El servidor no tiene un hilo propio. Se atiende desde el `loop()` cada vez que la bandera de red lo indica (cada 20 ms), por turnos y sin esperas largas, para no quitarle tiempo a los sensores ni a MQTT ([[06-Diseño de Software]], sección 3.8). La página se entrega desde `dashboard_page.h`, que es `dashboard.html` convertido en una constante en la memoria de programa.

## 3. Rutas HTTP

| Ruta | Función |
|---|---|
| `/` | Entrega el tablero |
| `/data` | JSON con el valor actual de todas las variables, el riesgo y el estado de la alarma |
| `/history` | JSON con el histórico reciente |
| `/measure` | Fuerza una medición |
| `/savebase` | Guarda la línea base con los valores actuales |
| `/alarmoff` | Silencia la alarma física, solo si hay un evento activo |
| `/alarmon` | Rearma la alarma física |
| `/led/...` | Prueba de los LEDs |
| `/wifi` | Configuración de la red Wi-Fi |
| `/mqtt?h=IP&p=1883` | Fija la dirección y el puerto del broker y los guarda en EEPROM |

La ruta `/mqtt` es nueva en este challenge. Existe porque la IP de la Raspberry Pi cambia según la red y el orden en que se conectan los equipos; con esta ruta se apunta el nodo al gateway desde el navegador, sin recompilar. El LCD confirma el resultado con `MQTT OK` o `MQTT --`.

## 4. Tablero de control

El tablero muestra las lecturas en vivo, el anillo de riesgo con el porcentaje del score, las gráficas del histórico, la lista de alertas y los botones de medir, guardar línea base y apagar o activar la alarma.

[COMPLETAR: captura del tablero local con la ventana de login, y captura del tablero con datos, usando este formato]

`<img src="ENLACE" width="700" alt="Tablero local de AERIS"/>`

`*Figura 5. Tablero de control local servido por el nodo.*`

## 5. Restricción de acceso

### 5.1 Qué había en el Challenge #2

La única barrera era la red: quien estuviera en la WLAN podía abrir el tablero y apagar la alarma. El requisito de usuarios autorizados quedó parcial y así se declaró en esa entrega.

### 5.2 Qué se implementó

Todas las rutas piden autenticación HTTP Basic [28]. Si la petición no trae la cabecera `Authorization` con un usuario y una clave válidos, el nodo responde `401 Unauthorized` con la cabecera `WWW-Authenticate`, y el navegador muestra su ventana de login. Esto incluye las rutas de acción (`/alarmoff`, `/savebase`, `/mqtt`).

Ahora hay dos barreras: estar en la WLAN (WPA2) y conocer la credencial.

### 5.3 Limitaciones que se declaran

- HTTP Basic envía la credencial codificada en Base64, sin cifrar. Dentro de una WLAN con WPA2 el tráfico va cifrado en el aire, pero otro equipo de la misma red podría capturarlo. La solución completa es HTTPS, que queda como trabajo futuro.
- Hay un solo usuario, definido en el firmware. No hay roles ni registro de quién apagó la alarma.
- En el prototipo se usó la misma clave para el tablero y para MQTT. En un despliegue real cada servicio debe tener la suya.

## 6. Apagado de la alarma desde el tablero local

1. La autoridad abre el tablero e ingresa usuario y clave.
2. Presiona «Apagar alarma». El navegador llama a `/alarmoff`.
3. Si hay un evento activo, el nodo pone D9 en bajo y marca la alarma como silenciada. Si no lo hay, responde que no hay alarma activa y no cambia nada.
4. En la siguiente telemetría el campo `alarmaRoja` cambia, el gateway lo ve y actualiza el switch en Ubidots. Así el tablero global refleja lo que se hizo en el local.
5. Cuando el evento termina, el nodo rearma la alarma por sí mismo.

El diagrama de secuencia está en [[07-Diagramas UML]].
