# Plantilla: menú digital (Astro 7.4 + Tailwind 4)

## Para un cliente nuevo

1. Copia esta carpeta con el nombre del cliente.
2. Edita `src/data/site.json`: nombre, WhatsApp (con 53, sin +), moneda, horario, dirección y menú.
3. Cambia los colores en `src/styles/global.css` (bloque @theme).
4. `npm install` (solo la primera vez), luego `npm run dev` para ver el sitio.
5. `npm run build` crea la carpeta `dist`. Sube su CONTENIDO a `public_html` en Hostinger.

Si el sitio no va en la raíz del dominio, añade `base: "/carpeta"` en astro.config.mjs.
