# Catálogo de complementos de Ciacco

Catálogo experimental para probar el descubrimiento y la instalación desde **Plugins y repositorios**.

- Registro para Ciacco: https://raw.githubusercontent.com/dbqp01/ciacco-plugin-catalog/main/registry.json
- YouTube Music Bridge 0.5.2: descriptor comunitario de dbqp01 con servicio externo gestionado, catálogo, letras, descargas, playlists, Me gusta, suscripciones, login OAuth device y credencial local descubierta desde el sidecar. Reproduce mediante un proxy local `Range`/`206` prefiriendo Opus 251 (48 kHz) con respaldo AAC 140; las portadas se sirven por `/v1/artwork/{id}?v=2` en alta resolución con caché y los metadatos se completan cuando YouTube Music los expone. El ZIP contiene únicamente el manifiesto, disponible también como archivo legible en `descriptors/ytm-bridge/manifest.json`.
- Deezer, TIDAL y Qobuz 0.1.0: sidecars comunitarios con servicio gestionado y ejecutable autónomo publicado en sus repositorios externos. El ZIP contiene solo el manifiesto; cada ficha declara capacidades, dominios y cuenta/calidad requeridas. Deezer y Qobuz usan login por navegador temporal; TIDAL usa OAuth device. Ninguno devuelve una muestra de 30 s como canción completa.
- Spotify 0.0.1: iteración de catálogo e importación con OAuth PKCE para cuentas Free o Premium. El ZIP contiene solo el manifiesto y el ejecutable se publica en `dbqp01/ciacco-spotify`; el audio completo todavía no está incluido en esta versión.
- El paquete se verifica con el SHA-256 indicado en el catálogo. La ficha declara también el servicio externo (`service.artifacts`): tras la confirmación explícita del usuario, Ciacco descarga los ejecutables publicados en la release `dbqp01/ciacco-ytm-bridge` v0.5.2, verifica sus huellas, arranca el sidecar y lo supervisa. Consultar el catálogo no descarga ni ejecuta nada.
- Este repositorio no distribuye binarios, medios, cookies, tokens ni datos de cuenta. El bridge vive aparte bajo GPL-3.0-or-later y no es una integración oficial de YouTube. La ficha y los binarios publicados no garantizan disponibilidad futura de YouTube Music.

El descriptor es GPL-3.0-or-later. El reproductor Ciacco conserva su licencia MIT. Véase LICENSE.
