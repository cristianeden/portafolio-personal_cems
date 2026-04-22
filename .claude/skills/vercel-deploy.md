# Skill: Vercel Deploy

Guía para hacer deploy del portafolio a Vercel.

## Verificar build antes de subir
```bash
cd site
npm run build
# Si pasa sin errores, proceder
```

## Opción 1: Vercel CLI (recomendado)
```bash
cd site
npx vercel --yes
# Primera vez: pedirá login con GitHub/email
# Siguientes veces: deploy instantáneo
```

## Opción 2: Conectar repo de GitHub a Vercel
1. Sube el código a GitHub: `git push origin main`
2. Entra a vercel.com → New Project
3. Importa el repositorio
4. Framework preset: Next.js (auto-detectado)
5. Root directory: `site` (si el proyecto vive en subcarpeta)
6. Deploy → URL lista en ~60 segundos

## Variables de entorno
Si el portafolio usa alguna API key (formulario de contacto, etc.):
- En Vercel Dashboard → Project → Settings → Environment Variables
- Agregar las mismas que están en `.env.local`

## Dominio personalizado
- En Vercel Dashboard → Project → Settings → Domains
- Agregar dominio propio o usar el `*.vercel.app` gratuito

## Redeploy automático
Cada `git push` a `main` dispara un deploy automático si el repo está conectado a Vercel.
