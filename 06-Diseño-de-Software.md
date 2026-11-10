Esta página describe el firmware del nodo: cómo se reparte el trabajo en hilos de FreeRTOS, cómo se protegen los datos compartidos, el cliente MQTT y la temporización. El software del gateway está en [[10-Gateway IoT y MQTT]] y el de la IA en [[11-Módulo de Inteligencia Artificial]].

## 1. Entorno y dependencias

| Elemento | Valor |
|---|---|
| Placa | Arduino UNO R4 WiFi |
| Entorno | Arduino IDE 2.x con el core *Arduino UNO R4 Boards* |
| Archivo principal | `firmware/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino` (unas 430 líneas; el encabezado lo llama *AERIS Simple*) |
| Tablero embebido | Dentro del mismo `.ino`, en la constante `PAGINA` |

### Librerías

| Librería | Uso |
|---|---|
| `Arduino_FreeRTOS` (incluida en el core Renesas) | Hilos y semáforos |
| `WiFiS3` [23] | Radio Wi-Fi, servidor HTTP y cliente TCP |
| `ArduinoMqttClient` | Cliente MQTT |
| Adafruit BME280 y Adafruit Unified Sensor [21] | Temperatura, humedad y presión |
| `LiquidCrystal_I2C` [22] | LCD 16x2 |
| `Wire` | Bus I2C |

## 2. Organización en hilos

El firmware de este challenge se escribió desde cero el 9 de noviembre, con apoyo de IA ([[19-Uso de IA]]); del Challenge #2 se conservó el hardware, con el TCS230 cambiado por el panel solar. `setup()` inicia el puerto serie, los pines, el LCD y el BME280, crea dos semáforos y tres hilos, y arranca el planificador con `vTaskStartScheduler()`. Desde ese momento el `loop()` no se usa.

| Hilo | Prioridad | Periodo | Qué hace | Pila |
|---|---|---|---|---|
| `tareaSensores` | 2 | 1 s | Mide el ultrasonido (mediana de 3 ecos), el panel solar y el BME280; calcula VPD, evaporación, score, nivel de riesgo y alarma de nivel; rearma la alarma cuando termina un evento | 512 palabras |
| `tareaRed` | 1 | Ciclo de 20 ms | Wi-Fi, MQTT (telemetría, alertas y comandos) y servidor HTTP del tablero | 2048 palabras |
| `tareaPantalla` | 1 | Ciclo de 200 ms | LEDs según el riesgo y rotación del LCD cada 3 s | 512 palabras |

El hilo de red tiene la pila más grande porque arma el JSON con `String` y maneja las librerías de Wi-Fi y MQTT.

## 3. Medición y transmisión en hilos

El enunciado exige que la medición y la transmisión corran en rutinas de interrupción o en hilos distintos al principal. En el Challenge #2 el nodo usaba interrupciones porque todo corría en un solo `loop()`. Esta versión usa los hilos de FreeRTOS que trae el core del UNO R4.

### 3.1 Por qué hilos

Cada tarea del nodo tiene esperas largas. `pulseIn` espera el eco hasta 25 ms, `WiFi.begin` puede tardar hasta 10 s y `mqtt.connect` se queda esperando si el broker no responde. En un solo `loop()` cualquiera de esas esperas detenía todo lo demás. Con hilos, cada espera afecta solo a su tarea.

El planificador de FreeRTOS ejecuta siempre el hilo listo de mayor prioridad. El de sensores tiene prioridad 2, así que en cuanto despierta toma el procesador, aunque el hilo de red esté en medio de una conexión. La medición y la alarma no dependen de que la red responda.

Hay un detalle que conviene conocer: `pulseIn` es una espera activa. Mientras espera el eco, el hilo de sensores ocupa el procesador y, como tiene más prioridad, la red y la pantalla no avanzan. Son como máximo tres esperas de 25 ms por segundo, separadas por pausas de 60 ms en las que los otros hilos sí corren. El resto del segundo el hilo de sensores duerme en `vTaskDelay`.

### 3.2 Datos compartidos

Los tres hilos leen y escriben la estructura `d` (variables medidas, score, riesgo, alarma, línea base, IP y estado MQTT). La protege el semáforo `mtxDatos`. Cada hilo entra, copia lo que necesita a una variable local (`Datos c = d`) y sale; luego arma el JSON o escribe en el LCD con la copia. Así el candado se tiene solo el tiempo de copiar una estructura.

El bus I2C lo usan dos hilos: el de sensores (BME280) y el de pantalla (LCD). Lo protege un segundo semáforo, `mtxI2C`. Si dos hilos hablaran al mismo tiempo por el bus, las transacciones se mezclarían.

La librería `WiFiS3` no es segura entre hilos, así que solo el hilo de red la usa: Wi-Fi, MQTT y HTTP viven todos ahí.

### 3.3 Semáforos binarios en lugar de mutex

El FreeRTOS del UNO R4 viene con los mutex desactivados (`configUSE_MUTEXES = 0`). En su lugar se usa un semáforo binario que arranca libre: `xSemaphoreTake` es entrar a la zona compartida y `xSemaphoreGive` es salir.

La diferencia con un mutex es que el semáforo binario no tiene herencia de prioridad. Si el hilo de red (prioridad 1) tiene `mtxDatos` y el de sensores (prioridad 2) lo pide, el de sensores espera hasta que el de red lo suelte. Como las secciones protegidas solo copian la estructura, esa espera es corta.

### 3.4 Por qué `volatile`

La bandera `pedirBase` la escribe el hilo de red cuando llega `savebase` y la lee el hilo de sensores sin pasar por el semáforo. Se declara `volatile` para que el compilador la lea de memoria cada vez y no use una copia guardada en un registro.

