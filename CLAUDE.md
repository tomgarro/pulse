# Pulse: reglas del proyecto

## Cómo hablarle a Tom
- Español rioplatense, voseo, simple. Respuestas cortas, un paso por vez.
- Casi no usa la terminal y trabaja en Windows: todo lo técnico se entrega listo (un `.bat` de doble clic).
- Ser honesto con lo no probado: corrientes, consumo y autonomía son estimaciones hasta que Tom las mida.

## Lo que NUNCA se hace
1. **Git y PC:** cada cambio se entrega de dos formas: commit + push a `main` (un commit por cambio con título de versión, ej. `Pulse 0.2: ...`; sin `push --force` ni reescribir historia) y los mismos archivos escritos en la carpeta del proyecto en la PC de Tom. Si el push falla, avisar y no insistir.
2. **Claves o tokens en el repo o en el chat.** WiFi y OTA van en `firmware/pulse/secrets.h` (copia de `secrets.h.example`, ignorado por git). Claves VAPID y tokens de Cloudflare van como secretos del Worker o de GitHub.
3. **Recomendar Telegram u otro canal:** las notificaciones son **Web Push**, como en los otros Workers de Tom (`macrodeck-push`, `cuba-push`, `runica-push`).

## Reglas de electrónica (heredadas del Initiative Tracker 2.0)
- Los LEDs **nunca** se alimentan desde el pin 5V del ESP32: van a una fuente de 5 V aparte, con GND común.
- 330 Ω en serie en la línea de datos y un capacitor de 470 µF o más entre 5V y GND de la matriz.
- Nivel lógico: en el tracker anduvo **sin adaptador**. Si hay parpadeos, la opción correcta es un 74HCT125/74AHCT125, pero hay que avisarle a Tom antes de proponer una compra.
- Evitar GPIO2, GPIO8 y GPIO9 (pines de arranque). No usar ADC2 con WiFi.
- Brillo por defecto de 30–40 % y un tope de corriente en el firmware. No probar blanco al 100 %.

## Cómo se entrega un cambio
- Entrada nueva **arriba de todo** en `CHANGELOG.md`.
- Si cambia el firmware: avisar con 🔌 que hay que cargarlo y probarlo.
- Mantener `docs/` al día: `HARDWARE.md` (pines, materiales, consumo), `PROTOCOLO.md` (eventos), `DECISIONES.md` (qué se eligió y por qué).
