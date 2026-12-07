# Decisiones

| Fecha | Decisión | Por qué |
|---|---|---|
| 29/11/2026 | Nombre del proyecto: **Pulse** | lo eligió Tom |
| 29/11/2026 | LEDs: la tira WS2812 de 60/m del Initiative Tracker 2.0 | ya la tiene y ya anduvo con el C3 |
| 29/11/2026 | Pantalla: OLED 0,96" SSD1306 (no la de 2,9") | es la que tiene; mismo driver y pines que el tracker |
| 29/11/2026 | Notificaciones: **Web Push** desde el Worker `pulse-hub` | mismo esquema que sus otras apps |
| 29/11/2026 | Forma: cubo de ~100 mm con matriz **6 × 6** al frente y **anillo de 12 LEDs** en la base | aprovecha los 48 LEDs que quedan de la tira; 6 bandas de vúmetro y letras de 5 px |
| 29/11/2026 | Energía: litio + TP4056 + MT3608, como el tracker | ya lo tiene y lo conoce |
| 07/12/2026 | **Sin OLED**: el estado se muestra en la matriz y el anillo | libera los pines 5 y 6 para el audio y simplifica la caja |
| 07/12/2026 | **Asistente de voz**: se activa manteniendo apretado el botón del encoder | el C3 no tiene memoria ni potencia para detectar una palabra de activación ("Ok Pulse") de forma confiable; eso pediría un ESP32-S3 |
| 07/12/2026 | El asistente piensa en la nube: audio → `pulse-hub` → Workers AI (voz a texto, respuesta, texto a voz) | el C3 no puede hacerlo solo; el vúmetro y los motivos siguen andando sin internet |
| 07/12/2026 | Respuesta: voz por un **MAX98357A + parlante de 4 Ω**, animación en la matriz y el texto completo por Web Push | Tom eligió sumar voz; el texto queda en el celu para releerlo |
| 07/12/2026 | Micrófono y amplificador comparten el único bus I2S del C3 (full duplex, 16 kHz) | no hay un segundo I2S; compartir relojes ahorra dos pines |
| 07/12/2026 | El amplificador se alimenta directo de la batería, no del MT3608 | el MT3608 ya está al límite con los LEDs; así los picos de audio no los hacen parpadear |
