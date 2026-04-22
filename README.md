# Portafolio Personal

Portafolio personal interactivo construido con Next.js 15, Tailwind CSS y Framer Motion.

## Stack
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Framer Motion (animaciones)
- shadcn/ui (componentes)

## Setup

```bash
npx create-next-app@latest site --typescript --tailwind --app --src-dir --no-import-alias --yes
cd site
npm install framer-motion lucide-react
npx shadcn@latest init -y
```

## Estructura planeada
- Hero con animación de entrada
- Sección de proyectos con cards animadas
- Sección de habilidades / stack técnico
- Sección de contacto
- Diseño responsivo mobile-first

## Deploy
Vercel (recomendado) — `npx vercel --yes` desde `/site`
