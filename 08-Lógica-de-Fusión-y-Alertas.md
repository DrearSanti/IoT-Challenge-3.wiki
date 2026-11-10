Esta página explica cómo se combinan las señales de los sensores para calcular el riesgo y cómo ese resultado se convierte en alertas en sitio, en el tablero local, en la nube y en las notificaciones.

La lógica vive en el hilo de sensores del nodo ([[06-Diseño de Software]]) y se recalcula cada segundo. Tiene dos partes:

| Evaluación | Fundamento | Salida |
|---|---|---|
| Índice de riesgo por variación, con alarma de nivel | Variación ponderada respecto a una línea base | Semáforo, alarma física, `scoreRiesgo` y `riesgo` |
| Déficit de presión de vapor (VPD) y evaporación potencial | Físico: ecuación de Tetens (FAO-56) [8], [29] y radiación del panel | `vpd` y `evaporacion` en el LCD, el tablero, MQTT y la nube |

La primera dice cuánto cambió la situación respecto a la referencia. La segunda describe qué tan fuerte es ahora la demanda evaporativa del aire.

## 1. Índice de riesgo por variación

### 1.1 Fundamento

Las condiciones normales cambian según el sitio, la altitud y la temporada. Como el índice mide variaciones respecto a una línea base, el mismo firmware sirve en sitios distintos sin recompilar.

La línea base se toma sola con la primera lectura válida de distancia y se puede renovar desde el tablero o por MQTT. Mientras no hay línea base el estado es `SIN BASE`.

### 1.2 Variaciones

| Variable | Cálculo | Valor positivo significa |
|---|---|---|
| Nivel | distancia actual − distancia base | El agua se alejó del sensor: el nivel bajó |
| Temperatura | temperatura actual − temperatura base | El ambiente se calentó |
| Humedad | humedad base − humedad actual | El aire se secó |
| Radiación | irradiancia actual − irradiancia base | Aumentó la radiación solar |

### 1.3 Normalización

Las variaciones tienen unidades distintas. Cada una se divide por su umbral y se limita entre 0 y 1:

```
normalizado = limitar(variación / umbral, 0, 1)
```

| Variable | Umbral (vale 1) |
|---|---|
| Nivel | 1,0 cm |
| Temperatura | 6 °C |
| Humedad | 20 puntos porcentuales |
| Radiación | 300 W/m² |

