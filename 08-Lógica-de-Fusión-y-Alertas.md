Esta página explica cómo se combinan las señales de los sensores para calcular el riesgo y cómo ese resultado se convierte en alertas en sitio, en el tablero local, en la nube y en las notificaciones.

La lógica de fusión vive en el nodo y es la misma desde el Challenge #1: el sistema usa tres evaluaciones con escalas de tiempo y fundamentos distintos:

| Evaluación | Escala | Fundamento | Salida |
|---|---|---|---|
| Índice de riesgo por variación | Tiempo real | Variación ponderada respecto a una línea base | Semáforo fijo, `scoreRiesgo` y `riesgo` en el tablero |
| Déficit de presión de vapor (VPD) | Tiempo real | Físico: ecuación de Tetens (FAO-56) [8], [29] | Semáforo intermitente, `vpd` y `evaporacion` en el tablero |
| Índice de sequía por periodo | Semanas | Condiciones ponderadas sobre promedios semanales | Alerta de sequía de largo plazo |

La primera dice cuánto cambió la situación respecto a la referencia, la segunda qué tan fuerte es ahora la demanda evaporativa del aire y la tercera si las condiciones adversas persisten.

## 1. Índice de riesgo por variación

### 1.1 Fundamento

Las condiciones normales cambian según el sitio, la altitud y la temporada. Como el índice mide variaciones respecto a una línea base, el mismo firmware sirve en sitios distintos sin recompilar.

Sin línea base el estado es `SIN BASE` y el score es 0.

### 1.2 Variaciones

| Variable | Cálculo | Valor positivo significa |
|---|---|---|
| Nivel | distancia actual − distancia base | El agua se alejó del sensor: el nivel bajó |
| Temperatura | temperatura actual − temperatura base | El ambiente se calentó |
| Humedad | humedad base − humedad actual | El aire se secó |
| Luz | índice actual − índice base | Aumentó la radiación |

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
| Luz | 300 unidades de índice |

