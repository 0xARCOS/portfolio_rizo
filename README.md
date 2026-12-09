# RIZO — Catálogo de Portafolios Urbanos

Catálogo web de formatos de portafolio a medida para creativos urbanos (fotógrafos, diseñadores gráficos y tatuadores), con una demo navegable de cada formato. Lema: *Portafolios que venden antes de hablar*.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

## Qué incluye

**Página de catálogo (`/`)**: cabecera con los tipos de cliente, marquee animado, rejilla con los tres formatos disponibles (cada tarjeta muestra una vista previa esquemática, descripción, características y plazo de entrega) y pie con contacto.

**Demos de cada formato:**

| Ruta | Formato | Cliente | Contenido |
| --- | --- | --- | --- |
| `/demo/fotografo` | Flash Gallery | Fotógrafo urbano | Hero a pantalla completa, grid editorial de 3 columnas, about minimalista |
| `/demo/disenador` | Print Brand | Diseñador gráfico | Hero tipográfico, paleta de color, showcases de proyectos |
| `/demo/tatuador` | Ink Canvas | Tatuador / artista | Hero, galería de flash, bio, formulario de reserva |

El formulario de reserva de la demo de tatuador es solo de muestra: al enviarlo enseña un mensaje de confirmación, sin enviar datos.

Los formatos se definen en `src/data/portfolios.ts`, por lo que añadir uno nuevo consiste en añadir su entrada y su página de demo.

## Tecnologías

- Next.js 14 (App Router) + React 18
- TypeScript
- Tailwind CSS 3 (paleta propia en `tailwind.config.ts`), `clsx` y `tailwind-merge`
- Fuentes Geist / Geist Mono locales

## Estructura

```
src/
├── app/
│   ├── page.tsx              # Catálogo
│   ├── layout.tsx
│   └── demo/{fotografo,disenador,tatuador}/page.tsx
├── components/
│   ├── catalog/              # CatalogGrid, CatalogCard, ClientBadge
│   ├── demo/                 # Secciones de cada demo + DemoHeader
│   └── ui/                   # Button, Marquee, SectionLabel
├── data/portfolios.ts        # Definición de los formatos
└── lib/utils.ts
```

## Ejecutar en local

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # build de producción
npm start       # sirve el build
npm run lint
```

## Despliegue

Proyecto Next.js estándar sin configuración especial: se puede desplegar directamente en Vercel o en Netlify importando el repositorio.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
