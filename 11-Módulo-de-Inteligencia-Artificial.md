Esta página describe el módulo de Inteligencia Artificial: qué problema resuelve, cómo está construido, por qué tiene dos capas y qué limitaciones tiene.

## 1. Requisito y enfoque

El enunciado pide un módulo de IA que use los datos del ecosistema para generar funciones de predicción, detección de anomalías o recomendación, y recomienda explorar APIs de modelos generativos siempre que su uso sea pertinente y se justifique.

AERIS implementa las tres funciones, repartidas en dos capas con papeles distintos:

| Capa | Técnica | Función | Papel |
|---|---|---|---|
| 1. Estadística | Regresión lineal por mínimos cuadrados y análisis de residuos | Predicción y detección de anomalías | Decide |
| 2. Generativa | Modelo de lenguaje por API | Recomendación en lenguaje natural | Explica |

El módulo corre en el gateway, en su propio hilo, cada 300 s, sobre una ventana de las últimas 3 horas. Necesita al menos 10 lecturas válidas.

```mermaid
flowchart LR
    L[("lecturas válidas\ny no anómalas")] --> R["Recta distancia(t)\ncon la historia"]
    R --> Z["Residuo de cada\nlectura nueva"]
    Z --> A{"|z| > 3"}
    A -->|sí| M["Marcar anómala"]
    A -->|no| K["Lectura normal"]
    M --> P["Regresión sin anómalas"]
    K --> P
    P --> T["Tasa en cm/h\ny horas a vacío"]
    T --> G["LLM: recomendación\nen 3 frases"]
    G --> S[("tabla ia")]
    G --> U["Ubidots: aeris-ia"]
    G --> N["Telegram"]
```

## 2. Capa 1: predicción

### 2.1 Qué predice

En cuántas horas se vacía el tanque si el nivel sigue bajando al ritmo actual.

### 2.2 Cómo

El sensor mide la distancia hasta el agua, así que una distancia que crece significa que el nivel baja. Se ajusta una recta a los puntos (tiempo, distancia) de la ventana:

```
distancia(t) = m · t + b
```

La pendiente `m`, en cm/h, es la tasa de descenso. Con ella:

```
horas_a_vacio = (distancia_vacio − distancia_actual) / m        solo si m > 0,01 cm/h
```

`distancia_vacio` es la distancia entre el sensor y el fondo (parámetro `DISTANCIA_VACIO_CM`). Si la pendiente es cero o negativa, el nivel está estable o subiendo y no hay predicción de vaciado.

### 2.3 Por qué una regresión lineal

- Es explicable. A una autoridad se le puede decir "baja 2 cm por hora y quedan 30 cm".
- Funciona con pocos datos. Diez lecturas bastan; un modelo de series de tiempo o una red neuronal necesitarían semanas de histórico que el reto no da.
- Corre en una Raspberry Pi sin librerías pesadas: se implementó con el módulo `statistics` de Python.
- En una ventana corta, el descenso de un tanque es aproximadamente lineal. Para horizontes largos no lo es, y se declara como limitación.

## 3. Capa 1: detección de anomalías

### 3.1 Qué detecta

Lecturas de nivel que no encajan con la tendencia reciente: un salto brusco por una fuga o una extracción grande, o un eco falso del sensor.

### 3.2 Cómo

1. Se ajusta la recta solo con la historia, es decir, con las lecturas anteriores al ciclo actual.
2. Para cada lectura nueva se calcula el residuo: la diferencia entre lo medido y lo que la recta esperaba.
3. El residuo se divide por la desviación estándar de los residuos de la historia. El resultado es `z`.
4. Si `|z| > 3`, la lectura es anómala.

```
z = (distancia_medida − distancia_esperada) / max(desviación_de_residuos, 0,5 cm)
```

### 3.3 Decisiones de diseño y su razón

| Decisión | Razón |
|---|---|
| Comparar contra la recta y no contra el promedio | Un nivel que baja de forma constante se aleja del promedio sin que haya nada raro. Quitar la tendencia evita esos falsos positivos |
| La lectura evaluada no participa en su propio ajuste | Si un pico entra en la recta, la tuerce hacia él y se disimula a sí mismo |
| Evaluar todas las lecturas nuevas, no solo la última | Un pico que ocurre entre dos ciclos no se escapa |
| Piso de 0,5 cm en la desviación | Cuando el nivel está casi quieto, la desviación tiende a cero y cualquier variación mínima daría un `z` enorme. El piso es cercano a la resolución del sensor |
| Marcar la anómala en la base y excluirla después | Un pico que se queda en la historia contamina la tasa y las predicciones siguientes. La lectura no se borra: queda con `anomala = 1` |
| Umbral de 3 | Criterio usual: bajo una distribución normal, menos del 0,3 % de los valores caen fuera de 3 desviaciones [40] |

Los tres parámetros (`IA_UMBRAL_Z`, `IA_SD_MIN_CM`, `IA_VENTANA_S`) se configuran en `.env`.

## 4. Capa 2: recomendación

### 4.1 Qué hace

Recibe los resultados de la capa 1 y redacta una sola recomendación operativa de máximo tres frases, en español, con un nivel de urgencia (bajo, medio o alto).

### 4.2 Modelo y proveedor

