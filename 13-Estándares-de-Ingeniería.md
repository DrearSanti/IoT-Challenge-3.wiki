Esta página presenta los estándares y normas que se tuvieron en cuenta en el diseño del sistema.

## 1. Estándares técnicos aplicados

| Área | Estándar | Aplicación en AERIS |
|---|---|---|
| Arquitectura IoT | ISO/IEC 30141:2024, arquitectura de referencia IoT [18] | Separación en dominios de detección, operación, aplicación y usuario ([[04-Arquitectura del Sistema]]) |
| Arquitectura IoT | IEEE 2413-2019, marco arquitectónico para IoT [19] | Descripción de la arquitectura por vistas (hardware, software, despliegue) |
| Arquitectura IoT | Modelo de cuatro módulos de Terán et al. [5] | Sensado, embebido, comunicación y analítica, ahora repartidos entre nodo, gateway y nube |
| Mensajería | MQTT 3.1.1, estándar OASIS e ISO/IEC 20922 [30] | Temas jerárquicos, QoS 0 y 1, mensajes retenidos y *Last Will* entre nodo, gateway y nube |
| Seguridad de transporte | TLS, RFC 8446 [37] | Enlace MQTT del gateway con la nube en el puerto 8883; HTTPS hacia las API |
| Autenticación web | HTTP Basic, RFC 7617 [28] | Acceso al tablero local |
| Protocolo web | HTTP/1.1, RFC 9110 [14] | Rutas del tablero local; código 401 para peticiones sin credencial |
| Red inalámbrica | IEEE 802.11 [13] | Wi-Fi de 2,4 GHz con WPA2 para el nodo y el gateway |
| Resolución de nombres | DNS, RFC 1035 [17] | El gateway resuelve el servidor de Ubidots y las API por nombre |
| Hora | NTP v4, RFC 5905 [15] | El nodo no lleva hora; las marcas de tiempo las pone el gateway con el reloj del sistema operativo, que se sincroniza por red |
| Bus de sensores | I2C, NXP UM10204 [16] | BME280 y LCD en el mismo bus |
| Formato de datos | JSON, RFC 8259 [42] | Telemetría, alertas y mensajes hacia la nube |
| Base de datos | SQL (SQLite) [32] | Almacenamiento local en el gateway |
| Demanda evaporativa | FAO-56 [8] | Ecuación de Tetens para la presión de saturación y el VPD |
| Modelado | UML 2.5.1 (OMG) [20] | Diagramas de [[07-Diagramas UML]] |
| Documentación | Guía de referencias IEEE [24] | Citas numeradas en toda la wiki |

## 2. Buenas prácticas de diseño de ingeniería

- Requisitos trazables. Cada requisito del enunciado se relaciona con una decisión de diseño ([[03-Restricciones de Diseño]]) y con una prueba ([[15-Configuración Experimental y Resultados]]).
- Diseño modular y por capas. El nodo, el gateway y la nube tienen responsabilidades separadas y se comunican por una interfaz definida (los temas MQTT).
- Degradación controlada. La falla de una capa no detiene a las anteriores.
- Integración incremental. Cada componente se validó antes de agregar el siguiente.
- Configuración separada del código. Las credenciales y los parámetros del gateway están en `.env`. En el nodo se compilan en el firmware, y el repositorio solo trae valores de ejemplo.
- Criterios de aceptación definidos antes de probar.
- Declaración explícita de limitaciones. Lo que no se validó se declara ([[16-Autoevaluación]]).

## 3. Estándares no aplicados que un despliegue real requeriría

| Estándar | Motivo |
|---|---|
| Configuración del nodo fuera del código | Hoy la red, el broker y las claves se compilan en el firmware |
| TLS en el tramo local (MQTT y HTTP del nodo) | En el prototipo la credencial del tablero y el tráfico MQTT local viajan sin cifrado de aplicación dentro de la WLAN |
| IEC 60529 (grado de protección IP) | La carcasa debería resistir polvo y agua a la intemperie |
| Trazabilidad metrológica de los sensores | Para que los datos tuvieran validez oficial |
| Gestión de identidades por usuario y registro de auditoría | Hoy hay un solo usuario en el tablero local y no queda registro de quién apagó la alarma |
