Esta página describe el firmware del nodo: su organización, la medición desde interrupciones con la justificación de cada decisión, el cliente MQTT y la temporización. El software del gateway está en [[10-Gateway IoT y MQTT]] y el de la IA en [[11-Módulo de Inteligencia Artificial]].

## 1. Entorno y dependencias

| Elemento | Valor |
|---|---|
| Placa | Arduino UNO R4 WiFi |
| Entorno | Arduino IDE 2.x con el core *Arduino UNO R4 Boards* |
| Archivo principal | `firmware/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino` (alrededor de 2 900 líneas) |
| Tablero embebido | `dashboard.html` (fuente) y `dashboard_page.h` (la misma página dentro de la flash) |

### Librerías

| Librería | Uso |
|---|---|
| `WiFiS3` [23] | Radio Wi-Fi, servidor HTTP y cliente TCP |
| `FspTimer` (core Renesas) | Timer de hardware para el reloj de 1 kHz |
| Adafruit BME280 y Adafruit Unified Sensor [21] | Temperatura, humedad y presión |
| `LiquidCrystal_I2C` [22] | LCD 16x2 |
| `EEPROM` | Configuración e histórico |
| Cliente MQTT | [COMPLETAR: nombre de la librería MQTT usada en el `.ino`] |

## 2. Organización modular

| Módulo | Responsabilidad |
|---|---|
| Interrupciones | `isrReloj`, `isrEcho`, `isrLuz`: anotan eventos y nada más |
| Sensores | Disparo y cierre de cada medida, filtros y validación |
| Fusión | `evaluarRiesgo`, VPD, probabilidad de evaporación e índice de sequía |
| Aviso in situ | Semáforo, alarma roja, LCD con cinco pantallas y menú |
| Persistencia | Línea base, credenciales Wi-Fi, configuración MQTT (con CRC) e histórico en EEPROM |
| Red | Conexión Wi-Fi, portal de configuración y hora por NTP |
| Servidor HTTP | Rutas del tablero y autenticación HTTP Basic |
| Cliente MQTT | Telemetría, alertas, estado con *Last Will* y comandos |

## 3. Medición desde interrupciones

El enunciado exige que la medición se ejecute desde rutinas de servicio de interrupción o desde hilos distintos al principal. El RA4M1 no tiene sistema operativo ni hilos, así que se usan interrupciones. Esta sección explica cada una y por qué está hecha así.

### 3.1 Las tres ISR

| ISR | Disparo | Qué hace | Qué deja para el `loop()` |
|---|---|---|---|
| `isrReloj` | Timer de hardware a 1 kHz | Suma un milisegundo a `tickMs` y levanta dos banderas: sensores cada 5 ms y red cada 20 ms | Todo el trabajo: la bandera solo dice "ya toca" |
| `isrEcho` | `CHANGE` en D3 | Guarda `micros()` en el flanco de subida y otra vez en el de bajada | Calcular la distancia, filtrar y validar |
| `isrLuz` | `FALLING` en D6 | Cuenta 8 periodos de la señal del TCS230 y anota cuánto duraron | Promediar y convertir a índice de luz |

La distancia se obtiene como `duración × 0,0343 / 2` (centímetros, con la velocidad del sonido en cm/µs y dividiendo entre dos porque el pulso va y vuelve).

### 3.2 Por qué una ISR debe ser corta

Mientras una ISR se ejecuta, el resto del programa está detenido y las demás interrupciones esperan. Una ISR larga atrasa el reloj, hace que se pierdan flancos del eco y deforma la medición que justamente se quería proteger. Por eso en todo el firmware la ISR anota y el `loop()` calcula.

### 3.3 Por qué Wi-Fi, I2C, LCD y EEPROM nunca van dentro de una ISR

