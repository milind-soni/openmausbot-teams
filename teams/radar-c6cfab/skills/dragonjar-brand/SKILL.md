---
name: dragonjar-brand
description: "Usa esta skill SIEMPRE que una tarea involucre a DragonJAR y requiera aplicar su identidad — crear piezas gráficas, documentos, presentaciones, posts, banners, sitios web, reportes, plantillas, avatares o cualquier contenido con su logo, colores, tipografías o voz — aunque el usuario no mencione \"manual de marca\". También cuando se necesite descargar los logos oficiales, elegir la variante correcta del logo, validar si una pieza cumple la marca, o escribir texto con la voz de DragonJAR."
---

# Manual de Marca DragonJAR

Esta skill condensa el Manual de Marca DragonJAR v1.0 (2026) en un solo archivo. Aplícala como fuente única de verdad: si una pieza contradice estas reglas, la pieza está mal, no el manual. Todos los logos oficiales están publicados en dragonjar.org y se descargan por URL — nunca redibujes, recrees ni rearmes el logo; usa siempre los archivos oficiales.

## La marca en una frase

DragonJAR es una empresa y comunidad hispanohablante de seguridad informática ofensiva (Colombia): "Hackeamos tu empresa para que un delincuente informático no lo haga". La marca debe sentirse técnica, directa y con evidencia — cero humo.

Datos que importan al escribir sobre la marca:

- Se escribe siempre **DragonJAR**, una sola palabra, con D y JAR en mayúsculas. Es marca registrada: el símbolo ® forma parte del logo y nunca se elimina ni se redibuja; en texto corrido se escribe «DragonJAR» sin símbolo, salvo la primera mención en documentos legales o contratos.
- **JAR** son las iniciales del fundador (Jaime Andrés Restrepo) y **DragoN** su nickname en internet.
- El isotipo es un dragón que envuelve un escudo con un candado, evocando al ouroboros (conocimiento que se renueva). La **mirilla del candado es el eje geométrico de toda la identidad**.
- Descriptor oficial: "Seguridad Informática". No usar "Penetration Testing" ni otros como descriptor del logo.

## Arquitectura de marca

Marca monolítica con dos extensiones. Regla: **una sola marca por pieza**, la que corresponde al contenido; ante la duda, la principal.

| Marca | Uso |
|---|---|
| DragonJAR (principal) | Todo por defecto: servicios, web, reportes, redes |
| DragonJAR Education | Solo cursos, certificaciones y formación |
| DragonJAR Security Conference | Solo piezas del congreso anual |

## Elegir el logo correcto (decisión rápida)

1. **¿Fondo claro u oscuro?** Fondo claro → versión "para-fondo-claro" (texto negro). Fondo oscuro o fotografía → "para-fondo-oscuro" (texto blanco, dragón rojo).
2. **¿Una sola tinta?** (serigrafía, bordado, grabado, fotocopia) → monocromo negro o blanco. Nunca crees monocromos en otros colores.
3. **¿Sobre el rojo corporativo?** Únicamente el monocromo/versión blanca.
4. **¿Solo el símbolo?** Usa el isotipo. Versión **óptica** para aplicar (avatares, favicons, contenedores). Versión **mirilla** para construir composiciones.
5. **¿Avatar de redes?** No lo armes: usa los avatares oficiales ya exportados.
6. **¿Imprenta o escala?** Usa el PDF vectorial del mismo nombre, no el PNG.

## Activos oficiales descargables (catálogo completo)

Base: `https://www.dragonjar.org/wp-content/uploads/2026/06/` + nombre + extensión. **PNG** = pantalla (web, redes, slides); **PDF vectorial** = imprenta, vinilo, gran formato (CMYK en preprensa). Descárgalos con la herramienta de fetch disponible o referéncialos directo por URL en HTML/Markdown. Ejemplo: `https://www.dragonjar.org/wp-content/uploads/2026/06/logo-dragonjar-color-para-fondo-claro.png`

