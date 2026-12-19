# Since México: reglas propias de agenciasincemarketing.mx

Sitio de Since para México. Nació el 2026-12-18 como copia de `since-web` (Colombia) con todo el texto reescrito para México. Las reglas comunes del equipo están en las skills (protocolo del equipo, `metodo-web`, `redaccion-geo`).

## Publicación

- GitHub Pages con GitHub Actions (`.github/workflows/publicar.yml`, igual que since-ecuador). Dominio en `CNAME`: `agenciasincemarketing.mx`, registrado en Hostinger.
- Push y cambios de DNS: solo con el sí de la persona que dirige el trabajo.

## Datos del negocio en este sitio

- WhatsApp: +52 1 999 904 9023 (`whatsapp_numero` y `telefono_visible` en `_config.yml`).
- Precio confirmado: manejo de redes sociales desde $9,500 MXN + IVA al mes (de `since-tema/_data/paises.yml`). Ningún otro precio en MXN está confirmado: los demás servicios dicen «se cotiza».
- Sin dirección física publicada. Mercado: solo México.
- Cliente de referencia en México: Servicios Dentales Personalizados (Nezahualcóyotl), https://serviciosdentalespersonalizados.mx/.

## Medición

- GTM `GTM-M4VNX5ZP` (cuenta «Since» de Tag Manager), solo carga en el dominio real.
- GA4 `G-7XN6EH6NFP` (propiedad «Since México - agenciasincemarketing.mx», cuenta Since).
- Clarity `zv8wxwp3zt`.
- Search Console: propiedad de dominio `agenciasincemarketing.mx` (cuenta soysebastianrincon@gmail.com), registro TXT agregado en Hostinger el 2026-12-18; la verificación espera a que el DNS se propague.
- Pixel de Meta: pendiente (falta elegir el portafolio de Meta Business).
- Repo: soysebastianrincon-del/since-mexico (privado). GitHub Pages y DNS del dominio: pendientes del sí de Sebastián.

## Reglas de contenido

- Similitud de texto con Colombia y Ecuador menor a 0,30 (regla de Julián). No copiar párrafos de `since-web`.
- `casos-exito-latinoamerica`, `testimonios-de-clientes`, `recursos-gratuitos` y `autor/*` tienen canonical hacia Colombia.
- Las ciudades usan `estado`, `lat` y `lng` en el front matter para el schema.
- Nunca descuentos ni promociones. Tono directo, tuteo y español de México (celular, platicar, cotizar).
