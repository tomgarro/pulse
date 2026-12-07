# Protocolo

## Notificaciones: Web Push

Las notificaciones al celu son **Web Push** desde el Worker `pulse-hub`, con el mismo esquema que `macrodeck-push`, `cuba-push` y `runica-push` (claves VAPID como secretos del Worker, preferencias por tipo y horario de silencio).

## Evento común (propuesta, a cerrar)

Todo lo que entra o sale del Worker usa el mismo formato:

```json
{ "app": "pulse", "tipo": "motivo", "titulo": "…", "texto": "…", "urgente": false, "datos": {} }
```

- `app`: quién lo manda (`pulse`, `macrodeck`, `cuba`, `gamify`, `ender3`, `humo`).
- `tipo`: qué pasó (por app, como los `TIPOS` de `macrodeck-push`).
- `datos`: lo propio de cada evento (por ejemplo, el dibujo de la matriz).

## Asistente de voz (propuesta, a cerrar)

1. Tom mantiene apretado el botón del encoder: el anillo se pone en modo "escuchando".
2. El ESP32 manda el audio **mientras graba** (PCM 16 kHz, 16 bits, mono) a `POST /voz` del Worker, con el token de la matriz. No lo guarda entero: 5 s de audio son 160 KB y el C3 no tiene esa memoria libre con WiFi.
3. El Worker pasa el audio a texto (Whisper de Workers AI), arma la respuesta con un modelo de lenguaje y la convierte en voz en español.
4. El Worker devuelve el audio, también de a partes, en PCM 16 kHz (el C3 no decodifica MP3); mientras tanto la matriz muestra "pensando".
5. Al terminar, el Worker manda la respuesta completa como Web Push:

```json
{ "app": "pulse", "tipo": "asistente", "titulo": "Pulse", "texto": "…", "urgente": false, "datos": { "pregunta": "…" } }
```

**A verificar antes de programar:** qué modelo de texto a voz de Workers AI tiene buena voz en español y si entrega PCM o hay que convertirlo en el Worker.

## Pendiente
- Rutas del Worker y autenticación de cada app.
- Cómo recibe la matriz los motivos: por WiFi local (sin nube) y, si no está en casa, a través del Worker.
