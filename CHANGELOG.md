# Cambios

## Pulse 0.3 (07/12/2026)
- Sale la OLED: el estado se muestra en la matriz y el anillo.
- Asistente de voz: se habla manteniendo apretado el botón del encoder; responde con voz (MAX98357A + parlante de 4 Ω), animación y Web Push.
- Micrófono INMP441 y amplificador comparten el bus I2S del C3. Pines nuevos: 5 BCLK, 6 WS, 7 micrófono, 10 parlante, 0/1/20 encoder.
- Amplificador alimentado directo de la batería; consumo y cableado de audio en `HARDWARE.md`; flujo del asistente en `PROTOCOLO.md`.

## Pulse 0.2 (29/11/2026)
- Forma decidida: cubo de ~100 mm, matriz 6 × 6 (GPIO4) + anillo de 12 LEDs en la base (GPIO3).
- Energía a batería (litio + TP4056 + MT3608) con tope de ~1 A en la tira y autonomía estimada.

## Pulse 0.1 (29/11/2026)
- Repo nuevo: README, reglas del proyecto (`CLAUDE.md`) y docs base (`HARDWARE.md`, `PROTOCOLO.md`, `DECISIONES.md`).
- Hardware base tomado del Initiative Tracker 2.0: tira WS2812 de 60/m, OLED 0,96" SSD1306 por I2C y los mismos pines probados.
