Esta página presenta las restricciones identificadas, agrupadas en seis dimensiones, y la decisión de diseño que responde a cada una.

## 1. Restricciones técnicas

| Restricción | Origen | Decisión en el diseño |
|---|---|---|
| Microcontrolador como sistema embebido y Raspberry Pi como Gateway IoT | Enunciado | Arduino UNO R4 WiFi (Renesas RA4M1 + radio ESP32-S3) [9] y Raspberry Pi con `gateway.py` |
| Medición y transmisión por ISR o hilos independientes del hilo principal | Enunciado | Nodo: tres hilos de FreeRTOS (sensores, red y pantalla). Gateway: cinco hilos; el hilo principal solo espera |
| Datos almacenados en una base de datos local antes de ir a la nube | Enunciado | SQLite (`aeris.db`): cada lectura se guarda al llegar; el agregado se guarda antes de publicarse |
| MQTT entre dispositivo y gateway, y entre gateway y plataforma | Enunciado | Mosquitto local (puerto 1883, usuario y clave) y MQTT sobre TLS (8883) hacia Ubidots |
| Procesamiento local antes de la transferencia | Enunciado | Validación por rango físico, mediana por ventana y envío solo del agregado |
| Alarma física y variables en tiempo real en el dispositivo | Enunciado | LED rojo en D9 y LCD 16x2 por I2C |
| Tablero local en servidor web embebido, en la WLAN de la zona | Enunciado | `WiFiServer` en el puerto 80; la página va en la flash del microcontrolador |
| Tablero global consultable desde cualquier lugar de Colombia | Enunciado | Tablero en Ubidots |
| Acceso restringido a usuarios autorizados, local y global | Enunciado | HTTP Basic [28] en todas las rutas del nodo; cuenta de usuario en Ubidots |
| Desactivar alarmas físicas | Enunciado | Local: `/alarmoff`. Global: switch `alarma` en Ubidots, que el gateway traduce a `aeris/<id>/cmd` |
| Módulo de IA de predicción, anomalías o recomendación | Enunciado | Regresión y residuos en el gateway; LLM por API para redactar la recomendación |
| La librería `WiFiS3` no es segura entre hilos | Librería del core | Solo el hilo de red usa Wi-Fi, MQTT y HTTP |
| El FreeRTOS del UNO R4 trae los mutex desactivados | Configuración del core | Semáforos binarios como candado para los datos compartidos y el bus I2C |
| La radio del UNO R4 es un ESP32-S3 al que se le habla por UART | Diseño de la placa [9] | El hilo de red corre cada 20 ms |
| El UNO R4 no tiene recursos cómodos para TLS con certificados propios | Plataforma | MQTT local sin TLS, con usuario y clave dentro de una WLAN con WPA2. El TLS se aplica en el tramo que sale a internet |
| Cuota del plan académico de Ubidots (10 variables por dispositivo y un tope diario y por minuto de datos) | Plataforma | Dos dispositivos (`aeris` y `aeris-ia`), envío cada 300 s y reenvío con pausa de 20 s |
| Zona ciega del ultrasonido (20 cm) | AJ-SR04M | Se descartan lecturas fuera del rango de 20 a 400 cm en el nodo y otra vez en el gateway |
| Sin piranómetro calibrado | Costo y disponibilidad | La irradiancia se estima con un panel solar y una resistencia de carga, sin calibrar contra un piranómetro |
| La red de la universidad aísla a los clientes entre sí | Entorno de pruebas | Las pruebas se hicieron con un punto de acceso propio (teléfono en 2,4 GHz) |

## 2. Restricciones económicas

El nodo reutiliza los módulos de los challenges anteriores. Las compras nuevas de esta etapa fueron el panel solar y una tarjeta microSD; la Raspberry Pi fue prestada. Los servicios externos se usan en sus planes gratuitos: Ubidots en plan académico, Groq en plan gratuito y Telegram sin costo.

| Componente | Cantidad | Costo aproximado (COP) |
|---|---|---|
| Arduino UNO R4 WiFi | 1 | $ 80.000 |
| BME280 | 1 | $ 24.000 |
| AJ-SR04M | 1 | $ 35.000 |
| Panel solar de 5 V y 3 mA | 1 | $ 22.000 |
| LCD 16x2 con I2C | 1 | $ 21.000 |
| LEDs, resistencias, pulsadores, cables, protoboard | Varios | $ 65.000 |
| Raspberry Pi 5 de 8 GB (prestada), tarjeta microSD y fuente | 1 | Unos 200 USD por la Raspberry Pi; el costo de la microSD y la fuente no se registró |
| **Total** | | $ 247.000 en el nodo, más la Raspberry Pi |

