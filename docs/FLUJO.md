# FLUJO.md: de la tendencia al posteo

Desde diciembre de 2026 el trabajo se reparte entre dos proyectos:

- **Este repo (Redes Sociales).** Busca trends, propone ideas y guiones con el elenco, los fondos y los clips que ya existen. Cuando el clip animado vuelve de producción, le pone la voz, lo edita (marca de agua, formato) y lo deja listo para que Nicolas lo publique.
- **Anvorgueso.cat.** Produce todo lo visual: modelos 3D con rig, fondos, utilería y animaciones, con el motor 2D-desde-3D del repo `Joakoniko/Animacion` (Blender + HyperFrames). Acá no se dibuja nada.

El flujo lo corre **un solo agente admin** (Claude en este repo) siguiendo los roles de `agents/` en orden. No hay agentes en paralelo. Cada paso deja un archivo en `content/` y el paso siguiente lo lee.

```
propuesta ──> ok de Nicolas ──> producción en Anvorgueso.cat ──> clip en content/listo/<slug>/ ──> voz ──> edición ──> aprobación ──> publicación
content/         (elige)        (Animacion: Blender + HyperFrames)                             anv voice   anv edit   APROBADO    Meta Business Suite,
propuestas/                                                                                                                      TikTok Studio, YT Studio
```

## Carpetas

| Carpeta | Qué hay | Quién escribe |
|---|---|---|
| `content/propuestas/` | Un `.md` por semana con los 3 trends propuestos (formato en [PLANTILLA.md](../content/propuestas/PLANTILLA.md)). | Roles tendencias y guionista. |
| `content/idea/` | Un `.md` por idea suelta (trend de origen, por qué encaja, nuestra versión). Hoy lo usa `anv trend`; las propuestas semanales van en `propuestas/`. | Rol tendencias (`anv trend`). |
| `content/guion/` | Un `.json` por video aprobado: tomas, texto en pantalla, lo que dice cada personaje, rig, set, caption y hashtags. Es lo que lee el CLI para voz, subtítulos y edición. | Rol guionista (`anv script`). |
| `content/render/<slug>/` | Voz (`voz/`). Solo si se usa el render 2D viejo: fotogramas y `video-mudo.mp4`. | Rol voz (`anv voice`); productor legado (`anv render`). |
| `content/listo/<slug>/` | El clip que vuelve de Anvorgueso.cat, el `.mp4` final con marca de agua, `caption.txt`, `meta.json` y `PUBLICAR.md`. | Nicolas (clip), rol editor (`anv edit`). |
| `content/publicado/<slug>/` | Lo mismo más `publicado.json` con fecha y plataformas. | Rol publicador (`anv publish --hecho`). |

El `slug` identifica el video en todo el flujo: `AAAA-MM-DD-nombre-corto` (por ejemplo `2026-12-15-pov-delivery`).

## Pasos

### 1. Propuesta semanal (roles tendencias y guionista)
Entrada: trends actuales de TikTok, Instagram Reels y Shorts en Argentina (observación, lo que cuenta Nicolas, listas públicas de las plataformas) y el calendario argentino. Salida: `content/propuestas/AAAA-MM-DD.md` con **3 trends**. Para cada uno:
1. **El trend**, con link al video o al audio original (solo para mirar el formato, nunca para reusarlo).
2. **La idea** con nuestro elenco: qué personajes, qué chiste, por qué le queda a Anvorgueso.
3. **Guion por tomas**: para cada toma, personaje(s) y rig, fondo del kit (`living`, `cocina`, `dormitorio`, `vereda`, `plaza` o set liso), utilería, qué hace (animación), texto en pantalla, qué dice y duración.
4. **Personajes** que aparecen y su rol en el video.
5. **Fondo** principal (uno de los seis del kit).
6. **Animaciones que hacen falta**: cuáles ya existen como clip y cuáles hay que hacer nuevas en Anvorgueso.cat.
7. **Audio**: voz TTS (quién habla), sonidos propios, música libre o sin música. Si el trend depende de un audio con derechos, se reemplaza por voz propia o se descarta.

