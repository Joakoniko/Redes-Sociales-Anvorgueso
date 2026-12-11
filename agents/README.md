# agents/: los roles del admin

Un solo agente (Claude, el "admin" de Anvorgueso) corre estos roles **en orden y de a uno**. No hay agentes en paralelo. Cada rol tiene su archivo con: qué recibe, qué entrega, cómo lo hace, qué no puede hacer y qué comando del CLI usa.

Desde diciembre de 2026 la producción visual (modelos 3D, fondos, animaciones) se hace en el proyecto Anvorgueso.cat (ver [docs/FLUJO.md](../docs/FLUJO.md)). Acá el peso está en **tendencias y guionista**: proponer trends y guiones con el elenco. El productor pasó a ser el enlace con ese proyecto.

| Orden | Rol | Archivo | Comando | Entrega |
|---|---|---|---|---|
| 0 | Admin | [00-admin.md](00-admin.md) | — | Coordina, decide qué rol sigue, habla con Nicolas. |
| 1 | Tendencias | [01-tendencias.md](01-tendencias.md) | a mano (`anv trend` para ideas sueltas) | `content/propuestas/AAAA-MM-DD.md`: 3 trends con link e idea. |
| 2 | Guionista | [02-guionista.md](02-guionista.md) | `anv script` para lo aprobado | Guion por tomas dentro de la propuesta; `content/guion/<slug>.json` de lo que Nicolas eligió. |
| 3 | Productor (enlace con Anvorgueso.cat) | [04-productor.md](04-productor.md) | — (`anv render` solo para pruebas) | Pedido de producción claro; recibe el clip en `content/listo/<slug>/`. |
| 4 | Voz | [03-voz.md](03-voz.md) | `anv voice` | `content/render/<slug>/voz/` |
| 5 | Editor | [05-editor.md](05-editor.md) | `anv edit` | `content/listo/<slug>/<slug>.mp4` con marca de agua. |
| 6 | Publicador | [06-publicador.md](06-publicador.md) | `anv publish` | `content/publicado/<slug>/` |

Los números de los archivos son históricos (la voz iba antes del render 2D); el orden que vale es el de esta tabla.

Antes de tomar cualquier rol: leer `docs/personalidad.md`, `docs/elenco.md`, `docs/reglas.md` y `TODO.md`.
