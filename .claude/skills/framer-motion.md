# Skill: Framer Motion

Referencia de patrones de animación para Next.js con Framer Motion.

## Instalación
```bash
npm install framer-motion
```

## Animación de entrada staggered (hero section)
```tsx
import { motion } from 'framer-motion';

const container = {
  hidden: {},
  show: { transition: { staggerChildren: 0.12 } }
};

const item = {
  hidden: { opacity: 0, y: 24 },
  show: { opacity: 1, y: 0, transition: { duration: 0.5, ease: [0.16, 1, 0.3, 1] } }
};

<motion.div variants={container} initial="hidden" animate="show">
  <motion.h1 variants={item}>Título</motion.h1>
  <motion.p variants={item}>Subtítulo</motion.p>
  <motion.div variants={item}><button>CTA</button></motion.div>
</motion.div>
```

## Trigger al hacer scroll (useInView)
```tsx
'use client';
import { motion, useInView } from 'framer-motion';
import { useRef } from 'react';

export function AnimatedSection({ children }) {
  const ref = useRef(null);
  const inView = useInView(ref, { once: true, margin: '-80px' });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, y: 32 }}
      animate={inView ? { opacity: 1, y: 0 } : {}}
      transition={{ duration: 0.6, ease: [0.16, 1, 0.3, 1] }}
    >
      {children}
    </motion.div>
  );
}
```

## Hover en cards de proyectos
```tsx
<motion.div
  whileHover={{ y: -4, scale: 1.01 }}
  transition={{ duration: 0.2, ease: 'easeOut' }}
>
  {/* card content */}
</motion.div>
```

## Respetar prefers-reduced-motion
```tsx
import { useReducedMotion } from 'framer-motion';

const shouldReduce = useReducedMotion();
const transition = shouldReduce ? { duration: 0 } : { duration: 0.5 };
```

## Curvas de easing recomendadas
- Entrada suave: `[0.16, 1, 0.3, 1]` (ease out expo)
- Salida: `[0.4, 0, 1, 1]`
- NO usar bounce ni elastic — se ven poco profesionales

## "use client" requerido
Todos los componentes que usen `motion.*`, `useInView`, `useReducedMotion` deben tener `"use client"` al inicio.
