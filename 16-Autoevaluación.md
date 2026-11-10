Esta página evalúa críticamente el protocolo de [[15-Configuración Experimental y Resultados]]: qué demostró, qué quedó sin demostrar y qué debe mejorarse.

## 1. Fortalezas del protocolo

### 1.1 Prueba la cadena completa

En el Challenge #2 las pruebas de tablero, fusión y alarma quedaron sin registrar. Este protocolo recorre el camino entero: de la medición en el nodo al mensaje en el teléfono, pasando por MQTT, la base de datos y la IA.

### 1.2 Criterios de aceptación definidos antes de probar

Cada prueba tiene un resultado esperado concreto y observable. Se mantiene la práctica introducida en el Challenge #2.

### 1.3 Cada capa se puede observar por separado

`mosquitto_sub` muestra lo que sale del nodo, `sqlite3` lo que guardó el gateway, `journalctl` lo que decidió, y Telegram lo que recibió la autoridad. Cuando algo falla, se sabe en qué tramo.

### 1.4 Incluye pruebas de falla

P5, P7, P16 y P17 revisan cómo se comporta el sistema cuando algo sale mal: un silencio accidental, un cliente sin credencial, una caída de internet y una caída del gateway.

### 1.5 El simulador hace repetibles las pruebas de IA

`simular.py` genera siempre el mismo tipo de serie (descenso constante con ruido y un pico opcional). Así la predicción y la anomalía se pueden probar sin esperar horas y sin depender del sensor.

### 1.6 Las pruebas encontraron errores reales

La interpretación equivocada del signo por parte del modelo de lenguaje y el valor anormal del índice de luz se detectaron en las pruebas. Revisando el código no los habíamos visto.

## 2. Estado de cada prueba

El estado de cada prueba está en las tablas de la sección 4 de [[15-Configuración Experimental y Resultados]]. En resumen:

| Grupo | Pruebas | Estado |
|---|---|---|
| Nodo | P1 a P5 | Ejecutadas; P2 y P5 sin resultado registrado |
| Gateway | P6 a P9 | Ejecutadas; P7 y P9 sin resultado registrado |
| Notificaciones e IA | P10 a P13 | Ejecutadas, con resultado registrado |
| Nube | P14 a P16 | Ejecutadas; P14 con capturas, P15 sin resultado registrado y P16 solo con el caso sin token de Ubidots |
| Tolerancia a fallas | P17 | Ejecutada, sin resultado registrado |

## 3. Deficiencias identificadas

### 3.1 La nube fue lo último en integrarse

La plataforma en la nube se dejó para el final y es la parte con menos tiempo de prueba. P14 se ejecutó y tiene capturas ([[15-Configuración Experimental y Resultados]], Figuras 7 y 8). P15 consta como ejecutada en el acta 03, pero sin resultado registrado. La causa fue de planificación: se priorizó que el gateway, la IA y las notificaciones funcionaran sin depender de la cuota de la plataforma.

### 3.2 Pocas repeticiones y sin mediciones de tiempo

La mayoría de las pruebas se ejecutó una vez y su resultado es "funciona" o "no funciona". No se midieron latencias (por ejemplo, cuánto tarda una alerta desde el descenso hasta el mensaje) ni tasas de pérdida de mensajes.

### 3.3 La caracterización de los sensores no se repitió

Se usó la del Challenge #2. Los módulos son los mismos, pero el montaje cambió y en una de las sesiones dos sensores reportaron lecturas inválidas.

### 3.4 La radiación no está calibrada

El TCS230 dio valores que no correspondían a la luz ambiente y se reemplazó por un panel solar. El panel tampoco está calibrado contra un piranómetro: su escala depende de una sola constante, así que el término de radiación de la fusión es aproximado.

### 3.5 La predicción no se validó contra un vaciado real

Se probó con cambios pequeños de nivel y con el simulador. No se contrastó la hora estimada de vaciado con un vaciado real cronometrado.

### 3.6 La recomendación de la IA se evaluó solo por lectura

No hay una métrica: se comprobó que el texto fuera coherente con los datos en las corridas observadas. Un modelo generativo puede responder distinto ante los mismos datos.

### 3.7 Estimulación artificial

Como en los challenges anteriores, los cambios de nivel, calor y luz se provocaron a mano. Esto muestra que la lógica responde, pero no que detecte un evento real de sequía.

### 3.8 Seguridad probada de forma básica

Se comprobó que el tablero rechaza a quien no presenta credencial (P3); la prueba equivalente del broker (P7) no tiene resultado registrado. No se hicieron pruebas de captura de tráfico ni de fuerza bruta, y el tramo local no usa TLS.

### 3.9 Estado que no sobrevive a un reinicio

La línea base y el silencio de la alarma viven en memoria. Si el nodo se reinicia, toma como base la primera lectura válida, aunque el tanque ya esté bajo. No se probó el comportamiento tras un corte de energía.

### 3.10 Un solo nodo

El diseño admite varios nodos, pero solo se probó con uno.

## 4. Evaluación global

| Aspecto | Valoración | Comentario |
|---|---|---|
| Cobertura de requisitos | Completa en el diseño, parcial en la evidencia | Cada requisito tiene al menos una prueba asociada; 10 de las 17 pruebas tienen resultado registrado |
| Integración de extremo a extremo | Buena | Nodo, gateway, IA y notificaciones probados juntos |
| Rigor cuantitativo | Bajo | Faltan repeticiones, latencias y errores medidos |
| Pruebas de falla | Baja | Diseñadas y ejecutadas según el acta 03, pero sin resultados registrados |
| Validación en condiciones reales | Baja | Entorno controlado, simulador y una prueba en un lago |

## 5. Qué se haría distinto

- Integrar la nube en la primera semana, aunque fuera con una sola variable, para no dejarla al final.
- Registrar cada prueba con captura y hora en el momento de ejecutarla.
- Medir la latencia de la alerta de extremo a extremo con marcas de tiempo, que ya existen en SQLite.
- Dejar el sistema corriendo una noche completa con el tanque de prueba perdiendo agua a ritmo conocido, y comparar la predicción con el vaciado real.
- Comparar el panel solar con un piranómetro y repetir la caracterización de los sensores en el montaje definitivo.
