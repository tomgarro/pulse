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

## Pendiente
- Rutas del Worker y autenticación de cada app.
- Cómo recibe la matriz los motivos: por WiFi local (sin nube) y, si no está en casa, a través del Worker.
