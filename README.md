# CoachApp MVP (HTML estático)
MVP sin backend para gestionar clientes y sesiones. Guarda datos en LocalStorage del navegador.
Fecha de creación: 2025-08-12

## Cómo desplegar en Vercel (recomendado)
1. Crea un repositorio en GitHub y sube **index.html** (este archivo).
2. Entra a https://vercel.com → New Project → Importa tu repo.
3. Framework: **Other** (estático). Build command: *(vacío)*. Output: **.**
4. Deploy. Vercel te dará una URL pública.

## Alternativa: GitHub Pages
1. En tu repo, Settings → Pages → Source: **Deploy from a branch** → Branch: **main** y carpeta **/**.
2. Guarda. Te aparecerá la URL pública en unos minutos.

## Alternativa: Netlify (drag & drop)
1. Ve a https://app.netlify.com/drop y suelta el **ZIP** o la carpeta con index.html.

## Personalización
- Cambia el título y estilos en el `<head>`.
- Los datos se exportan con el botón **Exportar datos (.json)**.
- Para persistencia real (multi-dispositivo), conecta una API o usa servicios como Supabase/Xano (opcional).