| Nombre de archivo | Formatos | Cuándo usarlo |
|---|---|---|
| `logo-dragonjar-color-para-fondo-claro` | png, pdf | Logo por defecto sobre blanco/claros (texto negro, dragón rojo) |
| `logo-dragonjar-color-para-fondo-oscuro` | png, pdf | Sobre negro/oscuros/foto con overlay (texto blanco, dragón rojo) |
| `logo-dragonjar-education-para-fondo-claro` | png, pdf | Solo formación/cursos, sobre claros |
| `logo-dragonjar-education-para-fondo-oscuro` | png, pdf | Solo formación/cursos, sobre oscuros |
| `logo-dragonjar-conference-para-fondo-claro` | png, pdf | Solo el congreso anual, sobre claros |
| `logo-dragonjar-conference-para-fondo-oscuro` | png, pdf | Solo el congreso anual, sobre oscuros |
| `logo-monocromo-negro-para-1-tinta` | png, pdf | 1 tinta: documentos B/N, sellos, grabado |
| `logo-monocromo-blanco-para-1-tinta` | png, pdf | 1 tinta sobre oscuros; única versión válida sobre el rojo |
| `isotipo-centrado-optico-para-avatares` | png, pdf | Símbolo para APLICAR: avatares, favicons, contenedores |
| `isotipo-eje-mirilla-para-construccion` | png, pdf | Símbolo para CONSTRUIR: composiciones ancladas a la mirilla |
| `isotipo-negro` | png | Símbolo a 1 tinta sobre claros |
| `isotipo-blanco` | png | Símbolo a 1 tinta sobre oscuros o sobre el rojo |
| `avatar-400x400-1` | png | Avatar oficial de redes (no lo armes a mano) |
| `avatar-fondo-negro-500x500-1.png` | png | Avatar oficial de redes (fondo oscuro) |
| `avatar-1024x1024-1` | png | Avatar en alta resolución |

