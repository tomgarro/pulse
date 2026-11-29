# Hardware

## Materiales

| Pieza | Qué es | Estado |
|---|---|---|
| Placa | ESP32-C3 Super Mini | la tiene |
| LEDs | tira WS2812 de 60/m (la misma del Initiative Tracker 2.0): quedan 48. **36 en una matriz 6 × 6** (frente de ~100 mm, LEDs cada 16,7 mm, filas en zigzag) + **12 en un anillo en la base** | la tiene |
| Pantalla | OLED 0,96" 128×64, I2C, SSD1306 en `0x3C` | la tiene |
| Micrófono | **falta el modelo**: digital I2S (INMP441) o analógico (MAX4466 / MAX9814) | lo tiene |
| Energía | celdas de litio + TP4056 + step up MT3608 a 5,0 V (como el tracker). **Falta:** qué celdas | a confirmar |
| Varios | 330 Ω (datos), capacitor ≥ 470 µF (5V–GND de la matriz), cable más grueso para 5V/GND | |
| Difusor | impresiones 3D en filamento translúcido delante de los LEDs | a diseñar |

## Pines (propuestos, sin probar)

| GPIO | Para qué | Nota |
|---|---|---|
| 4 | datos de la matriz 6 × 6 (con 330 Ω) | el mismo que anduvo en el tracker |
| 3 | datos del anillo de la base (con 330 Ω) | el mismo que anduvo en el tracker |
| 5 | SDA de la OLED | igual que en el tracker |
| 6 | SCL de la OLED | igual que en el tracker |
| 7 / 10 / 20 | SCK / WS / SD del micrófono I2S (INMP441) | solo si es I2S |
| 0 o 1 | salida del micrófono analógico (ADC1) | solo si es analógico |

No usar GPIO2, GPIO8 ni GPIO9 (pines de arranque; el 8 es el LED de la placa y el 9 el botón BOOT).

## Consumo (estimado)

Cada LED WS2812 consume hasta **~60 mA en blanco a pleno**. Cuenta rápida:

`corriente ≈ cantidad de LEDs × 60 mA × brillo × parte encendida`

- Máximo teórico de los 48 LEDs: 2,9 A. **No se usa nunca:** el firmware limita la tira a ~1 A en 5 V, porque el MT3608 no aguanta mucho más sostenido.
- Uso normal (brillo 35 %, ~40 % encendido): ~0,4 A de LEDs + ~0,1 A del ESP32 y la OLED = **~0,5 A en 5 V**, que son ~0,8 A de la batería.
- Autonomía: ~2,5 h con 2 celdas de 1000 mAh en paralelo; ~6 h con 2 de 2500 mAh.
- El TP4056 no separa carga de consumo: cargar con el aparato apagado.

## Cableado

Celdas → TP4056 → interruptor → MT3608 a 5,0 V (regulado con multímetro y sin carga) → 5V/GND de la matriz y del anillo, y por un diodo al pin 5V del ESP32 (banda hacia el pin). GND común entre todo. Con el diodo se puede programar por USB con el aparato prendido.
