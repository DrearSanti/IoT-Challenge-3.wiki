## 1. Contexto del problema

### 1.1 Situación hidrológica de la región

Durante el 2026, el Gobierno Nacional y el IDEAM confirmaron que el Fenómeno de El Niño empezó antes de lo esperado [1]. Esto agravó los problemas ambientales, climáticos e hidrológicos que ya existían en la Sabana de Bogotá y en gran parte de Cundinamarca. La disponibilidad de agua dulce se volvió una amenaza para la seguridad hídrica, la agroindustria y la salud pública, por dos situaciones que ocurren al mismo tiempo: la disminución de las lluvias en las cuencas abastecedoras y el aumento de la evaporación por radiación solar [1].

### 1.2 Municipios en riesgo

La Corporación Autónoma Regional de Cundinamarca (CAR) identificó municipios del departamento en riesgo extremo de desabastecimiento de agua e incendios forestales, principalmente por el agotamiento de las fuentes superficiales y de los reservorios locales [2].

### 1.3 Presión sobre los caudales

El alto consumo de agua para actividades industriales y distritos de riego presiona los caudales de los ríos de Sabana Centro. Además, las autoridades distritales tipificaron 16 escenarios de riesgo crítico para la región metropolitana; entre ellos, el desabastecimiento de agua potable y la caída de los niveles de los embalses son los de mayor impacto [3].

### 1.4 El vacío que atiende el proyecto

Ante esta situación se ordenaron planes de contingencia para reforzar el monitoreo hidrometeorológico continuo [4]. Aun así, faltan herramientas locales que crucen al mismo tiempo las variables del clima y el nivel del agua y que le entreguen a la autoridad el dato junto con una indicación de qué hacer. AERIS propone una infraestructura de vigilancia distribuida basada en IoT, complementaria a las redes institucionales, con un tablero de control local y otro global, notificaciones y un módulo de IA que apoya la decisión.

## 2. Planteamiento del reto

> Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

### 2.1 Pregunta guía

¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro, que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ y en un tablero de control local y global a las autoridades locales de manera efectiva?

## 3. Justificación

### 3.1 Complementariedad con las redes institucionales

La red del IDEAM trabaja a escala de cuenca y consolida la información de manera periódica [7]. Un reservorio de una vereda puede quedarse sin agua aunque los indicadores generales de la cuenca sigan en niveles normales. El nodo AERIS vigila un solo punto de almacenamiento y reacciona en segundos, una escala que la red oficial no cubre. La complementa; no la reemplaza. El monitoreo de nivel en reservorios con IoT [25] y los nodos con servidor web embebido [26], [27] son líneas de trabajo conocidas; el aporte de AERIS está en unir la fusión de señales, el procesamiento en el borde y la recomendación.

### 3.2 Detección de eventos complejos mediante fusión

Una bajada del nivel con calor, aire seco y mucha radiación representa más riesgo que la misma bajada con clima fresco y húmedo, porque el agua se pierde más rápido. Un solo sensor no distingue los dos casos; la combinación de señales sí. A esa conclusión llegamos en el Challenge #1 y sigue vigente.

### 3.3 Por qué un gateway en el borde

En el Challenge #2 el nodo hacía todo: medir, decidir, guardar y servir el tablero. Eso tiene un techo: 8 KB de EEPROM, dos navegadores a la vez y ningún análisis más allá de las reglas. Llevar parte del cómputo a un equipo cercano a los sensores, en lugar de enviarlo todo a la nube, es la idea de la computación en el borde [41]. El gateway en la Raspberry Pi nos sirve para lo siguiente:

- Almacena sin límite práctico y permite consultar el histórico con SQL.
- Procesa antes de subir: a la nube llega la mediana de cada ventana en lugar de cada lectura. Esto reduce el tráfico, filtra los picos del ultrasonido y respeta la cuota de la plataforma.
- Aísla al nodo de internet. El Arduino solo habla con la Pi dentro de la WLAN. Si se cae internet, el gateway guarda y reenvía después; el nodo ni se entera.

### 3.4 Por qué una plataforma en la nube

El tablero embebido solo se ve dentro de la WLAN de la zona. Una autoridad municipal o departamental no está siempre allí. La nube permite consultar el estado y apagar la alarma física desde cualquier lugar de Colombia, con una cuenta autorizada.

### 3.5 Por qué IA, y por qué de dos capas

Para racionar a tiempo hay que saber a qué ritmo baja el nivel y cuánto falta para que se acabe el agua. Esa pregunta se responde con una regresión, que es verificable y barata. La IA generativa se usa para traducir los números a una recomendación corta en lenguaje natural para una autoridad que no es técnica. La decisión nunca depende del modelo generativo ([[11-Módulo de Inteligencia Artificial]]).

### 3.6 La alerta local no depende de la red

En Sabana Centro la conectividad no es uniforme. Por eso la alerta en sitio (LCD, semáforo y alarma roja) funciona aunque fallen la WLAN, el gateway o internet. Ninguna capa nueva es requisito de la anterior.

## 4. Alcance del proyecto

Incluye un nodo que mide nivel de agua, temperatura, humedad y presión y estima la irradiancia solar con un panel; calcula VPD y un índice de riesgo; alerta en sitio; sirve un tablero local con acceso restringido; publica por MQTT a un gateway que guarda en SQLite, procesa, analiza con IA, notifica por Telegram y sube a una plataforma en la nube desde la que también se puede apagar la alarma.

No incluye medición de caudal (el enunciado admite nivel y/o caudal), certificación metrológica, validez oficial de los datos, despliegue permanente en campo (hubo una prueba en un lago) ni operación con varios nodos a la vez (el diseño lo permite, pero no se probó).

El sistema identifica condiciones compatibles con un aumento del riesgo de sequía. No declara sequía meteorológica.
