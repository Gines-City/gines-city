# gines.city

Página de entrada de gines.city: qué es y enlaces a Transparencia Ciudadana (transparencia.gines.city).

Estático, sin compilación: todo está en `public/`.

- Cloudflare Pages: directorio de salida `public`, sin comando de compilación.
- Desplegado como Worker con recursos estáticos en el dominio gines.city: `npx wrangler deploy` (usa `wrangler.jsonc`).

Prueba en local: `npx wrangler dev`.
