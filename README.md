# Redes Sociales Anvorgueso

Contenido para **@anvorgueso.cat**, el gato influencer virtual mitad verde y mitad rosa, y su elenco. Acá viven la personalidad, el elenco y las reglas de la marca, las instrucciones de cada rol, las propuestas semanales de trends y el CLI `anv`, que le pone voz, marca de agua y formato al clip animado, usando solo herramientas gratis.

La producción visual (modelos 3D con rig, fondos, animaciones) se hace en el proyecto [Joakoniko/Anvorgueso.cat](https://github.com/Joakoniko/Anvorgueso.cat), con el motor de animación de [Joakoniko/Animacion](https://github.com/Joakoniko/Animacion) (Blender + HyperFrames). Lo que Nicolas aprueba de las propuestas se produce allá y vuelve acá a `content/listo/` para voz, edición y publicación.

## Empezar

Requisitos: Node ≥ 18, `ffmpeg` y `ffprobe`, Python 3.

```bash
npm install
npm test
node bin/anv.js --help              # o: npm link && anv --help
```

## Voz (Python)

Las voces gratis (edge-tts y Piper) se instalan en un entorno virtual dentro del repo. El CLI lo usa solo si existe la carpeta `.venv`. Piper todavía no funciona con Python 3.14 o más nuevo, por eso se usa 3.12:

```bash
brew install python@3.12            # en Mac; en Windows: winget install Python.Python.3.12
python3.12 -m venv .venv
.venv/bin/pip install edge-tts piper-tts
```

## El flujo

1. Propuesta semanal de 3 trends en `content/propuestas/AAAA-MM-DD.md` (plantilla en `content/propuestas/PLANTILLA.md`).
2. Nicolas elige. Lo elegido pasa a `content/guion/<slug>.json` y se produce en Anvorgueso.cat.
3. El clip vuelve a `content/listo/<slug>/` y el CLI lo termina:

```bash
anv script <slug>                                           # content/guion/<slug>.json (y --check para validar)
anv voice <slug>                                            # content/render/<slug>/voz/ (en la Mac, con voz argentina)
anv edit <slug>                                             # content/listo/<slug>/<slug>.mp4 con marca de agua
anv publish <slug>                                          # verifica la aprobación de Nicolas y da las instrucciones
```

`anv trend` (ideas sueltas) y `anv render` (render 2D con los SVG viejos, solo para pruebas) siguen disponibles.

`anv estado` muestra en qué paso está cada video. El reel de prueba se regenera con `npm run prueba:reel`.

## Dónde está cada cosa

- `docs/`: [personalidad](docs/personalidad.md), [elenco](docs/elenco.md), [reglas](docs/reglas.md), [FLUJO](docs/FLUJO.md), [DERECHOS](docs/DERECHOS.md), [DECISIONES](docs/DECISIONES.md).
- `agents/`: instrucciones de cada rol (un solo admin los corre en orden).
- `personajes/`: voz TTS de cada personaje. `assets/personajes/`: SVG viejos, solo para pruebas (el arte real está en Anvorgueso.cat).
- `content/`: propuestas → guion → listo → publicado.
- `TODO.md`: prioridades. `CLAUDE.md`: reglas para el agente.

## Reglas cortas

Solo herramientas gratis. Nada se publica sin la aprobación de Nicolas. Se copia el formato del trend, nunca el material ajeno. Marca de agua en todo. Vertical 9:16. Colores planos, sin degradados. Apto para chicos. Verde a la izquierda, rosa a la derecha, ojo rojo del lado verde, mechones de cada color, sin bigotes, cola rosa.
