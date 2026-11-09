Este modelo toma como base el de los challenges anteriores y se actualiza con lo que cambia al tener gateway, nube e inteligencia artificial.

## 1. Propuesta de valor

AERIS ayuda a las comunidades rurales y a las autoridades locales de Sabana Centro a anticiparse al desabastecimiento en sus propios puntos de almacenamiento. Junta en un mismo equipo la alerta inmediata en sitio, la consulta y el control desde cualquier lugar y una recomendación en lenguaje claro sobre qué hacer y con cuánta urgencia. Una estación convencional no ofrece esa combinación.

| Dimensión | Red institucional | AERIS Challenge #2 | AERIS Challenge #3 |
|---|---|---|---|
| Escala | Cuenca | Punto de almacenamiento | Punto de almacenamiento, con varios nodos por gateway |
| Latencia | Consolidación periódica | Segundos, dentro de la WLAN | Segundos en sitio y por Telegram; minutos en la nube |
| Consulta remota | Portal institucional | Solo en la WLAN de la zona | Desde cualquier lugar, con cuenta |
| Histórico | Oficial y extenso | 160 registros | Base de datos local sin límite práctico y nube |
| Anticipación | Boletines | Índice de riesgo | Índice de riesgo + horas estimadas a vacío |
| Apoyo a la decisión | Informes técnicos | Semáforo | Recomendación redactada por IA |
| Dependencia de infraestructura | Red de comunicaciones | WLAN local | WLAN e internet (la alerta en sitio no depende de ellas) |
| Validez oficial | Certificada | Indicativa | Indicativa |

## 2. Segmentos de clientes

| Segmento | Quiénes | Qué necesitan |
|---|---|---|
| Primario | Juntas de acción comunal y acueductos veredales de los municipios en riesgo [2] | Saber cuándo racionar su propio tanque y cuánto tiempo les queda |
| Secundario | Alcaldías y unidades municipales de gestión del riesgo | Ver varios puntos desde una oficina y activar protocolos con datos locales |
| Terciario | Distritos de riego y usuarios agroindustriales | Anticipar restricciones de suministro |

## 3. Lienzo del modelo de negocio

| Bloque | Contenido |
|---|---|
| Socios clave | Alcaldías (proveen la WLAN y la conexión a internet), CAR, UAEGRD de Cundinamarca, universidades, proveedor de la plataforma en la nube |
| Actividades clave | Ensamble, instalación, calibración de la línea base, configuración del gateway y del tablero, capacitación, mantenimiento |
| Recursos clave | Diseño abierto del nodo, firmware, software del gateway, conocimiento de calibración |
| Propuesta de valor | Alerta temprana local, tablero global y recomendación de IA a bajo costo |
| Relación con clientes | Capacitación inicial y soporte de mantenimiento |
| Canales | Alcaldías, convocatorias de gestión del riesgo, juntas de acción comunal |
| Segmentos | Ver sección 2 |
| Estructura de costos | Materiales, ensamble, instalación, capacitación, mantenimiento, plataforma en la nube y uso de la API del modelo |
| Fuentes de ingreso | Instalación y mantenimiento; contratos con alcaldías; suscripción opcional al servicio de nube e IA |

## 4. Estructura de costos

| Categoría | Naturaleza |
|---|---|
| Materiales del nodo | Variable por punto de medición (ver [[03-Restricciones de Diseño]]) |
| Gateway (Raspberry Pi) | Variable por zona: un gateway atiende varios nodos |
| Ensamble, calibración e instalación | Variable por unidad |
| Capacitación a operadores | Semivariable |
| Plataforma en la nube | Recurrente. Gratuita en el plan académico; un despliegue con varios nodos requiere un plan pago o una plataforma propia |
| API del modelo de lenguaje | Recurrente y baja: una consulta corta cada 5 minutos. Puede eliminarse con un modelo local |
| Conexión a internet del gateway | Recurrente |
| Mantenimiento | Recurrente |
| Desarrollo del firmware y del gateway | Fijo, no recurrente |

Respecto al Challenge #2, aparece un costo recurrente (nube, internet y API) que antes no existía. A cambio, el costo por punto adicional baja, porque el gateway, la cuenta y el tablero se comparten entre los nodos de una misma zona.

## 5. Modelo recomendado

Se mantiene el modelo de código abierto con servicio: el diseño, el firmware y el gateway se publican con licencia abierta y el ingreso viene de instalar, calibrar, capacitar y mantener. Se agregan dos niveles de servicio:

- Básico, sin costo recurrente: nodo con alerta en sitio y tablero local. Es el Challenge #2 y funciona sin internet.
- Completo: gateway, tablero global, notificaciones e IA. El costo recurrente lo asume la alcaldía o la junta que administra varios puntos.

## 6. Ventajas competitivas

- Cuesta mucho menos que una estación hidrometeorológica.
- Funciona por capas: una comunidad puede empezar con el nodo y agregar el gateway después.
- La alerta se entiende sin formación técnica: semáforo, porcentaje de riesgo y una recomendación de tres frases.
- Tolera fallas de conectividad: guarda y reenvía; la alerta en sitio no depende de la red.
- Permite controlar a distancia la alarma física, con protección contra silencios accidentales.
- Se apoya en la física de la demanda evaporativa (VPD) y toma las decisiones con métodos verificables.

## 7. Limitaciones y riesgos

- Datos indicativos, sin validez oficial.
- Dependencia de servicios de terceros (plataforma en la nube, proveedor del modelo, Telegram), con cuotas y condiciones que pueden cambiar. En este mismo proyecto el proveedor retiró el modelo que se usaba y hubo que cambiarlo.
- El gateway necesita energía e internet estables.
- Requiere capacitación para guardar bien la línea base y para entender que la recomendación es un apoyo y la decisión sigue siendo de la autoridad.
- La operación con varios nodos está diseñada pero no probada.
