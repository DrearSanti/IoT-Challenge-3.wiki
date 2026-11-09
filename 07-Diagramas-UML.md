Esta página reúne los diagramas UML [20] de la solución completa y de cada módulo de software: el firmware del nodo, el gateway y el módulo de IA. Los diagramas del menú del LCD, del portal Wi-Fi y de la simulación no cambiaron y están en la [wiki del Challenge #2](https://github.com/DrearSanti/IoT-Challenge-2/wiki/07-Diagramas-UML).

## 1. Casos de uso

```mermaid
flowchart LR
    AL(["Autoridad local\nen la zona"])
    AR(["Autoridad remota"])
    OP(["Operador técnico"])
    NB(["Plataforma en la nube"])
    LM(["Modelo de lenguaje"])
    subgraph AERIS
        U1["Ver variables en el dispositivo"]
        U2["Ingresar al tablero local con usuario y clave"]
        U3["Consultar valor actual e histórico local"]
        U4["Apagar o rearmar la alarma física"]
        U5["Guardar línea base"]
        U6["Consultar el tablero global"]
        U7["Recibir notificaciones"]
        U8["Consultar predicción y recomendación"]
        U9["Configurar red y broker"]
        U10["Instalar y supervisar el gateway"]
        U11["Almacenar y procesar datos"]
        U12["Generar recomendación"]
    end
    AL --- U1
    AL --- U2
    U2 --- U3
    U2 --- U4
    U2 --- U5
    AR --- U6
    AR --- U4
    AR --- U7
    AR --- U8
    AL --- U7
    OP --- U9
    OP --- U10
    U6 --- NB
    U11 --- NB
    U12 --- LM
    U8 --- U12
```

## 2. Paquetes

```mermaid
flowchart TB
    subgraph FIRM["firmware/MonitorHidrico_LOCAL"]
        P1["Interrupciones"]
        P2["Sensores"]
        P3["Fusión"]
        P4["Aviso in situ"]
        P5["Persistencia EEPROM"]
        P6["Servidor HTTP"]
        P7["Cliente MQTT"]
    end
    subgraph GATE["gateway"]
        Q1["Configuración (.env)"]
        Q2["Base de datos"]
        Q3["MQTT local"]
        Q4["MQTT nube"]
        Q5["Procesamiento y reenvío"]
        Q6["IA"]
        Q7["Notificaciones"]
    end
    P1 --> P2 --> P3
    P3 --> P4
    P3 --> P6
    P3 --> P7
    P5 --> P3
    P7 --> Q3
    Q3 --> Q2
    Q2 --> Q5 --> Q4
    Q2 --> Q6 --> Q4
    Q6 --> Q7
    Q3 --> Q7
    Q1 --> Q3
    Q1 --> Q4
    Q1 --> Q6
```

## 3. Componentes

```mermaid
flowchart LR
    subgraph Nodo
        FW["Firmware AERIS"]
        DP["dashboard_page.h"]
    end
    subgraph Raspberry["Raspberry Pi"]
        MO["Mosquitto"]
        GP["gateway.py"]
        SL[("aeris.db")]
        ENV["Archivo .env"]
        SD["systemd"]
    end
    UB["Ubidots"]
    GQ["API del LLM"]
    TG["API de Telegram"]
    BR["Navegador"]
    FW -- "MQTT 1883" --> MO
    MO -- "MQTT" --> GP
    GP --> SL
    ENV --> GP
    SD --> GP
    GP -- "MQTT TLS 8883" --> UB
    GP -- "HTTPS" --> GQ
    GP -- "HTTPS" --> TG
    BR -- "HTTP Basic" --> FW
    FW --> DP
    BR -- "HTTPS" --> UB
```

## 4. Despliegue

```mermaid
flowchart TB
    subgraph ZONA["WLAN de la zona, WPA2"]
        subgraph ARD["Arduino UNO R4 WiFi"]
            A1["Firmware: ISR, fusión, HTTP :80, cliente MQTT"]
        end
        subgraph RPI["Raspberry Pi, Linux"]
            R1["Mosquitto :1883"]
            R2["gateway.py como servicio systemd"]
            R3["SQLite aeris.db"]
        end
        PC["Computador o teléfono con navegador"]
    end
    subgraph NET["Internet"]
        N1["Ubidots: broker MQTT :8883 y tablero"]
        N2["Groq: API del modelo"]
        N3["Telegram: API de bots"]
    end
    TEL["Teléfono de la autoridad"]
    A1 -- "MQTT" --> R1
    R1 --> R2
    R2 --> R3
    PC -- "HTTP" --> A1
    R2 -- "MQTT sobre TLS" --> N1
    R2 -- "HTTPS" --> N2
    R2 -- "HTTPS" --> N3
    N3 --> TEL
    TEL -- "HTTPS" --> N1
```

## 5. Clases lógicas

El firmware está escrito en C++ de Arduino y el gateway en Python con funciones; ninguno usa clases propias. Los diagramas muestran la estructura lógica: qué datos y qué operaciones van juntos.

### 5.1 Nodo

```mermaid
classDiagram
    class Interrupciones {
        +volatile tickMs
        +volatile banderaSensores
        +volatile banderaRed
        +isrReloj()
        +isrEcho()
        +isrLuz()
    }
    class Sensores {
        +distancia
        +temperatura
        +humedad
        +presion
        +luz
        +medirDistancia()
        +medirClima()
        +medirLuz()
    }
    class Fusion {
        +lineaBase
        +scoreRiesgo
        +riesgo
        +vpd
        +alarmaNivel
        +evaluarRiesgo()
        +calcularVPD()
        +calcularScoreSemana()
    }
    class Alarma {
        +alarmaRojaActiva
        +eventoActivo
        +silenciar()
        +rearmar()
        +actualizarLeds()
    }
    class ServidorHTTP {
        +autenticar()
        +despacharHttp()
    }
    class ClienteMQTT {
        +host
        +puerto
        +reintento
        +publicarTelemetria()
        +publicarAlerta()
        +atenderComando()
    }
    class Persistencia {
        +guardarConfigMQTT()
        +leerConfigMQTT()
        +guardarHistorico()
    }
    Interrupciones --> Sensores : banderas y tiempos
    Sensores --> Fusion : variables
    Fusion --> Alarma : riesgo
    Fusion --> ServidorHTTP : estado
    Fusion --> ClienteMQTT : estado
    ServidorHTTP --> Alarma : alarmoff, alarmon
    ClienteMQTT --> Alarma : cmd
    Persistencia --> ClienteMQTT : broker
```

### 5.2 Gateway

```mermaid
classDiagram
    class Configuracion {
        +LOCAL_HOST
        +UBIDOTS_TOKEN
        +UBIDOTS_INTERVALO_S
        +IA_MODO
        +IA_UMBRAL_Z
        +RANGOS
    }
    class BaseDatos {
        +db
        +db_lock
        +guardar_lectura(d, valida)
        +lecturas_validas(dispositivo, desde_ts)
    }
    class Estado {
        +dispositivo
        +ultimo_riesgo
        +alarma_arduino
        +alarma_nube
        +ia_ultimo_ts
        +estado_lock
    }
    class MqttLocal {
        +local_on_connect()
        +local_on_message()
    }
    class MqttNube {
        +nube_on_connect()
        +nube_on_message()
        +publicar_nube(payload)
        +sincronizar_switch(alarma_roja)
    }
    class Procesamiento {
        +es_valida(d)
        +agregar_ventana(disp, desde_ts)
        +hilo_procesamiento()
        +hilo_reenvio()
    }
    class IA {
        +regresion(xs, ys)
        +analizar(disp, desde_nuevas)
        +preguntar_llama(a)
        +ciclo_ia()
        +hilo_ia()
    }
    class Notificaciones {
        +notificar(texto)
    }
    MqttLocal --> BaseDatos : guarda lecturas y alertas
    MqttLocal --> Notificaciones : desconexión y alerta
    MqttLocal --> MqttNube : sincroniza switch
    MqttNube --> MqttLocal : publica cmd
    Procesamiento --> BaseDatos
    Procesamiento --> MqttNube
    IA --> BaseDatos
    IA --> MqttNube
    IA --> Notificaciones
    MqttLocal --> Estado
    MqttNube --> Estado
    IA --> Estado
    Configuracion <.. MqttLocal
    Configuracion <.. MqttNube
    Configuracion <.. IA
```

La función `preguntar_llama` conserva el nombre de la primera versión, que usaba un modelo Llama; hoy consulta el modelo configurado en `IA_MODO`.

## 6. Datos persistentes

El modelo de la base de datos SQLite (tablas `lecturas`, `agregados`, `alertas` e `ia`) está en [[10-Gateway IoT y MQTT]], sección 4. En el nodo, la EEPROM guarda la credencial Wi-Fi, la configuración del broker con su CRC y el histórico heredado del Challenge #2.

## 7. Diagramas de estados

### 7.1 Enlace MQTT del nodo

```mermaid
stateDiagram-v2
    [*] --> SinWiFi
    SinWiFi --> Desconectado : Wi-Fi conectado
    Desconectado --> Conectando : vence la espera
    Conectando --> Conectado : broker acepta
    Conectando --> Desconectado : falla, la espera sube a 15, 30, 60, 120 s
    Conectado --> Desconectado : se pierde el broker
    Conectado --> SinWiFi : se pierde el Wi-Fi
    Desconectado --> SinWiFi : se pierde el Wi-Fi
    note right of Conectado
        Publica online, se suscribe a cmd,
        telemetría cada 5 s. LCD: MQTT OK
    end note
    note right of Desconectado
        LCD: MQTT --
        La alerta en sitio sigue funcionando
    end note
```

### 7.2 Alarma física

```mermaid
stateDiagram-v2
    [*] --> Armada
    Armada --> Sonando : descenso de 1,0 cm o más, o riesgo alto
    Sonando --> Armada : el descenso baja de 0,6 cm y el riesgo cede
    Sonando --> Silenciada : alarmoff desde el tablero local o la nube
    Silenciada --> Sonando : alarmon
    Silenciada --> Armada : termina el evento, rearme automático
    Armada --> Armada : alarmoff sin evento, se ignora
```

### 7.3 Lectura en el gateway

```mermaid
stateDiagram-v2
    [*] --> Recibida
    Recibida --> Invalida : fuera de rango físico
    Recibida --> Valida : dentro de rango
    Valida --> Anomala : |z| mayor de 3 en el ciclo de IA
    Valida --> Agregada : entra en la mediana de la ventana
    Invalida --> [*] : se conserva con valida = 0
    Anomala --> [*] : se conserva con anomala = 1
    Agregada --> [*]
```

### 7.4 Agregado

```mermaid
stateDiagram-v2
    [*] --> Guardado : enviado_nube = 0
    Guardado --> Publicado : hay nube, se publica con QoS 1
    Publicado --> Confirmado : llega el PUBACK
    Publicado --> Guardado : sin PUBACK
    Guardado --> Guardado : sin nube, espera al hilo Reenvio
    Confirmado --> [*] : enviado_nube = 1
```

## 8. Diagramas de secuencia

### 8.1 Medición del eco por interrupción

```mermaid
sequenceDiagram
    participant T as isrReloj
    participant L as loop()
    participant S as AJ-SR04M
    participant E as isrEcho
    T->>L: bandera de sensores
    L->>S: pulso en TRIG
    S-->>E: flanco de subida en ECHO
    E->>E: guarda micros() de inicio
    Note over L: el loop sigue con red, LCD y botones
    S-->>E: flanco de bajada en ECHO
    E->>E: guarda micros() de fin, marca listo
    L->>L: noInterrupts, copia tiempos, interrupts
    L->>L: distancia = duración × 0,0343 / 2
    L->>L: mediana de 3 y suavizado
```

### 8.2 De la telemetría a la nube

```mermaid
sequenceDiagram
    participant N as Nodo
    participant M as Mosquitto
    participant G as paho-local
    participant D as SQLite
    participant P as Procesamiento
    participant U as Ubidots
    loop cada 5 s
        N->>M: aeris/id/telemetria (QoS 0)
        M->>G: mensaje
        G->>G: es_valida()
        G->>D: INSERT lecturas
    end
    loop cada 300 s
        P->>D: lecturas válidas de la ventana
        P->>P: mediana por variable
        P->>D: INSERT agregados (enviado_nube = 0)
        P->>U: publicar (QoS 1, TLS)
        U-->>P: PUBACK
        P->>D: UPDATE enviado_nube = 1
    end
```

### 8.3 Alerta y notificación

```mermaid
sequenceDiagram
    participant N as Nodo
    participant M as Mosquitto
    participant G as Gateway
    participant D as SQLite
    participant T as Telegram
    actor A as Autoridad
    N->>N: evaluarRiesgo: descenso de 1,0 cm
    N->>N: enciende LED rojo, actualiza LCD
    N->>M: aeris/id/alerta (QoS 1, retenido)
    M->>G: alerta
    G->>D: INSERT alertas
    G->>G: ¿alarma de nivel o cambio de riesgo?
    G->>T: sendMessage
    T->>A: "AERIS: riesgo ALTO. Alarma de nivel: SI"
```

### 8.4 Apagar la alarma desde el tablero local

```mermaid
sequenceDiagram
    actor A as Autoridad
    participant B as Navegador
    participant N as Nodo
    participant G as Gateway
    participant U as Ubidots
    A->>B: abre el tablero
    B->>N: GET /
    N-->>B: 401, pide credencial
    A->>B: usuario y clave
    B->>N: GET / con Authorization
    N-->>B: tablero
    A->>B: Apagar alarma
    B->>N: GET /alarmoff
    alt hay evento activo
        N->>N: D9 en bajo, alarma silenciada
        N-->>B: alarma apagada
    else no hay evento
        N-->>B: no hay alarma activa
    end
    N->>G: telemetría con alarmaRoja = false
    G->>U: alarma = 0
```

### 8.5 Apagar la alarma desde la nube

El diagrama está en [[12-Plataforma en la Nube y Notificaciones]], sección 5.

### 8.6 Caída de internet y reenvío

```mermaid
sequenceDiagram
    participant P as Procesamiento
    participant D as SQLite
    participant R as Reenvio
    participant U as Ubidots
    P->>D: INSERT agregado (enviado_nube = 0)
    P-xU: publicar, sin conexión
    Note over P,U: Internet caído. El nodo y el gateway siguen funcionando
    P->>D: INSERT agregado (enviado_nube = 0)
    Note over P,U: Vuelve internet
    loop cada 60 s, pausa de 20 s entre mensajes
        R->>D: pendientes en orden
        R->>U: publicar con su marca de tiempo original
        U-->>R: PUBACK
        R->>D: UPDATE enviado_nube = 1
    end
```

### 8.7 Ciclo de IA

```mermaid
sequenceDiagram
    participant I as Hilo IA
    participant D as SQLite
    participant L as LLM por API
    participant U as Ubidots
    participant T as Telegram
    I->>D: lecturas válidas y no anómalas de 3 h
    I->>I: recta con la historia
    I->>I: z de cada lectura nueva
    I->>I: regresión sin anómalas: tasa y horas a vacío
    I->>L: hecho principal + datos
    L-->>I: recomendación
    I->>D: UPDATE lecturas anómalas, INSERT ia
    I->>U: aeris-ia (QoS 1)
    opt anomalía o vaciado en menos de 24 h
        I->>T: recomendación
    end
```

### 8.8 Desconexión del nodo

```mermaid
sequenceDiagram
    participant N as Nodo
    participant M as Mosquitto
    participant G as Gateway
    participant T as Telegram
    N->>M: CONNECT con Last Will: estado = offline
    N->>M: estado = online (retenido)
    Note over N: el nodo se apaga o pierde la red
    M->>M: vence el keepalive
    M->>G: estado = offline (Last Will)
    G->>T: "el dispositivo se desconectó"
```

## 9. Diagramas de actividades

### 9.1 Mensaje recibido en el gateway

```mermaid
flowchart TD
    A["Llega un mensaje de Mosquitto"] --> B{"Tipo de tema"}
    B -->|estado| C{"offline"}
    C -->|sí| D["Notificar desconexión"]
    C -->|no| Z["Fin"]
    B -->|telemetria o alerta| E{"JSON válido"}
    E -->|no| F["Registrar aviso y descartar"]
    E -->|sí| G["Recordar el dispositivo"]
    G --> H{"Trae alarmaRoja"}
    H -->|sí| I["Sincronizar switch de la nube"]
    H -->|no| J
    I --> J{"telemetria o alerta"}
    J -->|telemetria| K["Validar rangos y guardar en lecturas"]
    J -->|alerta| L["Guardar en alertas"]
    L --> M{"Alarma de nivel o el riesgo cambió a medio o alto"}
    M -->|sí| N["Notificar por Telegram"]
    M -->|no| Z
    K --> Z
    N --> Z
    D --> Z
    F --> Z
```

### 9.2 Análisis de la IA

```mermaid
flowchart TD
    A["Inicio del ciclo"] --> B["Leer lecturas válidas de la ventana"]
    B --> C{"Hay al menos 10"}
    C -->|no| X["Registrar que faltan lecturas y terminar"]
    C -->|sí| D["Separar historia y lecturas nuevas"]
    D --> E["Ajustar recta con la historia"]
    E --> F["Desviación de residuos, con piso de 0,5 cm"]
    F --> G["Calcular z de cada lectura nueva"]
    G --> H["Marcar anómalas las de |z| mayor de 3"]
    H --> I["Regresión sin las anómalas"]
    I --> J{"Pendiente mayor de 0,01 cm/h"}
    J -->|sí| K["Calcular horas a vacío"]
    J -->|no| L["Sin predicción de vaciado"]
    K --> M["Armar hecho principal y pedir recomendación"]
    L --> M
    M --> N["Guardar en la tabla ia y marcar anómalas"]
    N --> O["Publicar en aeris-ia"]
    O --> P{"Anomalía o vaciado en menos de 24 h"}
    P -->|sí| Q["Notificar por Telegram"]
    P -->|no| R["Fin"]
    Q --> R
```

## 10. Dependencias que no se cruzan

- Ninguna ISR llama a Wi-Fi, I2C, LCD, EEPROM ni MQTT.
- El nodo no conoce la nube: solo conoce al broker local.
- El modelo de lenguaje no escribe en `lecturas`, no publica comandos y no participa en la alarma.
- La nube no habla con el nodo: toda orden pasa por el gateway.
