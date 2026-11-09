Esta página describe la arquitectura de AERIS en el Challenge #3: sus capas, los diagramas de bloques de hardware y de software, el flujo de la información y los criterios de diseño.

## 1. Visión general

AERIS tiene tres capas. El nodo mide, decide y alerta en sitio. El gateway recibe, guarda, procesa, analiza y notifica. La nube muestra el estado a quien no está en la zona y permite actuar a distancia. Las capas se comunican por MQTT, y cada una sigue cumpliendo su función si la siguiente falla.

```mermaid
flowchart LR
    N["Nodo\nArduino UNO R4 WiFi"] -- "MQTT 1883\nusuario y clave" --> G["Gateway\nRaspberry Pi"]
    G -- "MQTT sobre TLS 8883" --> C["Nube\nUbidots"]
    C -- "switch alarma" --> G
    G -- "comando" --> N
    G --> T["Telegram"]
    N <-- "HTTP con login" --> L["Navegador en la WLAN"]
    C <--> A["Autoridad remota"]
    T --> A
```

## 2. Capas funcionales

La división sigue la arquitectura de referencia de ISO/IEC 30141 [18] y el modelo de cuatro módulos de Terán et al. [5] (sensado, embebido, comunicación y analítica), que en los challenges anteriores vivían en un solo dispositivo y ahora se reparten.

| Capa | Función | Dónde se ejecuta |
|---|---|---|
| Percepción | Nivel, temperatura, humedad, presión y luz | Sensores del nodo |
| Cómputo en el dispositivo | Medición por ISR, filtrado, fusión, VPD, índice de sequía | Arduino UNO R4 WiFi |
| Actuación y aviso en sitio | LCD, semáforo, alarma roja, matriz LED | Nodo |
| Tablero local | Valor actual, histórico, alertas y apagado de la alarma, con login | Servidor HTTP del nodo |
| Comunicación local | Telemetría, alertas, estado y comandos por MQTT | Mosquitto en la Raspberry Pi |
| Almacenamiento | Lecturas, agregados, alertas y resultados de IA | SQLite en la Raspberry Pi |
| Procesamiento en el borde | Validación, mediana por ventana, *store-and-forward* | `gateway.py` |
| Analítica | Predicción de vaciado, anomalías y recomendación | `gateway.py` + LLM por API |
| Notificación remota | Mensajes a la autoridad | Bot de Telegram |
| Plataforma global | Tablero, histórico y switch de alarma | Ubidots |

## 3. Arquitectura de hardware

```mermaid
flowchart TB
    subgraph NODO["Nodo sensor"]
        AJ["AJ-SR04M\nultrasonido"]
        BME["BME280\nT, HR, P"]
        TCS["TCS230\nluz"]
        MCU["Arduino UNO R4 WiFi\nRA4M1 + ESP32-S3"]
        LCD["LCD 16x2 I2C"]
        LED["LED verde, amarillo, rojo"]
        BTN["2 pulsadores"]
        MAT["Matriz LED 12x8"]
        AJ -- "TRIG D2, ECHO D3" --> MCU
        BME -- "I2C" --> MCU
        TCS -- "OUT D6, S1 a S3" --> MCU
        MCU -- "I2C" --> LCD
        MCU -- "D7, D8, D9" --> LED
        BTN -- "D11, D12" --> MCU
        MCU --> MAT
    end
    AP["Punto de acceso Wi-Fi\n2,4 GHz, WPA2"]
    subgraph GW["Gateway"]
        RPI["Raspberry Pi\nMosquitto, gateway.py, SQLite"]
    end
    NET["Internet"]
    MCU -. "Wi-Fi" .- AP
    RPI -. "Wi-Fi" .- AP
    AP --- NET
    NET --- UBI["Ubidots"]
    NET --- GROQ["API del LLM"]
    NET --- TG["API de Telegram"]
```

El detalle de componentes, pines y alimentación está en [[05-Diseño de Hardware]].

## 4. Arquitectura de software

