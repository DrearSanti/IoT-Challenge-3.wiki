Esta página documenta la selección de componentes, el esquemático de interconexión, el mapa de pines, la alimentación y el montaje físico del prototipo.

## 1. Selección de componentes

### 1.1 Inventario

| Componente | Función | Interfaz |
|---|---|---|
| Arduino UNO R4 WiFi | Medición, fusión, tablero local y cliente MQTT | Wi-Fi 2,4 GHz |
| Raspberry Pi | Gateway IoT: broker MQTT, base de datos, procesamiento, IA y enlace a la nube | Wi-Fi |
| BME280 | Temperatura, humedad relativa y presión | I2C (0x76 o 0x77) |
| AJ-SR04M | Nivel de agua por tiempo de vuelo | TRIG / ECHO |
| Panel solar pequeño con resistencia de carga | Estimación de la irradiancia solar | Analógica (A0) |
| LCD 16x2 con expansor PCF8574 | Variables en tiempo real, riesgo, IP y estado MQTT | I2C (0x27) |
| LED verde, amarillo y rojo | Semáforo de riesgo; el rojo es la alarma física | Digital |
| Batería externa USB | Alimentación del nodo en las pruebas | USB-C |

### 1.2 Criterios de selección

Microcontrolador. Se conservó el Arduino UNO R4 WiFi del Challenge #2. Reúne el microcontrolador Renesas RA4M1 (Arm Cortex-M4 a 48 MHz, 256 KB de flash y 32 KB de SRAM) y un módulo ESP32-S3 que hace de radio Wi-Fi [9], [10]. Su core trae FreeRTOS, y eso permitió organizar el firmware en hilos ([[06-Diseño de Software]]).

Gateway. El enunciado pide una Raspberry Pi. Como corre Linux, admite Mosquitto, SQLite, Python con hilos reales y un servicio `systemd` sin desarrollo adicional [38]. Modelo usado: [COMPLETAR: modelo de la Raspberry Pi y memoria RAM].

Sensores. El BME280 y el AJ-SR04M son los mismos desde el Challenge #1: el BME280 integra tres variables en I2C [11] y el AJ-SR04M mide el nivel sin tocar el agua.

Radiación solar. En los challenges anteriores la luz se medía con un TCS230, un sensor de color que entrega un índice sin unidades. En las pruebas de este challenge ese sensor dio lecturas fuera de escala ([[17-Problemas y Soluciones]], sección 2.2). En la versión final del nodo la radiación se estima con un panel solar pequeño. La corriente de un panel es casi proporcional a la irradiancia; una resistencia de carga convierte esa corriente en una tensión que lee el conversor analógico en A0, y el firmware la expresa en W/m². Sigue siendo una estimación: el panel no se ha comparado con un piranómetro.

Notificación in situ. El LCD rota cinco pantallas con las variables, el riesgo y el estado de la red. El semáforo muestra el estado de un vistazo y el LED rojo es la alarma física.

## 2. Esquemático de interconexión

```mermaid
flowchart TB
  subgraph uno [UNO R4 WiFi]
    D2["D2 TRIG"]
    D3["D3 ECHO"]
    A0["A0 panel solar"]
    D7["D7 LED verde"]
    D8["D8 LED amarillo"]
    D9["D9 LED rojo alarma"]
    SDA["SDA I2C"]
    SCL["SCL I2C"]
    V5["5 V"]
    V33["3,3 V"]
    GND["GND"]
  end
  AJ["AJ-SR04M"]
  PS["Panel solar, terminal +"]
  RC["Resistencia de carga a GND"]
  BME["BME280 0x76 o 0x77"]
  LCD["LCD 16x2 0x27"]
  LV["LED verde + 220 ohm"]
  LA["LED amarillo + 220 ohm"]
  LR["LED rojo + 220 ohm"]
  D2 --> AJ
  D3 --> AJ
  V5 --> AJ
  PS --> A0
  PS --> RC
  RC --> GND
  SDA --> BME
  SCL --> BME
  V33 --> BME
  SDA --> LCD
  SCL --> LCD
  V5 --> LCD
  D7 --> LV
  D8 --> LA
  D9 --> LR
```

El terminal negativo del panel va a GND.

[COMPLETAR: imagen del esquemático en Fritzing o Wokwi, con el formato de figura de esta página]

El gateway no lleva cableado hacia el nodo: la Raspberry Pi y el Arduino se comunican solo por Wi-Fi.

## 3. Mapa de pines

