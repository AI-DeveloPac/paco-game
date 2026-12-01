# AGENTS.md — paco-game

## Qué es
Páginas HTML estáticas, de un solo archivo cada una, desplegadas en GitHub Pages
(`https://ai-developac.github.io/paco-game/`). Hablan directo con la API REST de
Airtable usando un PAT guardado en `localStorage`. No hay servidor, build ni dependencias.

- `index.html`: PacoGame (gamificación). Base Airtable `Gamification_Paco`.
- `checkin.html`: Check-in de Voz. Base `Personal` (`appKJCQWXan27Wfwy`), tabla `Checkin-Voz`.

## Comandos
- Instalar: no aplica (HTML/CSS/JS vanilla, sin dependencias).
- Build: no aplica.
- Tests: no hay suite automatizada. La verificación se hace abriendo el HTML en un
  navegador (servidor estático local, p. ej. `python -m http.server 8000`) e
  interceptando `fetch` para revisar el payload que se manda a Airtable.
- Lint: no configurado.

## Reglas
- Un solo archivo por página: CSS y JS inline; nada de frameworks ni CDNs nuevos
  (la única excepción ya existente es Google Fonts).
- Uso principal: iPhone, instalado en pantalla de inicio (Safari). Hay que diseñar
  para pulgar: objetivos táctiles de 44 px o más y sin zoom.
- Nunca escribir un PAT ni otro secreto en el repo.
- No hacer push a `main` sin autorización: ese push despliega a producción (Pages).