```mermaid
flowchart TB
    subgraph FW["Firmware del nodo"]
        I1["isrReloj 1 kHz"]
        I2["isrEcho D3"]
        I3["isrLuz D6"]
        TS["Tarea de sensores"]
        EV["evaluarRiesgo, VPD, sequía"]
        AC["LEDs, LCD, menú"]
        HT["Servidor HTTP + HTTP Basic"]
        MQ["Cliente MQTT"]
        EE["EEPROM: configuración e histórico"]
        I1 --> TS
        I2 --> TS
        I3 --> TS
        TS --> EV --> AC
        EV --> HT
        EV --> MQ
        EV --> EE
    end
    subgraph GWS["gateway.py"]
        PL["Hilo paho-local"]
        PR["Hilo Procesamiento"]
        RE["Hilo Reenvio"]
        HI["Hilo IA"]
        PN["Hilo paho-nube"]
        SQ[("SQLite")]
        NO["notificar()"]
        PL --> SQ
        SQ --> PR
        SQ --> RE
        SQ --> HI
        PR --> PN
        RE --> PN
        HI --> PN
        PL --> NO
        HI --> NO
        PN --> PL
    end
    MQ -- "aeris/id/telemetria, alerta, estado" --> PL
    PL -- "aeris/id/cmd" --> MQ
    PN <--> UB["Ubidots"]
    NO --> TG["Telegram"]
    HI --> LLM["LLM por API"]
```

El firmware se describe en [[06-Diseño de Software]] y el gateway en [[10-Gateway IoT y MQTT]].

## 5. Flujo de información

1. Cada ISR anota un evento (un tick del reloj, un flanco del eco, un periodo de la señal de luz). El `loop()` convierte esos eventos en mediciones.
2. El firmware fusiona las variables, actualiza el LCD y el semáforo y decide si hay alarma. Esto ocurre aunque no haya red.
3. Cada 5 s el nodo publica la telemetría en `aeris/<id>/telemetria`. Cuando cambia el riesgo o la alarma, publica en `aeris/<id>/alerta`.
4. El gateway guarda cada lectura en SQLite con una marca de validez. Si llega una alerta, la guarda y avisa por Telegram cuando hay alarma de nivel o el riesgo sube a medio o alto.
5. Cada 300 s el gateway calcula la mediana de la ventana, guarda el agregado y lo publica en Ubidots. Si no recibe la confirmación, el agregado queda pendiente y se reenvía después.
6. Cada 300 s el hilo de IA estima la tasa de descenso y las horas a vacío, marca las lecturas anómalas, pide la recomendación al modelo de lenguaje, guarda el resultado, lo sube y, si es crítico, lo notifica.
7. Si la autoridad mueve el switch `alarma` en Ubidots, el gateway lo recibe y publica el comando en `aeris/<id>/cmd`. El nodo apaga o rearma la alarma física.

## 6. Criterios de diseño

| Criterio | Cómo se aplica |
|---|---|
| Cada capa funciona sin la siguiente | El nodo alerta sin gateway; el gateway guarda, analiza y notifica sin nube |
| La ISR anota, el `loop()` calcula | Ninguna ISR usa Wi-Fi, I2C, LCD ni EEPROM |
| Guardar antes de enviar | Toda lectura y todo agregado se escriben en SQLite antes de publicarse |
| Enviar confirmado o reintentar | El agregado solo se marca como enviado cuando llega el PUBACK de la nube |
| La decisión es verificable | La alarma la deciden reglas y estadística; el modelo generativo solo redacta |
| Mínimo privilegio | Broker sin acceso anónimo, tablero con login, tokens fuera del repositorio |
| Una orden vieja no pisa una nueva | El estado del switch de alarma se sincroniza solo desde el estado real del nodo, no desde el agregado |
| Fallar sin tumbar | El hilo de IA captura sus errores; el servicio se reinicia solo con `systemd` |

## 7. Justificación de la arquitectura

Se evaluaron tres alternativas para llevar los datos a la nube:

| Alternativa | Ventaja | Por qué no se eligió |
|---|---|---|
| El Arduino publica directo a Ubidots | Menos componentes | No cumple el enunciado (gateway, base de datos y procesamiento local); exige TLS en el microcontrolador; si se cae internet se pierden los datos |
| El Arduino sube a un servidor web propio por HTTPS (versión anterior del equipo) | Tablero propio | No usa MQTT ni gateway; quedó descartada y fuera de la entrega |
| Nodo, gateway y nube por MQTT (elegida) | Cumple el enunciado, aísla el nodo de internet y permite almacenar, procesar y analizar en el borde | Requiere una Raspberry Pi y mantener un servicio más |

MQTT encaja mejor que HTTP para este tramo por tres razones: el nodo publica sin esperar respuesta, el broker desacopla al que publica del que consume, y el protocolo trae resueltos el aviso de desconexión (*Last Will*) y los mensajes retenidos [30].
