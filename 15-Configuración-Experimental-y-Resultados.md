Esta página describe cómo se validó el sistema: la estrategia, el montaje, el protocolo de pruebas con sus criterios de aceptación, los resultados y su análisis.

## 1. Estrategia de validación

Como en los challenges anteriores, la integración fue incremental: cada capa se probó antes de conectar la siguiente.

| Etapa | Qué se valida | Cómo se observa |
|---|---|---|
| 1. Nodo | Sensores, hilos, fusión, alarma y tablero local con login | LCD, LEDs, navegador |
| 2. Nodo a gateway | Publicación MQTT y recepción | `mosquitto_sub` en la Raspberry Pi |
| 3. Almacenamiento y procesamiento | Lecturas, validación y agregados | Consultas `sqlite3` |
| 4. IA y notificaciones | Predicción, anomalía, recomendación y mensajes | Registro del servicio y Telegram |
| 5. Nube | Datos en Ubidots y switch de alarma | Tablero global y LED rojo |

Cada prueba tiene un criterio de aceptación fijado antes de ejecutarla.

## 2. Configuración experimental

### 2.1 Instrumentación y entorno

| Elemento | Detalle |
|---|---|
| Nodo | Arduino UNO R4 WiFi con AJ-SR04M, BME280, panel solar, LCD y semáforo, en su carcasa, alimentado con batería externa. Las pruebas del 4 y el 5 de noviembre, y la Figura 11, son de la versión anterior del firmware, con el TCS230, porque el firmware entregado es del 9 de noviembre. No se registró qué pruebas se repitieron con él |
| Gateway | Raspberry Pi 5 de 8 GB con Mosquitto, `gateway.py` como servicio y SQLite |
| Red | Punto de acceso de un teléfono en 2,4 GHz con WPA2; nodo, gateway y computador en la misma red |
| Escenarios | Entorno controlado y un lago. El recipiente del entorno controlado y sus dimensiones no se registraron |
| Referencia de distancia | Cinta métrica |
| Herramientas | Monitor Serie, `mosquitto_sub`, `mosquitto_pub`, `sqlite3`, `journalctl`, navegador |
| Fecha de la corrida | 9 de noviembre de 2026 |

No se usó la red de la universidad porque aísla a los clientes entre sí y el nodo no alcanza al broker.

### 2.2 Montaje

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-vista-general.jpg?raw=true" width="700" alt="Montaje del nodo durante las pruebas"/>

*Figura 10. Montaje del nodo durante las pruebas del 9 de noviembre.*

### 2.3 Parámetros para la demostración

En operación normal el gateway agrega y analiza cada 300 s. Para ver resultados dentro de una sesión de pruebas se usaron valores más cortos (`IA_INTERVALO_S=60`, `IA_VENTANA_S=900`, `IA_NOTIFICAR_SIEMPRE=1`). Estos valores son solo para la demostración.

## 3. Protocolo de pruebas

