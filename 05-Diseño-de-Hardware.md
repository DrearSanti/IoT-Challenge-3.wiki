Esta página documenta la selección de componentes, el esquemático de interconexión, el mapa de pines, la alimentación y el montaje físico del prototipo.

## 1. Selección de componentes

### 1.1 Inventario

| Componente | Función | Interfaz |
|---|---|---|
| Arduino UNO R4 WiFi | Medición, fusión, tablero local y cliente MQTT | Wi-Fi 2,4 GHz |
| Raspberry Pi | Gateway IoT: broker MQTT, base de datos, procesamiento, IA y enlace a la nube | Wi-Fi |
| BME280 | Temperatura, humedad relativa y presión | I2C (0x76 o 0x77) |
| AJ-SR04M | Nivel de agua por tiempo de vuelo | TRIG / ECHO |
| TCS230 | Índice de luminosidad como aproximación de la radiación | Frecuencia de pulsos |
| LCD 16x2 con expansor PCF8574 | Variables en tiempo real, menú, IP y estado MQTT | I2C (0x27) |
| LED verde, amarillo y rojo | Semáforo de riesgo; el rojo es la alarma física | Digital |
| Matriz LED 12x8 (integrada) | Estado general del nodo | Interna |
| 2 pulsadores | Navegación del menú | Digital con pull-up interno |
| Batería externa USB | Alimentación del nodo en las pruebas | USB-C |

### 1.2 Criterios de selección

Microcontrolador. Se conservó el Arduino UNO R4 WiFi del Challenge #2. Reúne el microcontrolador Renesas RA4M1 (Arm Cortex-M4 a 48 MHz, 256 KB de flash, 32 KB de SRAM y 8 KB de memoria de datos) y un módulo ESP32-S3 que hace de radio Wi-Fi [9], [10]. Ya tenía resueltos la medición por interrupciones y el tablero embebido, así que el trabajo nuevo se concentró en el cliente MQTT.

Gateway. El enunciado pide una Raspberry Pi. Como corre Linux, admite Mosquitto, SQLite, Python con hilos reales y un servicio `systemd` sin desarrollo adicional [38]. Modelo usado: [COMPLETAR: modelo de la Raspberry Pi y memoria RAM].

Sensores. Son los mismos desde el Challenge #1, porque ya estaban caracterizados: el BME280 integra tres variables en I2C [11], el AJ-SR04M mide nivel sin tocar el agua y el TCS230 entrega la luz como frecuencia, sin depender del conversor analógico [12].

Notificación in situ. El LCD muestra los valores, el semáforo muestra el estado de un vistazo y el LED rojo es la alarma física. En esta versión el LCD agrega una pantalla de red con la IP del nodo y el estado del enlace MQTT.

## 2. Esquemático de interconexión

```mermaid
flowchart TB
  subgraph uno [UNO R4 WiFi]
    D2["D2 TRIG"]
    D3["D3 ECHO, IRQ CHANGE"]
    D4["D4 TCS S2"]
    D5["D5 TCS S3"]
    D6["D6 TCS OUT, IRQ FALLING"]
    D7["D7 LED verde"]
    D8["D8 LED amarillo"]
    D9["D9 LED rojo alarma"]
    D11["D11 BTN1, sondeo"]
    D12["D12 BTN2, sondeo"]
    D13["D13 TCS S1"]
    SDA["SDA I2C"]
    SCL["SCL I2C"]
    V5["5 V"]
    V33["3,3 V"]
    GND["GND"]
  end
  AJ["AJ-SR04M"]
  TCS["TCS230"]
  BME["BME280 0x76 o 0x77"]
  LCD["LCD 16x2 0x27"]
  LV["LED verde + 220 ohm"]
  LA["LED amarillo + 220 ohm"]
  LR["LED rojo + 220 ohm"]
  B1["Pulsador 1 a GND"]
  B2["Pulsador 2 a GND"]
  D2 --> AJ
  D3 --> AJ
  V5 --> AJ
  D13 --> TCS
  D4 --> TCS
  D5 --> TCS
  D6 --> TCS
  V5 --> TCS
  SDA --> BME
  SCL --> BME
  V33 --> BME
  SDA --> LCD
  SCL --> LCD
  V5 --> LCD
  D7 --> LV
  D8 --> LA
  D9 --> LR
  D11 --> B1
  D12 --> B2
```

[COMPLETAR: imagen del esquemático en Fritzing o Wokwi, con el formato de figura de esta página]

El gateway no lleva cableado hacia el nodo: la Raspberry Pi y el Arduino se comunican solo por Wi-Fi.

