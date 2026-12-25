# RedstoneRepublic — Sitio web

Landing oficial de **RedstoneRepublic**, estudio de desarrollo de software por proyectos en Colombia.

**Código que enciende ideas.**

- Sitio: [www.redstonerepublic.dev](https://www.redstonerepublic.dev)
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

## Publicación

El sitio se publica con **GitHub Pages** desde la rama `main` (raíz `/`) y usa el dominio personalizado `www.redstonerepublic.dev` (archivo `CNAME`). No hay paso de build.

### DNS (Hostinger u otro proveedor)

| Tipo | Nombre | Valor |
|---|---|---|
| `CNAME` | `www` | `redstonerepublic.github.io` |
| `A` | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `AAAA` (opcional) | `@` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |

Con el dominio personalizado en `www`, los registros `A`/`AAAA` del apex hacen que GitHub redirija `redstonerepublic.dev` → `www.redstonerepublic.dev`. Elimina cualquier registro `A` previo del apex (por ejemplo, la IP de parking) y no uses comodines `*`.

### GitHub Pages

- *Settings → Pages*: Source `Deploy from a branch`, rama `main`, carpeta `/`.
- Custom domain: `www.redstonerepublic.dev`.
- *Enforce HTTPS*: activado.
- Verificación de dominio (recomendada): *Organization Settings → Pages → Add a domain* y añade el TXT `_github-pages-challenge-RedstoneRepublic` que indique GitHub.

También puede desplegarse en Vercel, Netlify, Cloudflare Pages o cualquier hosting estático (sin comando de build, salida `/`).

## Pendientes

- [ ] **Correo:** el CTA usa `hola@redstonerepublic.dev`. Crea el buzón/alias (con sus registros MX/SPF) o cambia el correo en `index.html` (aparece 6 veces).
- [ ] **DNS del apex:** sustituir el registro `A @` de parking por los cuatro de GitHub Pages (tabla anterior) para que `redstonerepublic.dev` redirija a `www`.
- [ ] **GitHub de la organización:** avatar, biografía y URL.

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