- Sus librerías no son reentrantes: si la ISR interrumpe al `loop()` a mitad de una transacción I2C y arranca otra, las dos se corrompen.
- Varias de ellas dependen de sus propias interrupciones para avanzar. Dentro de una ISR esas interrupciones no se atienden, y la llamada se queda esperando algo que no puede ocurrir.
- Tardan milisegundos, demasiado para una ISR.

### 3.4 Por qué `isrEcho` reemplaza a `pulseIn`

`pulseIn` mide el eco bloqueando el programa hasta que el pulso termina o vence el tiempo de espera, que puede llegar a unos 25 ms. Durante ese tiempo no se atiende la red, ni el LCD, ni los botones. Con `isrEcho` el programa dispara el pulso y sigue con otra cosa; la interrupción captura los dos flancos con precisión de microsegundos, y el `loop()` recoge el resultado cuando está listo.

### 3.5 Por qué `digitalRead()` sí en `isrEcho` y no en `isrLuz`

`isrEcho` se dispara con `CHANGE`, es decir, en los dos flancos, y necesita saber cuál llegó para decidir si guarda el inicio o el fin. Esa lectura cuesta unos microsegundos, que equivalen a cerca de 0,05 cm de error: despreciable frente a la resolución de 1 cm del sensor.

`isrLuz` se dispara solo con `FALLING`. Como siempre es el mismo flanco, no hay nada que preguntar, y quitar la lectura hizo la rutina más corta. Esto importa porque la señal del TCS230 es continua y de alta frecuencia: en el Challenge #2 esta ISR llegó a saturar el ciclo. Ahora la interrupción se conecta solo mientras se mide, cuenta 8 periodos (como máximo 9 interrupciones) y se desconecta.

### 3.6 Por qué `volatile`

Las variables que comparte una ISR con el `loop()` se declaran `volatile`. Sin esa palabra, el compilador puede suponer que una variable que el `loop()` no modifica no cambia, guardarla en un registro y no volver a leerla de memoria. `volatile` lo obliga a leerla de memoria cada vez, porque puede haber cambiado en cualquier momento.

### 3.7 Por qué `noInterrupts()` e `interrupts()`

Una variable de 32 bits como el tiempo de inicio del eco no se copia en una sola instrucción. Si la ISR la modifica justo en medio de la copia, el `loop()` se queda con una mitad vieja y una nueva. Para evitarlo, el `loop()` desactiva las interrupciones, copia las variables a locales y las reactiva. La sección crítica dura unas pocas instrucciones.

### 3.8 Por qué la red se atiende cada 20 ms y no cada 2 ms

En el UNO R4 WiFi la radio no es parte del microcontrolador: es un ESP32-S3 al que el RA4M1 le habla por un puerto serie. Cada llamada como `WiFi.status()` o `server.available()` es un comando que viaja por ese puerto y tarda milisegundos. Con la red cada 2 ms, el `loop()` pasaba casi todo el tiempo esperando al módulo. Con 20 ms, y consultando el estado del Wi-Fi como máximo cada 500 ms, el tablero y MQTT siguen respondiendo y queda tiempo para los sensores, el LCD y los botones.

### 3.9 Por qué los botones van por sondeo

En el RA4M1, D11 comparte el canal de interrupción con D6. D6 es la salida del sensor de luz y necesita la interrupción; un botón no, porque una pulsación humana dura decenas de milisegundos y el `loop()` la alcanza a ver.

### 3.10 Qué pasa si la red bloquea el `loop()`

Si el broker no responde (por ejemplo, la Raspberry Pi está apagada), el intento de conexión MQTT bloquea el `loop()` durante un tiempo. En ese lapso:

- Las ISR siguen funcionando: el reloj avanza y el eco se captura. La medición queda guardada y se procesa cuando el `loop()` vuelve.
- Lo que sí puede perderse es una pulsación de botón, porque va por sondeo.
- Para que el bloqueo no se repita seguido, los reintentos se espacian: 15 s, 30 s, 60 s y 120 s. El firmware imprime por el puerto serie cuánto duró cada bloqueo (`MQTT intento bloqueo ms=...`).

