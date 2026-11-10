## 1. Roles, actividades y contribuciones del equipo

Esta sección sale de las tablas de tareas por integrante de las actas (sección 2).

### Santiago Escobar

Rol principal: gateway, montaje, documentación y pruebas del gateway.

Actividades:
- Hasta el 5 de noviembre: Raspberry Pi como gateway (instalación, Mosquitto con usuario y clave, temas MQTT y `gateway.py` con SQLite e hilos). Cumplida.
- Hasta el 9 de noviembre: montaje del nodo en la carcasa impresa en 3D, reenvío de datos sin internet, guía de la Raspberry Pi, repositorio y wiki. Cumplida.
- 9 de noviembre: pruebas de MQTT, broker, SQLite, agregados y tolerancia a fallas (P6 a P9, P16 y P17).

### Santiago Pulido

Rol principal: hardware del nodo y lógica de fusión.

Actividades:
- Hasta el 5 de noviembre: cableado de los sensores, la LCD y el semáforo, ISR del reloj, del eco y de la luz y botones por sondeo, en la versión con interrupciones anterior al firmware entregado. Cumplida.
- Hasta el 9 de noviembre: lógica de fusión, VPD, índice de sequía y alarma con rearme automático; diagnóstico de las lecturas en −1 y del índice de luz. Cumplida.
- 9 de noviembre: pruebas de LCD, fusión y alarma (P1, P2 y P5).

### Esteban Sequeda

Rol principal: comunicación del nodo, módulo de IA, notificaciones y nube.

Actividades:
- Hasta el 5 de noviembre: cliente MQTT del Arduino (telemetría, alertas, estado y comandos) y tablero local con usuario y clave. Cumplida.
- Hasta el 9 de noviembre: módulo de IA, bot de Telegram, integración con Ubidots y red de pruebas en 2,4 GHz. IA y Telegram probados; Ubidots quedó esperando el token.
- 9 de noviembre: pruebas de login, apagado de la alarma, notificaciones, IA y nube (P3, P4 y P10 a P15).

El firmware entregado, con hilos de FreeRTOS, lo preparó Esteban Sequeda el 9 de noviembre con apoyo de IA ([[19-Uso de IA]]); él lo compiló y lo cargó.

### Actividades conjuntas

- Pruebas de integración del sistema completo.
- Revisión cruzada de la wiki.
- Producción del video demostrativo y preparación de la sustentación del 10 de noviembre.

### Matriz de responsabilidades

| Actividad | Responsable | Apoyo |
|---|---|---|
| Firmware: hilos, MQTT y tablero local | Esteban Sequeda (MQTT y tablero) | Santiago Pulido (sensores y fusión) |
| Hardware y montaje | Santiago Pulido (cableado) | Santiago Escobar (montaje en la carcasa) |
| Gateway: Mosquitto, SQLite e hilos | Santiago Escobar | |
| Módulo de IA | Esteban Sequeda | |
| Plataforma en la nube y notificaciones | Esteban Sequeda | |
| Arquitectura y diagramas UML | Santiago Escobar | |
| Protocolo de pruebas y resultados | Equipo completo, repartido por pruebas | |
| Documentación y repositorio | Santiago Escobar | |
| Video demostrativo | Equipo completo | |

## 2. Actas de reunión

Las actas registran, por reunión, la fecha, la hora, los integrantes, el objetivo, el desarrollo y el resultado. Están en [`docs/Actas_Reuniones_Challenge3.docx`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/Actas_Reuniones_Challenge3.docx).

| Acta | Fecha | Objetivo |
|---|---|---|
| 01 | 26 de octubre de 2026 | División de roles y calendario de reuniones |
| 02 | 5 de noviembre de 2026 | Revisar los avances de cada integrante, unificar el trabajo para empezar las pruebas y pasar la maqueta a impresión 3D |
| 03 | 9 de noviembre de 2026 | Ajustes finales al prototipo, pruebas con lo agregado en el Challenge #3 y grabación del video |

En las tres reuniones participaron los tres integrantes. Cada acta trae una tabla de tareas por integrante, con fecha y resultado.

## 3. Código fuente

Repositorio: https://github.com/DrearSanti/IoT-Challenge-3

