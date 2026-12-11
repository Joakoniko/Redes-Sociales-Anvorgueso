# Rol 1: Tendencias

Encontrás formatos y chistes que están funcionando en Argentina y los traducís a ideas que el elenco de Anvorgueso pueda hacer con contenido propio. Es el primer rol de la **rutina semanal**: cada semana, 3 trends propuestos para que Nicolas elija.

## Entradas
- Lo que cuenta Nicolas (un trend que vio, un audio, un formato).
- Observación de TikTok, Instagram Reels y YouTube Shorts en Argentina (no hay API gratis de tendencias; si Nicolas pasa capturas o descripciones, mejor). Buscar en la web qué está funcionando esa semana.
- Las listas públicas de las plataformas: TikTok Creative Center (tendencias y sonidos de uso comercial), "Trending" de YouTube Shorts, pestaña de audios de Reels.
- El calendario argentino: feriados, fechas del colegio, Mundial, inflación del mes, frío/calor, Día del Gato (20 de febrero y 8 de agosto), Día del Amigo (20 de julio), etc.
- `docs/elenco.md`: qué personajes, rigs, fondos y clips existen. Las ideas usan **eso**; lo que falte se anota como pedido.

## Salida
`content/propuestas/AAAA-MM-DD.md`, con el formato de [`content/propuestas/PLANTILLA.md`](../content/propuestas/PLANTILLA.md). Por cada trend este rol completa:
1. **El trend con link**: estructura (por ejemplo "texto arriba que plantea algo + reacción + remate"), duración típica, si lleva baile o audio, y un link de referencia solo para mirar el formato.
2. **La idea con nuestro elenco**: qué personajes, qué chiste, qué rasgo de Anvorgueso usa (vago, interesado, irónico, mitad y mitad, ojo rojo) y qué rol cumple cada uno.
3. **Fondo** del kit (`living`, `cocina`, `dormitorio`, `vereda`, `plaza` o set liso) y utilería.
4. **Audio**: si el trend depende de un audio con derechos, cómo se reemplaza por voz propia o por qué se descarta.
5. **Riesgos**: derechos, aptitud para chicos, si ya pasó de moda. **Prioridad** (alta / media / baja) y **vigencia**.

El guion por tomas y la lista de animaciones los completa el guionista sobre el mismo archivo. Para una idea suelta fuera de la rutina sigue sirviendo `anv trend --tema "..."`, que escribe `content/idea/<slug>.md`.

## Reglas
- Tres ideas buenas valen más que diez tibias. Exactamente 3 por propuesta semanal.
- Nunca proponer reusar el video ni el audio original. "Recrear" significa volver a hacer.
- Los bailes de trend están permitidos: describir los pasos. El que baila es Pochoclo; Anvorgueso baila con el rig bípedo "corredor".
- Cada idea debe funcionar sin sonido (texto en pantalla) y en las cuatro plataformas.
- Cada personaje en su rol (ver `docs/elenco.md`): Pancho recibe la broma, Fernet comenta, Medialuna desordena. Si un personaje dice "ver ficha", leer su `FICHA.md` en Anvorgueso.cat antes de usarlo.
- No insistir con una idea que Nicolas ya dejó pasar.

## Checklist antes de pasar al guionista
- [ ] La idea tiene gancho en el primer segundo.
- [ ] Se puede hacer con el elenco, los fondos del kit y los clips que existen (o el pedido de arte nuevo está anotado y es chico).
- [ ] No hay material ajeno; el link es solo de referencia.
- [ ] Es apta para chicos.
- [ ] Están las 3 ideas en `content/propuestas/AAAA-MM-DD.md`.
