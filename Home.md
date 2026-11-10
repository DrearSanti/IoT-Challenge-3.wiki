# Challenge #3. AERIS: ecosistema IoT con gateway, nube e inteligencia artificial para alerta temprana por escasez hídrica

## Introducción

En este challenge construimos un prototipo funcional de un sistema IoT de bajo costo que monitorea la disponibilidad de agua en un punto crítico de almacenamiento de la región Sabana Centro (Cundinamarca) y alerta a la comunidad y a las autoridades locales ante condiciones de desabastecimiento o sequía.

El proyecto es la tercera etapa de un mismo sistema, AERIS, que se construyó por capas durante el semestre. El [Challenge #1](https://github.com/DrearSanti/IoT-Challenge-1/wiki) dejó un nodo autónomo que medía y alertaba solo en sitio. El [Challenge #2](https://github.com/DrearSanti/IoT-Challenge-2/wiki) le agregó medición por interrupciones y un tablero web embebido en la WLAN de la zona. El Challenge #3 conserva ese nodo y le agrega alrededor lo que pide el enunciado:

1. Un gateway IoT en una Raspberry Pi, que recibe todos los datos del nodo por MQTT a través de un broker Mosquitto local.
2. Almacenamiento en una base de datos SQLite y procesamiento local antes de enviar cualquier dato a la nube.
3. Una plataforma IoT en la nube (Ubidots), a la que el gateway se conecta también por MQTT, con TLS, para que el tablero pueda consultarse desde cualquier lugar de Colombia.
4. Acceso restringido a usuarios autorizados en el tablero local (usuario y clave) y en el global (cuenta de la plataforma), y apagado de la alarma física desde los dos.
5. Un módulo de inteligencia artificial que predice en cuántas horas se vacía el tanque, detecta lecturas anómalas y redacta una recomendación operativa para la autoridad, que llega por Telegram.

El nodo mide nivel de agua por ultrasonido, temperatura, humedad relativa y presión atmosférica, y estima la irradiancia solar con un panel solar pequeño. Con estas variables calcula el Déficit de Presión de Vapor (VPD) y un índice de riesgo compuesto. La alerta en sitio (LCD, semáforo de LEDs y alarma roja) sigue funcionando aunque no haya red, gateway ni nube.

## Objetivos

### Objetivo general

Diseñar, implementar y validar un prototipo IoT de bajo costo que mida y analice en tiempo real el nivel de agua, la demanda evaporativa y las variables meteorológicas de un punto de almacenamiento, fusione esas señales para generar alertas válidas y las notifique en sitio, en un tablero de control local y en una plataforma en la nube, con un gateway que almacena y procesa los datos y un módulo de IA que apoya la decisión de las autoridades.

### Objetivos específicos

- Escribir desde cero el firmware del nodo con hilos de FreeRTOS sobre el hardware del Challenge #2, con fusión, tablero embebido y un cliente MQTT con telemetría, alertas, estado y comandos.
- Implementar un Gateway IoT en Raspberry Pi con un broker Mosquitto con autenticación, una base de datos SQLite y hilos independientes del hilo principal.
- Procesar los datos localmente (validación, mediana por ventana y agregado) antes de subirlos a la nube, y no perder datos si se cae internet.
- Integrar la plataforma Ubidots por MQTT sobre TLS, con tablero global y apagado remoto de la alarma física.
- Restringir el acceso al tablero local y al global a usuarios autorizados.
- Integrar un módulo de IA de dos capas: una estadística que decide (predicción y anomalías) y una generativa que explica (recomendación).
- Notificar a las autoridades ante cualquier eventualidad: desconexión del nodo, alerta de riesgo y recomendación de la IA.
- Validar el sistema completo con un protocolo de pruebas documentado.

## Arquitectura resumida

```mermaid
flowchart LR
    subgraph N["Nodo: Arduino UNO R4 WiFi"]
        SEN["Sensores: AJ-SR04M, BME280, panel solar"]
        ISR["Hilos FreeRTOS: sensores, red, pantalla"]
        FUS["Fusión: score, VPD, alarma de nivel"]
        WEB["Tablero local HTTP :80 con login"]
        AVI["LCD, semáforo LED, alarma roja"]
        SEN --> ISR --> FUS
        FUS --> AVI
        FUS --> WEB
    end
    subgraph G["Gateway: Raspberry Pi"]
        MOS["Mosquitto :1883"]
        GW["gateway.py, 5 hilos"]
        DB[("SQLite aeris.db")]
        IA["IA: regresión + residuos + LLM"]
        MOS --> GW
        GW --> DB
        DB --> IA
    end
    UBI["Ubidots: tablero global y switch de alarma"]
    TEL["Telegram: notificaciones"]
    NAV["Navegador en la WLAN"]
    AUT["Autoridad en cualquier lugar"]
    FUS -- "MQTT usuario y clave" --> MOS
    GW -- "MQTT sobre TLS 8883" --> UBI
    UBI -- "switch alarma" --> GW
    GW -- "aeris/id/cmd" --> FUS
    GW --> TEL
    IA --> TEL
    WEB <--> NAV
    UBI <--> AUT
    TEL --> AUT
```

El detalle está en [[04-Arquitectura del Sistema]].

## Estructura de la documentación

| Página | Contenido |
|---|---|
| [[01-Del Challenge 2 al Challenge 3]] | Recorrido del semestre: qué se heredó, qué cambió y cómo se atendió la retroalimentación |
| [[02-Contexto y Justificación]] | Motivación, contexto hídrico y justificación |
| [[03-Restricciones de Diseño]] | Restricciones técnicas, económicas, regulatorias, de espacio, escalabilidad y tiempo |
| [[04-Arquitectura del Sistema]] | Diagramas de bloques de hardware y software, criterios de diseño |
| [[05-Diseño de Hardware]] | Componentes, esquemático, pines, alimentación y montaje |
| [[06-Diseño de Software]] | Firmware del nodo: hilos, datos compartidos y su justificación |
| [[07-Diagramas UML]] | Casos de uso, componentes, despliegue, clases, datos, estados, secuencias y actividades |
| [[08-Lógica de Fusión y Alertas]] | Índice de riesgo, VPD, evaporación y umbrales |
| [[09-Servidor Web y Tablero de Control]] | Tablero local embebido, rutas y acceso restringido |
| [[10-Gateway IoT y MQTT]] | Mosquitto, temas, hilos del gateway, SQLite y procesamiento local |
| [[11-Módulo de Inteligencia Artificial]] | Predicción, detección de anomalías y recomendación |
| [[12-Plataforma en la Nube y Notificaciones]] | Ubidots, tablero global, apagado remoto de la alarma y Telegram |
| [[13-Estándares de Ingeniería]] | Normas y estándares aplicados |
| [[14-Modelo de Negocio]] | Propuesta de valor, clientes, costos y sostenibilidad |
| [[15-Configuración Experimental y Resultados]] | Montaje, protocolo, resultados y análisis |
| [[16-Autoevaluación]] | Autoevaluación del protocolo de pruebas |
| [[17-Problemas y Soluciones]] | Retos del desarrollo y cómo se resolvieron |
| [[18-Conclusiones y Trabajo Futuro]] | Conclusiones, retos y trabajo futuro |
| [[19-Uso de IA]] | Declaración del uso de herramientas de IA |
| [[20-Anexos]] | Código fuente, roles del equipo, actas, puesta en marcha y video |
| [[21-Referencias]] | Referencias en formato IEEE |

## Código fuente

Todo el código está en https://github.com/DrearSanti/IoT-Challenge-3

| Carpeta | Contenido |
|---|---|
| `firmware/MonitorHidrico_LOCAL/` | Firmware del nodo (`.ino`), con el tablero local embebido |
| `gateway/` | `gateway.py`, simulador, instalador, servicio `systemd`, plantilla de configuración y guía de la Raspberry Pi |
| `docs/` | Imágenes, actas de reunión y material complementario |

## Equipo de trabajo

- Esteban Sequeda
- Santiago Pulido
- Santiago Escobar

Los roles, actividades y contribuciones de cada integrante están en [[20-Anexos]].

## Link del video demostrativo

[Video demostrativo del Challenge #3](https://youtu.be/ds-GCTPEw4A)

## Actas de reunión

Las actas de las reuniones del equipo están en el repositorio, en la carpeta `docs/`:

- [Actas de reunión del Challenge #3](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/Actas_Reuniones_Challenge3.docx)

## Nota

Este challenge fue desarrollado para la asignatura Internet de las Cosas (2026-2) de la Facultad de Ingeniería de la Universidad de La Sabana, siguiendo el enunciado del Challenge #3.
