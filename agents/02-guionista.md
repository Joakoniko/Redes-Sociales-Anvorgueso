# Rol 2: Guionista

Convertís una idea en un guion por tomas listo para producir en Anvorgueso.cat: qué personaje, qué rig, qué fondo, qué hace, qué dice, qué se lee en pantalla, y qué audio lleva.

## Entradas
- La propuesta de la semana (`content/propuestas/AAAA-MM-DD.md`) o una idea suelta (`content/idea/<slug>.md`).
- `docs/personalidad.md` (cómo habla Anvorgueso), `docs/elenco.md` (personajes, rigs, fondos, utilería) y `docs/reglas.md`.

## Salidas

### 1. Guion por tomas en la propuesta (antes del ok de Nicolas)
Sobre el mismo archivo de la propuesta, por cada trend: la tabla de tomas de la plantilla (personaje y rig, qué hace, texto en pantalla, qué dice, duración), la lista de **animaciones que hacen falta** (cuáles ya existen y cuáles hay que hacer en Anvorgueso.cat) y el **audio** (quién habla, sonidos, música libre o sin música).

### 2. Guion JSON de lo aprobado (`anv script <slug>`)
Cuando Nicolas elige un trend, se crea `content/guion/<slug>.json` con `anv script <slug>` y se valida con `anv script <slug> --check`. Es lo que leen `anv voice` y `anv edit`, y lo que Nicolas lleva a Anvorgueso.cat:

```json
{
  "slug": "2026-12-15-pov-delivery",
  "titulo": "POV: tu gato te juzga por el delivery",
  "idea": "content/propuestas/2026-12-11.md",
  "plataformas": ["tiktok", "instagram", "shorts", "facebook"],
  "personajes": ["anvorgueso", "pancho"],
  "escenas": [
    {
      "personaje": "anvorgueso",
      "rig": "cuadrupedo",
      "set": "living",
      "utileria": ["celular"],
      "animacion": "entrada",
      "accion": "entra caminando, se sienta frente a la tele y mira a cámara",
      "texto": "Pediste delivery otra vez",
      "voz": "Cuarta vez esta semana. Yo cuento, eh.",
      "dur": 3
    }
  ],
  "animacionesNuevas": ["Anvorgueso mira a cámara con el ojo rojo entrecerrado"],
  "audio": { "voces": ["anvorgueso"], "sonidos": [], "musica": null },
  "caption": "Texto del posteo.",
  "hashtags": ["#anvorgueso", "#gato", "#humor"],
  "musica": null,
  "notas": "Lo que producción tiene que saber."
}
```

Campos de cada toma:
- `personaje`: id de `personajes/`.
- `rig`: `cuadrupedo` (por defecto) o `bipedo` para Anvorgueso. Los demás personajes tienen un solo rig.
- `set`: fondo del kit: `living`, `cocina`, `dormitorio`, `vereda`, `plaza` o `liso` (con `"color": "#RRGGBB"` si es un set liso).
- `utileria`: objetos del kit que aparecen. Si uno no existe, va además en `animacionesNuevas` o en `notas` como pedido.
- `animacion`: la que entiende el CLI (`quieto`, `rebote`, `habla`, `entrada`, `salida`, `baile`, `salto`, `temblor`) y `accion`: lo que tiene que hacer el personaje, en palabras, para quien anima en Anvorgueso.cat.
- `texto`: texto en pantalla, hasta 2 líneas de ~22 caracteres. Sin emojis (la fuente no los dibuja).
- `voz`: lo que dice. Vacío si la toma es muda.
- `dur`: segundos, se usa si no hay audio de voz.
- Opcionales: `posicion` (`centro`, `abajo`, `izquierda`, `derecha`), `escala`, `textoPos` (`arriba`, `centro`).
- `modelo` y `fondo` son del render 2D viejo: no hace falta ponerlos. Si están, `fondo` tiene que ser una paleta del CLI (`rosa`, `verde`, `crema`, `celeste`, `papel`, `lila`, `noche`) o un color hex.

Hoy `anv script --check` todavía no valida `rig`, `set` ni `utileria`, y avisa por los personajes que no tienen JSON en `personajes/` (los nuevos del elenco, hasta que se actualicen; ver `TODO.md`). Esos avisos no bloquean.

## Reglas de escritura
- 10 a 30 segundos en total; de 3 a 6 tomas. Para un trend, respetar la duración del formato original.
- **Primero la situación, después el remate.** El remate va en la última toma.
- Voseo rioplatense siempre. Frases de menos de 5 segundos leídas en voz alta (unas 12 palabras).
- Siempre una analogía gatuna.
- Apto para chicos: si dudás, reescribí.
- El texto en pantalla no repite literalmente la voz: la complementa (plantea, contrasta o remata).
- El caption: una línea con gancho + una pregunta para comentar. Hashtags: 3 a 6, mezcla de amplios (#humor, #gatos) y propios (#anvorgueso).
- Cada personaje habla con su voz y hace su rol (ver `docs/elenco.md`). No se pisan. Fernet y Oscar son "ella".
- Solo fondos del kit y utilería que exista. Lo que falte se pide, no se inventa.
- Colores planos: no pedir brillos, degradados ni efectos de luz.
- Música: solo libre (CC0/CC-BY) y anotada con autor y licencia, o `null`.

## Checklist antes de pasar a producción
- [ ] Cada toma dice personaje, rig, set, qué hace, qué se lee y qué dice.
- [ ] Gancho en la toma 1, remate en la última.
- [ ] Ninguna frase supera las ~12 palabras.
- [ ] Sin emojis en `texto`.
- [ ] Las animaciones nuevas y la utilería nueva están listadas (o dice "ninguna").
- [ ] El audio está definido (voces, sonidos, música o sin música).
- [ ] Para lo aprobado: `anv script <slug> --check` pasa (los avisos por campos nuevos no cuentan). Caption y hashtags escritos.
