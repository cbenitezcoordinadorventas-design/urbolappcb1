# URBOL — Aplicaciones web

Archivos listos para publicar (HTML estático, sin instalación ni compilación):

| Archivo | Qué es | Quién lo usa |
|---|---|---|
| `index.html` | Formulario "Descubre tu Terreno Ideal" (Nuevo Arroyito y URBOL ESTE) | Prospectos |
| `cotizador.html` | Cotizador Comercial URBOL | Asesores (uso interno) |

## Publicar en GitHub Pages

1. Cree una cuenta en https://github.com y un repositorio nuevo (por ejemplo `urbol-app`). Con el plan gratuito, el repositorio debe ser **público**.
2. En el repositorio: **Add file → Upload files**, suba `index.html` y `cotizador.html` (y este `README.md`) y pulse **Commit changes**.
3. Vaya a **Settings → Pages**. En **Source** elija **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y pulse **Save**.
4. En 1 a 3 minutos la página queda en:
   - Formulario: `https://SU-USUARIO.github.io/urbol-app/`
   - Cotizador: `https://SU-USUARIO.github.io/urbol-app/cotizador.html`

## Qué puede editar

- **Número de WhatsApp del asesor:** en `index.html`, busque `const WA='59164595565'` (código de país 591 + número).
- **Rangos y condiciones comerciales:** en `index.html`, funciones `evalBudget` y `evalLead`, y las constantes `RG` y `refc`/`refk`.
- **Precios del cotizador:** se ingresan dentro de la app, en "Parámetros de precio". Se guardan solo en el navegador de cada asesor. Los valores que trae por defecto son de ejemplo.

## Notas

- Las páginas cargan React, Tailwind y la tipografía desde internet (CDN), así que necesitan conexión.
- Los datos del formulario no se guardan en ningún servidor: llegan al asesor solo si el cliente toca "Enviar por WhatsApp".
- El cotizador es de uso interno: en un repositorio público cualquiera con el enlace puede abrirlo. Si prefiere mantenerlo privado, no lo suba.
