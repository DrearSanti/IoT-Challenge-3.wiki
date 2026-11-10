Esta página registra los problemas encontrados durante el desarrollo, su causa y cómo se resolvieron. Están agrupados por la parte del sistema donde aparecieron.

## 1. Problemas del firmware

Los problemas 1.1 a 1.7 aparecieron mientras se trabajaba sobre el firmware basado en interrupciones. Al final el firmware se escribió desde cero con hilos de FreeRTOS ([[06-Diseño de Software]]); esa versión ya no tiene botones, EEPROM ni sensor de luz por frecuencia, así que 1.3, 1.4 y 1.5 dejaron de aplicar.

### 1.1 El `loop()` pasaba casi todo el tiempo esperando a la radio

**Síntoma.** El nodo respondía con lentitud.

**Causa.** La red se atendía cada 2 ms. En el UNO R4 WiFi la radio es un ESP32-S3 al que el microcontrolador le habla por un puerto serie, y cada consulta como `WiFi.status()` o `server.available()` tarda milisegundos.

**Solución.** La red se atiende cada 20 ms y `WiFi.status()` se consulta como máximo cada 500 ms.

**Lección.** Una llamada que parece instantánea puede implicar un intercambio de mensajes con otro procesador.

### 1.2 Con la Raspberry Pi apagada se congelaba el LCD

**Síntoma.** Si el broker no estaba disponible, el nodo se quedaba pegado a intervalos regulares.

**Causa.** Cada intento de conexión MQTT bloquea el `loop()` hasta que vence el tiempo de espera, y los intentos eran seguidos.

**Solución.** En la versión con interrupciones: reintento con espera progresiva de 15, 30, 60 y 120 s. En la versión entregada el intento de conexión bloquea solo el hilo de red: los sensores, los LEDs y el LCD siguen funcionando, y el reintento es cada 10 s.

### 1.3 El nodo olvidaba el broker al reiniciarse

**Síntoma.** Después de un reinicio había que configurar de nuevo la dirección del broker.

**Causa.** Un error en el CRC con el que se valida la configuración MQTT guardada en EEPROM.

**Solución.** Se corrigió el CRC y se definió un broker por defecto.

### 1.4 Lecturas ruidosas del sensor de luz

**Síntoma.** El índice de luz variaba mucho y fallaba con poca luz.

**Causa.** La forma de medir la frecuencia dentro de la ISR.

**Solución.** La interrupción se dispara solo con `FALLING`, sin `digitalRead()`, y promedia 8 periodos.

### 1.5 Conflicto entre un pulsador y el sensor de luz

**Causa.** En el RA4M1, D11 y D6 comparten el canal de interrupción externa.

**Solución.** Los botones pasaron a leerse por sondeo.

### 1.6 Un toque accidental dejaba muda la alarma

**Síntoma.** Si alguien presionaba «Apagar alarma» sin que hubiera alarma, el siguiente evento real no encendía el LED rojo.

**Causa.** `alarmoff` desactivaba el permiso de la alarma sin condiciones.

**Solución.** `alarmoff` solo actúa si hay un evento activo, y la alarma se rearma sola cuando el evento termina.

### 1.7 No se sabía la IP del nodo en una red nueva

**Síntoma.** En cada red el nodo recibía otra IP y había que buscarla en el Monitor Serie.

**Solución.** Se agregó al LCD una pantalla de red con la IP y el estado de MQTT.

## 2. Problemas de sensado

### 2.1 Ultrasonido y sensor de luz en −1

**Síntoma.** En la sesión del 5 de noviembre los dos sensores reportaron lectura inválida.

**Causa.** No se confirmó. Como fallaron dos sensores al mismo tiempo, la hipótesis es una conexión compartida suelta en la protoboard (GND o 5 V).

**Solución.** Se revisó el cableado. El 9 de noviembre el ultrasonido volvió a leer (279 cm y 127 cm).

El sistema se comportó como estaba diseñado: las lecturas inválidas no entraron al score ni a los agregados.

### 2.2 Índice de luz fuera de escala

**Síntoma.** El LCD mostró un índice de luz de 64 516, cuando la fusión espera variaciones del orden de 300.

**Causa probable.** Los LEDs blancos del módulo TCS230 quedan encendidos dentro de la carcasa e iluminan el propio sensor.

**Solución.** En la versión entregada del nodo la radiación se mide con un panel solar en A0 ([[05-Diseño de Hardware]]).

## 3. Problemas del gateway

