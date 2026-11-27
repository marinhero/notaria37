# Notaría Pública No. 37 — sitio web

Sitio estático de una página hecho con [Hugo](https://gohugo.io/) (v0.170.1). Sin JavaScript ni recursos externos. Identidad gráfica en `BRAND.md`.

## Vista previa local

```
hugo server
```

Abra http://localhost:1313/.

## Publicar en GitHub Pages

1. Suba el repositorio a GitHub (`git push`).
2. En GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**. El flujo `.github/workflows/hugo.yml` compila (`hugo --minify --gc`) y publica en cada push a `main`.
3. Dominio propio: `static/CNAME` ya contiene `notaria37mich.com`. En **Settings → Pages → Custom domain** escriba el mismo dominio y active **Enforce HTTPS**.
4. En su proveedor de DNS apunte el dominio a GitHub Pages (registros A/AAAA del apex, o CNAME de `www` a `<usuario>.github.io`).

## Dónde editar

- **Datos de contacto** (teléfonos, WhatsApp, correo, dirección, mapa, sitio): sección `[params]` de `hugo.toml`. Se usan en la página, el pie y los datos estructurados (JSON-LD). `static/contacto.vcf` es una vCard 3.0 con finales de línea CRLF y se edita aparte.
- **Plantillas**: `layouts/` (parciales en `layouts/_partials/`). **Estilos**: `static/styles.css`.
- **Imágenes y tipografías**: `static/assets/` (se sirven en `/assets/...`).
- `robots.txt` y `sitemap.xml` los genera Hugo.

## Pendiente

- Horario de atención (no proporcionado; ver comentario `TODO` en `layouts/home.html`).
