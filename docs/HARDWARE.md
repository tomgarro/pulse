# Hardware

## Materiales

| Pieza | Qué es | Estado |
|---|---|---|
| Placa | ESP32-C3 Super Mini | la tiene |
| LEDs | tira WS2812 de 60/m (la misma del Initiative Tracker 2.0), cortada en filas | la tiene. **Falta definir:** filas × columnas |
| Pantalla | OLED 0,96" 128×64, I2C, SSD1306 en `0x3C` | la tiene |
| Micrófono | **falta el modelo**: digital I2S (INMP441) o analógico (MAX4466 / MAX9814) | lo tiene |
| Fuente | 5 V aparte para los LEDs. **Falta:** cuántos amperes | a confirmar |
| Varios | 330 Ω (datos), capacitor ≥ 470 µF (5V–GND de la matriz), cable más grueso para 5V/GND | |
| Difusor | impresiones 3D en filamento translúcido delante de los LEDs | a diseñar |

## Pines (propuestos, sin probar)

| GPIO | Para qué | Nota |
|---|---|---|
| 4 | datos de la matriz (con 330 Ω) | el mismo que anduvo en el tracker |
| 5 | SDA de la OLED | igual que en el tracker |
| 6 | SCL de la OLED | igual que en el tracker |
| 7 / 10 / 20 | SCK / WS / SD del micrófono I2S (INMP441) | solo si es I2S |
| 0 o 1 | salida del micrófono analógico (ADC1) | solo si es analógico |

No usar GPIO2, GPIO8 ni GPIO9 (pines de arranque; el 8 es el LED de la placa y el 9 el botón BOOT).

## Consumo (estimado)

Cada LED WS2812 consume hasta **~60 mA en blanco a pleno**. Cuenta rápida:

`corriente ≈ cantidad de LEDs × 60 mA × brillo × parte encendida`

| Matriz | LEDs | Máximo teórico | Uso real (brillo 35 %, ~40 % prendido) |
|---|---|---|---|
| 8 × 8 | 64 | 3,8 A | ~0,6 A |
| 16 × 16 | 256 | 15,4 A | ~2,2 A |
| 8 × 32 | 256 | 15,4 A | ~2,2 A |

El firmware limita la corriente total según los amperes de la fuente (con un 20 % de margen). Hay que sumar ~0,35 A de pico del ESP32 con WiFi.

## Cableado

Fuente 5 V → 5V/GND de la matriz (cada 128 LEDs más o menos, inyectar 5 V también en la otra punta) y, por un diodo, al pin 5V del ESP32. GND común entre todo. Si se programa por USB con la fuente conectada, el diodo evita que se crucen las dos alimentaciones.
