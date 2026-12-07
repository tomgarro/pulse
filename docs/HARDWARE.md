# Hardware

## Materiales

| Pieza | Qué es | Estado |
|---|---|---|
| Placa | ESP32-C3 Super Mini | la tiene |
| LEDs | tira WS2812 de 60/m (la misma del Initiative Tracker 2.0): quedan 48. **36 en una matriz 6 × 6** (frente de ~100 mm, LEDs cada 16,7 mm, filas en zigzag) + **12 en un anillo en la base** | la tiene |
| Micrófono | INMP441, digital I2S | lo tiene |
| Amplificador | módulo MAX98357A (I2S, clase D, mono) | a conseguir |
| Parlante | 4 Ω. **Falta:** la potencia en W (suele venir impresa atrás) | lo tiene |
| Encoder | KY-040 con botón (girar = volumen/modo, mantener apretado = hablarle al asistente) | lo tiene |
| Energía | celdas de litio + TP4056 + step up MT3608 a 5,0 V (como el tracker). **Falta:** qué celdas | a confirmar |
| Varios | 330 Ω (datos, uno por tira), capacitor ≥ 470 µF (5V–GND de los LEDs), capacitor de 100–220 µF en la entrada del MAX98357A, cable más grueso para 5V/GND | |
| Difusor | impresiones 3D en filamento translúcido delante de los LEDs | a diseñar |

La OLED de 0,96" **se saca** (ver `DECISIONES.md`): el estado se muestra en la matriz y el anillo.

## Pines (propuestos, sin probar)

| GPIO | Para qué | Nota |
|---|---|---|
| 4 | datos de la matriz 6 × 6 (con 330 Ω) | el mismo que anduvo en el tracker |
| 3 | datos del anillo de la base (con 330 Ω) | el mismo que anduvo en el tracker |
| 5 | BCLK del audio: SCK del INMP441 **y** BCLK del MAX98357A | reloj compartido |
| 6 | WS/LRC del audio: WS del INMP441 **y** LRC del MAX98357A | reloj compartido |
| 7 | SD del INMP441 (entra el sonido) | |
| 10 | DIN del MAX98357A (sale el sonido) | |
| 0 / 1 | CLK / DT del encoder | |
| 20 | botón (SW) del encoder, con pull-up interno | |
| 21 | libre | es el TX del arranque: no conectarle el parlante ni el encoder |

- El C3 tiene **un solo bus de audio (I2S)**. Micrófono y amplificador lo comparten en modo *full duplex*: mismos BCLK y WS, un cable de datos para cada uno. Por eso los dos van a la misma frecuencia (16 kHz, la que usa el reconocimiento de voz).
- El pin L/R del INMP441 va a GND (canal izquierdo).
- Los dos módulos andan con lógica de 3,3 V: no hace falta adaptador.
- No usar GPIO2, GPIO8 ni GPIO9 (pines de arranque; el 8 es el LED de la placa y el 9 el botón BOOT).

## Consumo (estimado)

Cada LED WS2812 consume hasta **~60 mA en blanco a pleno**. Cuenta rápida:

`corriente ≈ cantidad de LEDs × 60 mA × brillo × parte encendida`

- Máximo teórico de los 48 LEDs: 2,9 A. **No se usa nunca:** el firmware limita la tira a ~1 A en 5 V, porque el MT3608 no aguanta mucho más sostenido.
- Uso normal (brillo 35 %, ~40 % encendido): ~0,4 A de LEDs + ~0,1 A del ESP32 = **~0,5 A en 5 V**, que son ~0,8 A de la batería.
- Amplificador: se alimenta **directo de la batería**, no del MT3608 (ver Cableado). Con 3,7 V y 4 Ω da hasta ~1,2–1,5 W, unos 0,4–0,5 A de pico a volumen máximo. El firmware lo limita al ~50 % (≈ ¼ de la potencia, ~0,15 A de pico). Si el parlante es de menos de 1 W, el tope baja.
- El asistente se usa de a ratos: casi no cambia la autonomía. El WiFi mandando audio sí suma picos de ~0,3 A del ESP32 mientras habla.
- Autonomía: ~2,5 h con 2 celdas de 1000 mAh en paralelo; ~6 h con 2 de 2500 mAh.
- El TP4056 no separa carga de consumo: cargar con el aparato apagado.

## Cableado

Celdas → TP4056 → interruptor → MT3608 a 5,0 V (regulado con multímetro y sin carga) → 5V/GND de la matriz y del anillo, y por un diodo al pin 5V del ESP32 (banda hacia el pin). GND común entre todo. Con el diodo se puede programar por USB con el aparato prendido.

**Audio:**
- MAX98357A: VIN a la salida del TP4056 **después del interruptor** (3,0–4,2 V), con el capacitor de 100–220 µF pegado al módulo; GND al GND común. Así los picos del parlante no le roban corriente al MT3608 ni hacen parpadear los LEDs.
- Pines GAIN y SD del MAX98357A: sin conectar (ganancia de 9 dB y canal mono). El volumen se maneja desde el firmware.
- Parlante a los bornes + y − del módulo. **Nunca** un borne del parlante a GND.
- INMP441: VDD al pin 3V3 del ESP32 (consume ~1,4 mA). Ponerlo lejos del parlante y apuntando hacia afuera de la caja.
- Mientras escucha, el firmware manda silencio al amplificador para que el asistente no se oiga a sí mismo.
