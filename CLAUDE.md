# Portafolio Personal — Contexto para Claude Code

## Objetivo
Portafolio personal interactivo con animaciones fluidas. Debe verse como trabajo humano, no como template genérico de IA.

## Stack
- Next.js 15 (App Router, Server Components por defecto)
- TypeScript
- Tailwind CSS
- Framer Motion para animaciones
- shadcn/ui para componentes base

## Comandos
```bash
cd site
npm run dev       # http://localhost:3000
npm run build
npx tsc --noEmit  # type check
```

## Setup inicial
```bash
npx create-next-app@latest site --typescript --tailwind --app --src-dir --no-import-alias --yes
cd site
npm install framer-motion lucide-react
npx shadcn@latest init -y
npx shadcn@latest add button card badge separator -y
```

## Secciones planeadas
1. Hero — nombre, rol, CTA, animación de entrada staggered
2. Proyectos — grid de cards con hover animation
3. Stack técnico — iconos con tooltip
4. Contacto — links + formulario simple

## Reglas de diseño
- Usar skills en `.claude/skills/` como referencia
- NO usar paleta IA (cyan/purple gradients)
- NO centrar todo — layouts asimétricos
- Animaciones con `useInView` de Framer Motion (trigger al hacer scroll)
- `"use client"` solo donde haya hooks o event handlers
- Todo el copy debe pasar por el skill `humanizer`

## Fuentes
- Cargar SIEMPRE con `next/font/google`, nunca CDN link
- Elegir de las recomendaciones en `.claude/skills/frontend-design.md`
