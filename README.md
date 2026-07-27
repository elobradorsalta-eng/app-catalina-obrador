# App de Fidelización · Catalina's Café + El Obrador

Prototipo funcional en React + Tailwind CSS. Incluye las 22 pantallas del cliente y de la app de caja, con los logos reales embebidos.

## Opción A — Desplegar YA en Vercel (sin instalar nada)

El archivo `index.html` es autónomo: trae React, Tailwind, los íconos y los logos adentro.

1. Entrá a https://vercel.com e iniciá sesión.
2. "Add New… → Project" y subí esta carpeta (o solo `index.html`), o arrastrala en https://vercel.com/new
3. Vercel la publica como sitio estático. Listo: ya tenés tu URL para compartir.

También podés abrir `index.html` directamente en cualquier navegador (doble clic).

> Nota: `index.html` usa las versiones CDN de React/Tailwind/Babel, ideales para mostrar y compartir. Para producción real conviene la Opción B (build optimizado).

## Opción B — Proyecto React con build (Vite)

Para integrarlo a un proyecto real y optimizado:

1. `npm create vite@latest mi-app -- --template react`
2. `cd mi-app && npm install`
3. Copiá `App.jsx` a `src/App.jsx` (reemplazando el existente).
4. En `index.html` de Vite, dentro de `<head>`, agregá los `<link>` de Tabler Icons y Playfair Display, y en `<body>` el CDN de Tailwind (o configurá Tailwind por PostCSS):
   - `<script src="https://cdn.tailwindcss.com"></script>`
   - `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@2.47.0/tabler-icons.min.css">`
   - `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;1,500&display=swap">`
5. `npm run dev` para probar, `npm run build` para producir, y desplegá en Vercel (detecta Vite automáticamente).

## Notas

- Es un prototipo de diseño y flujo: los datos son de ejemplo y no hay backend todavía.
- Paleta Warm Minimalist: Crema #FBF9F5, Espresso #2B1E1A, Terracota #C87A51, Verde Salvia #7A8B7B.
- La lógica de negocio (reglas 9+1, Desafío Dual, validación, etc.) está en el documento de especificación que acompaña a este proyecto.
