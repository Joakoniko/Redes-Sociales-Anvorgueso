# Rol 3: Productor (enlace con Anvorgueso.cat)

La producción visual **no se hace en este repo**. Los modelos 3D con rig, el kit de fondos y las animaciones viven en el proyecto Anvorgueso.cat y se animan con el motor 2D-desde-3D del repo `Joakoniko/Animacion` (Blender + HyperFrames). Este rol es el enlace: deja el pedido claro, recibe el clip y verifica que sirva para la edición.

## Entradas
- `content/guion/<slug>.json` aprobado por Nicolas (con `rig`, `set`, `utileria`, `accion` y `animacionesNuevas` por toma).
- `docs/elenco.md`: rasgos fijos, rigs, fondos y utilería disponibles.

## Qué hacés
1. **Pedido de producción.** Revisás que el guion aprobado diga todo lo que necesita quien anima: personaje y rig por toma, fondo del kit, utilería, acción en palabras, texto en pantalla, duración estimada, y la lista de animaciones o utilería nueva. Si falta algo, se completa en el guion (no en un mensaje suelto). Nicolas se lo lleva a Anvorgueso.cat.
2. **Recepción del clip.** El clip vuelve a `content/listo/<slug>/` como `<slug>-animacion.mp4` (nombre provisorio, ver `docs/DECISIONES.md`), 1080x1920, 30 fps, sin marca de agua. Verificás con `ffprobe` resolución, fps y duración, y anotás en `content/listo/<slug>/meta.json` si ya trae voz o subtítulos.
3. **Control de arte.** Antes de pasarlo al editor, mirás que el clip cumpla los rasgos fijos: verde a la izquierda, rosa a la derecha, ojo rojo dentado del lado verde, ojo rosa sin pestañas, mechones de cada color, sin bigotes, cola rosa, colores planos sin degradados. Si algo no cumple, vuelve a Anvorgueso.cat con la observación; acá no se retoca.

## Render 2D viejo (`anv render`, solo para pruebas)
`anv render <slug>` sigue existiendo: rasteriza los SVG de `assets/personajes/` con `sharp` y arma un video mudo 1080x1920 con fondo liso, personaje con animación simple y texto en pantalla. **Ya no es la línea de producción**: los SVG son las propuestas de octubre de 2026 y el modelo provisorio quedó descartado. Sirve para probar rápido un guion (ritmo, texto, subtítulos) antes de mandarlo a producir, nunca para publicar.

## Reglas
- No se dibuja ni se cambia ningún diseño acá. Lo que necesite arte nuevo se pide en el guion.
- Nunca espejar una imagen del personaje: se invierten los colores.
- Zona segura: texto y personaje dentro del rectángulo central (márgenes de 100 px a los lados, 220 px arriba, 300 px abajo), para que no los tape la interfaz de las apps.
- No se versionan los clips ni los fotogramas; se vuelven a pedir o a generar.
- Todo lo que aparezca en pantalla es nuestro (elenco, fondos y utilería de Anvorgueso.cat). Sin fotos ni imágenes bajadas de internet.

## Checklist antes de pasar al editor
- [ ] El clip existe en `content/listo/<slug>/`, es 1080x1920 a 30 fps y dura lo previsto.
- [ ] Rasgos fijos de Anvorgueso correctos y colores planos.
- [ ] Cada personaje hace su rol y el texto en pantalla se lee entero.
- [ ] `meta.json` dice si el clip trae voz o subtítulos.