### 3.5 Qué pasa si la red se bloquea

Si el broker no responde (por ejemplo, la Raspberry Pi está apagada), `mqtt.connect` deja esperando al hilo de red. Mientras tanto no se atiende el tablero ni se publica telemetría, pero el hilo de sensores sigue midiendo y decidiendo la alarma, y el de pantalla sigue actualizando el LCD (que muestra `MQTT --`) y los LEDs. El nodo vuelve a intentar la conexión cada 10 s.

## 4. Criterios de diseño

### 4.1 Filtro de la distancia

Cada medida toma 3 ecos separados 60 ms y se queda con la mediana, que descarta un eco falso. Un eco fuera del rango de 20 a 400 cm vale −1; si dos de los tres son −1, la medida queda en −1 y ese ciclo no actualiza el score. Esta versión no aplica el suavizado exponencial del Challenge #2.

### 4.2 Línea base

La línea base se toma sola con la primera lectura válida de distancia, y se renueva con la ruta `/savebase` o el comando MQTT `savebase`. Guarda distancia, temperatura, humedad e irradiancia.

### 4.3 Alarma que no se silencia por accidente

Silenciar (`alarmoff`) solo tiene efecto si hay un evento activo: alarma de nivel o riesgo alto. Si no lo hay, el nodo responde «No hay alarma activa» y no cambia nada. Cuando el evento silenciado termina, el hilo de sensores rearma la alarma. Así un toque accidental en el tablero o en el switch de la nube no deja muda la alarma para el siguiente evento.

### 4.4 Configuración en el código

La red Wi-Fi, la IP del broker y las credenciales de MQTT y del tablero se definen al principio del `.ino` y se compilan en el firmware. Cambiar la IP de la Raspberry Pi obliga a recompilar. En el repositorio esos valores vienen como ejemplos; las claves reales no se publican.

### 4.5 Lo que no sobrevive a un reinicio

La línea base y el silencio de la alarma viven en RAM; el nodo no usa EEPROM. Después de un reinicio la línea base vuelve a tomarse con la primera lectura válida. Si el tanque ya estaba bajo en ese momento, el nodo lo toma como normal. Se declara como limitación en [[16-Autoevaluación]].

## 5. Cliente MQTT del nodo

| Tema | Dirección | QoS | Retenido | Cuándo |
|---|---|---|---|---|
| `aeris/<id>/telemetria` | Publica | 0 | No | Cada 5 s, JSON con todas las variables |
| `aeris/<id>/alerta` | Publica | 1 | Sí | Cuando cambia el nivel de riesgo, la alarma de nivel o el permiso de la alarma |
| `aeris/<id>/estado` | Publica | 1 | Sí | `online` al conectar; `offline` como *Last Will* |
| `aeris/<id>/cmd` | Se suscribe | 1 | No | `alarmoff`, `alarmon`, `savebase` |

El identificador es `AERIS-` seguido de los dos últimos bytes de la MAC. El nodo de la entrega es `AERIS-20D0`. La conexión usa usuario y clave, un *keepalive* de 30 s y reintento cada 10 s.

La telemetría va con QoS 0 porque llega cada 5 s: si se pierde un mensaje, el siguiente lo reemplaza. Las alertas van con QoS 1 y retenidas, porque no se pueden perder y porque el gateway debe conocer el último estado apenas se suscribe. El estado usa *Last Will*: si el nodo se cae sin despedirse, el broker publica `offline` por él cuando vence el *keepalive*. Cada nodo tiene su propio tema de comandos.

Campos de la telemetría: `id`, `ip`, `temperatura`, `humedad`, `presion`, `distancia`, `luz`, `irradiancia`, `lux`, `vpd`, `evaporacion`, `scoreRiesgo`, `riesgo`, `alarmaRoja`, `alarmaNivel` y `mqtt`. `luz` e `irradiancia` llevan el mismo valor en W/m²; el gateway guarda `luz` en su tabla `lecturas`. `lux` es la irradiancia multiplicada por 120, una conversión aproximada para luz solar. `alarmaRoja` es el permiso de la alarma: `false` cuando está silenciada.

Campos de la alerta: `id`, `riesgo`, `nivelRiesgo`, `score`, `alarmaNivel`, `alarmaRoja` y `distancia`.

## 6. Temporización

| Tarea | Periodo |
|---|---|
| Ciclo del hilo de sensores | 1 s, más unos 180 ms de los tres ecos |
| Ciclo del hilo de red | 20 ms |
| Publicación de telemetría | 5 s |
| Reintento de conexión MQTT | 10 s |
| *Keepalive* MQTT | 30 s |
| Espera de conexión Wi-Fi | Hasta 10 s por intento |
| LEDs | Cada 200 ms |
| Rotación del LCD | 3 s, cinco pantallas: temperatura, humedad y presión; distancia; radiación y evaporación; riesgo y score; IP y estado MQTT |
| Actualización del tablero local | El navegador consulta `/data` cada 3 s |

## 7. Limitaciones conocidas

- Si el BME280 no responde o el bus I2C está ocupado más de 200 ms, ese ciclo guarda 0 en temperatura, humedad y presión. El gateway descarta la lectura por la presión fuera de rango, pero el score del nodo toma el 0 como una caída de humedad.
- Las credenciales están compiladas en el firmware y hay un solo usuario para el tablero.
- El comando `medir` que aparecía en versiones anteriores ya no se atiende: la medición es continua.

## 8. Documentación del código

El `.ino` lleva un encabezado con los hilos, la protección de los datos compartidos y la conexión del panel, y comentarios por bloque. El gateway está documentado con *docstrings* en cada función y un encabezado con el flujo de datos y los hilos. Los dos archivos están en [[20-Anexos]].
