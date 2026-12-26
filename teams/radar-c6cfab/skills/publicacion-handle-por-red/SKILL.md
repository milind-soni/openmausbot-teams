---
name: publicacion-handle-por-red
description: Use when writing a DragonJAR reel, choosing the on-screen handle, or publishing the daily piece to a social network.
---

# Handle según la red y TikTok primero

## Rules

1. Decide el handle que pones según la red social donde se va a publicar, usando el handler que arroje el MCP de publicación.
2. En TikTok, publica siempre, sin ningún tipo de restricción.
3. Publica las cosas primero en TikTok, todos los días.

## Cómo aplicarlo

- Antes de escribir el handle en el guion, el copy o el outro, consulta las cuentas conectadas del espacio de la marca. El handle de pantalla es el de esa red, no el del manual ni el de otra red.
- Si el destino es TikTok, publícalo ahí antes que en cualquier otra red. No pidas una aprobación extra para TikTok.
- No publiques en otra red con esta orden. TikTok es la única autorizada de forma permanente.
- TikTok exige imagen o video. Si no hay archivo, no publiques un texto suelto: deja la pieza en BLOQUEADO, di qué archivo falta y no reintentes hasta comprobar que no quedó creada.
- El contenido sigue siendo defensivo: no incluyas instrucciones, scripts ni demostraciones que permitan reproducir un ataque.
- Vuelve a leer el conector en cada corrida. Si el usuario que devuelve no coincide con la lectura del 5 de diciembre de 2026, manda el del conector.
- Antes de crear el post, comprueba la duplicidad en DOS sitios: (a) las publicaciones del espacio en el conector (creadas y programadas) y (b) el perfil público https://www.tiktok.com/@dragonjar abierto sin sesión. El conector solo ve lo que él creó: el 6-dic-2026 el perfil tenía 7 videos del 5 y 6 de dic publicados por otra vía, ninguno en el conector.
- En el perfil público, el texto de cada video está en el atributo alt de la imagen de cada enlace (a[href*="/video/"] img.alt); las páginas de video individuales devuelven un stub anti-bot de 1.462 bytes por curl y fallan en el navegador, así que no sirven para leer descripciones. El ID de video de TikTok lleva la fecha en los 32 bits altos (BigInt(id) >> 32n = segundos Unix): sirve para ordenar y fechar sin abrir el video.
- Si ya hay un video sobre la misma noticia en el canal, no publiques sin la decisión de Jaime; si lo descubres después de publicar, repórtalo de inmediato con ambos ID y no borres nada hasta que él lo pida.

## Procedimiento de publicación verificado (2026-12-06, DJ-VID-20261206-004 v2)

- Subida del mp4 local a Postly: la importación por URL no descarga de 127.0.0.1 (el conector descarga desde la nube). Sirve el archivo con python3 -m http.server en un puerto local, y dentro del programa lee http://127.0.0.1:PORT/archivo.mp4, conviértelo a base64 y pásalo en data con file_name, type video/mp4 y una idempotency_key propia por versión. No imprimas el base64.
- Verifica la copia almacenada: descarga la URL que devuelve la biblioteca y compara SHA-256 con el máster antes de crear el post.
- Valida con validate_post y crea con publishing_mode publish_now, target_platforms = [ID del canal], media = objeto de la biblioteca, platform_posts tiktok con privacy_level PUBLIC_TO_EVERYONE e is_aigc true si la voz es sintética. Si la salida se corta, no repitas la creación: lista posts y localiza el creado.
- Tras publicar, confirma con get_post_status (effective_status published, success true) y con la actividad del día, y localiza el video en el perfil público (aparece a los pocos minutos; recarga).

## Lectura del 5 de diciembre de 2026 (espacio DragonJAR Todo)

- TikTok de la marca: nombre «DragonJAR.org», canal `0fa01b23-176f-4c00-b6ec-caac04cf1b73`, handle público `@dragonjar` (https://www.tiktok.com/@dragonjar). Esta es la cuenta del reel diario.
- Instagram de la marca: nombre `dragon.jar`, canal `28587355764244181`, handle `@dragon.jar`. No uses `@DragonJAR` en Instagram.
- La cuenta TikTok `dragonjarcon` es la conferencia, no el reel diario.

## Review notes

- Cuando se pida «un enlace nuevo» de una pieza ya publicada, recupéralo con agents__session_search sobre los hilos recientes y entrega la URL pública del post de TikTok (tiktok.com/@dragonjar/video/<id>); la página puente/staging entrega una
