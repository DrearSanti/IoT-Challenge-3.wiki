Esta página describe el tablero de control local: el servidor HTTP embebido en el nodo, sus rutas y el control de acceso. El tablero global está en [[12-Plataforma en la Nube y Notificaciones]].

## 1. Requisitos del enunciado y respuesta

| Requisito | Respuesta |
|---|---|
| Tablero alojado en un servidor web embebido, conectado a la WLAN de las autoridades | Servidor HTTP en el puerto 80 del Arduino UNO R4 WiFi; la página va dentro del firmware |
| Acceso desde un navegador, en computador o teléfono | Página HTML única, sin instalar nada |
| Valor actual de las variables | Ruta `/data`, que la página consulta cada 3 s |
| Histórico reciente | El tablero local muestra solo el valor actual. El histórico está en el tablero global y en SQLite ([[10-Gateway IoT y MQTT]]) |
| Estado de las alertas | Tarjetas de estado (BAJO, MEDIO, ALTO) y riesgo en porcentaje |
| Desactivar alarmas físicas | Botón «Apagar alarma» (`/alarmoff`) |
| Acceso restringido a usuarios autorizados | Autenticación HTTP Basic en todas las rutas |

## 2. Servidor HTTP

El servidor corre en el hilo de red, que lo atiende en cada ciclo de 20 ms junto con MQTT ([[06-Diseño de Software]], sección 2). En cada ciclo atiende como máximo un cliente: lee la petición hasta el final de las cabeceras o hasta 1,5 s, responde con `Connection: close` y cierra. Como corre en su propio hilo, una petición lenta no detiene la medición ni el LCD.

La página está en la constante `PAGINA` del mismo `.ino`. Es una página corta con estilos y un script que pide `/data` cada 3 s y dibuja una tarjeta por variable.

## 3. Rutas HTTP

| Ruta | Función |
|---|---|
| `/data` | JSON con el valor actual de todas las variables, el riesgo y el estado de la alarma (el mismo de la telemetría MQTT) |
| `/alarmoff` | Silencia la alarma física, solo si hay un evento activo |
| `/alarmon` | Rearma la alarma física |
| `/savebase` | Pide una nueva línea base con los valores actuales |
| Cualquier otra | Entrega el tablero |

Respecto al Challenge #2 desaparecieron las rutas `/history`, `/measure`, `/led` y `/wifi`, y la ruta `/mqtt` que había en versiones intermedias de este challenge. La red Wi-Fi y la IP del broker ahora se compilan en el firmware.

## 4. Tablero de control

El tablero muestra diez tarjetas: temperatura, humedad, presión, distancia, radiación (W/m²), VPD, evaporación, riesgo (%), estado y conexión MQTT. Debajo están los botones «Apagar alarma», «Activar alarma» y «Guardar línea base», y una línea donde aparece la respuesta del nodo a cada botón.

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/tablero-local-version-anterior.jpg?raw=true" width="700" alt="Tablero local de AERIS con datos en vivo y riesgo alto"/>

*Figura 6. Tablero local servido por el nodo el 4 de noviembre de 2026, con la versión anterior del firmware: lecturas en vivo, riesgo de 100 % (ALTO), alertas de nivel y botón «Apagar alarma».*

Esta captura es de la versión anterior del firmware, que todavía guardaba lecturas en EEPROM y tenía pestañas de histórico, Wi-Fi y tema. El tablero del firmware entregado es la página más corta que describe esta sección. [COMPLETAR: captura del tablero del firmware entregado y de la ventana de login]

## 5. Restricción de acceso

### 5.1 Qué había en el Challenge #2

La única barrera era la red: quien estuviera en la WLAN podía abrir el tablero y apagar la alarma. El requisito de usuarios autorizados quedó parcial y así se declaró en esa entrega.

### 5.2 Qué se implementó

Todas las rutas piden autenticación HTTP Basic [28]. El nodo busca en la petición la cabecera `Authorization` con el usuario y la clave codificados en Base64. Si no la encuentra, responde `401 Unauthorized` con la cabecera `WWW-Authenticate`, y el navegador muestra su ventana de login. Esto incluye las rutas de acción (`/alarmoff`, `/alarmon`, `/savebase`). Una vez que el usuario se autentica, el navegador repite la credencial en las consultas a `/data`.

Ahora hay dos barreras: estar en la WLAN (WPA2) y conocer la credencial.

### 5.3 Limitaciones que se declaran

- HTTP Basic envía la credencial codificada en Base64, sin cifrar. Dentro de una WLAN con WPA2 el tráfico va cifrado en el aire, pero otro equipo de la misma red podría capturarlo. La solución completa es HTTPS, que queda como trabajo futuro.
- Hay un solo usuario, compilado en el firmware. No hay roles ni registro de quién apagó la alarma.
- En el prototipo se usó la misma clave para el tablero, para MQTT y para la red Wi-Fi. En un despliegue real cada servicio debe tener la suya.

## 6. Apagado de la alarma desde el tablero local

1. La autoridad abre el tablero e ingresa usuario y clave.
2. Presiona «Apagar alarma». El navegador llama a `/alarmoff`.
3. Si hay un evento activo, el nodo marca la alarma como silenciada (`alarmaRoja = false`) y responde «Alarma apagada». El hilo de pantalla apaga D9 en su siguiente ciclo, a más tardar en 200 ms. Si no hay evento, el nodo responde «No hay alarma activa» y no cambia nada.
4. Como cambió el permiso de la alarma, el nodo publica una alerta con `alarmaRoja = false`. El gateway la recibe y pone el switch de Ubidots en 0, así el tablero global refleja lo que se hizo en el local.
5. Cuando el evento termina, el nodo rearma la alarma por sí mismo.

El diagrama de secuencia está en [[07-Diagramas UML]].