| Elemento | Valor |
|---|---|
| Modelo | GPT-OSS 20B, modelo de pesos abiertos de OpenAI [35] |
| Proveedor | API de Groq [36] |
| Alternativas soportadas en el código | Gemini por API, un modelo local con Ollama, o ninguna (`IA_MODO`) |

Se usa una API y no un modelo local porque un modelo de ese tamaño no corre con fluidez en una Raspberry Pi. El soporte para Ollama queda para un despliegue sin internet, con un modelo más pequeño.

### 4.3 La instrucción

La instrucción le da al modelo, en este orden: el hecho principal ya interpretado, su papel (asistente de gestión del agua para autoridades de Sabana Centro durante El Niño), el formato de la respuesta, los datos en JSON y el significado de cada campo.

El hecho principal lo calcula el código:

| Tasa | Hecho principal que recibe el modelo |
|---|---|
| Mayor de 0,5 cm/h | "el nivel del agua está BAJANDO a X cm/h" |
| Menor de −0,5 cm/h | "el nivel del agua está SUBIENDO a X cm/h (no hay pérdida)" |
| Entre los dos | "el nivel del agua está estable" |

Esto corrige un error observado en las pruebas: al recibir solo el número, el modelo interpretó una tasa negativa como pérdida de agua, cuando significaba lo contrario. Entregarle la tendencia resuelta en palabras eliminó la ambigüedad ([[17-Problemas y Soluciones]]).

### 4.4 Ejemplo

Ciclo real del 9 de noviembre de 2026 a las 12:00:19, tomado del registro del servicio (Figura 12 en [[15-Configuración Experimental y Resultados]]):

```
IA: {'tasa_cm_h': -74.795, 'horas_a_vacio': None, 'residuo_z': 1.36, 'anomalia': 0, 'n_anomalas': 0,
     'n_lecturas': 47, 'distancia': 82.93, 'temperatura': 23.21, 'humedad': 45.82, 'presion': 757.56,
     'lux': 0.0, 'evaporacion': 61.7, 'score': 0.0}
| El nivel del agua está subiendo a 74.8 cm/h (sin pérdidas). Se recomienda inspeccionar de inmediato
  el sistema de drenaje y activar alarmas de nivel para evitar sobrellenado. Urgencia: **alto**.
```

La distancia disminuía, así que la tasa salió negativa: el agua estaba subiendo. El código le entregó al modelo esa tendencia ya resuelta y la recomendación habla de sobrellenado, no de pérdida. No hubo predicción de vaciado (`horas_a_vacio` vacío) ni anomalía (`z` = 1,36, por debajo de 3).

El mismo registro muestra la línea `NOTIFICACION` con el texto que se envió a Telegram.

## 5. Por qué dos capas

| Pregunta | Quién responde | Por qué |
|---|---|---|
| ¿A qué ritmo baja el nivel? | Regresión | Es un cálculo; debe dar siempre lo mismo con los mismos datos |
| ¿Esta lectura es anómala? | Residuos | Debe poder auditarse: se puede mostrar el `z` y el umbral |
| ¿Se activa la alarma? | Reglas de fusión en el nodo | Es una decisión de seguridad; no puede depender de internet ni de un modelo |
| ¿Qué le digo a la autoridad? | Modelo generativo | Convertir números en una frase clara es lo que estos modelos hacen bien |

Un modelo de lenguaje puede equivocarse con los números y no da la misma respuesta dos veces. Por eso no decide nada: no activa alarmas, no marca anomalías y no calcula la predicción. Si la API falla o no hay internet, el sistema se queda sin la frase, pero la alerta sigue: la predicción y la anomalía se guardan y se suben igual.

Con esto respondemos a lo que pide el enunciado sobre un uso pertinente y justificado: la IA generativa redacta, y queda fuera de las partes donde un error tendría consecuencias.

## 6. Salidas del módulo

| Destino | Qué recibe |
|---|---|
| Tabla `ia` de SQLite | Tasa, horas a vacío, `z`, anomalía y texto de la recomendación |
| Tabla `lecturas` | Las lecturas anómalas quedan marcadas |
| Ubidots, dispositivo `aeris-ia` | `tasa_descenso_cm_h`, `horas_a_vacio`, `anomalia`, `residuo_z` y `recomendacion_ia` (el texto viaja en el contexto de la variable) |
| Telegram | La recomendación, si hay anomalía o el vaciado se estima en menos de 24 horas |

Para la demostración existe `IA_NOTIFICAR_SIEMPRE=1`, que envía la recomendación en cada ciclo. En operación normal va en 0, para que la autoridad reciba mensajes solo cuando hay algo que atender.

## 7. Limitaciones

- La predicción supone que el ritmo de descenso se mantiene. No anticipa cambios de consumo ni de clima.
- No se validó contra un vaciado real de varias horas; se probó con cambios de nivel de laboratorio y con el simulador.
- El detector solo analiza el nivel. Una anomalía en la temperatura o en la humedad no se detecta.
- El modelo generativo depende de internet y de un servicio de terceros con cuota.
- Al proveedor del modelo se le envían variables ambientales y resultados numéricos. No se envían credenciales ni datos personales.
- El texto de la recomendación no se evalúa de forma automática; la autoridad debe leerlo junto con los números.
