# elenco.md: Anvorgueso y su elenco

Quiénes son los personajes de @anvorgueso.cat, cómo se ven, qué rol cumple cada uno y dónde está su arte. **El elenco ya no está en boceto**: desde diciembre de 2026 todos tienen modelo 3D con rig (esqueleto) y animaciones, hechos en el proyecto Anvorgueso.cat.

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Ficha de cada personaje (diseño, personalidad, voz, qué puede hacer) | Repo `Joakoniko/Anvorgueso.cat`, `personajes/<personaje>/FICHA.md`. **Es la fuente de verdad**: si algo de este documento choca con una ficha, gana la ficha. |
| Modelos 3D con rig y animaciones | Mac de Nicolas, `Desktop/Claude/Anvorgueso`. No se versionan en este repo. |
| Kit de fondos 9:16 en capas y utilería | Repo `Anvorgueso.cat`, carpeta `fondos/` (entró con el PR #24). |
| Motor de animación (2D desde 3D) | Repo `Joakoniko/Animacion`: Blender + HyperFrames. |
| Voz TTS de cada personaje | Acá, en `personajes/<id>.json` (pendiente de actualizar al elenco nuevo, ver `TODO.md`). |

Los SVG de `assets/personajes/` son las propuestas de octubre de 2026 y **ya no son fuente de arte**: sirven solo para pruebas rápidas del render 2D viejo (`anv render`). El modelo provisorio `09-mascota-parada` / `01-mochi` quedó descartado el 2026-12-11.

## Anvorgueso (protagonista)

Gato mitad verde (izquierda) y mitad rosa (derecha). Irónico, tierno, vago con orgullo, siempre pide atún. Cómo habla y cómo piensa está en [personalidad.md](personalidad.md).

### Rasgos fijos (no se cambian nunca)

| Rasgo | Regla |
|---|---|
| División de color | Partido justo al medio, en vertical. **Mirándolo de frente: verde a la izquierda, rosa a la derecha.** |
| Mechones | Dos mechones a los costados de la cabeza, **cada uno del color de su lado**: verde el de la izquierda, rosa el de la derecha. |
| Ojo del lado verde | **Rojo y dentado.** Es el rasgo más reconocible. |
| Ojo del lado rosa | Ojo rosa, **sin pestañas**. |
| Bigotes | **No tiene.** |
| Cola | **Rosa**, sale del lado rosa y se curva hacia arriba. |
| Acabado | **Colores planos, sin degradados** ni brillos. Vale para el personaje, los fondos y la utilería. |
| Verde / rosa de referencia | `#4CD137` / `#FF4FA3`. Los valores exactos del modelo están en su ficha. |

De perfil se ve un solo lado: mirando a la izquierda es todo verde con el ojo rojo; mirando a la derecha es todo rosa. **Nunca se espeja una imagen** para darlo vuelta porque se invierten los colores.

### Los dos rigs

| Rig | Versión | Para qué |
|---|---|---|
| **Cuadrúpedo** | v4, **el definitivo** | Casi todo: caminar, sentarse, dormir, mirar fijo, reaccionar, hablar. Es "el" Anvorgueso. |
| **Bípedo "corredor"** | v5 | Cuando necesita pararse en dos patas: correr, bailar, señalar texto, sostener algo. |

En un guion se indica el rig de cada toma (`cuadrupedo` o `bipedo`). Si no se dice nada, es el cuadrúpedo.

## El elenco

Diez personajes. Nombres y especies salen de las fichas de Anvorgueso.cat. El "rol en los videos" es la función fija de cada uno, para que no se pisen entre sí. Donde dice "ver ficha" la personalidad detallada todavía no está copiada acá: antes de escribirle un guion, leer su `FICHA.md`.

| Personaje | Qué es | Pronombre | Rol en los videos |
|---|---|---|---|
| **Anvorgueso** | Gato mitad verde / mitad rosa | él | Protagonista: el que opina, se burla y cierra el chiste. |
| **Pancho** (antes se llamaba Choripán) | Salchicha en pan | él | El "normal" que recibe la broma en los trends de a dos. Bueno, lento, se cree todo. |
| **Medialuna** | Hámster | él | La energía caótica: los videos que salen mal, "guardé esto para después". |
| **Fernet** | Paloma | ella | Comentarista de fondo y narradora de storytimes: chusma, ya lo vio todo. |
| **Oscar** | Oveja | ella | Ver ficha. |
| **Eco** | Bichofeo | él | Ver ficha. |
| **Vinagre** | Zarigüeya | él | Ver ficha. |
| **Pochoclo** | Zorro bailarín | él | El que baila: coreografías y trends de baile. |
| **Limoncito** | Caniche | él | Ver ficha. |
| **El Algoritmo** | Nube de un ojo | él | Ver ficha. |

Fernet y Oscar son "ella" (lo confirmó Nicolas el 2026-12-11). Para los demás vale lo que diga su ficha. Cuando un personaje con "ver ficha" se use por primera vez, su rol fijo se anota en esta tabla y en [DECISIONES.md](DECISIONES.md).

Reglas de convivencia del elenco:
- Anvorgueso siempre es el centro; los demás lo acompañan, lo contradicen o le arruinan el plan.
- Cada personaje tiene una función y no se la roba a otro: el que baila es Pochoclo, la que comenta es Fernet, el que recibe la broma es Pancho.
- Nunca se nombran ni copian personajes de otras marcas.

## Fondos y utilería

Kit de fondos **9:16 en capas** (las capas se separan para dar profundidad y movimiento) más utilería, en `fondos/` del repo Anvorgueso.cat (PR #24). Son los únicos escenarios que usan los guiones:

| Fondo | Cuándo usarlo |
|---|---|
| `living` | Sillón, tele, la vida en casa, reacciones mirando algo. |
| `cocina` | Comida, atún, heladera, "qué hay para comer". |
| `dormitorio` | Siesta, noche, zoomies de las 3 a.m., "recién levantado". |
| `vereda` | Barrio, bondi, el kiosco, la calle argentina. |
| `plaza` | Exterior de día, palomas (Fernet), encuentros del elenco. |
| sets lisos | Un color plano, para trends de "texto + reacción", bailes y primeros planos. |

La utilería son objetos sueltos que se agregan a cualquier fondo; la lista exacta está en `fondos/` del repo de arte. Si un guion necesita un objeto que no está, se anota en la propuesta como **utilería nueva** para que se haga en Anvorgueso.cat.

## Cómo se suma un personaje nuevo

1. Un nombre corto que suene de barrio (muchos son comidas: Pancho, Medialuna, Fernet, Pochoclo, Limoncito), un rasgo visual que se reconozca chiquito en un celular, un rol fijo que no se pise con los demás y una paleta propia que no use el verde ni el rosa de Anvorgueso como color principal.
2. La ficha (`personajes/<personaje>/FICHA.md`) y el modelo 3D con rig se hacen en Anvorgueso.cat. **Acá no se dibuja ni se cambia ningún diseño.**
3. Acá: `personajes/<id>.json` con su voz TTS, una fila en la tabla de arriba y la decisión fechada en [DECISIONES.md](DECISIONES.md).
