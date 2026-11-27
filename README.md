# Notaría Pública No. 37 — sitio web

Sitio estático de una página (HTML + CSS, sin JavaScript ni recursos externos). Identidad gráfica en `BRAND.md`.

## Vista previa local

```
python3 -m http.server 8037
```

Abra http://localhost:8037/

## Publicar en GitHub Pages

1. Suba el repositorio a GitHub (`git push`).
2. En GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`**.
3. Dominio propio: el archivo `CNAME` ya contiene `notaria37mich.com`. En **Settings → Pages → Custom domain** escriba el mismo dominio y active **Enforce HTTPS**.
4. En su proveedor de DNS apunte el dominio a GitHub Pages (registros A/AAAA del apex, o CNAME de `www` a `<usuario>.github.io`).

## Notas

- Todas las rutas de `index.html` y `styles.css` son relativas. `404.html` usa URLs absolutas (`https://notaria37mich.com/...`) porque en un dominio propio se sirve desde cualquier profundidad de ruta. Si cambia el dominio, actualícelas.
- Pendiente de contenido: horario de atención (ver comentario `TODO` en `index.html`).
- `contacto.vcf` es una vCard 3.0 con finales de línea CRLF.
- El año del pie de página (2026) está escrito a mano.
