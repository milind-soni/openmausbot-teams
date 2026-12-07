---
name: editoria
description: "EditorIA, navaja suiza de edición de video con IA. Crea, edita, resume o mejora videos (.mp4): resúmenes animados de reuniones, tipografía cinética, anuncios por plan, films cinematográficos, films en estilos de biblioteca (rayos X, HUD, terminal CRT, plano técnico) y piezas verticales para redes, para cualquier marca o sin marca. Úsalo cuando el usuario pida \"hazme un video\", \"resume esta reunión\", \"edita este anuncio\", \"mejora este video\", \"hazlo en estilo...\" o \"ponle música\"."
---

# EditorIA

Navaja suiza para crear videos dinámicos y profesionales de cualquier tipo,
para cualquier marca — o sin marca. El listón es cine: cada pieza debe verse
fluida, intencional y digna de un festival, no "un video con IA".
Produce resúmenes animados, tipografía cinética, anuncios, films
cinematográficos y verticales para redes.

**Plataformas**: Windows 10/11, macOS (Intel y Apple Silicon) y Linux.
Instalación por SO: `references/instalacion.md`. Los scripts resuelven
fuentes, temporales y binarios según el sistema operativo.

## Marca: pack o modo libre (leer primero)

EditorIA es marca-blanca. La identidad nunca está hardcodeada: vive en un
**brand pack** (`brand/*.json`, spec en `references/brand-packs.md`).

- **El usuario nombra una marca** → cargar su pack (`brand/dragonjar.json`
  es el ejemplo incluido). El pack fija colores, tipografías, logos, voces
  y reglas; el brief aporta el contenido.
- **El usuario no nombra marca** → **modo libre**: ignorar toda identidad
  de marca y diseñar con criterio cinematográfico puro — paleta, tipografía
  e idioma de transición se eligen según el brief, el tono y lo que la
  pieza pida. El único límite es que se vea intencional y premium.

Regla de oro: **el pack manda sobre el preset; el brief manda sobre todo**.
Nunca inventar identidad de marca (colores, logos, slogans): sin pack,
diseño libre; con pack, fidelidad total.

## Selector de motor (leer primero)

| Brief | Motor |
|---|---|
| Anuncio con escenas y narración | **Plan**: `plan.json` + `scripts/render_plan.py` (13 escenas en `references/escenas.md`; conceptos extendidos portables en `references/escenas-extendidas.md`) |
| Resumen de reunión/transcripción | **Composición**: `references/pipeline-resumen.md` + estilos de `references/estilos.md` |
| Film cinematográfico 16:9 | **Cine**: recetas en `references/cine.md` (con brand pack: `scripts/film_marca_v2.py` para DragonJAR) |
| Tarjeta cinética rápida (una frase) | **Quick**: receta `quick-kinetic` en `references/modos-rapidos.md` |
| Montaje de clips con música | **Quick**: receta `quick-montage` en `references/modos-rapidos.md` |
| Recorte/adaptación de un video existente | **Quick**: receta `quick-cut` en `references/modos-rapidos.md` |
| Short vertical desde un video largo | **Shorts**: `shorts-plan.json` (schema en `references/shorts-plan-schema.md`) + `scripts/ffmpeg_tools/shorts_plan.py` |
| Video real + animación que lo complementa | **Híbrido**: `references/modos-produccion.md` (puentes, capas, continuidad) |
| Video existente + música de fondo | `scripts/musica.py musiconly -v video.mp4 -m mus.mp3 -o final.mp4` |
| Video + voz en off + música con ducking | `scripts/musica.py gen` → `mix` (la música respira bajo la voz) |
| Animación programática compleja (data-driven, componentes) | **Remotion** (opcional): `references/remotion.md` — solo si el motor Python no alcanza |
| Pieza HTML determinista / re-render con datos cambiantes | **HyperFrames** (opcional): `references/hyperframes.md` — `npx skills add heygen-com/hyperframes` |
| Film con un look de biblioteca (rayos X, HUD, CRT, plano técnico, dossier...) | **Lemo-Opuscar** (98 estilos; motor fuera del skill, `lemo_render.py setup`): elegir en `estilos-lemo/catalogo.md` → `scripts/lemo_render.py proyecto {id} --brand {pack}` → `render`. Guía: `references/lemo-opuscar.md` |

¿No encaja en la tabla? Usar el motor más cercano y componer: los motores son
capas, no silos (un film de marca puede llevar un `quick-kinetic` encima).

