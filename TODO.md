# TODO.md

Prioridades del proyecto. Se actualiza en cada sesión: lo hecho se mueve a "Hecho" con fecha, lo nuevo entra en la prioridad que corresponda. Las tareas marcadas **[Nicolas]** las tiene que hacer él.

Contexto (2026-12-11): la producción visual (modelos 3D con rig, fondos, animaciones) se hace en el proyecto Anvorgueso.cat. Acá se proponen trends y guiones con el elenco; lo que Nicolas aprueba se produce allá y vuelve a `content/listo/` para voz, edición y publicación. Ver `docs/FLUJO.md`.

## P0: primera propuesta y primer video con el elenco 3D

- [ ] Primera propuesta semanal: 3 trends actuales de TikTok / Reels / Shorts en Argentina con el formato de `content/propuestas/PLANTILLA.md` (trend con link, idea con el elenco, guion por tomas, personajes, fondo del kit, animaciones que faltan, audio). **[Nicolas]** elige cuáles se producen.
- [ ] Acordar con el proyecto Anvorgueso.cat cómo vuelve el clip a `content/listo/<slug>/` (nombre, 1080x1920, 30 fps, con o sin voz y subtítulos) y qué campos del guion lee el motor (`rig`, `set`, `utileria`, `accion`, `animacionesNuevas`). Hoy es provisorio (ver `docs/DECISIONES.md`).
- [ ] **[Nicolas]** Decidir si la voz se genera antes de animar (para sincronizar boca y ritmo) o después, como está escrito en el flujo.
- [ ] `anv edit`: poner la marca de agua y los subtítulos sobre un clip que viene de afuera (hoy los dibuja `anv render` y `anv edit` se niega a exportar si no la encuentra). Marca de agua como PNG superpuesto con ffmpeg, sin `drawtext`.
- [ ] Actualizar `personajes/*.json` al elenco: renombrar `choripan` → `pancho`, sumar Oscar, Eco, Vinagre, Pochoclo, Limoncito y El Algoritmo, sacar `estado: boceto`, y proponer una voz TTS para cada uno (edge-tts es-AR; Fernet y Oscar con voz femenina). **[Nicolas]** confirma las voces.
- [ ] `anv script --check`: validar `rig` (`cuadrupedo` / `bipedo`), `set` (`living`, `cocina`, `dormitorio`, `vereda`, `plaza`, `liso`) y `utileria`; dejar de exigir modelo SVG.
- [ ] Completar en `docs/elenco.md` el rol y la personalidad de Oscar, Eco, Vinagre, Limoncito y El Algoritmo desde sus `FICHA.md` de Anvorgueso.cat (hoy dice "ver ficha").
- [ ] **[Nicolas]** Confirmar la voz de Anvorgueso: `es-AR-TomasNeural` vs `es-AR-ElenaNeural` con tono subido.
- [ ] **[Nicolas]** Crear o verificar las cuentas @anvorgueso.cat en TikTok, Instagram (profesional), Facebook (página) y YouTube, y entrar a Meta Business Suite, que es desde donde publica él al principio. Si el usuario no está libre, elegir una variante igual en todas.
- [ ] **[Nicolas]** Verificar que en la Mac sigan andando Node ≥ 18, ffmpeg, Python 3.12 y el `.venv` con edge-tts y piper-tts (README, sección "Voz"). El 2026-10-30 funcionaba.

## P1: calidad del video

- [ ] Subtítulos: usar los tiempos reales por palabra de edge-tts cuando estén (hoy se estiman por largo de palabra, sirve para cualquier motor).
- [ ] Biblioteca de música libre (CC0 / CC-BY) con licencias guardadas en `assets/musica/LICENCIAS.md`, y mezcla a volumen bajo en `anv edit`.
- [ ] Efectos de sonido propios (pop, bufido, ronroneo) grabados o generados con ffmpeg/sox, libres.
- [ ] `anv edit --carrusel`: exportar 1080x1350 para carruseles de Instagram desde un guion de viñetas (con renders del elenco pedidos a Anvorgueso.cat).
- [ ] `anv edit --story`: variante con texto más arriba para Stories.
- [ ] Revisar que el texto en pantalla con tildes y "¿¡" se vea bien en Windows y Mac (fontconfig con la fuente del repo).
- [ ] Si se vuelve a usar el render 2D para pruebas: elementos extra por escena (celular, globo de chat). Para producción esto lo cubre la utilería del kit de Anvorgueso.cat.

