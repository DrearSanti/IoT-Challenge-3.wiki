El enunciado exige declarar el uso de herramientas de inteligencia artificial: qué herramienta se consultó, el enlace de la conversación o las instrucciones exactas, cómo se validaron las respuestas y cómo se aplicaron a la solución. Esta página es esa declaración.

Se distinguen dos usos. El primero es la IA **como herramienta de apoyo** del equipo durante el desarrollo, que es lo que el enunciado pide declarar. El segundo es la IA **como componente del sistema** (el modelo de lenguaje que redacta las recomendaciones), que es parte de la solución y se documenta en [[11-Módulo de Inteligencia Artificial]].

---

## 1. Herramientas consultadas

| Herramienta | Quién la usó | Para qué |
|---|---|---|
| Claude (Anthropic) | Santiago Escobar | Análisis del enunciado, la rúbrica y la retroalimentación del Challenge #2; organización del repositorio; redacción y estructura de la wiki a partir del código, del resumen técnico del equipo y de la wiki del Challenge #2; diagramas en Mermaid |
| Claude (Anthropic) | Esteban Sequeda | Auditoría técnica del proyecto el 9 de noviembre: contraste de la wiki con `gateway.py` y la guía de la Raspberry Pi, matriz de requisitos, lista de pendientes y el documento `CHALLENGE_3_IOT_DOCUMENTACION_COMPLETA.md` |
| Claude (Anthropic) | Esteban Sequeda | Generación del firmware del nodo con hilos de FreeRTOS (`AERIS_Simple.ino`, hoy `MonitorHidrico_LOCAL.ino`) el 9 de noviembre. Esteban lo compiló y lo cargó en el UNO R4 WiFi; un error de compilación llevó a cambiar el mutex por un semáforo binario |
| [COMPLETAR: herramienta] | [COMPLETAR: quién] | [COMPLETAR: apoyo en el desarrollo del gateway, si aplica] |
| Cursor | [COMPLETAR: quién y con qué modelo] | [COMPLETAR: para qué] |

## 2. Instrucciones enviadas

### 2.1 Claude: documentación y repositorio

Instrucciones de la sesión de documentación (transcritas con correcciones de ortografía):

1. "Ahora vamos a hacer la última parte del challenge #3 de IoT, te voy a enviar toda la información que tenemos, el feedback del challenge anterior, el link de ambos challenges para que vuelvas a tener contexto y la rúbrica. Analiza todo y luego empezamos con la creación del nuevo repo del challenge #3."
2. "Quiero que mantengas la misma estructura del repo del challenge 2."
3. "Cuando digo misma estructura no es la misma información [...] si hay que agregar cosas se agregan, pero poniendo contexto de lo que llevamos haciendo durante el semestre."
4. "¿Agrego un gitignore o no?"
5. "Mientras, metámosle a la wiki con lo que podamos."

Material entregado a la herramienta: el enunciado, la rúbrica, la retroalimentación del Challenge #2, el resumen técnico del sistema escrito por el equipo, el código del gateway, las fotos del prototipo y los repositorios de los Challenges #1 y #2.

Enlace de la conversación: [COMPLETAR: enlace, si se comparte]

### 2.2 Claude: auditoría técnica

Instrucción de la sesión de Esteban Sequeda del 9 de noviembre de 2026, titulada "SUPERPROMPT MAESTRO — Reconstrucción, auditoría y documentación completa del Challenge #3 IoT". Pedía reconstruir y auditar el proyecto a partir del repositorio, la wiki y los challenges anteriores, marcando cada afirmación como verificada, declarada, inferida o propuesta.

Material entregado a la herramienta: el repositorio y la wiki del Challenge #3, los repositorios y wikis de los Challenges #1 y #2 y notas del equipo. El enunciado, la rúbrica y el firmware del Challenge #3 no estaban disponibles en esa sesión.

Enlace de la conversación: [COMPLETAR: enlace, si se comparte]

Cómo se usó el resultado: del documento se tomaron la relación con el artículo de Terán et al., los códigos de error de MQTT, los pendientes del cambio de Wi-Fi y de la batería, la corrección del comentario de cuota en `gateway.py` y la recomendación de un `requirements.txt`. Las partes que describían la versión anterior del firmware (TCS230 e interrupciones) se descartaron al contrastarlas con el `.ino` final.

### 2.3 Otras sesiones

[COMPLETAR: instrucciones o enlaces de las demás sesiones con Claude y con Cursor usadas durante el desarrollo del firmware y del gateway.]

## 3. Cómo se validaron las respuestas

- **Contraste con el código.** Los temas MQTT, los hilos, las tablas de SQLite, los rangos de validación, los parámetros de la IA y el texto de la instrucción al modelo se verificaron línea por línea contra `gateway.py` y `.env.ejemplo`. Los hilos, las rutas HTTP, los pines y los umbrales se verificaron contra el `.ino`.
- **Contraste con el enunciado.** Cada requisito se cruzó con una decisión de diseño y con una prueba ([[15-Configuración Experimental y Resultados]]).
- **Pruebas en el prototipo.** El código se validó ejecutándolo: lo que no funcionó en el hardware se corrigió, como la interpretación del signo de la tasa por parte del modelo ([[17-Problemas y Soluciones]]).
- **Sin datos inventados.** Ninguna herramienta generó resultados de medición. Los estados de las pruebas y las capturas son de las corridas del equipo; lo que no se ejecutó se declara como tal.
- **Verificación de referencias.** Los datos bibliográficos y los DOI se comprobaron en las páginas de los editores.
- **Revisión humana.** Cada integrante revisó las páginas de su parte antes de publicarlas.

## 4. Aplicación a la solución

La IA se usó para **organizar y redactar la documentación**, para identificar brechas frente al enunciado y a la retroalimentación del challenge anterior, y como apoyo en la escritura y depuración de código. El firmware del nodo se generó con Claude a pedido de Esteban Sequeda y él lo compiló, lo corrigió y lo cargó ([[06-Diseño de Software]]). [COMPLETAR: si el gateway tuvo apoyo de IA.] Las decisiones de diseño, el montaje, las pruebas y la validación son del equipo.

## 5. Declaración de autoría

El equipo declara que revisó, verificó y asume la responsabilidad de todo el contenido de esta wiki y del código entregado.
