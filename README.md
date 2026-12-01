# paco-game
App de gamification personal

## Check-in de Voz

Página en `checkin.html`: check-in diario, **1 vez al día a las 9:00 PM**. Se llena con toques: energía, foco y creatividad del 1 al 5; hora de dormir y de despertar; chips de hábitos; y una nota opcional que se puede dictar. Guarda en la tabla `Checkin-Voz` de la base Airtable `Personal`. Las notas se estructuran cada lunes con la tarea programada `checkin-voz-corte-semanal`.

**Setup en el iPhone:**
1. Crear un PAT dedicado en [airtable.com/create/tokens](https://airtable.com/create/tokens): scopes `data.records:read` + `data.records:write`, acceso a la base `Personal`, expira a 90 días.
2. Abrir `https://ai-developac.github.io/paco-game/checkin.html`, pegar el PAT.
3. **Agregar a pantalla de inicio** (obligatorio — Safari borra `localStorage` en ~7 días si no está instalada).

**Recordatorios (iOS Shortcuts, sin código):**
1. App Shortcuts → pestaña Automatización → "+" → Crear Automatización Personal → Hora del día → **9:00 PM**, se repite diario.
2. Añadir acción "Hablar texto" con el texto: `Hora de tu check-in`.
3. Añadir acción "Abrir URLs" con `https://ai-developac.github.io/paco-game/checkin.html`.
4. Desactivar "Preguntar antes de ejecutar" para que corra sola.
5. Si existe la automatización vieja del mediodía (12:00 PM), borrarla: el check-in ahora es uno al día.
