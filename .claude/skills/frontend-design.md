# Skill: Frontend Design

Guía de diseño para construir interfaces que se vean hechas por humanos, no por IA.

## Reglas anti-slop (lo que NO hacer)
- No usar gradientes cyan-to-purple ni fondos oscuros con neon
- No centrar todo — los layouts asimétricos se ven más intencionales
- No repetir el mismo card pattern (ícono + título + texto) más de 3 veces seguidas
- No usar Inter, Roboto, Arial o fuentes del sistema como tipografía principal
- No usar glassmorphism en todo — úsalo con moderación si acaso

## Tipografía
Cargar SIEMPRE con `next/font/google`. Opciones sólidas:
- Display: Playfair Display, Fraunces, DM Serif Display
- Body: DM Sans, Plus Jakarta Sans, Instrument Sans
- Mono: JetBrains Mono, Fira Code

Escala tipográfica (rem): 0.75 / 0.875 / 1 / 1.125 / 1.25 / 1.5 / 1.875 / 2.25 / 3 / 3.75

## Paletas recomendadas para portafolios
- Neutral + acento cálido: slate oscuro + amber/orange
- Minimalista: zinc + blanco roto + negro
- Editorial: crema + negro intenso + rojo
- Tech sobrio: gris azulado + índigo suave

## Espaciado — escala de 4px
4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128

## Copy humano
Variar longitud de frases. Combinar oraciones cortas con párrafos más largos.
Evitar: "leverage", "innovative", "cutting-edge", "dive into", "seamlessly", "elevate".

## Layout
- CSS Grid para layouts de página, Flexbox para componentes lineales
- Mobile-first: diseña a 375px primero
- Breakpoints: sm:640 md:768 lg:1024 xl:1280 2xl:1536
