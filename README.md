# AMB Digital — sitio web

Web corporativa de AMB Digital, construida con [Astro](https://astro.build) (HTML estático, sin frameworks pesados) siguiendo el diseño de `Info web ambdigital/design_handoff_amb_digital`.

## Comandos

```sh
npm install
npm run dev       # servidor local en localhost:4321
npm run build     # genera ./dist para producción
npm run preview   # previsualiza el build de producción
```

## Estructura

- `src/pages/` — las 4 rutas reales: `/`, `/servicios`, `/precios`, `/contacto` (+ `/contacto/gracias`, `/aviso-legal`, `/privacidad`, `/cookies`, `404`)
- `src/components/` — cabecera, pie, CTA final y secciones de cada página
- `src/layouts/Layout.astro` — `<head>`, SEO, Open Graph y JSON-LD
- `src/lib/site.ts` — datos de contacto (WhatsApp, email, Instagram) en un único sitio
- `public/images/` — icono de marca y capturas de los dos proyectos de ejemplo

## Formulario de contacto

Usa **Netlify Forms** (gratis en el plan de Netlify, sin backend ni API keys que mantener): el `<form name="contacto" data-netlify="true">` de `/contacto` se detecta automáticamente al hacer `npm run build` y desplegar en Netlify. Incluye:

- Honeypot (`empresa-web`) contra spam automático
- Casilla de consentimiento RGPD obligatoria
- Validación nativa: nombre y teléfono obligatorios, teléfono con patrón español
- Redirección a `/contacto/gracias` al enviar

Los envíos aparecen en el panel de Netlify → **Forms**. Para recibir un email por cada envío, activar una notificación en Netlify → Site settings → Forms → Form notifications → Email notification.

## Desplegar en Netlify

1. Sube este proyecto a un repositorio Git (GitHub/GitLab/Bitbucket).
2. En Netlify: **Add new site → Import an existing project**, conecta el repo.
3. Build command: `npm run build` · Publish directory: `dist` (ya configurado en `netlify.toml`).
4. Configura el dominio `ambdigital.es` en Netlify → Domain settings.

## Pendiente antes de publicar (importante)

1. **Datos legales**: el nombre (Alex Mellado Berloso) y el NIF (47133914Z) ya están en `src/pages/aviso-legal.astro` y `src/pages/privacidad.astro`. Falta solo el **domicilio fiscal** a efectos de notificaciones (obligatorio por LSSI-CE y RGPD) — buscar `[Dirección completa...]` en ambos archivos y sustituirlo en cuanto lo tengas.
2. **Notificación del formulario**: activar el email de aviso en Netlify (Site settings → Forms → Form notifications → Email notification) para no perderte ningún contacto.
3. Si en algún momento se instala Google Analytics u otra herramienta de medición, actualizar `src/pages/cookies.astro` con el detalle de cookies y añadir un banner de consentimiento previo.
4. Cuando tengas el CIF (si en el futuro constituyes una sociedad), sustituir el NIF por el CIF en los mismos dos archivos.
