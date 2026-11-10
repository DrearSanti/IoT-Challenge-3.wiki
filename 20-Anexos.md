## 1. Roles, actividades y contribuciones del equipo

[COMPLETAR: revisar y ajustar esta sección. Está redactada a partir del reparto del video y debe reflejar lo que hizo cada uno.]

### Esteban Sequeda

Rol principal: gateway, módulo de IA y plataforma en la nube.

Actividades:
- [COMPLETAR: actividades concretas con fecha, por ejemplo instalación de Mosquitto y del servicio, desarrollo de `gateway.py`, integración con Groq, Telegram y Ubidots.]

### Santiago Pulido

Rol principal: hardware y firmware del nodo.

Actividades:
- [COMPLETAR: actividades concretas con fecha, por ejemplo cliente MQTT del firmware, ajuste de las interrupciones, autenticación del tablero, montaje y cableado.]

### Santiago Escobar

Rol principal: arquitectura, integración, validación y documentación.

Actividades:
- [COMPLETAR: actividades concretas con fecha, por ejemplo arquitectura del sistema, repositorio y wiki, protocolo de pruebas, análisis de la retroalimentación del Challenge #2.]

### Actividades conjuntas

- Pruebas de integración del sistema completo.
- Revisión cruzada de la wiki.
- Producción del video demostrativo.

### Matriz de responsabilidades

| Actividad | Responsable | Apoyo |
|---|---|---|
| Firmware: hilos, MQTT y tablero local | [COMPLETAR] | |
| Hardware y montaje | [COMPLETAR] | |
| Gateway: Mosquitto, SQLite e hilos | [COMPLETAR] | |
| Módulo de IA | [COMPLETAR] | |
| Plataforma en la nube y notificaciones | [COMPLETAR] | |
| Arquitectura y diagramas UML | [COMPLETAR] | |
| Protocolo de pruebas y resultados | [COMPLETAR] | Equipo completo |
| Documentación y repositorio | [COMPLETAR] | |
| Video demostrativo | Equipo completo | |

## 2. Actas de reunión

Las actas registran, por reunión, la fecha, la hora, los integrantes, el objetivo, el desarrollo y el resultado. Están en [`docs/Actas_Reuniones_Challenge3.docx`](https://github.com/DrearSanti/IoT-Challenge-3/blob/main/docs/Actas_Reuniones_Challenge3.docx).

| Acta | Fecha | Objetivo |
|---|---|---|
| 01 | 26 de octubre de 2026 | División de roles y calendario de reuniones |
| 02 | 5 de noviembre de 2026 | Revisar los avances de cada integrante, unificar el trabajo para empezar las pruebas y pasar la maqueta a impresión 3D |
| 03 | [COMPLETAR: el acta dice 9 de septiembre; confirmar si es el 9 de noviembre] | Ajustes finales al prototipo, pruebas con lo agregado en el Challenge #3 y grabación del video |

En las tres reuniones participaron los tres integrantes.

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
- Esquemático: [COMPLETAR: enlace al archivo en `docs/`].