Mapa completo del skill: `references/arquitectura.md` — qué hace cada script
(incluido el kit `scripts/ffmpeg_tools/`) y cada referencia.

## Workflow

**A. Por plan (anuncios y piezas con escenas)** — el flujo principal:
0. **Capacidades**: `python scripts/check_env.py` (`references/capacidades.md`).
   Validar primero, prometer después; degradar con honestidad si algo falta.
1. **Plan**: en piezas de 30 s o más, primero el tratamiento
   (`references/direccion.md` → Tratamiento). Luego `plan.json` según `references/plan-video.md` (13 tipos de escena,
   tiempos absolutos, `at` por elemento, campo `voz` por escena si hay narración).
   Ver `scripts/demo_plan.json` como ejemplo.
2. **Render**: `python scripts/render_plan.py plan.json -o salida.mp4`
   (motor de fluidez: resortes, fondo vivo, transiciones según el brand pack
   o el tono; `--force` para re-renderizar, sin él retoma donde iba).
3. **Voz en off** (si se pide): `python scripts/voz_off.py plan.json -o voz.mp3`
   (ElevenLabs, campo `voz` por escena). **Apartado de sonido**:
   `references/sonido.md` — dirección de voz (tags `[excited]`, `[whisper]`...),
   voces por idioma (la voz por defecto es el idioma en que hable el usuario),
   música y SFX.
4. **Música**: `python scripts/musica.py gen --prompt "..." --dur 30 -o mus.mp3`.
   Con voz: `mix -v video.mp4 -a voz.mp3 -m mus.mp3 -o final.mp4` (ducking
   sidechain). Sin voz: `musiconly -v video.mp4 -m mus.mp3 -o final.mp4`.
5. **QA**: `references/checklist-qa.md` + `references/coherencia-espacial.md`.
   Mirar frames en los tiempos clave; piso de lectura con
   `scripts/verificar_lectura.py` (`references/ritmo.md`).
6. **Iterar y documentar**: cada fix → lección en `references/reglas-tecnicas.md`.

**B. Por composición (resúmenes, piezas libres)**:
0. **Capacidades**: `python scripts/check_env.py` (`references/capacidades.md`).
1. **Brief**: qué pieza, duración objetivo, formato, y qué debe decir.
   Si falta el material fuente, pedirlo — no inventar contenido.
2. **Marca**: ¿el usuario nombró una marca? → cargar su brand pack de `brand/`
   (ver sección "Marca: pack o modo libre" arriba). Si no, modo libre:
   diseñar la identidad visual desde cero según el brief y el tono.
3. **Estilo**: elegir el lenguaje visual en `references/estilos.md`.
4. **Guion visual**: 6–10 momentos fuertes verificados contra la fuente;
   en piezas de 30 s o más, tratamiento antes (`references/direccion.md`).
   Elegirlos con la rúbrica de `references/scoring-shorts.md` (puntuar 8–12
   candidatos, tabla al usuario si hay que elegir).
5. **Construir**: `references/pipeline-resumen.md`, técnicas de `references/estilos.md`
   y `references/tecnicas-reutilizables.md`. Para elegir QUÉ técnica usar y cuándo:
   `references/tecnicas-video.md` (catálogo 2025–2026 con estado fresca/estándar/cansada).
   Dirección con métricas: `references/direccion.md`.
6. **QA y entrega**: igual que el flujo A.

## Output Contract

- 1080×1920 @30fps para vertical; 1920×1080 @30fps para horizontal (24fps en
  piezas de cine). H.264, yuv420p, CRF 18–22.
- Audio: voz en off (`scripts/voz_off.py`) y música (`scripts/musica.py`) cuando se pidan;
  con voz siempre hay ducking; sin voz, `musiconly` con fade de salida.
  La API key sale de `$ELEVENLABS_API_KEY` (`~/.secrets.env`) — nunca en el skill,
  en memoria ni en logs.
- Coherencia espacial: `references/coherencia-espacial.md` antes de entregar.
- Piezas premium 16:9: recetas en `references/cine.md`.
- Thumbnails: `references/thumbnails.md` (concepto → review-gate con el usuario → generar).
- Poster: `scripts/poster_frame.py` hornea el frame asentado más fuerte como
  frame 0 del mp4 (lo que capturan los thumbnail-grabbers) + `*_poster.jpg`.