### 3.1 La red de la universidad no dejaba pasar los datos

**Síntoma.** El nodo se conectaba al Wi-Fi pero no llegaba nada al broker.

**Causa.** La red institucional aísla a los clientes entre sí.

**Solución.** Usar un punto de acceso propio (un teléfono en 2,4 GHz, en modo de máxima compatibilidad), con el nodo, la Pi y el computador en esa red.

Para diagnosticar la conexión, el nodo imprime en el Monitor Serie el código de error de MQTT. `MQTT error 5` significa que el usuario o la clave no coinciden con los de Mosquitto; `MQTT error -2`, que la IP del broker está mal o que la Pi y el Arduino están en redes distintas (`gateway/RASPBERRY_SETUP.md`).

### 3.1.1 La Raspberry Pi no se conectaba a otro punto de acceso

**Síntoma.** Al intentar configurar la Raspberry Pi con otro punto de acceso, no quedaba conectada.

**Primera hipótesis.** Se pensó que la microSD estaba mal configurada y se compró una nueva para empezar de cero.

**Causa.** La microSD no era el problema: el teléfono que hacía de punto de acceso no tenía los datos móviles funcionando, así que esa red no daba conexión.

**Solución.** Se volvió a la red con la que el equipo había trabajado. El punto de acceso se configuró con el mismo nombre (SSID) y la misma clave de la red doméstica de Santiago Pulido, y la Raspberry Pi se conectó sola. En la versión entregada la red también está compilada en el firmware del nodo, así que cada cambio de red obliga a recompilarlo.

**Lección.** Antes de reconfigurar un equipo, comprobar que la red tenga salida a internet.

### 3.1.2 Escritura fallida de la microSD

**Síntoma.** Una escritura de la imagen del sistema en la microSD falló en Raspberry Pi Imager, y con la segunda imagen la contraseña configurada no coincidía.

**Solución.** Se reformateó la tarjeta en FAT32 y se volvió a grabar la imagen.

### 3.2 La IP de la Pi cambia

**Síntoma.** Según el orden de conexión al punto de acceso, la Pi recibía otra IP (por ejemplo, pasó de terminar en `.4` a terminar en `.2`) y el nodo publicaba a una dirección equivocada.

**Solución.** En la versión intermedia, la ruta `/mqtt?h=IP&p=1883` del nodo cambiaba el broker desde el navegador. En la versión entregada la IP del broker se compila en el firmware (`MQTT_BROKER`), así que un cambio de IP obliga a recompilar.

### 3.3 Límite de variables y de datos de la plataforma

**Síntoma.** Las variables de sensores más las de IA superaban el máximo por dispositivo, y el envío frecuente agotaría la cuota diaria.

**Solución.** Dos dispositivos (`aeris` y `aeris-ia`), envío cada 300 s y reenvío con pausa de 20 s.

### 3.3.1 Dos gateways se desconectaban entre sí

**Síntoma.** Con dos instancias del gateway corriendo al mismo tiempo, las dos se desconectaban de Mosquitto una y otra vez. En el registro del 5 de noviembre la conexión se repite cada 2 s (Figura 13 de [[15-Configuración Experimental y Resultados]]).

**Causa.** El cliente local de `gateway.py` siempre se conecta con el mismo identificador (`aeris-gateway`). MQTT no admite dos sesiones con el mismo identificador: cuando entra una, el broker cierra la otra, y cada reconexión vuelve a tumbar a la contraria.

**Solución.** Dejar una sola instancia: el servicio `systemd`, sin lanzar `gateway.py` a mano al mismo tiempo.

### 3.4 Riesgo de perder datos sin internet

**Riesgo.** Si la publicación a la nube falla y el dato solo estaba en memoria, se pierde.

**Solución.** *Store-and-forward*: el agregado se guarda antes de enviarse y solo se marca como enviado con el PUBACK.

### 3.5 Bucle entre la nube y el nodo con el switch de alarma

**Riesgo.** El cambio del switch llega al nodo, el nodo reporta su nuevo estado, el gateway lo sube y la nube vuelve a notificar el cambio.

**Solución.** El gateway recuerda el estado del nodo y el de la nube, y solo envía un comando o una actualización cuando difieren.

### 3.6 Avisos repetidos en Telegram

**Síntoma.** En las pruebas el chat recibió el mismo aviso («riesgo ALTO, score 100,0 %, alarma de nivel: SI») seis veces a las 9:27 p. m. y otra vez a las 9:28 y a las 9:31 (Figura 9 de [[12-Plataforma en la Nube y Notificaciones]]).