## P2: publicación y medición

- [ ] Probar la **Instagram Graph API / Facebook** (gratis): app en Meta for Developers, cuenta profesional vinculada a página. **[Nicolas]** crea la app. Va primero porque Nicolas ya publica con Meta Business Suite.
- [ ] Probar la **YouTube Data API** (gratis): proyecto en Google Cloud + OAuth, subir en privado como prueba. **[Nicolas]** crea el proyecto y pasa el client secret como variable de entorno (no al repo).
- [ ] Probar la **TikTok Content Posting API** (gratis, requiere revisión de la app). Mientras tanto: TikTok Studio con programación.
- [ ] `anv publish` con APIs reales cuando las anteriores funcionen, siempre detrás del archivo `APROBADO`.
- [ ] Planilla simple de métricas por video (`content/metricas.csv`): vistas, likes, comentarios a las 24 h y a los 7 días.

## P3: universo

- [ ] Un video corto de presentación por personaje del elenco (10 en total), empezando por los que ya tienen rol claro: Anvorgueso, Pancho, Medialuna, Fernet, Pochoclo.
- [ ] Stickers para WhatsApp/Telegram con renders del elenco (`anv stickers`); los PNG se piden a Anvorgueso.cat.

## P4: experimentos

- [ ] Lip-sync básico: abrir y cerrar la boca según la energía del audio (ffmpeg `astats` por fotograma). Solo si el motor de `Joakoniko/Animacion` no lo resuelve.
- [ ] Animación de pixel art con los sprites originales de 32x32 (ya existen 29 cuadros en el repo de arte).

## Herramientas pagas que podrían valer la pena (no se usan sin ok de Nicolas)

| Herramienta | Para qué | Costo aprox. | Por qué podría valer |
|---|---|---|---|
| Ninguna por ahora | — | — | El flujo completo corre con herramientas gratis. Se anota acá si aparece algo. |

## Hecho

- 2026-12-11: docs actualizados al elenco 3D y al nuevo rol del repo: `docs/personalidad.md`, `docs/elenco.md` y `docs/reglas.md` (reemplazan a `BRAND.md` y `PERSONAJES.md`), `docs/FLUJO.md` con la producción en Anvorgueso.cat, roles de `agents/` ajustados, plantilla de propuesta semanal en `content/propuestas/PLANTILLA.md`.
- 2026-12-11 (descartado, lo reemplaza la producción 3D en Anvorgueso.cat): elegir modelo y modo 2D definitivos; mirar el reel de prueba 2D; probar los modos SVG en el render; separar partes del SVG para bailes; transición "caja"; poses SVG por personaje; confirmar el diseño de los amigos (ya está en las fichas); 3D por código sin GPU; primer lote de ideas con `anv trend` (ahora es la propuesta semanal).
- 2026-10-30: primer anuncio del servicio de Nicolas, `2026-10-30-asistente-whatsapp` (4 escenas, 17,7 s), generado de punta a punta. En el cloud salió con voz Piper de respaldo; en la Mac de Nicolas `anv voice` lo regenera con la argentina. Falta que Nicolas pase su nombre y WhatsApp para la escena 4.
- 2026-10-27: subtítulos de la voz palabra por palabra (grupos de 3, palabra que suena en amarillo) y pop de entrada en cada escena. Se desactivan con `"subtitulos": false` en el guion o la escena.
- 2026-10-27: base del proyecto: `docs/`, `agents/`, CLI `anv` (trend, script, voice, render, edit, publish, estado), `personajes/`, SVG copiados del repo de arte, reel de prueba `2026-10-27-presentacion` generado de punta a punta con voz TTS y marca de agua.