- Share copy: `references/share-copy.md` — caption canónico en `share-copy.txt`.
- Créditos: `CREDITS.txt` con cada asset de terceros y su licencia, y registro
  de afirmaciones con fuente (`references/checklist-qa.md` → L4).
- Tono: `references/tonos.md` — elegir el tono (demo/resumen/anuncio/trailer/
  parodia/caos) en el brief, antes del guion; el tono manda sobre la técnica.
- Audio avanzado: `references/audio.md` + `scripts/beat_grid.py` (beat grid) y
  `scripts/medir_mezcla.py` (QA numérico del ducking).
- SFX: `references/sfx.md` (doctrina: tono→energía, momento→sonido, timing) +
  `scripts/sfx.py` (sintetiza el pack procedural: click, pop, drop, whoosh,
  ding, thud, tick, swell).
- Post-producción (cadenas cerradas, sin pasos manuales sueltos):
  transcribir → retakes/silence → EDL → `scripts/ffmpeg_tools/aplicar_edl.py`;
  `scripts/ffmpeg_tools/shorts_plan.py` valida y ejecuta un `shorts-plan.json`
  (schema en `references/shorts-plan-schema.md`); `scripts/beat_sync.py` ajusta
  cortes a la rejilla de beats; `scripts/chapters.py` genera capítulos de YouTube.
- Ritmo anti-slideshow: `references/ritmo.md` + `scripts/verificar_ritmo.py`
  (cadencia, pausas, ráfagas — el render final no debe leer como PPT).
- Lecciones de producción: `references/lecciones-produccion.md` (audio, video,
  transcripción y entrega — portadas del sistema original).
- Exportar o meter el skill en un kit: solo con `scripts/empaquetar_skill.py`
  (excluye `estilos-lemo/`, CC BY-NC: no redistribuir). El motor Lemo nunca va dentro del skill.
- Archivo final en la carpeta del proyecto del usuario (ej. `~/workspace/video-dragonjar/{proyecto}/`) + entrada en memoria del proyecto.

## Success Criteria (definición de terminado)

Un video está terminado solo si cumple TODO:
1. **Brief**: dice lo que el usuario pidió, ni más ni menos. Sin texto inventado.
2. **Marca**: con brand pack, fidelidad total a sus colores, tipos y logos
   (sin deformar ni rotar). En modo libre, identidad diseñada con criterio
   y consistente en toda la pieza.
3. **Fluidez**: `references/fluidez.md` — nada quieto sin propósito, ningún corte
   accidental, resortes en las entradas.
4. **Coherencia espacial**: `references/coherencia-espacial.md` — alineación
   quirúrgica, sin solapes ni recortes.
5. **Audio**: si lleva música, con cadencia acorde al ritmo visual; si lleva voz,
   ducking aplicado y niveles verificados con `scripts/medir_mezcla.py`
   (música ~15 dB bajo la voz durante el habla).
6. **QA visual**: frames extraídos en los tiempos clave y mirados. Sin defectos.
   Todo texto cumple el piso de lectura (`scripts/verificar_lectura.py`).
7. **Aprendizaje**: cada fix dejó su lección en `references/reglas-tecnicas.md`.

## Métricas (guía de skills de Claude)

- **Triggering**: la skill debe activarse en ≥90% de las consultas relevantes
  (probar con 10–20 queries de `Trigger Tests`) y en 0% de las no relacionadas.
- **Ejecución**: 0 llamadas API fallidas por workflow; el workflow completa sin
  que el usuario tenga que corregir el rumbo a mitad de camino.
- **Consistencia**: el mismo brief produce la misma estructura y calidad entre
  sesiones (ver `scripts/validate_skill.py`: 13/13 escenas renderizan siempre).

## Ejemplos

**Ejemplo 1 — anuncio por plan**
Usuario: "Hazme un anuncio de 30 segundos para mi producto"
1. Escribir `plan.json` (ver `references/plan-video.md` y `scripts/demo_plan.json`).
2. `python scripts/render_plan.py plan.json -o anuncio.mp4`
3. QA con `references/checklist-qa.md` (mirar frames en los tiempos clave).
4. Entregar el MP4 adjunto en el chat.

**Ejemplo 2 — resumen animado de reunión**
Usuario: "Resume la transcripción de esta reunión en un video vertical"
1. Extraer 6–10 momentos verificados de la transcripción (cifras, frases, decisiones).
2. Elegir estilo en `references/estilos.md` (resumen-animado).
3. Construir con `references/pipeline-resumen.md`.
4. QA cuadro por cuadro y entregar.