Duración medida del bloqueo: [COMPLETAR: valor en ms observado en el Monitor Serie con la Pi apagada].

## 4. Criterios de diseño

### 4.1 Filtro de la distancia

Cada medida toma 3 ecos, se queda con la mediana y la suaviza con un filtro exponencial (α = 0,30). La mediana descarta un eco falso; el suavizado quita el ruido sin esconder un descenso real. Las lecturas fuera del rango de 20 a 400 cm se descartan y el nodo reporta −1.

### 4.2 Alarma que no se silencia por accidente

`alarmoff` solo tiene efecto si hay un evento activo. Si no lo hay, el nodo responde que no hay alarma activa y no cambia nada. Cuando el evento silenciado termina, la alarma se rearma sola. Así un toque accidental en el tablero o en el switch de la nube no deja muda la alarma para el siguiente evento.

### 4.3 Configuración fuera del código

La red Wi-Fi y la dirección del broker se configuran en tiempo de ejecución y se guardan en EEPROM. El broker se cambia con la ruta `/mqtt?h=IP&p=1883`, sin recompilar. La configuración MQTT lleva un CRC: si el dato guardado está dañado, el firmware lo detecta y usa el valor por defecto.

### 4.4 Lo que no sobrevive a un reinicio

La línea base y el silencio de la alarma se mantienen en memoria RAM. Si el nodo se reinicia, hay que guardar la línea base de nuevo. Se declara como limitación en [[16-Autoevaluación]].

## 5. Cliente MQTT del nodo

| Tema | Dirección | QoS | Retenido | Cuándo |
|---|---|---|---|---|
| `aeris/<id>/telemetria` | Publica | 0 | No | Cada 5 s, JSON con todas las variables |
| `aeris/<id>/alerta` | Publica | 1 | Sí | Al cambiar el nivel de riesgo o la alarma |
| `aeris/<id>/estado` | Publica | 1 | Sí | `online` al conectar; `offline` como *Last Will* |
| `aeris/<id>/cmd` | Se suscribe | El gateway publica con QoS 1 | No | `alarmoff`, `alarmon`, `medir`, `savebase` |

El identificador del nodo de la entrega es `AERIS-20D0`.

- La telemetría va con QoS 0 porque llega cada 5 s: si se pierde un mensaje, el siguiente lo reemplaza y no vale la pena pagar la confirmación.
- Las alertas van con QoS 1 y retenidas. Una alerta no se puede perder, y si el gateway se reinicia debe conocer el último estado apenas se suscribe.
- El estado usa *Last Will*. Si el nodo se cae sin despedirse, el broker publica `offline` por él. Así el gateway se entera de una desconexión que el propio nodo no puede reportar.
- Cada nodo tiene su propio tema de comandos, así que un comando para `AERIS-20D0` no afecta a otro nodo.

Campos principales de la telemetría: `temperatura`, `humedad`, `presion`, `distancia`, `luz`, `lux`, `vpd`, `evaporacion`, `scoreRiesgo`, `riesgo`, `alarmaNivel` y `alarmaRoja`.

## 6. Temporización

| Tarea | Periodo |
|---|---|
| Reloj (`isrReloj`) | 1 ms |
| Bandera de sensores | 5 ms |
| Bandera de red (HTTP y MQTT) | 20 ms |
| Consulta de `WiFi.status()` | Como máximo cada 500 ms |
| Publicación de telemetría | 5 s |
| Rotación de pantallas del LCD | 3 s (cinco pantallas: temperatura y humedad, presión, distancia, luz y red) |
| Reintento de conexión MQTT | 15, 30, 60 y 120 s |

## 7. Documentación del código

El `.ino` lleva un encabezado que describe el sistema y comentarios por bloque y por función. El gateway está documentado con *docstrings* en cada función y un encabezado con el flujo de datos y los hilos. Los dos archivos están en [[20-Anexos]].