| ID | Requisito | Procedimiento | Criterio de aceptación |
|---|---|---|---|
| P1 | Variables en tiempo real en el dispositivo | Encender el nodo y observar el LCD | El LCD rota las pantallas con temperatura, humedad, presión, distancia, radiación, evaporación, riesgo y red |
| P2 | Alarma física y fusión | Guardar la línea base y bajar el nivel 1 cm o más | `riesgo` pasa a ALTO y se enciende el LED rojo; al recuperar el nivel por debajo de 0,6 cm de descenso se apaga |
| P3 | Acceso restringido local | Abrir el tablero sin credencial y luego con ella | Sin credencial, respuesta 401; con credencial, carga el tablero |
| P4 | Apagar la alarma desde el tablero local | Con la alarma activa, presionar «Apagar alarma» | El LED rojo se apaga; `scoreRiesgo` y `riesgo` no cambian |
| P5 | Alarma protegida contra silencios accidentales | Sin evento activo, enviar `alarmoff` | El nodo responde que no hay alarma activa y sigue armado |
| P6 | MQTT del nodo al gateway | `mosquitto_sub -t 'aeris/#' -v` en la Pi | Llega telemetría cada 5 s y el estado `online` |
| P7 | Broker con autenticación | Conectarse a Mosquitto sin usuario | El broker rechaza la conexión |
| P8 | Almacenamiento en SQLite | Consultar `lecturas` dos veces con un minuto de diferencia | El número de filas aumenta; las lecturas fuera de rango quedan con `valida = 0` |
| P9 | Procesamiento local | Consultar `agregados` después de una ventana | Hay una fila por ventana con la mediana de cada variable |
| P10 | Notificación de alerta | Repetir P2 con el gateway activo | Llega un mensaje a Telegram con el riesgo y la alarma de nivel |
| P11 | Notificación de desconexión | Apagar el nodo | El gateway registra `offline` y llega el mensaje a Telegram |
| P12 | IA: predicción y recomendación | Dejar bajar el nivel, o usar el simulador | La tabla `ia` registra tasa, horas a vacío y recomendación; el sentido de la recomendación coincide con la tendencia real |
| P13 | IA: anomalía | `simular.py --n 40 --cada 2 --anomalia` | El ciclo siguiente registra `anomalia = 1` y la lectura queda marcada |
| P14 | Datos en la nube por MQTT | Configurar el token y esperar una ventana | Las variables aparecen en Ubidots y `enviado_nube` pasa a 1 |
| P15 | Apagar la alarma desde la nube | Con la alarma activa, poner el switch en 0 | El LED rojo se apaga |
| P16 | Tolerancia a caída de internet | Cortar internet al gateway durante dos ventanas y restablecerlo | Los agregados quedan pendientes y luego se reenvían con su hora original |
| P17 | Tolerancia a caída del gateway | Apagar la Raspberry Pi con el nodo midiendo | El LCD muestra `MQTT --`, el nodo sigue midiendo y alertando |

## 4. Resultados

### 4.1 Nodo (P1 a P5)

| Prueba | Estado | Observación |
|---|---|---|
| P1 | Ejecutada | El LCD mostró temperatura y humedad (23,3 °C y 47,6 % en la Figura 4) y el índice de luz del TCS230 (Figura 11) |
| P2 | Ejecutada según el acta 03 | Resultado no registrado |
| P3 | Ejecutada (4 de noviembre) | Sin credencial el nodo respondió 401; con la credencial se abrió el tablero. |
| P4 | Ejecutada | El apagado desde el tablero local funcionó. No se registró captura del momento del apagado; el botón se ve en la Figura 6 |
| P5 | Ejecutada según el acta 03 | Resultado no registrado |

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-lcd-indice-luz.jpg?raw=true" width="700" alt="LCD mostrando el índice de luz"/>

*Figura 11. Pantalla del índice de luz del TCS230 en el LCD, con la versión anterior del nodo.*

Sobre el índice de luz: el valor de la Figura 11 (64 516) es muy alto frente al umbral de 300 unidades con el que la fusión normaliza la luz. La causa más probable es que los LEDs blancos del propio módulo TCS230, que se ven encendidos dentro de la carcasa en las Figuras 1 y 2, iluminan el sensor; en ese caso la lectura no representa la luz ambiente y el término de luz del score queda saturado. No se descarta un problema en el conteo de periodos; queda por verificar con el sensor destapado y los LEDs apagados. Se trata en [[17-Problemas y Soluciones]].

Sobre el ultrasonido: en la sesión del 5 de noviembre el ultrasonido y el sensor de luz reportaron −1 (lectura inválida). El firmware los trató como se diseñó: no entraron al score y el gateway las habría marcado como inválidas. Que fallaran dos sensores a la vez apunta a algo compartido, como un GND o los 5 V sueltos en la protoboard, pero la causa no se confirmó. Después de revisar el cableado, el 9 de noviembre el ultrasonido volvió a leer (279 cm y 127 cm).

La exactitud de cada sensor se caracterizó en el Challenge #2 con los mismos módulos: error absoluto promedio de 2,16 cm en distancia entre 30 y 200 cm, y temperatura con una diferencia de +1,5 °C frente a la referencia. Esa caracterización no se repitió.

### 4.2 Gateway: MQTT, SQLite y procesamiento (P6 a P9)

