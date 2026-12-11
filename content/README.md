# content/

Acá vive cada video en su etapa. El `slug` (por ejemplo `2026-10-27-presentacion`) es el mismo de punta a punta.

| Carpeta | Qué hay | Lo escribe |
|---|---|---|
| `propuestas/` | Un `.md` por semana con 3 trends propuestos (formato en `PLANTILLA.md`). | Roles tendencias y guionista |
| `idea/` | `<slug>.md` con una idea suelta (trend, por qué, nuestra versión). | `anv trend` |
| `guion/` | `<slug>.json` con escenas, voz, texto, caption y hashtags. | `anv script` |
| `render/<slug>/` | `voz/` (audios y `voz.json`). Solo con el render 2D viejo: `render.json`, `video-mudo.mp4`. | `anv voice`, `anv render` |
| `listo/<slug>/` | El clip animado que vuelve de Anvorgueso.cat, el `<slug>.mp4` final con marca de agua, `caption.txt`, `meta.json`, `portada.png`, `PUBLICAR.md` y, cuando Nicolas aprueba, `APROBADO`. | Nicolas (clip), `anv edit`, Nicolas (`APROBADO`) |
| `publicado/<slug>/` | Lo mismo más `publicado.json`. | `anv publish --hecho` |

Los archivos pesados (fotogramas, audios, mp4) no se versionan salvo excepciones anotadas en `docs/DECISIONES.md`. Lo que genera el CLI se regenera desde el guion; el clip animado se vuelve a pedir a Anvorgueso.cat.
