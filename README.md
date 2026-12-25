# RedstoneRepublic — Sitio web

Landing oficial de **RedstoneRepublic**, estudio de desarrollo de software por proyectos en Colombia.

**Código que enciende ideas.**

- Sitio: [redstonerepublic.dev](https://redstonerepublic.dev)
- Organización: [github.com/RedstoneRepublic](https://github.com/RedstoneRepublic)

Sitio estático en HTML, CSS y JavaScript, sin frameworks, sin build y sin dependencias. La raíz de este repositorio es la raíz del sitio.

## Contenido

```
index.html          Contenido, metadatos, Open Graph y JSON-LD
styles.css          Sistema visual, responsive y movimiento reducido
main.js             Header al hacer scroll, aparición de bloques y año del footer
CNAME               Dominio para GitHub Pages
robots.txt          Indexación
sitemap.xml         Mapa del sitio
assets/
  favicon.svg · apple-touch-icon.png
  img/og-image.png  Imagen para redes (1200×630)
  img/team-*.jpg    Avatares del equipo
  fonts/            Space Grotesk, Inter, JetBrains Mono (woff2) + licencias OFL
```

## Ver en local

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publicar

Cualquier hosting estático sirve; no hay paso de build.

- **Vercel / Netlify / Cloudflare Pages:** importar el repositorio, framework «Other», sin comando de build, directorio de salida `/`.
- **GitHub Pages:** *Settings → Pages → Deploy from a branch* (`main`, `/`). El archivo `CNAME` ya contiene `redstonerepublic.dev`; añade en tu proveedor DNS los registros que indique GitHub y activa *Enforce HTTPS*.
- **Hostinger u otro hosting con cPanel:** subir el contenido del repositorio a `public_html/`.

### Antes de publicar

- [ ] **Correo:** el CTA usa `hola@redstonerepublic.dev`. Crea el buzón/alias (o cambia el correo en `index.html`; aparece 6 veces) antes de publicar.
- [ ] **Dominio:** apunta `redstonerepublic.dev` al hosting elegido y activa HTTPS.
- [ ] **GitHub de la organización:** sube un avatar, completa la biografía y la URL.

## Detalles técnicos

- Sin peticiones a la API de GitHub en tiempo de ejecución: los datos de los colaboradores son estáticos y editables en `index.html`.
- Fuentes autoalojadas (≈ 250 KB) con `font-display: swap`; sin peticiones a terceros.
- Imagen Open Graph, favicon e icono de iOS incluidos.
- Accesibilidad: un solo `h1`, jerarquía de encabezados correcta, foco visible, enlace «Saltar al contenido», contraste AA y soporte de `prefers-reduced-motion`. Sin JavaScript el contenido sigue siendo visible.
- Verificado con axe-core (WCAG 2.0/2.1 A + AA + buenas prácticas): 0 violaciones en escritorio y móvil.

## Créditos y licencias

- **Fuentes:** Space Grotesk (Florian Karsten), Inter (Rasmus Andersson) y JetBrains Mono (JetBrains) — SIL Open Font License 1.1. Licencias en `assets/fonts/licenses/`.
- **Avatares:** imágenes públicas de perfil de GitHub de [@ClusterMax](https://github.com/ClusterMax) y [@JohnMarulanda](https://github.com/JohnMarulanda).
- **Icono de GitHub:** Octicons (MIT).

RedstoneRepublic es una marca independiente, sin afiliación con Mojang Studios ni Microsoft.