Tipografías (Google Fonts, libres): [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans), [Montserrat](https://fonts.google.com/specimen/Montserrat), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono). Para activos no listados (plantillas DOCX/PPTX, header de redes, manual completo): <email>.

## Construcción gráfica del logo

Retícula: toda la geometría se mide en unidades **X**, donde X = altura de las mayúsculas del wordmark. Isotipo: 1.6X de altura (sobresale 0.5X por encima del texto y 0.1X bajo la línea base). Descriptor: 0.3X. Ancho total del lockup: 10.4X. **Espacio de protección: 0.8X en los 4 lados** (≈50% de la altura del símbolo) — es un mínimo, no un objetivo. Tamaño mínimo: 28 mm de ancho en impresión, 120 px en digital; por debajo, usa el isotipo solo (favicon: 16/32 px, Apple Touch 180 px).

La mirilla como eje: en la versión "eje mirilla" el centro del lienzo coincide exactamente con el ojo del candado — toda composición se ancla ahí. El ala del dragón desplaza el peso visual a la izquierda, pero el anclaje nunca se mueve: esa asimetría es parte del carácter del isotipo, no un error a compensar. En la versión "centrado óptico" la silueta del cuerpo (sin el ala) queda con aire igual en los 4 lados — úsala en avatares y contenedores. Elementos alineados al isotipo (handles, textos) se alinean a la **altura de la mirilla**, no al borde del símbolo.

Matriz de fondos: blanco/claros → versión fondo claro; negro/oscuros → versión fondo oscuro; fotografía → fondo oscuro siempre con overlay negro ≥60% debajo; rojo corporativo → solo versión blanca; 1 tinta → monocromo según el fondo.

Formatos: PNG (RGB) solo pantalla; PDF vectorial para imprenta, gran formato, corte de vinilo o bordado, con conversión a CMYK en preprensa. Nunca escales un PNG por encima de su tamaño original.

## Paleta de color

Proporción 60/30/10: el negro domina (60%), el blanco da aire (30%), el rojo es acento (10%) — nunca un fondo de lectura.

| Color | HEX | RGB | CMYK | Uso |
|---|---|---|---|---|
| Negro | #0A0A0A | 10,10,10 | 40/30/30/100 | Base de las piezas |
| Rojo DragonJAR | #C11B05 | 193,27,5 | 28/98/100/1 (Pantone 485 C aprox.) | Acento: isotipo, CTAs, datos críticos |
| Blanco Roto | #FAF8F6 | 250,248,246 | papel | Aire y legibilidad |
| Gris Táctico | #4A4A4A | 74,74,74 | — | Solo texto secundario |

Accesibilidad: rojo sobre blanco = 6.1:1 (AA en cualquier tamaño; AAA solo en texto grande). Sobre fotografía, aplica siempre un overlay negro ≥60% antes de montar elementos blancos.

### Colores de severidad (reportes técnicos, escala CVSS)

| Severidad | CVSS | HEX |
|---|---|---|
| Crítico | 9.0–10.0 | #890F0A |
| Alto | 7.0–8.9 | #FF0000 |
| Medio | 4.0–6.9 | #FBB03B |
| Bajo | 0.1–3.9 | #40A9F6 |
| Informativa | 0.0 | #46586B |

## Tipografía

Tres familias, todas libres (Google Fonts), jerarquía fija:

1. **Plus Jakarta Sans** — principal. Titulares en Bold (700); énfasis especial en ExtraBold Italic (800 italic).
2. **Montserrat** — secundaria. Cuerpo de texto y UI.
3. **IBM Plex Mono** — terciaria. Código, comandos, datos técnicos y evidencias.

No uses otras tipografías en piezas de marca. El logotipo no se recompone tipográficamente jamás (es un dibujo, no texto).

## Iconografía

Iconos de la librería **Iconsax (estilo Linear, esquinas redondeadas)**, usados tal cual, sin modificar, en blanco sobre fondos oscuros. Un icono por concepto/servicio. No mezclar librerías ni rellenar los iconos.

## Voz y redacción

DragonJAR habla como un **hacker ético senior**: con autoridad técnica real, sin arrogancia y sin alarmismo. Si una frase la podría firmar cualquier consultora genérica, no es de DragonJAR. Cuatro pilares:

| Pilar | En la práctica |
|---|---|
| **Experto** | Habla desde la evidencia y la experiencia ofensiva real. Cita fuentes, muestra pruebas, no especula. |
| **Directo** | Va al punto. Frases cortas, hallazgos primero, sin relleno corporativo ni promesas vagas. |
| **Cercano** | Español latinoamericano natural, **de tú** (tuteo siempre). Explica lo complejo sin condescendencia: educar es parte de la marca. |
| **Ético** | Nunca usa el miedo para vender ni expone información que ponga en riesgo a terceros. |

**Así escribe / así no:**

- Sí: «Encontramos 3 vulnerabilidades críticas que permiten acceso a la base de datos de clientes. Así las explotamos y así se corrigen.» / No: «Soluciones holísticas de ciberseguridad de clase mundial para potenciar sinergias digitales.» (jerga vacía)
- Sí: «En este curso aprendes a hacer pentesting a aplicaciones Android con casos reales, no diapositivas.» / No: «¡Los hackers van a destruir tu empresa HOY! Compra ya.» (alarmismo)

**Reglas de escritura:** tecnicismos estándar en inglés (pentesting, exploit, red team), lo demás en español; los descriptores Education y Security Conference se conservan en inglés por registro de marca. Tono por canal: redes → conversacional y didáctico; reportes → formal y preciso (siempre de tú); formación → tono mentor. Cero promesas absolutas («100% seguro» no existe — y DragonJAR lo sabe mejor que nadie). *Hacker* (investigador, comunidad) nunca como sinónimo de criminal — eso es *delincuente informático*.

**Tagline:** «HACKEAMOS TU EMPRESA PARA QUE UN DELINCUENTE INFORMÁTICO NO LO HAGA.» En piezas gráficas se compone en Plus Jakarta Sans con «EMPRESA» y «DELINCUENTE INFORMÁTICO» en rojo y el resto en blanco, sobre negro.

**Severidades en reportes:** terminología exacta Crítico/Alto/Medio/Bajo/Informativa con sus colores CVSS; hallazgos primero, de mayor a menor severidad, cada uno con evidencia y remediación; evidencias en IBM Plex Mono.

## Aplicaciones

### Redes sociales — anatomía del post (normativa)

Post 1:1 = 1080×1080 px; story/reel 9:16 = 1080×1920 px. Zonas fijas: margen de seguridad 8% del lado menor (nada de contenido fuera); barra de acento roja siempre sobre el titular; titular en Plus Jakarta Sans Bold Italic blanco, máximo 3 líneas; bajada opcional en Montserrat Regular (1–2 líneas); isotipo abajo-izquierda al 13% del ancho; handle @DragonJAR abajo-derecha en IBM Plex Mono rojo, alineado a la altura de la mirilla; fondo negro o foto con overlay ≥60%. El rojo solo como acento — nunca como fondo completo del post.

### Perfiles y firma

Avatar: los oficiales ya exportados (isotipo rojo sobre negro, centrado óptico), el mismo en todas las plataformas. Banner/cover: logo blanco sobre negro alineado al tercio izquierdo, nunca texto que duplique el handle (header oficial de referencia: 6600×1650). Favicon: isotipo en 16/32/180 px. Firma de email: logo + nombre + cargo + contacto (`Nombre Apellido / Cargo • DragonJAR / <email>`), respetando el espacio de protección.

### Presentaciones y reportes

Presentación 16:9: fondo negro por defecto (blanco para handouts), barra roja como marcador de título, títulos en Jakarta Bold, contenido en Montserrat (máx. 5 líneas por slide), isotipo pequeño abajo-izquierda en cada slide, `dragonjar.org` al pie derecho. Reporte técnico: marca principal en portada, sello CONFIDENCIAL cuando aplique, estructura Cliente · Alcance · Fecha, hallazgos con colores de severidad.

### Motion (video y animación)

El movimiento comunica **precisión técnica, no espectáculo**: entradas sobrias, cortes secos, cero efectos gratuitos.

Intro oficial del logo (2.5 s): 0.0–0.4 s isotipo fade + escala 96→100% → 0.4–1.0 s wordmark barrido izq→der → 1.0–2.0 s hold estático → 2.0–2.5 s resolve/fade out. Easing `cubic-bezier(0.2, 0, 0, 1)` (desaceleración técnica, sin rebote), 30/60 fps, fondo negro, export con alpha (ProRes 4444 / WebM).

Bumper reels/shorts: 0.8 s total, isotipo + handle, corte seco; sin música propia. Lower third: barra roja entra primero (0.3 s), texto Montserrat 0.2 s después; salida en orden inverso. Outro: 1.5 s, fade a negro, marca completa centrada + handle — cierre de toda pieza de video.

Reglas: el isotipo nunca rota, rebota ni se deforma; el dragón no se anima por partes (entra y sale como unidad); sin glitch, 3D ni partículas; el rojo puede pulsar una sola vez como señal de dato crítico; la tipografía nunca se anima letra por letra.

### Co-branding

Igualar la altura óptica de los logos (no el ancho); ningún logo de tercero supera la altura del de DragonJAR en piezas propias. Separación mínima = espacio de protección de DragonJAR, opcionalmente con filete vertical de 1 px. DragonJAR va primero (izquierda) cuando es anfitrión; último cuando es patrocinador invitado. Lockups de co-branding solo sobre blanco o negro neutro — nunca sobre rojo ni colores del partner. Grillas de patrocinadores: todos en monocromo blanco sobre negro, misma altura, por categoría; Security Conference preside con el doble de altura que el patrocinador mayor.

## Tokens listos para código (HTML/CSS)

```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,700;0,800;1,800&family=Montserrat:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap');

:root {
  --dragon-negro: #0A0A0A;   /* base (60%) */
  --dragon-rojo: #C11B05;    /* acento (10%) — nunca fondo de lectura */
  --dragon-blanco: #FAF8F6;  /* aire (30%) */
  --dragon-gris: #4A4A4A;    /* solo texto secundario */
  --sev-critico: #890F0A; --sev-alto: #FF0000; --sev-medio: #FBB03B;
  --sev-bajo: #40A9F6; --sev-informativa: #46586B;
  --font-titulos: 'Plus Jakarta Sans', 'Montserrat', sans-serif; /* 700 / 800 italic */
  --font-cuerpo: 'Montserrat', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;
  --overlay-foto: rgba(10, 10, 10, 0.6); /* mínimo 60% sobre fotografía */
  --motion-easing: cubic-bezier(0.2, 0, 0, 1);
}
```

## Prohibiciones absolutas (mal uso)

No deformar ni rotar el logo; no aplicar sombras, biseles, degradados ni efectos; no cambiar sus colores; no usar la versión de fondo claro sobre fondos oscuros (ni viceversa); no recrear el logo con texto; no violar el espacio de protección; no poner el logo a color sobre el rojo corporativo; no escalar PNG por encima de su tamaño original; no eliminar el ®; no usar el rojo como fondo de bloques largos de texto; no usar clichés visuales (hackers encapuchados, candados dorados, lluvia Matrix, calaveras).

## Gobernanza

Todo uso no contemplado (nuevos productos, co-branding, prensa, modificaciones) se consulta a <email> antes de producir; la dirección de marca tiene la última palabra. Manual v1.0, vigente desde 2026, revisión anual; reemplaza al manual 2024.

## Checklist final antes de entregar cualquier pieza

1. ¿Logo oficial descargado (no redibujado) y en la variante correcta para el fondo?
2. ¿Espacio de protección (0.8X) y tamaño mínimo (28 mm / 120 px) respetados?
3. ¿Solo colores de la paleta, en proporción ~60/30/10, rojo solo como acento?
4. ¿Plus Jakarta Sans en títulos, Montserrat en cuerpo, IBM Plex Mono en lo técnico?
5. ¿Texto en tuteo, directo, sin clichés visuales ni verbales, sin promesas absolutas?
6. ¿"DragonJAR" bien escrito en todo el texto y el ® intacto en el logo?