| Prueba | Estado | Observación |
|---|---|---|
| P6 | Ejecutada (5 y 9 de noviembre) | Figuras 12 y 13. El registro del gateway mostró `AERIS-20D0 esta online` el 5 de noviembre a las 11:14 y el 9 de noviembre a las 11:39, y el LCD mostró `MQTT OK` |
| P7 | Ejecutada según el acta 03 | Resultado no registrado |
| P8 | Ejecutada | El ciclo de IA de las 12:00 del 9 de noviembre leyó 47 lecturas válidas de la tabla `lecturas` (Figura 12). No se guardó la salida de la consulta `sqlite3` |
| P9 | Ejecutada según el acta 03 | Resultado no registrado |

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/journalctl-gateway-ia.jpg?raw=true" width="700" alt="Registro del servicio aeris-gateway con el ciclo de IA y la notificación"/>

*Figura 12. Registro del servicio `aeris-gateway` el 9 de noviembre de 2026: arranque a las 11:59:56, conexión con Mosquitto, nodo `AERIS-20D0` en línea y, a las 12:00:19, ciclo de IA con su recomendación y la notificación a Telegram.*

El registro también muestra que en ese momento el gateway no tenía token de Ubidots: los agregados quedaron pendientes en SQLite y el resultado de la IA no se pudo subir a `aeris-ia` (quedó en la tabla `ia`). Es el comportamiento diseñado para la falta de nube.

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/gateway-reconexiones.jpg?raw=true" width="700" alt="Registro del gateway el 5 de noviembre con el nodo AERIS-20D0 en línea"/>

*Figura 13. Registro del gateway el 5 de noviembre de 2026 a las 11:14: el nodo `AERIS-20D0` aparece en línea y la IA espera a tener 10 lecturas válidas. La conexión con Mosquitto se repite cada 2 s, el síntoma de dos gateways corriendo a la vez ([[17-Problemas y Soluciones]], sección 3.3.1).*

### 4.3 Notificaciones e IA (P10 a P13)

| Prueba | Estado | Observación |
|---|---|---|
| P10 | Ejecutada | El 5 de noviembre a las 11:36 llegó una alerta de riesgo ALTO (score 80 %) generada con `mosquitto_pub`, es decir, publicada a mano y no por el nodo (Figura 14). Después llegaron los avisos de riesgo alto con alarma de nivel del nodo `AERIS-20D0` (Figura 9). El mismo aviso llegó varias veces seguidas ([[17-Problemas y Soluciones]], sección 3.6) |
| P11 | Ejecutada (5 de noviembre) | A las 11:19 llegó a Telegram el aviso de que el dispositivo se desconectó, generado por el *Last Will* (Figura 14) |
| P12 | Ejecutada (9 de noviembre) | A las 11:54, con el simulador, el modelo interpretó mal el signo: con una tasa de −390 cm/h dijo que el tanque perdía agua (Figura 15). Se corrigió la instrucción y a las 12:00 la recomendación fue correcta («nivel subiendo, sin pérdidas») y llegó a Telegram (Figura 12) |
| P13 | Ejecutada con el simulador | El pico de 8 cm se detectó como anomalía con z = 16,18 |

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/telegram-desconexion-y-alerta.jpg?raw=true" width="700" alt="Avisos de desconexión y de riesgo alto en el chat del bot"/>

*Figura 14. Chat del bot «AERIS Alertas» el 5 de noviembre de 2026: aviso de desconexión del nodo `AERIS-20D0` (11:19, P11) y alerta de riesgo alto del dispositivo de prueba `AERIS-PRUEBA`, publicada a mano con `mosquitto_pub` (11:36, P10).*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/ia-error-signo.jpg?raw=true" width="700" alt="Registro del gateway con la recomendación equivocada del modelo"/>

*Figura 15. Primera corrida de P12, el 9 de noviembre de 2026 a las 11:54, con el simulador (`AERIS-SIM0`): con una tasa de −390 cm/h, que significa que el nivel sube, el modelo recomendó actuar ante una fuga. La corrida corregida de las 12:00 está en la Figura 12.*