El umbral de nivel es de 1,0 cm para que el efecto se vea en el montaje de laboratorio, donde los cambios de nivel son pequeños (en el Challenge #1 era de 5 cm). En un tanque real este valor debe recalibrarse con la geometría del recipiente. El umbral de radiación conserva el número 300 de las versiones anteriores, pero ahora está en W/m² porque la medida viene del panel solar.

### 1.4 Ponderación

```
score = 0,4 · nivel + 0,2 · temperatura + 0,2 · humedad + 0,2 · radiación
```

El nivel es el estado del recurso que se quiere proteger; temperatura, humedad y radiación son presiones que aceleran la evaporación. Esa distinción entre estado y presión replica la estructura de dos ejes del Índice de Vulnerabilidad al Desabastecimiento Hídrico del IDEAM [6]. Los pesos suman 1, así que el score queda entre 0 y 1 y se reporta como porcentaje.

El score solo se recalcula cuando la distancia es válida. Si el ultrasonido da −1, el score y el estado se quedan con el último valor calculado.

### 1.5 Alarma de nivel con histéresis

Un promedio ponderado puede esconder una señal crítica: si el nivel baja mucho con clima favorable, el score podría quedar bajo. Por eso el nodo lleva una alarma de nivel aparte. Se enciende cuando el descenso respecto a la base llega a 1,0 cm y solo se apaga cuando vuelve a estar por debajo de 0,6 cm. Mientras está encendida, el estado es `ALTO` sin importar el score. Sin esa separación entre 1,0 y 0,6 cm, un nivel que oscila alrededor del umbral haría parpadear la alarma.

Respecto al Challenge #2, el umbral subió de 0,8 cm a 1,0 cm. El análisis de resultados del Challenge #2 había mostrado que 0,8 cm era más fino que el error del sensor y podía disparar falsas alarmas; el nuevo valor coincide con la resolución del ultrasonido (1 cm).

### 1.6 Decisión de estado

```mermaid
flowchart TD
  A["Hilo de sensores, cada 1 s"] --> B{"Hay linea base y distancia valida"}
  B -->|no hay base| C["estado SIN BASE"]
  B -->|distancia invalida| K["se conserva el ultimo estado"]
  B -->|si| D["delta nivel, temperatura, humedad, radiacion"]
  D --> E["Normalizar cada delta a 0..1 con su umbral"]
  E --> F["score = 0.4 nivel + 0.2 temp + 0.2 humedad + 0.2 radiacion"]
  F --> G{"Alarma de nivel: enciende en 1.0 cm, apaga bajo 0.6 cm"}
  G -->|encendida| H["ALTO"]
  G -->|apagada| I{"score >= 0.6"}
  I -->|si| H
  I -->|no| J{"score >= 0.3"}
  J -->|si| M["MEDIO"]
  J -->|no| L["BAJO"]
```

| Estado | Condición | LED |
|---|---|---|
| SIN BASE | Todavía no hay línea base | Verde |
| BAJO | score < 0,3 | Verde |
| MEDIO | 0,3 ≤ score < 0,6 | Amarillo |
| ALTO | score ≥ 0,6 o alarma de nivel | Rojo, si la alarma no está silenciada |

## 2. VPD y evaporación potencial

### 2.1 Fundamento

El VPD mide cuánta humedad le "falta" al aire para saturarse, es decir, cuánta agua puede llevarse. A diferencia de los umbrales del índice, que son criterio del equipo, el VPD tiene respaldo en la literatura agrometeorológica.

### 2.2 Cálculo

```
es  = 0,6108 · exp(17,27 · T / (T + 237,3))      [kPa]  presión de saturación (Tetens, FAO-56 ec. 11)
VPD = es · (1 − HR / 100)                        [kPa]  equivale a es − ea
```

Con el VPD y la irradiancia del panel se calcula un índice de evaporación potencial entre 0 y 100:

```
evaporacion = 100 · (0,6 · limitar(VPD / 3, 0, 1) + 0,4 · limitar(irradiancia / 1000, 0, 1))
```

Aire seco y sol fuerte llevan el índice hacia 100. Los pesos 0,6 y 0,4 y las escalas de 3 kPa y 1000 W/m² son criterio del equipo. Es un indicador, no una medición de tanque evaporímetro.

### 2.3 Cómo se usa

El VPD y la evaporación se muestran en el LCD y en el tablero local, viajan en la telemetría y suben a la nube, pero en esta versión no cambian el semáforo ni el score. En el Challenge #2 un VPD alto hacía parpadear el semáforo; esa señal no está en el firmware actual. Como referencia para leer el valor:

| VPD | Interpretación |
|---|---|
| < 1,2 kPa | Demanda evaporativa normal |
| 1,2 a 2,5 kPa | Demanda alta |
| ≥ 2,5 kPa | Demanda muy alta |

## 3. Índice de sequía por periodo

El índice semanal de los Challenges #1 y #2 (cinco condiciones sobre promedios semanales y alerta tras dos semanas seguidas de alto riesgo) no está en esta versión del firmware. Queda en [[18-Conclusiones y Trabajo Futuro]] como trabajo futuro, esta vez calculado en el gateway, que ya guarda el histórico en SQLite.

## 4. De la fusión a la alerta: quién se entera y por dónde

La decisión se toma una sola vez, en el nodo. Los demás canales la transportan; ninguno la recalcula.

| Canal | Qué muestra | Depende de |
|---|---|---|
| Semáforo LED y LCD | Estado BAJO / MEDIO / ALTO, score y variables | Solo del nodo |
| LED rojo (alarma física) | Riesgo alto, que incluye la alarma de nivel | Solo del nodo |
| Tablero local | `scoreRiesgo`, `riesgo` y variables | WLAN |
| Tema MQTT `aeris/<id>/alerta` | JSON con `riesgo`, `nivelRiesgo`, `score`, `alarmaNivel`, `alarmaRoja` y `distancia`, retenido | WLAN y broker |
| Telegram | Mensaje cuando llega una alerta con alarma de nivel o el riesgo sube a medio o alto | Gateway e internet |
| Ubidots | `score_riesgo` y `alarma_nivel` del último agregado | Gateway e internet |

```mermaid
flowchart LR
  F["Fusion en el hilo de sensores"] --> L["LED rojo y LCD"]
  F --> H["Tablero local"]
  F --> M["aeris/id/alerta"]
  M --> G["Gateway: tabla alertas"]
  G --> T["Telegram"]
  G --> U["Ubidots"]
```

El nodo publica una alerta cuando cambia el nivel de riesgo, la alarma de nivel o el permiso de la alarma. El gateway avisa por Telegram con cada alerta que traiga la alarma de nivel encendida, y con las que traen un cambio de riesgo a medio o alto. En las pruebas esto produjo avisos repetidos ([[17-Problemas y Soluciones]], sección 3.6).

La alarma física puede silenciarse desde el tablero local y desde la nube, pero solo mientras haya un evento activo, y se rearma sola al terminar ([[06-Diseño de Software]], sección 4.3). Silenciar la alarma no borra el dato: `scoreRiesgo` y `riesgo` siguen reportándose.

## 5. Parámetros de calibración

| Parámetro | Valor | Fundamento |
|---|---|---|
| Pesos del índice por variación | 0,4 / 0,2 / 0,2 / 0,2 | Analogía con el IVH del IDEAM [6] |
| Umbrales de normalización | 1,0 cm; 6 °C; 20 pts; 300 W/m² | Criterio del equipo, escala de laboratorio |
| Estados | 0,3 / 0,6 | Criterio del equipo (heredado del Challenge #1) |
| Alarma de nivel | Enciende en 1,0 cm, apaga por debajo de 0,6 cm | Resolución del sensor; evitar que la alarma oscile |
| Evaporación potencial | 0,6 · VPD/3 + 0,4 · irradiancia/1000 | Criterio del equipo |
| VPD de referencia | 1,2 / 2,5 kPa | Literatura agrometeorológica [8] |
| Calibración del panel | 800 cuentas de A0 = 1000 W/m² | Valor de partida del firmware ([[05-Diseño de Hardware]]) |