**Ejemplo 3 — iterar sobre un defecto**
QA muestra texto cortado en un frame:
1. Corregir el renderer o el plan.
2. Registrar la lección en `references/reglas-tecnicas.md`.
3. Re-renderizar y verificar el frame.

**Ejemplo 4 — música a un video existente**
Usuario: "Ponle música de fondo a este video"
1. `python scripts/musica.py gen --prompt "..." --dur {seg} -o mus.mp3`
2. `python scripts/musica.py musiconly -v video.mp4 -m mus.mp3 -o final.mp4`
3. Verificar niveles y entregar.

## Trigger Tests

El skill debe activarse con:
- Obvias: "hazme un video", "resume esta reunión", "edita este anuncio",
  "mejora este video", "ponle música", "créame un reel".
- Paráfrasis: "necesito una pieza para redes", "convierte esta transcripción
  en video", "el video está soso, dale vida", "hazlo más dinámico",
  "quiero un bumper de marca".
- NO debe activarse con: "edita este documento", "mejora este texto",
  "hazme una imagen", "resume este PDF en texto", "qué video me recomiendas".

## Casos funcionales (evaluación)

1. **Plan completo**: `plan.json` de 30s con 6 escenas → MP4 1080×1920 @30fps,
   H.264 yuv420p, sin frames negros ni texto cortado.
2. **Voz + música**: `mix` produce voz al frente y música con ducking audible;
   duración final == duración del video.
3. **Solo música**: `musiconly` produce video + música con fade de salida,
   sin voz.
4. **Resume**: interrumpir `render_plan.py` a mitad y re-ejecutar sin `--force`
   retoma los frames faltantes (no re-renderiza desde 0).
5. **Validación**: `python scripts/validate_skill.py` sale 0 (13/13 escenas
   renderizan, scripts compilan, referencias existen).

## Troubleshooting

**El render muere a mitad (sin traceback)**
Causa probable: el proceso fue matado por timeout o por falta de RAM, no por un bug.
Verificar con `pgrep -f render_plan` si sigue vivo antes de depurar. Los frames se
guardan de forma incremental: re-ejecutar sin `--force` retoma donde iba.

**Texto cortado en el borde**
Causa: falta auto-fit o centro mal calculado. Ver reglas de `reglas-tecnicas.md`
(auto-fit ≤1000px, `cx=W/2` para centrar).

**Escenas vacías después del intro (ffmpeg)**
Causa: `overlay` sincroniza por PTS. Ver regla del `setpts` en `reglas-tecnicas.md`.

**Carpetas `.frames` gigantes**
Son caché de render (cientos de MB). Borrarlas tras entregar; se regeneran.
Nunca dentro de `~/workspace/your_files/`.

## Operating Rules

1. **Marca-blanca**: la identidad vive en el brand pack, nunca en el skill.
   Con pack: fidelidad total. Sin pack (modo libre): diseño cinematográfico
   puro según el brief — el listón es "digno de un festival de cine".
   Nunca inventar identidad de marca.
2. **Fluidez suprema** (`references/fluidez.md`): resortes en toda entrada, fondo
   siempre vivo, salidas anticipadas, micro-fade de 30ms en cada corte.
   Nada se queda quieto sin propósito; ningún corte es brusco o accidental.
   El idioma de transición lo fija el brand pack o el tono de la pieza
   (ver `references/brand-packs.md`).
3. Los tres pilares de `references/principios.md` (coherencia visual, armonía espacial,
   efectos especiales deslumbrantes y acordes) son obligatorios en cada entrega.
   El listón: el mejor video jamás creado sobre el tema.
4. Documentar SIEMPRE los aprendizajes: cada build que enseñe algo nuevo actualiza
   `references/reglas-tecnicas.md` y, si toca un pilar, `references/principios.md`.
   El skill mejora de forma continua; cada proyecto lo deja mejor de lo que lo encontró.
5. Cero confabulación: cifras, nombres y citas salen de la fuente o se marcan `[PENDIENTE]`.
6. QA visual obligatorio: extraer frames en los tiempos clave y mirarlos antes de entregar.
7. Los renders largos van en segundo plano; no bloquear el chat.
8. Mandato de Jaime (2026-10-03): mejorar este skill de forma continua hasta que sea
   el mejor skill de edición con IA jamás creado.
