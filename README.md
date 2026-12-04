# gines.city

Página de entrada de gines.city: qué es y una tarjeta por proyecto (transparencia.gines.city y callejero.gines.city).

Estático, sin compilación: todo está en `public/`.

- Worker `gines-city` con recursos estáticos en el dominio gines.city (configuración en `wrangler.jsonc`).
- Se despliega solo con Cloudflare Workers Builds: cada push a `main` ejecuta `npx wrangler deploy`; el resto de ramas suben una versión de prueba (`npx wrangler versions upload`) sin tocar la web.
- A mano, si hiciera falta: `npx wrangler deploy`.

Prueba en local: `npx wrangler dev`.

Licencia: AGPL-3.0-or-later, como [TransparenciaCiudadana](https://github.com/Gines-City/TransparenciaCiudadana). Ver `LICENSE`.
