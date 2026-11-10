## 1. Conclusiones

### 1.1 Cumplimiento del reto

Se construyó un prototipo funcional que mide nivel de agua y variables meteorológicas en hilos de FreeRTOS, fusiona las señales, alerta en sitio, sirve un tablero local con acceso restringido, publica por MQTT a un gateway en Raspberry Pi que almacena en SQLite y procesa localmente, analiza con un módulo de IA y notifica a la autoridad. Los datos llegan al tablero global de Ubidots ([[15-Configuración Experimental y Resultados]], P14). El apagado de la alarma desde la nube (P15) consta como probado en el acta 03, pero su resultado no se registró.

### 1.2 Un sistema por capas que no se cae en cadena

La decisión más importante del semestre fue que ninguna capa nueva se volviera requisito de las anteriores. El nodo alerta sin red, y el gateway guarda, analiza y notifica sin nube. La nube amplía el alcance, pero el sistema funciona sin ella. En una región con conectividad irregular, de eso depende que la alerta llegue.

### 1.3 Hilos en el nodo y en el gateway

El enunciado pedía medición y transmisión fuera del hilo principal. En el Arduino se resolvió con tres hilos de FreeRTOS y en la Raspberry Pi con cinco hilos de Python. En los dos casos había que compartir datos entre flujos de ejecución sin leerlos a medias: en el nodo con semáforos de FreeRTOS y en el gateway con cerrojos de `threading`. En el nodo además hubo que decidir prioridades: la medición va primero, para que una red lenta no retrase la alarma.

### 1.4 El gateway cambia lo que el sistema puede hacer

Con 8 KB de EEPROM el nodo guardaba 160 registros. Con SQLite el histórico deja de ser una restricción, y el sistema puede validar, resumir, reenviar lo que no llegó y analizar tendencias.

### 1.5 El papel de la IA

La predicción y la detección de anomalías se hicieron con métodos que se pueden verificar a mano. El modelo generativo se usó solo para redactar. Cuando el modelo se equivocó, el error quedó en un texto y no en una alarma, y se corrigió sin tocar la lógica de decisión. Esa separación es la principal conclusión técnica del módulo.

### 1.6 Qué le dice el sistema a la autoridad

En el Challenge #1 el sistema decía "el nivel bajó". En el #2, "el riesgo es alto, y puede verlo desde su celular en la zona". En el #3 dice "a este ritmo el tanque se vacía en tantas horas; se recomienda racionar", y lo dice en el teléfono de quien decide.

### 1.7 Alcance

El sistema identifica condiciones compatibles con un aumento del riesgo de desabastecimiento. No declara sequía, no reemplaza la red oficial y sus recomendaciones son un apoyo a la decisión.

## 2. Retos del desarrollo

- Entender que en el UNO R4 la radio es otro procesador y ajustar toda la temporización a eso.
- Hacer convivir un servidor HTTP, un cliente MQTT y la medición en el microcontrolador, primero con interrupciones y después con hilos de FreeRTOS.
- Subir el código a medida que se desarrolla: el firmware llegó al repositorio el día de la entrega.
- Coordinar cinco hilos sobre una misma base de datos.
- Trabajar dentro de las cuotas de servicios gratuitos, y reaccionar cuando el proveedor retiró el modelo que se usaba.
- Lograr que el modelo de lenguaje no contradijera los datos.
- Probar un sistema de tres capas con una red que cambia de direcciones en cada sesión.

El detalle está en [[17-Problemas y Soluciones]].

## 3. Trabajo futuro

### 3.1 Prioridad alta

- TLS en el tramo local: MQTT y HTTP cifrados entre el nodo, el navegador y el gateway.
- Guardar la línea base y el estado de la alarma en EEPROM para que sobrevivan a un reinicio.
- Sacar del código la red Wi-Fi, la IP del broker y las claves del nodo, y usar una clave distinta para cada servicio.
- Calibrar el panel solar contra un piranómetro.
- Corregir el montaje del sensor de luz y recalibrar los umbrales con el recipiente real.
- Una clave por servicio y usuarios individuales en el tablero local, con registro de quién apagó la alarma.

### 3.2 Plataforma y escalabilidad

- Operar varios nodos con un solo gateway, llevando el estado por dispositivo.
- Dirección fija o nombre de red para el gateway, para no depender de configurar la IP.
- Alimentación solar y carcasa con grado de protección para intemperie.
- Evaluar una plataforma propia o un plan pago cuando el número de nodos supere la cuota gratuita.

### 3.3 Análisis

- Modelos de series de tiempo para la predicción, cuando haya histórico de varias semanas.
- Detección de anomalías en varias variables a la vez, no solo en el nivel.
- Un modelo de lenguaje local en el gateway, para que la recomendación no dependa de internet.
- Evaluación sistemática de las recomendaciones con casos de prueba.
- Incluir caudal.
- Recuperar el índice de sequía por periodo, calculado en el gateway con el histórico de SQLite.
- Fijar las versiones de las librerías del gateway en un `requirements.txt`.

## 4. Balance final

AERIS empezó el semestre como un Arduino con una pantalla y un semáforo, y termina como un ecosistema IoT con tres capas, dos tableros, una base de datos, notificaciones y un módulo de IA. Lo que quedó por hacer está identificado en esta wiki. En el camino aprendimos sobre interrupciones, concurrencia, protocolos y los límites de cada herramienta.