**Causa.** El gateway avisa con cada mensaje de alerta que traiga la alarma de nivel encendida, no solo cuando cambia. Así, cualquier alerta repetida se convierte en un aviso repetido. El nodo publica una alerta cada vez que cambia el riesgo, la alarma de nivel o el permiso de la alarma. No se registró qué generó las alertas seguidas en esa prueba.

**Solución propuesta.** Avisar por la alarma de nivel solo cuando pasa de apagada a encendida, igual que ya se hace con el riesgo.

### 3.7 Batería del nodo

En las pruebas el nodo se alimentó con una batería externa por USB-C. No se registró la intervención que se le hizo, su capacidad ni si tuvo relación con las lecturas en −1 del 5 de noviembre.

## 4. Problemas del módulo de IA

### 4.1 Falsos positivos con el z-score simple

**Síntoma.** El primer detector, un z-score respecto al promedio, marcaba como anómalas lecturas normales.

**Causa.** Comparar contra el promedio castiga la tendencia de un nivel que baja, y una desviación cercana a cero, cuando el nivel está quieto, infla el `z`.

**Solución.** Anomalía por residuos respecto a una recta, con un piso de 0,5 cm en la desviación.

### 4.2 Un pico contaminaba las predicciones siguientes

**Causa.** La lectura anómala seguía en la ventana y torcía la recta en los ciclos posteriores.

**Solución.** Las anómalas se marcan en la base y se excluyen de la historia.

### 4.3 El modelo confundió subir con bajar

**Síntoma.** Con el nivel subiendo, la recomendación hablaba de pérdida de agua (Figura 15 de [[15-Configuración Experimental y Resultados]]).

**Causa.** El modelo interpretó el signo de la tasa por su cuenta.

**Solución.** El código resuelve la tendencia y se la entrega en palabras como hecho principal, con la instrucción de no reinterpretar el signo.

**Lección.** Si el sentido de la respuesta depende de un número, el código debe interpretarlo antes de pasárselo al modelo.

### 4.4 El proveedor retiró el modelo

**Síntoma.** Las consultas al modelo empezaron a responder con error 404.

**Causa.** Groq retiró el modelo Llama 3.1 8B que se usaba.

**Solución.** Se cambió a GPT-OSS 20B. El nombre del modelo está en `.env`, así que el cambio no tocó el código. Además se agregó soporte para Gemini como alternativa.

**Lección.** Un servicio externo debe poder cambiarse por configuración.

## 5. Problemas de planificación y documentación

### 5.1 La nube quedó para el final

Se priorizó el gateway, la IA y las notificaciones, y la plataforma en la nube fue lo último en configurarse. Se reconoce en [[16-Autoevaluación]].

### 5.2 Documentación desactualizada frente al código

Al cambiar el modelo y los umbrales, varias partes de la documentación y de los comentarios seguían diciendo "Llama" y "0,8 cm". Se revisaron contra el código antes de la entrega.

## 6. Síntesis

| Problema | Tipo | Estado |
|---|---|---|
| `loop()` esperando a la radio | Firmware | Resuelto |
| Congelamiento sin broker | Firmware | Resuelto |
| Broker olvidado al reiniciar | Firmware | Resuelto |
| Ruido en el sensor de luz | Firmware | Resuelto |
| Conflicto de interrupciones D11 y D6 | Firmware | Resuelto |
| Silencio accidental de la alarma | Firmware | Resuelto |
| Sensores en −1 | Hardware | El ultrasonido volvió a leer; causa sin confirmar |
| Dos gateways corriendo a la vez | Gateway | Resuelto |
| Escritura fallida de la microSD | Entorno | Resuelto |
| Índice de luz fuera de escala | Hardware | Resuelto: se cambió el TCS230 por un panel solar |
| Avisos repetidos en Telegram | Gateway | Causa identificada; corrección propuesta, sin aplicar |
| La Pi no se conectaba a otro punto de acceso | Entorno | Resuelto |
| Batería del nodo | Hardware | Sin registro |
| Aislamiento de clientes en la red | Entorno | Resuelto |
| Cuota de la plataforma | Gateway | Resuelto |
| Pérdida de datos sin internet | Gateway | Resuelto |
| Falsos positivos de anomalía | IA | Resuelto |
| Interpretación del signo por el modelo | IA | Resuelto |
| Retiro del modelo por el proveedor | IA | Resuelto |
