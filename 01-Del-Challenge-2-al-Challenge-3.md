Esta página resume el recorrido de AERIS durante el semestre: qué dejó cada challenge, qué pide el Challenge #3 de nuevo, qué se conservó, qué cambió y cómo se atendió la retroalimentación recibida.

## 1. El recorrido del semestre

AERIS se construyó por capas a lo largo del semestre. Cada reto tomó lo que el anterior había dejado como trabajo futuro.

| | Challenge #1 | Challenge #2 | Challenge #3 |
|---|---|---|---|
| Idea central | Nodo autónomo que alerta en sitio | Nodo conectado con tablero en la WLAN | Ecosistema IoT: nodo, gateway, nube e IA |
| Microcontrolador | Arduino UNO R3 | Arduino UNO R4 WiFi | Arduino UNO R4 WiFi |
| Medición | Temporizadores de software en el `loop()` | Interrupciones (ISR) y tareas cooperativas | Hilos de FreeRTOS en el nodo e hilos de Python en el gateway |
| Notificación | LCD, semáforo y buzzer | In situ + tablero web embebido | In situ + tablero local + nube + Telegram |
| Red | Ninguna (restricción del reto) | Wi-Fi local y HTTP, sin MQTT | Wi-Fi, HTTP, MQTT local y MQTT sobre TLS a la nube |
| Almacenamiento | 4 periodos en EEPROM | Anillo de 160 registros en EEPROM | SQLite en el gateway e histórico en la nube |
| Acceso | No aplica | Solo por estar en la WLAN | Usuario y clave en el tablero local, cuenta en la nube |
| Análisis | Fusión por reglas | Fusión por reglas | Fusión + predicción, anomalías y recomendación con IA |

### 1.1 Qué fue el Challenge #1

Un nodo con Arduino UNO R3 que medía nivel de agua (AJ-SR04M), temperatura, humedad y presión (BME280) y luz (TCS230), y alertaba únicamente en sitio, sin redes de comunicación. De ahí vienen varias piezas que todavía usamos:

- La fusión de señales en un índice de riesgo por variación respecto a una línea base, con pesos inspirados en el Índice de Vulnerabilidad Hídrica del IDEAM [6].
- El déficit de presión de vapor (VPD) como fundamento físico de la demanda evaporativa [8].
- El índice de sequía por periodo, para distinguir un evento puntual de una tendencia.
- El muestreo no bloqueante. Ahí aprendimos que, en un microcontrolador de un solo hilo, la concurrencia cooperativa es necesaria para que el nodo funcione.

### 1.2 Qué fue el Challenge #2

El nodo pasó a un Arduino UNO R4 WiFi. La medición de tiempo crítico se movió a rutinas de interrupción y el propio microcontrolador empezó a servir un tablero web dentro de la WLAN de la zona, con valor actual, histórico de 160 registros y un botón para apagar la alarma física. No se usó MQTT porque el enunciado lo prohibía en esa etapa.

## 2. Qué pide el Challenge #3 de nuevo

| Requisito nuevo del enunciado | Respuesta en AERIS |
|---|---|
| Raspberry Pi como Gateway IoT | `gateway.py` como servicio `systemd` en la Raspberry Pi ([[10-Gateway IoT y MQTT]]) |
| Todos los datos del dispositivo viajan por MQTT al gateway | Cliente MQTT en el firmware y broker Mosquitto en la Pi |
| Base de datos local antes de la nube (se recomienda SQLite) | `aeris.db` con cuatro tablas |
| Procesamiento local antes de transferir | Validación por rango, mediana por ventana y agregado |
| Gateway y plataforma IoT se comunican por MQTT | MQTT sobre TLS (puerto 8883) hacia Ubidots |
| Tablero global, consultable desde cualquier lugar de Colombia | Tablero en Ubidots ([[12-Plataforma en la Nube y Notificaciones]]) |
| Acceso restringido a usuarios autorizados (local y global) | HTTP Basic en el nodo y cuenta en Ubidots |
| Recibir notificaciones ante cualquier eventualidad | Bot de Telegram: desconexión, alerta y recomendación |
| Desactivar alarmas físicas | Desde el tablero local y desde el switch de Ubidots |
| Medición y transmisión por ISR o hilos independientes | 3 hilos de FreeRTOS en el nodo y 5 hilos en el gateway |
| Módulo de Inteligencia Artificial | Predicción, anomalías y recomendación ([[11-Módulo de Inteligencia Artificial]]) |