### 4.4 Nube (P14 a P16)

| Prueba | Estado | Observación |
|---|---|---|
| P14 | Ejecutada | Las variables llegaron a Ubidots; la última actualización visible es del 9 de noviembre a las 20:52 (Figuras 7 y 8). No se guardó la consulta de `enviado_nube` |
| P15 | Ejecutada según el acta 03 | Resultado no registrado |
| P16 | Ejecutada según el acta 03 | Sin token configurado, los agregados quedaron en SQLite con `enviado_nube = 0`, que es el comportamiento diseñado para la falta de nube |

### 4.5 Tolerancia a fallas (P17)

| Prueba | Estado | Observación |
|---|---|---|
| P17 | Ejecutada según el acta 03 | Resultado no registrado |

## 5. Análisis de resultados

### 5.1 La cadena nodo, gateway, IA y notificación

Las pruebas P6, P8, P10, P11 y P12 recorren la cadena completa: una medición del nodo termina, sin intervención manual, como una fila en la base de datos y como un mensaje en el teléfono de la autoridad. 
### 5.2 El error de la IA y su corrección

La primera recomendación generada contradecía los datos: con el nivel subiendo, el modelo recomendó actuar ante una pérdida de agua. El cálculo estaba bien; el modelo interpretó mal el signo de un número. Lo corregimos entregándole la tendencia ya resuelta en palabras. Como el modelo no decide nada, el error se quedó en un texto ([[11-Módulo de Inteligencia Artificial]]).

### 5.3 El dato de luz

Con el TCS230 el índice de luz no servía y además subía el score de riesgo. Se detectó porque el LCD mostraba el valor crudo. En la versión entregada la radiación se mide con un panel solar en W/m² ([[05-Diseño de Hardware]]). No se registró una verificación del panel con poca luz o de noche.

### 5.4 Cumplimiento de requisitos del enunciado

| Requisito | Estado | Evidencia |
|---|---|---|
| Nivel de agua y variables meteorológicas | Cumple | P1 |
| Medición y transmisión por ISR o hilos | Cumple | 3 hilos de FreeRTOS en el nodo, 5 hilos en el gateway ([[06-Diseño de Software]], [[10-Gateway IoT y MQTT]]) |
| Lógica de fusión | Implementada; prueba sin resultado registrado | P2 |
| Alarma física y variables en el dispositivo | Variables: cumple. Alarma: implementada; prueba sin resultado registrado | P1, P2 |
| Tablero local en servidor embebido | Cumple | P3, P4 |
| Acceso restringido local | Cumple | P3 |
| Gateway en Raspberry Pi | Cumple | P6 |
| MQTT entre dispositivo y gateway | Cumple | P6 |
| Base de datos local y procesamiento | Base de datos: cumple. Procesamiento: implementado; prueba sin resultado registrado | P8, P9 |
| Notificaciones | Cumple | P10, P11 |
| Módulo de IA | Cumple | P12, P13 |
| Desactivar alarmas físicas | Local: cumple. Nube: implementado; prueba sin resultado registrado | P4, P15 |
| MQTT entre gateway y plataforma | Cumple | P14 |
| Tablero global con acceso restringido | Cumple: tablero en Ubidots con cuenta de usuario | P14, Figuras 7 y 8 |

### 5.5 Síntesis

Quedó demostrada la cadena que va del nodo al gateway, a la base de datos, a la IA y a Telegram (P6, P8 y P10 a P13), junto con el acceso restringido al tablero local (P3), el apagado local de la alarma (P4) y la llegada de los datos a Ubidots (P14). La alerta de P10 del 5 de noviembre se publicó a mano; los avisos de la Figura 9 sí los generó el nodo `AERIS-20D0`. Las pruebas de fusión y alarma (P2 y P5), del broker sin credencial (P7), de los agregados (P9), del apagado desde la nube (P15) y de tolerancia a fallas (P16 y P17) constan como ejecutadas en el acta 03, pero sus resultados no se registraron, y tampoco qué pruebas se repitieron con el firmware entregado. Esos requisitos están implementados en el código, pero no tienen evidencia de prueba.