El umbral de nivel es de 1,0 cm para que el efecto se vea en el montaje de laboratorio, donde los cambios de nivel son pequeños (en el Challenge #1 era de 5 cm). En un tanque real este valor debe recalibrarse con la geometría del recipiente.

### 1.4 Ponderación

```
score = 0,4 · nivel + 0,2 · temperatura + 0,2 · humedad + 0,2 · luz
```

El nivel es el estado del recurso que se quiere proteger; temperatura, humedad y luz son presiones que aceleran la evaporación. Esa distinción entre estado y presión replica la estructura de dos ejes del Índice de Vulnerabilidad al Desabastecimiento Hídrico del IDEAM [6]. Los pesos suman 1, así que el score queda entre 0 y 1 y se lee como porcentaje.

### 1.5 Atajo de emergencia

Un promedio ponderado puede esconder una señal crítica. Si el nivel baja mucho con clima favorable, el score podría quedar bajo. Por eso un descenso de nivel de 1,0 cm o más respecto a la base fuerza el estado `ALTO`, sin importar el score.

Respecto al Challenge #2, el umbral subió de 0,8 cm a 1,0 cm. El análisis de resultados del Challenge #2 había mostrado que 0,8 cm era más fino que el error del sensor y podía disparar falsas alarmas; el nuevo valor coincide con la resolución del ultrasonido (1 cm).

La alarma física de nivel tiene histéresis: el LED rojo se enciende cuando el descenso llega a 1,0 cm y solo se apaga cuando el descenso vuelve a estar por debajo de 0,6 cm. Sin esa separación, un nivel que oscila alrededor del umbral haría parpadear la alarma.

### 1.6 Decisión de estado

```mermaid
flowchart TD
  A["evaluarRiesgo"] --> B{"Hay linea base"}
  B -->|no| C["estado SIN BASE, score 0"]
  B -->|si| D["delta nivel, temperatura, humedad, luz"]
  D --> E["Normalizar cada delta a 0..1 con su umbral"]
  E --> F["score = 0.4 nivel + 0.2 temp + 0.2 humedad + 0.2 luz"]
  F --> G{"Nivel bajo 1.0 cm o mas"}
  G -->|si| H["ALTO"]
  G -->|no| I{"score >= 0.6"}
  I -->|si| H
  I -->|no| J{"score >= 0.3"}
  J -->|si| K["MEDIO"]
  J -->|no| L["BAJO"]
```

| Estado | Condición | LED |
|---|---|---|
| BAJO | score < 0,3 | Verde fijo |
| MEDIO | 0,3 ≤ score < 0,6 | Amarillo fijo |
| ALTO | score ≥ 0,6 o descenso ≥ 1,0 cm | Rojo fijo (si la alarma está habilitada) |

## 2. Déficit de presión de vapor (VPD)

### 2.1 Fundamento

El VPD mide cuánta humedad le "falta" al aire para saturarse, es decir, cuánta agua puede llevarse. A diferencia de los otros umbrales, que son criterio del equipo, el VPD tiene respaldo en la literatura agrometeorológica.

### 2.2 Cálculo

```
es  = 0,6108 · exp(17,27 · T / (T + 237,3))      [kPa]  presión de saturación (Tetens, FAO-56 ec. 11)
ea  = es · HR / 100                              [kPa]  presión real de vapor
VPD = max(0, es − ea)                            [kPa]
```

Con el VPD se calcula una probabilidad de evaporación entre 0 y 100 %: `VPD / 2,5` en porcentaje (tope 100), más hasta 10 puntos según el índice de luz (`luz / 40 000`). Es un indicador, no una medición de tanque evaporímetro.

```mermaid
flowchart TD
  A["T y HR del BME280"] --> B["es = 0.6108 exp 17.27 T / T+237.3"]
  B --> C["ea = es * HR/100"]
  C --> D["VPD = max 0, es - ea"]
  D --> E["prob = VPD/2.5 en por ciento, tope 100"]
  E --> F["mas hasta 10 puntos por el indice de luz / 40000"]
  F --> G["Probabilidad 0 a 100"]
```

### 2.3 Umbrales y precedencia

| VPD | Interpretación | Señal |
|---|---|---|
| < 1,2 kPa | Demanda evaporativa normal | Manda el índice por variación |
| 1,2 a 2,5 kPa | Demanda alta | Amarillo intermitente |
| ≥ 2,5 kPa | Demanda muy alta | Rojo intermitente (si la alarma está habilitada) |

La señal intermitente del VPD tiene precedencia sobre la señal fija del índice por variación. Así una demanda evaporativa severa se nota aunque el nivel todavía no haya bajado.

```mermaid
flowchart TD
  A["actualizarLeds"] --> B{"Simulacion manual"}
  B -->|si| Z["No toca los LEDs"]
  B -->|no| C{"Simulacion automatica"}
  C -->|si| D["LED segun estadoAuto"]
  C -->|no| E{"VPD >= 2.5 kPa"}
  E -->|si| F["Rojo parpadea si la alarma esta habilitada"]
  E -->|no| G{"VPD >= 1.2 kPa"}
  G -->|si| H["Amarillo parpadea, rojo apagado"]
  G -->|no| I["Verde, amarillo o rojo fijos segun riesgo 0, 1 o 2"]
  F --> J["escribirLedRojo respeta alarmaRojaActiva"]
  D --> J
  I --> J
```

## 3. Índice de sequía por periodo

### 3.1 Formulación

Cada semana se acumulan promedios de nivel, temperatura, humedad, luz y presión mínima y máxima. Al cerrar la semana se calcula:

```
índice_semana = 0,4 · N + 0,2 · H + 0,2 · T + 0,1 · P + 0,1 · L
```

| Término | Condición (valores de `calcularScoreSemana`) | Peso |
|---|---|---|
| N | El nivel bajó: la distancia promedio aumentó más de **0,3 cm** respecto a la semana anterior | 40 % |
| H | Humedad promedio **< 30 %** | 20 % |
| T | Temperatura promedio **> 30 °C** | 20 % |
| P | Presión promedio **> 745 hPa** y variación semanal (máx. − mín.) **< 2 hPa** | 10 % |
| L | Índice de luz promedio **> 700** | 10 % |

Cada término vale 1 si la condición se cumple y 0 si no. Una semana se considera de alto riesgo si el índice es ≥ 0,6.

La presión alta y estable se asocia a sistemas anticiclónicos que inhiben la lluvia y prolongan el régimen seco. El umbral se ajustó a la altitud de la Sabana, donde la presión ronda los 750 hPa, lejos de los 1013 hPa del nivel del mar (en el Challenge #1 se midieron alrededor de 754 hPa). Por eso el umbral es 745 hPa.

### 3.2 Confirmación en varias semanas

Dos semanas seguidas con índice ≥ 0,6 activan `alertaSequiaLargoPlazo`. El tablero lo muestra en los campos `alertaLargoPlazo` y `semanasAltoRiesgo` de `/data`. Una semana mala no basta: exigir persistencia separa una variación momentánea de una condición sostenida. El historial de 4 semanas se ve en el menú del LCD (opción 3).

### 3.3 Simulación

En simulación manual (4 muestras) y automática (cada 4 s).

## 4. De la fusión a la alerta: quién se entera y por dónde

La decisión se toma una sola vez, en el nodo. Los demás canales la transportan; ninguno la recalcula.

| Canal | Qué muestra | Depende de |
|---|---|---|
| Semáforo LED y LCD | Estado BAJO / MEDIO / ALTO, VPD y variables | Solo del nodo |
| LED rojo (alarma física) | Riesgo alto, descenso de nivel o VPD ≥ 2,5 kPa | Solo del nodo |
| Tablero local | `scoreRiesgo`, `riesgo`, alertas e histórico | WLAN |
| Tema MQTT `aeris/<id>/alerta` | JSON con `riesgo`, `nivelRiesgo`, `score` y `alarmaNivel`, retenido | WLAN y broker |
| Telegram | Mensaje cuando hay alarma de nivel o el riesgo sube a medio o alto | Gateway e internet |
| Ubidots | `score_riesgo` y `alarma_nivel` del último agregado | Gateway e internet |

```mermaid
flowchart LR
  F["evaluarRiesgo en el nodo"] --> L["LED rojo y LCD"]
  F --> H["Tablero local"]
  F --> M["aeris/id/alerta"]
  M --> G["Gateway: tabla alertas"]
  G --> T["Telegram"]
  G --> U["Ubidots"]
```

El gateway no notifica cada mensaje de alerta: avisa cuando hay alarma de nivel o cuando el riesgo cambia a medio o alto. Así un riesgo que se mantiene no genera un mensaje cada vez.

La alarma física puede silenciarse desde el tablero local y desde la nube, pero solo mientras haya un evento activo, y se rearma sola al terminar ([[06-Diseño de Software]], sección 4.2). Silenciar la alarma no borra el dato: `scoreRiesgo` y `riesgo` siguen reportándose.

## 5. Parámetros de calibración

| Parámetro | Valor | Fundamento |
|---|---|---|
| Pesos del índice por variación | 0,4 / 0,2 / 0,2 / 0,2 | Analogía con el IVH del IDEAM [6] |
| Umbrales de normalización | 1,0 cm; 6 °C; 20 pts; 300 | Criterio del equipo, escala de laboratorio |
| Estados | 0,3 / 0,6 | Criterio del equipo (heredado del Challenge #1) |
| Atajo de emergencia | 1,0 cm | Resolución del sensor; escala de laboratorio |
| Histéresis de la alarma de nivel | Enciende en 1,0 cm, apaga por debajo de 0,6 cm | Evitar que la alarma oscile |
| VPD | 1,2 / 2,5 kPa | Literatura agrometeorológica [8] |
| Pesos del índice semanal | 0,4 / 0,2 / 0,2 / 0,1 / 0,1 | Criterio del equipo (heredado del Challenge #1) |
| Condiciones semanales | nivel +0,3 cm; HR < 30 %; T > 30 °C; P > 745 hPa y rango < 2 hPa; luz > 700 | Criterio del equipo; presión ajustada a la altitud de la Sabana |
| Umbral de semana en alto riesgo | 0,6 | Criterio del equipo |
| Semanas para alerta de largo plazo | 2 | Criterio de persistencia |