## 3. Qué se heredó

| Elemento heredado | Estado en el Challenge #3 |
|---|---|
| Sensores AJ-SR04M y BME280, LCD y semáforo | Se conservan. El TCS230 se reemplazó por un panel solar ([[05-Diseño de Hardware]]) |
| Índice de riesgo por variación y VPD | Misma fórmula del índice; la alarma de nivel pasó de 0,8 cm a 1,0 cm. El índice de sequía por periodo no está en esta versión ([[08-Lógica de Fusión y Alertas]]) |
| Firmware del Challenge #2 | No se heredó: el firmware se escribió desde cero con hilos de FreeRTOS. Se mantuvieron la fórmula del índice y sus umbrales ([[06-Diseño de Software]]) |
| Tablero web embebido | Se conserva y ahora pide usuario y clave |
| Alerta en sitio independiente de la red | Se conserva: si no hay WLAN, gateway o nube, el nodo sigue alertando |
| Integración incremental como estrategia de pruebas | Se aplicó de nuevo: primero el nodo, luego MQTT, luego SQLite, luego IA y notificaciones, y al final la nube |

## 4. Qué cambió y por qué

| Cambio | Motivo |
|---|---|
| El nodo publica por MQTT además de servir HTTP | El enunciado exige que todos los datos lleguen al gateway por MQTT |
| El histórico principal pasó de la EEPROM a SQLite | Una base de datos en el gateway no tiene el límite de 8 KB y permite consultas y análisis |
| El tablero local pide usuario y clave | En el Challenge #2 el acceso quedó parcial: bastaba con estar en la WLAN |
| El firmware pasó de interrupciones a tres hilos de FreeRTOS | Cada tarea (sensores, red y pantalla) puede esperar sin detener a las demás, y la medición tiene la prioridad más alta |
| El TCS230 se reemplazó por un panel solar | El TCS230 dio lecturas fuera de escala; el panel entrega la radiación en W/m² |
| El hilo de red corre cada 20 ms | Cada consulta a la radio es un comando por UART al ESP32-S3 y tarda milisegundos |
| Se agregó una capa de análisis con IA | Requisito del enunciado. Con ella el sistema estima qué va a pasar y sugiere qué hacer |
| Las notificaciones salen del sitio | Antes solo se enteraba quien estaba frente al nodo o con el tablero abierto |

## 5. Retroalimentación del Challenge #2 y cómo se atendió

| Observación recibida | Qué se hizo en el Challenge #3 |
|---|---|
| En la sustentación faltó dominio técnico sobre el uso y la justificación de las interrupciones | El nodo pasó a hilos de FreeRTOS. La página 06 explica cada hilo y su prioridad, cómo comparten datos, por qué se usan semáforos binarios y qué pasa cuando la red se bloquea ([[06-Diseño de Software]], sección 3) |
| No era claro en el diseño cómo se visualizaban las alertas ni cómo se desactivaba la alarma física | Se agregaron diagramas de secuencia y de estados para la alerta y para el apagado de la alarma, tanto local como desde la nube ([[07-Diagramas UML]]) |
| No había un diferenciador frente a los demás equipos | IA de dos capas en la que la estadística decide y el modelo generativo solo explica; envío a la nube con confirmación y reenvío (*store-and-forward*); alarma que no se puede silenciar por accidente y se rearma sola |
| Las actas describían las actividades de forma superficial | Las tres actas de este challenge registran objetivo, desarrollo y resultado de cada reunión, y una tabla de tareas con integrante, fecha y resultado ([[20-Anexos]]) |
| El control de acceso al tablero había quedado parcial | HTTP Basic en todas las rutas del nodo; sin credencial el nodo responde 401 |
| Pruebas de tablero, fusión y alarma sin registrar | El protocolo de este challenge incluye la cadena completa nodo, gateway, IA y notificaciones, y registra qué se ejecutó y qué no ([[15-Configuración Experimental y Resultados]]) |

## 6. Lecciones aplicadas

- La alerta local no depende de nada más. Cada capa nueva (WLAN, gateway, nube, IA) se agregó sin volverla requisito de la anterior.
- Lo que no se validó se declara. Igual que en los challenges anteriores, lo que no se probó se dice en [[16-Autoevaluación]].
- Los criterios de aceptación se fijan antes de probar, como en el Challenge #2.