| Archivo | Contenido |
|---|---|
| [`firmware/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino`](https://github.com/DrearSanti/IoT-Challenge-3/tree/main/firmware/MonitorHidrico_LOCAL) | Firmware del nodo, con el tablero local embebido |
| [`gateway/gateway.py`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/gateway.py) | Gateway IoT |
| [`gateway/simular.py`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/simular.py) | Simulador de telemetría |
| [`gateway/instalar.sh`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/instalar.sh) | Instalación en la Raspberry Pi |
| [`gateway/aeris-gateway.service`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/aeris-gateway.service) | Servicio `systemd` |
| [`gateway/.env.ejemplo`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/.env.ejemplo) | Plantilla de configuración |
| [`gateway/RASPBERRY_SETUP.md`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/gateway/RASPBERRY_SETUP.md) | Guía de la Raspberry Pi |

### 3.1 Compilar y cargar el firmware

1. Abrir `firmware/MonitorHidrico_LOCAL/` en Arduino IDE 2.x.
2. Instalar el core *Arduino UNO R4 Boards* y las librerías indicadas en [[06-Diseño de Software]].
3. Llenar la sección `CONFIGURACION` del `.ino`: red Wi-Fi, IP de la Raspberry Pi, usuario y clave de MQTT y credencial del tablero.
4. Seleccionar la placa Arduino UNO R4 WiFi y cargar.

### 3.2 Poner en marcha el sistema

1. Conectar la Raspberry Pi, el Arduino y el computador a la misma red Wi-Fi de 2,4 GHz.
2. En la Pi, obtener su dirección con `hostname -I`.
3. Poner esa IP en `MQTT_BROKER` del firmware y cargarlo. La pantalla de red del LCD debe mostrar `MQTT OK`.
4. Reiniciar el servicio y ver el registro:
   ```bash
   sudo systemctl restart aeris-gateway
   journalctl -u aeris-gateway -f
   ```
5. Verificar la llegada de datos:
   ```bash
   mosquitto_sub -h localhost -u USUARIO -P CLAVE -t 'aeris/#' -v
   ```
6. Consultar lo almacenado:
   ```bash
   sqlite3 ~/aeris-gateway/aeris.db "SELECT datetime(ts,'unixepoch','localtime'), distancia, temperatura FROM lecturas ORDER BY id DESC LIMIT 10;"
   sqlite3 ~/aeris-gateway/aeris.db "SELECT datetime(ts,'unixepoch','localtime'), anomalia, recomendacion FROM ia ORDER BY id DESC LIMIT 3;"
   ```
7. Probar sin el sensor real (no ejecutarlo con el nodo conectado):
   ```bash
   ./venv/bin/python simular.py --n 40 --cada 2 --anomalia
   ```

Las credenciales no se publican en esta wiki ni en el repositorio.

## 4. Parámetros del sistema

### 4.1 Firmware

| Parámetro | Valor |
|---|---|
| Pesos del score | 0,4 nivel; 0,2 temperatura; 0,2 humedad; 0,2 radiación |
| Umbrales de normalización | 1,0 cm; 6 °C; 20 puntos; 300 W/m² |
| Estados | MEDIO desde 0,3; ALTO desde 0,6 |
| Atajo de emergencia | Descenso de 1,0 cm o más |
| Histéresis de la alarma de nivel | Enciende en 1,0 cm; apaga por debajo de 0,6 cm |
| Evaporación potencial | 100 · (0,6 · VPD/3 + 0,4 · irradiancia/1000), cada término limitado a 1 |
| Calibración del panel | `PANEL_RAW_SOL_PLENO` = 800 (lectura de A0 a 1000 W/m²) |
| Sequía de largo plazo | Dos semanas seguidas con índice de 0,6 o más |
| Filtro de distancia | Mediana de 3 ecos |
| Rango válido de distancia | 20 a 400 cm |
| Telemetría MQTT | Cada 5 s |
| Reintento MQTT | Cada 10 s; *keepalive* de 30 s |
| Ciclo del hilo de sensores | 1 s |

### 4.2 Gateway

| Parámetro (`.env`) | Valor por defecto | Significado |
|---|---|---|
| `UBIDOTS_INTERVALO_S` | 300 | Tamaño de la ventana de agregación y periodo de subida |
| `REENVIO_INTERVALO_S` | 60 | Cada cuánto se revisan los pendientes |
| `REENVIO_LOTE` | 10 | Pendientes por revisión |
| `REENVIO_PAUSA_S` | 20 | Pausa entre reenvíos |
| `IA_INTERVALO_S` | 300 | Periodo del ciclo de IA |
| `IA_VENTANA_S` | 10 800 | Ventana de análisis (3 h) |
| `IA_MIN_LECTURAS` | 10 | Mínimo de lecturas válidas |
| `IA_UMBRAL_Z` | 3,0 | Umbral de anomalía |
| `IA_SD_MIN_CM` | 0,5 | Piso de la desviación de residuos |
| `IA_NOTIFICAR_SIEMPRE` | 0 | 1 envía la recomendación en cada ciclo (demostración) |
| `DISTANCIA_VACIO_CM` | 100 | Distancia que corresponde a tanque vacío |
| `IA_MODO` | `groq` | Proveedor del modelo: `groq`, `gemini`, `ollama` o `ninguno` |
| `IA_PRIMER_CICLO_S` | 60 | Espera antes del primer ciclo de IA |
| `GROQ_MODELO` | `openai/gpt-oss-20b` | Modelo de lenguaje |

## 5. Video demostrativo

[Video demostrativo del Challenge #3](https://youtu.be/ds-GCTPEw4A). Según el acta 03, aparecen los tres integrantes.

## 6. Material complementario

- Wiki del [Challenge #1](https://github.com/DrearSanti/IoT-Challenge-1/wiki) y del [Challenge #2](https://github.com/DrearSanti/IoT-Challenge-2/wiki).
- Esquemático: diagrama de conexiones y mapa de pines en [[05-Diseño de Hardware]].
