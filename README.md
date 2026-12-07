# Pulse

Matriz de LEDs direccionables (WS2812) detrás de impresiones 3D translúcidas, con un ESP32-C3 Super Mini. Funciona como vúmetro, como "pantalla" audiorítmica o muestra motivos que mandás desde el celu. Además es un asistente de voz: mantenés apretada la perilla, le hablás y te contesta por un parlantito (y te deja el texto en el celu).

## Estado

Versión **0.3**: forma, energía, audio y asistente definidos en `docs/`. Todavía no hay firmware.

## Mapa del repo

| Carpeta | Qué va |
|---|---|
| `firmware/` | sketch del ESP32-C3 |
| `worker/` | Cloudflare Worker `pulse-hub` (Web Push y puente con las otras apps) |
| `web/` | control desde el celu (una sola página, instalable como app) |
| `models/` | STL/3MF de las piezas translúcidas y la caja |
| `tools/` | `.bat` de doble clic para compilar, cargar y publicar |
| `docs/` | `HARDWARE.md`, `PROTOCOLO.md`, `DECISIONES.md` |

Los cambios por versión están en [CHANGELOG.md](CHANGELOG.md).
