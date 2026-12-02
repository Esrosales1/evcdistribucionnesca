# Web de EVC Distribuciones C.A.

Página de una sola pieza para EVC Distribuciones C.A. (RIF J-410180315), distribuidor de Cuajo BIXA en Venezuela.

Fuentes:
- *Catálogo BIXA Venezuela 2026* de Corporación Cubix, C.A. (fabricante): productos, dosis, rendimientos, empaques y fotos.
- Logo de EVC Distribuciones (verde y blanco).
- *Brief Estratégico de Marca* (29-10-2026) e *Investigación de Contenido* (18-11-2026): mensajes, tono, objeciones y combo.

Cuando el brief y el catálogo no coinciden (fabricante, dosis de 1:150.000, quimosina, onoto), manda el catálogo.

## Archivos

- `public/index.html`: la página completa (estilos y código dentro del mismo archivo).
- `public/img/`: logo de EVC, logo BIXA y fotos de producto sacadas del catálogo, en WebP.
- `vista-previa/`: archivo HTML con las imágenes incrustadas para revisar la página sin publicarla, y capturas. No se publica.
- `public/404.html`, `public/robots.txt`, `public/_headers`.
- `wrangler.jsonc`: para publicarla en Cloudflare con `npx wrangler deploy` desde la raíz de este repositorio.

## Pendientes con el cliente

1. ~~Número de WhatsApp~~: listo, +58 416-2528766 (variable `WA_NUMBER` al final de `public/index.html`).
2. **Permiso para usar las fotos y el logo de BIXA** del catálogo de Corporación Cubix en la web de EVC.
3. **«Distribuidor oficial / autorizado / exclusivo»**: la web dice «distribuidor de Cuajo BIXA» hasta confirmarlo.
4. **Precios, mínimos de compra y envío**: la web remite a WhatsApp.
5. **Pestaña «Más insumos»** (lactasa, yogur, cúrcuma, sabores, empaques): vienen del brief, no del catálogo BIXA. Confirmar que EVC los vende o quitarla.
6. **Fotos propias**: queseras, clientes y almacén de EVC.
7. **Combo «Cuaja + Colorea»** y la firma «Lo que le pones a tu leche se nota en tu queso»: confirmar que están aprobados.
8. **Testimonios** de queseros con permiso (no hay sección de testimonios hasta tenerlos).
9. **Dominio**: configurado `evcdistribuciones.elisarosales.com` (y con www) en `wrangler.jsonc`; falta publicar. Si EVC compra su propio dominio, agregarlo ahí. Medición: Google Tag Manager / píxel de Meta, pendiente.

## Notas de contenido

- Claims según el brief §22 y §34: «colorante vegetal de onoto» / «de origen natural», nunca «100 % natural», «el mejor» ni «garantizado».
- EVC aparece siempre como distribuidor, nunca como fabricante.
- La calculadora usa la dosis por 100 L y el rendimiento por envase de los 7 coagulantes del catálogo BIXA 2026, con la declaración de dosis de referencia.
- No se usa el contacto de Corporación Cubix que trae el catálogo (es para quien quiere distribuir BIXA, no para clientes de EVC).
