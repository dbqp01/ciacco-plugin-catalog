# Catálogo de complementos de Ciacco

Catálogo experimental para probar el descubrimiento y la instalación desde **Plugins y repositorios**.

- Registro para Ciacco: https://raw.githubusercontent.com/dbqp01/ciacco-plugin-catalog/main/registry.json
- YouTube Music Bridge 0.5.1: descriptor comunitario de dbqp01 con servicio externo gestionado, catálogo, letras, descargas, playlists, Me gusta, suscripciones y credencial local descubierta desde el sidecar. Reproduce mediante un proxy local `Range`/`206` con caché en memoria y rangos completos resueltos en segundo plano; las portadas se sirven por `/v1/artwork/{id}` con caché y los metadatos se completan cuando YouTube Music los expone. El ZIP contiene únicamente el manifiesto, disponible también como archivo legible en `descriptors/ytm-bridge/manifest.json`.
- El paquete se verifica con el SHA-256 indicado en el catálogo. La ficha declara también el servicio externo (`service.artifacts`): tras la confirmación explícita del usuario, Ciacco descarga los ejecutables publicados en la release `dbqp01/ciacco-ytm-bridge` v0.5.1, verifica sus huellas, arranca el sidecar y lo supervisa. Consultar el catálogo no descarga ni ejecuta nada.
- Este repositorio no distribuye binarios, medios, cookies, tokens ni datos de cuenta. El bridge vive aparte bajo GPL-3.0-or-later y no es una integración oficial de YouTube. La ficha y los binarios publicados no garantizan disponibilidad futura de YouTube Music.

El descriptor es GPL-3.0-or-later. El reproductor Ciacco conserva su licencia MIT. Véase LICENSE.