El costo recurrente del prototipo es la energía y la conexión a internet del gateway. En un despliegue real habría que sumar el plan de la plataforma en la nube si se superan las cuotas gratuitas ([[14-Modelo de Negocio]]).

## 3. Restricciones regulatorias y de seguridad

- **Uso de los datos.** El sistema es una herramienta comunitaria de alerta temprana. No es un instrumento oficial, no tiene certificación metrológica y sus datos no reemplazan la red de referencia del IDEAM.
- **Alineación metodológica.** La lógica de fusión sigue la estructura del Índice de Vulnerabilidad Hídrica del IDEAM [6] como analogía de diseño. No pretende cumplir esa norma.
- **Espectro radioeléctrico.** La radio opera en la banda de 2,4 GHz (IEEE 802.11 [13]), de uso libre en Colombia. No requiere licencia.
- **Datos personales.** El sistema no recolecta datos personales: solo variables ambientales. El identificador del chat de Telegram de la autoridad se guarda únicamente en el archivo de configuración del gateway.
- **Datos enviados a terceros.** A Ubidots y al proveedor del modelo de lenguaje solo salen variables ambientales y resultados numéricos. No sale ninguna credencial ni dato personal.
- **Manejo de credenciales.** Los tokens de Ubidots, Groq y Telegram viven solo en `gateway/.env`, que no se versiona. El repositorio incluye `.env.ejemplo` sin valores.
- **Recomendaciones de la IA.** Sirven de apoyo. La decisión es de la autoridad, y el modelo generativo no participa en la activación de alarmas.

## 4. Restricciones de espacio y energía

- El nodo cabe en una caja impresa de unos 15 cm de lado; el gateway es una Raspberry Pi que puede quedar bajo techo.
- El ultrasonido necesita línea de vista al agua y quedar al menos 20 cm por encima del nivel máximo.
- El BME280 debe quedar expuesto al aire pero protegido de la lluvia y del sol directo; el panel solar debe mirar al cielo sin sombra.
- El nodo y el gateway deben estar en la misma WLAN. El gateway necesita además salida a internet para la nube, la IA por API y Telegram.
- En las pruebas el nodo se alimentó con una batería externa por USB-C. El consumo no se midió.

## 5. Restricciones de escalabilidad

El diseño admite varios nodos. Cada uno publica en `aeris/<id>/...` con su propio identificador, y el gateway se suscribe con comodín (`aeris/+/telemetria`), así que un segundo nodo no requiere cambiar el broker. Las tablas de SQLite guardan el identificador del dispositivo en cada fila.

Hay dos límites: el gateway reenvía a la nube y analiza con IA solo el último dispositivo que publicó, y el plan académico de Ubidots limita la cantidad de dispositivos y de variables. Con varios nodos habría que llevar el estado por dispositivo y cambiar de plan.

## 6. Restricciones de tiempo

- **Del fenómeno frente al reto.** Una sequía se desarrolla en semanas; el reto dura pocas. La predicción de vaciado se demostró con datos de laboratorio y con el simulador (`simular.py`), no con un evento real.
- **Del sistema.** El nodo publica telemetría cada 5 s y las alertas de inmediato. El gateway agrega y sube cada 300 s para respetar la cuota de la nube, de modo que el tablero global tiene un retraso de hasta 5 minutos; las alertas por Telegram no esperan ese ciclo.
- **De la IA.** El análisis corre cada 300 s sobre una ventana de 3 horas y necesita al menos 10 lecturas válidas.

## 7. Síntesis

| Dimensión | Restricción dominante | Consecuencia principal |
|---|---|---|
| Técnica | MQTT en los dos tramos, base de datos y procesamiento local | Arquitectura de tres capas: nodo, gateway y nube |
| Económica | Bajo costo | Reutilización del nodo y uso de planes gratuitos |
| Regulatoria | Datos no oficiales y credenciales de terceros | Alertas indicativas; claves fuera del repositorio |
| Espacio | El gateway necesita WLAN e internet | La alerta en sitio se mantiene independiente |
| Escalabilidad | Cuota de la nube y estado por dispositivo | Temas MQTT por nodo; varios nodos como trabajo futuro |
| Tiempo | Fenómeno lento, reto corto | Validación con laboratorio y simulador |
