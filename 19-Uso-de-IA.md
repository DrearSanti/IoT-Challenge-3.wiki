El enunciado exige declarar el uso de herramientas de inteligencia artificial: qué herramienta se consultó, el enlace de la conversación o las instrucciones exactas, cómo se validaron las respuestas y cómo se aplicaron a la solución. Esta página es esa declaración.

Hay dos usos distintos. El primero es la IA como herramienta de apoyo del equipo durante el desarrollo, que es lo que el enunciado pide declarar. El segundo es la IA como componente del sistema (el modelo de lenguaje que redacta las recomendaciones), que es parte de la solución y se documenta en [[11-Módulo de Inteligencia Artificial]].

## 1. Herramientas consultadas

El equipo usó Claude (Anthropic) como asistente en tres frentes. En todos, la herramienta propuso y el equipo decidió, revisó y probó.

| Herramienta | Quién la usó | Para qué se usó como apoyo |
|---|---|---|
| Claude (Anthropic) | Santiago Escobar | Análisis del enunciado, la rúbrica y la retroalimentación del Challenge #2; organización del repositorio; estructura y redacción de la wiki a partir del código, del resumen técnico del equipo y de la wiki del Challenge #2; diagramas en Mermaid; revisión de la redacción y contraste de la wiki con el código del gateway y del firmware |
| Claude (Anthropic) | Esteban Sequeda | Desarrollo de la nueva versión del firmware del nodo con hilos de FreeRTOS, el 9 de noviembre |
| Claude (Anthropic) | Esteban Sequeda | Auditoría técnica del proyecto el 9 de noviembre: contraste de la wiki con `gateway.py` y la guía de la Raspberry Pi, matriz de requisitos y lista de pendientes |

## 2. Instrucciones y uso de cada sesión

### 2.1 Documentación y repositorio (Santiago Escobar)

Instrucciones principales de la sesión, transcritas con correcciones de ortografía:

1. "Ahora vamos a hacer la última parte del challenge #3 de IoT, te voy a enviar toda la información que tenemos, el feedback del challenge anterior, el link de ambos challenges para que vuelvas a tener contexto y la rúbrica. Analiza todo y luego empezamos con la creación del nuevo repo del challenge #3."
2. "Quiero que mantengas la misma estructura del repo del challenge 2."
3. "Cuando digo misma estructura no es la misma información [...] si hay que agregar cosas se agregan, pero poniendo contexto de lo que llevamos haciendo durante el semestre."
4. "¿Agrego un gitignore o no?"
5. "Mientras, metámosle a la wiki con lo que podamos."

Material entregado a la herramienta: el enunciado, la rúbrica, la retroalimentación del Challenge #2, el resumen técnico del sistema escrito por el equipo, el código del gateway, las fotos del prototipo y los repositorios de los Challenges #1 y #2. Más adelante, el firmware, las actas y las capturas de las pruebas, para mantener la wiki al día con lo que el equipo iba entregando.

### 2.2 Firmware del nodo (Esteban Sequeda)

Esteban pidió apoyo para rehacer el firmware del nodo con hilos de FreeRTOS sobre el hardware que ya tenía el equipo, cambiando el TCS230 por el panel solar. La herramienta propuso la organización en tres hilos y una primera versión del código. Esteban la revisó, la compiló y corrigió el error de compilación que aparecía porque el FreeRTOS del UNO R4 no trae mutex (se cambió por un semáforo binario). Después la cargó en el UNO R4 WiFi. El diseño del firmware y sus decisiones se explican en [[06-Diseño de Software]].

### 2.3 Auditoría técnica (Esteban Sequeda)

La sesión se tituló "SUPERPROMPT MAESTRO — Reconstrucción, auditoría y documentación completa del Challenge #3 IoT". Pedía reconstruir y auditar el proyecto a partir del repositorio, la wiki y los challenges anteriores, marcando qué estaba verificado en el código y qué no. En esa sesión no estaban disponibles el enunciado, la rúbrica ni el firmware nuevo.

De la auditoría se tomaron la relación con el artículo de Terán et al., los códigos de error de MQTT, los pendientes del cambio de Wi-Fi y de la batería, la corrección del comentario de cuota en `gateway.py` y la recomendación de un `requirements.txt`. Lo que describía la versión anterior del firmware (TCS230 e interrupciones) se descartó al contrastarlo con el `.ino` entregado.

Los enlaces de las conversaciones no se comparten; las instrucciones principales quedan descritas en esta sección.

## 3. Cómo se validaron las respuestas

- Contraste con el código. Los temas MQTT, los hilos, las tablas de SQLite, los rangos de validación, los parámetros de la IA y el texto de la instrucción al modelo se verificaron contra `gateway.py` y `.env.ejemplo`. Los hilos, las rutas HTTP, los pines y los umbrales se verificaron contra el `.ino`.
- Contraste con el enunciado. Cada requisito se cruzó con una decisión de diseño y con una prueba ([[15-Configuración Experimental y Resultados]]).
- Pruebas en el prototipo. El código se validó ejecutándolo, y lo que no funcionó se corrigió. Por ejemplo, la interpretación del signo de la tasa por parte del modelo ([[17-Problemas y Soluciones]]) o el error de compilación del firmware.
- Sin datos inventados. Ninguna herramienta generó resultados de medición. Los estados de las pruebas y las capturas son de las corridas del equipo, y lo que no se registró se declara como tal.
- Verificación de referencias. Los datos bibliográficos y los DOI se comprobaron en las páginas de los editores.
- Revisión humana. Cada integrante revisó las páginas de su parte antes de publicarlas.

## 4. Aplicación a la solución

La IA sirvió de apoyo para organizar y redactar la documentación, para detectar brechas frente al enunciado y a la retroalimentación del challenge anterior, para revisar la wiki contra el código y para acelerar la escritura del firmware del nodo. Las decisiones de diseño, el hardware, el montaje, el gateway en operación, las pruebas y la validación son del equipo.

## 5. Declaración de autoría

El equipo declara que revisó, verificó y asume la responsabilidad de todo el contenido de esta wiki y del código entregado.