## 3. Mapa de pines

| Señal | Pin | Modo | Notas |
|---|---|---|---|
| TRIG del AJ-SR04M | D2 | Salida | Pulso de disparo |
| ECHO del AJ-SR04M | D3 | Entrada, interrupción `CHANGE` | La ISR solo anota `micros()` en cada flanco |
| TCS230 S2 | D4 | Salida | Selección de filtro junto con S3 |
| TCS230 S3 | D5 | Salida | |
| TCS230 OUT | D6 | Entrada, interrupción `FALLING` | La ISR cuenta 8 periodos por medida |
| LED verde | D7 | Salida | Riesgo bajo |
| LED amarillo | D8 | Salida | Riesgo medio o VPD ≥ 1,2 kPa |
| LED rojo (alarma) | D9 | Salida | Riesgo alto, descenso de nivel o VPD ≥ 2,5 kPa |
| BTN1 | D11 | Entrada con pull-up, sondeo | Menú |
| BTN2 | D12 | Entrada con pull-up, sondeo | Menú |
| TCS230 S1 | D13 | Salida | Escala de frecuencia |
| BME280 y LCD | SDA, SCL | I2C compartido | Se distinguen por dirección |

Respecto al Challenge #2, los pulsadores ya no usan interrupción. En el RA4M1, D11 comparte el canal de interrupción con D6, que es la salida del sensor de luz. Con los dos en interrupción una fuente interfería con la otra, y preferimos proteger la medición antes que el botón. Los botones se leen por sondeo en el `loop()`.

## 4. Alimentación

| Elemento | Tensión | Observación |
|---|---|---|
| UNO R4 WiFi | 5 V por USB-C | Batería externa en las pruebas |
| AJ-SR04M, TCS230, LCD | 5 V | |
| BME280 | 3,3 V | Pin de 3,3 V del UNO R4 WiFi |
| Raspberry Pi | 5 V | Fuente propia |

El consumo del nodo no se midió. Hará falta medirlo para dimensionar una alimentación solar ([[18-Conclusiones y Trabajo Futuro]]).

## 5. Criterios de diseño eléctrico

- El BME280 y el LCD comparten SDA y SCL y se distinguen por dirección.
- Solo usan interrupción las señales donde el tiempo es crítico: el eco (D3) y la luz (D6) usan pines con interrupción externa, y todo lo demás se atiende desde el `loop()`.
- Por la zona ciega del ultrasonido, el sensor se instala al menos 20 cm por encima del nivel máximo del tanque, para que las lecturas con el tanque lleno sigan siendo válidas.
- El TCS230 trae LEDs blancos de iluminación. Dentro de una caja cerrada esos LEDs alteran la lectura, así que el sensor debe mirar hacia afuera o llevar los LEDs apagados ([[17-Problemas y Soluciones]]).

## 6. Alarma física

La alarma física del sistema es el LED rojo en D9. Es la que encienden la lógica de fusión y el descenso de nivel, y la que se apaga desde el tablero local y desde la nube.

[COMPLETAR: en las fotos del montaje se ve un buzzer en la protoboard. Indicar aquí si está conectado en paralelo con el LED rojo en D9 (y entonces la alarma es visual y sonora) o si no está en uso.]

## 7. Construcción física

Se reutilizó la carcasa impresa de los challenges anteriores. Adentro van el Arduino, la protoboard con el semáforo y los módulos de los sensores; el transductor del ultrasonido sale por una de las paredes y el LCD queda a la vista.

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-vista-general.jpg?raw=true" width="700" alt="Vista general del nodo dentro de la carcasa"/>

*Figura 1. Vista general del nodo dentro de la carcasa, alimentado con una batería externa.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-cableado-protoboard.jpg?raw=true" width="700" alt="Cableado de la protoboard"/>

*Figura 2. Cableado de la protoboard: semáforo de LEDs, conexiones de los sensores y transductor del ultrasonido en la pared de la carcasa.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-arduino-r4.jpg?raw=true" width="700" alt="Arduino UNO R4 WiFi dentro del nodo"/>

*Figura 3. Arduino UNO R4 WiFi con su matriz LED mostrando el estado del nodo.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-lcd-semaforo.jpg?raw=true" width="700" alt="LCD con temperatura y humedad y semáforo en rojo"/>

*Figura 4. Notificación in situ: el LCD muestra temperatura y humedad en tiempo real y el semáforo tiene encendido el LED rojo de alarma.*

[COMPLETAR: foto de la Raspberry Pi usada como gateway, con el formato de figura de esta página]