Si la idea necesita arte nuevo (una pose, un objeto, un fondo), se anota como pedido para Anvorgueso.cat; no se dibuja acá.

### 2. Ok de Nicolas
Nicolas elige qué trend se produce (uno, varios o ninguno). Lo elegido pasa a `content/guion/<slug>.json` con `anv script <slug>` (y se valida con `--check`) y él lo lleva al proyecto Anvorgueso.cat. Lo que no eligió queda en la propuesta como registro; no se insiste con la misma idea.

### 3. Producción en Anvorgueso.cat (no se hace acá)
Con el guion, en Anvorgueso.cat se animan los personajes sobre los fondos del kit con el motor del repo `Joakoniko/Animacion`. El resultado es un clip 9:16 que vuelve a `content/listo/<slug>/` de este repo. Formato de entrega a acordar con ese proyecto (provisorio): `<slug>-animacion.mp4`, 1080x1920, 30 fps, sin marca de agua. Si el clip ya trae la voz o los subtítulos, se anota en `meta.json` para que los pasos 4 y 5 no los dupliquen.

### 4. Voz (`anv voice <slug>`)
Genera un audio por toma con TTS gratis (edge-tts con voz argentina; si falla, Piper offline). Se corre en la Mac de Nicolas, que es donde edge-tts funciona. Si la animación necesita sincronizar la boca o el ritmo con la voz, la voz se genera **antes** de producir y se manda junto con el guion (decisión pendiente, ver `TODO.md`).

### 5. Edición (`anv edit <slug>`)
ffmpeg: une el clip y la voz, pone la marca de agua `@anvorgueso.cat`, suma subtítulos si el clip no los trae, normaliza el audio y exporta H.264 + AAC 1080x1920 a 30 fps. Escribe `caption.txt`, `meta.json` y `PUBLICAR.md` en `content/listo/<slug>/`.

### 6. Aprobación
Nicolas mira el video en `content/listo/`. Si lo aprueba, crea el archivo `APROBADO` en esa carpeta (con `anv publish <slug> --aprobar`, que solo corre él). **Claude nunca aprueba.** Si hay cambios de guion o de voz, se vuelve al paso 4 o 5; si son de animación, vuelve a Anvorgueso.cat.

### 7. Publicación (`anv publish <slug>`)
Al principio publica Nicolas. El comando verifica la aprobación y muestra las instrucciones de `PUBLICAR.md` (qué archivo subir, caption y hashtags por plataforma, horario sugerido) para programarlo en Meta Business Suite (Instagram y Facebook), TikTok Studio y YouTube Studio. Cuando ya se publicó, `anv publish <slug> --hecho tiktok,instagram,...` lo mueve a `content/publicado/` y registra la fecha. Las APIs gratis se prueban más adelante (ver `TODO.md`).

## Ritmo sugerido

- Una propuesta por semana con 3 trends. De lo que Nicolas elige, 2 o 3 videos por semana para arrancar, con un colchón de 3 o 4 en `content/listo/`.
- Mejores horarios para Argentina (orientativo, se ajusta con datos reales): 12 a 14 h y 20 a 23 h, hora de Buenos Aires.
- Un mismo reel sale en TikTok, Reels, Shorts y Facebook. Las Stories reutilizan un fragmento o una imagen con pregunta.

## Reglas del flujo

- Tareas chicas: un comando por paso, un video por vez. No se rehace lo que ya está en `content/` salvo que Nicolas lo pida.
- Todo se puede volver a generar desde el guion: los archivos pesados (clips, wav, mp4) no se versionan.
- Las propuestas usan solo el elenco, los fondos y los clips que existen; lo que falte se pide, no se improvisa con arte de otro lado.
- Si una herramienta paga parece necesaria, se anota en `TODO.md` con la justificación y se sigue con la alternativa gratis.