| Señal | Pin | Modo | Notas |
|---|---|---|---|
| TRIG del AJ-SR04M | D2 | Salida | Pulso de disparo de 20 µs |
| ECHO del AJ-SR04M | D3 | Entrada | Se mide con `pulseIn`, con un tiempo máximo de 25 ms |
| Panel solar (+) | A0 | Entrada analógica | Promedio de 8 lecturas |
| LED verde | D7 | Salida | Riesgo bajo o sin línea base |
| LED amarillo | D8 | Salida | Riesgo medio |
| LED rojo (alarma) | D9 | Salida | Riesgo alto o descenso de nivel, si la alarma no está silenciada |
| BME280 y LCD | SDA, SCL | I2C compartido | Se distinguen por dirección |

Respecto al Challenge #2 se retiraron el TCS230 (D4, D5, D6 y D13) y los dos pulsadores del menú (D11 y D12), y la matriz LED integrada ya no se usa. El eco del ultrasonido dejó de medirse con interrupción: ahora lo mide el hilo de sensores ([[06-Diseño de Software]], sección 3).

## 4. Alimentación

| Elemento | Tensión | Observación |
|---|---|---|
| UNO R4 WiFi | 5 V por USB-C | Batería externa en las pruebas |
| AJ-SR04M y LCD | 5 V | |
| BME280 | 3,3 V | Pin de 3,3 V del UNO R4 WiFi |
| Panel solar | Genera su propia tensión | Resistencia de carga: [COMPLETAR: valor usado; el firmware sugiere entre 47 y 100 Ω] |
| Raspberry Pi | 5 V | Fuente propia |

La tensión que llega a A0 no debe pasar de los 5 V de referencia del conversor. Con una resistencia de carga baja el panel trabaja cerca del cortocircuito y la tensión se mantiene pequeña.

El consumo del nodo no se midió. Hará falta medirlo para dimensionar una alimentación solar ([[18-Conclusiones y Trabajo Futuro]]).

## 5. Criterios de diseño eléctrico

- El BME280 y el LCD comparten SDA y SCL y se distinguen por dirección. En el firmware los dos hilos que usan el bus se turnan con un semáforo.
- Por la zona ciega del ultrasonido, el sensor se instala al menos 20 cm por encima del nivel máximo del tanque, para que las lecturas con el tanque lleno sigan siendo válidas.
- El panel debe mirar al cielo sin sombra. Su calibración es una sola constante, `PANEL_RAW_SOL_PLENO = 800`: la lectura de A0 que se toma como 1000 W/m². [COMPLETAR: indicar si se midió a pleno sol o si se dejó el valor por defecto.]

## 6. Alarma física

La alarma física del sistema es el LED rojo en D9. La enciende el riesgo alto, que incluye el descenso de nivel, y se puede silenciar desde el tablero local y desde la nube.

El firmware no controla ningún pin de buzzer. [COMPLETAR: en las fotos del montaje se ve un buzzer en la protoboard. Indicar aquí si está conectado en paralelo con el LED rojo en D9 (y entonces la alarma es visual y sonora) o si no está en uso.]

## 7. Construcción física

Se reutilizó la carcasa impresa de los challenges anteriores. Adentro van el Arduino, la protoboard con el semáforo y los módulos de los sensores; el transductor del ultrasonido sale por una de las paredes. Las Figuras 1 a 4 son de una sesión anterior, cuando el nodo todavía tenía el TCS230. La Figura 5 muestra la carcasa con el panel solar en la tapa.

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-vista-general.jpg?raw=true" width="700" alt="Vista general del nodo dentro de la carcasa"/>

*Figura 1. Vista general del nodo dentro de la carcasa, alimentado con una batería externa.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-cableado-protoboard.jpg?raw=true" width="700" alt="Cableado de la protoboard"/>

*Figura 2. Cableado de la protoboard: semáforo de LEDs, conexiones de los sensores y transductor del ultrasonido en la pared de la carcasa.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-arduino-r4.jpg?raw=true" width="700" alt="Arduino UNO R4 WiFi dentro del nodo"/>

*Figura 3. Arduino UNO R4 WiFi con su matriz LED encendida.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-lcd-semaforo.jpg?raw=true" width="700" alt="LCD con temperatura y humedad y semáforo en rojo"/>

*Figura 4. Notificación in situ: el LCD muestra temperatura y humedad en tiempo real y el semáforo tiene encendido el LED rojo de alarma.*

<img src="https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/img/nodo-panel-solar.jpg?raw=true" width="700" alt="Carcasa del nodo con el panel solar en la tapa"/>

*Figura 5. Carcasa del nodo con el panel solar en la tapa; adentro se ven el LCD, la protoboard y el Arduino.*

[COMPLETAR: foto de la Raspberry Pi usada como gateway, con el formato de figura de esta página]
