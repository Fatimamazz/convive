# Convive — Web

Sitio estático de [Convive](mailto:hola@getconvive.com): la capa de transparencia con IA para comunidades de propietarios.

- `public/index.html` — landing de producto
- `public/inversores.html` — página para inversores
- `wrangler.jsonc` — configuración de despliegue en Cloudflare (Workers + assets estáticos)

## Desplegar en Cloudflare

Hay dos formas. La **A** es la más rápida si tienes cuenta de Cloudflare.

### A) Desde tu ordenador con Wrangler (CLI)

```bash
cd convive
npm install
npx wrangler login      # abre el navegador y autoriza tu cuenta (solo la 1ª vez)
npm run deploy          # despliega a convive.<tu-subdominio>.workers.dev
```

Para probar sin desplegar de forma permanente:

```bash
npm run dev             # servidor local en http://localhost:8787
npm run preview         # despliegue temporal de preview (cuenta temporal, sin login)
```

### B) Desde el panel de Cloudflare conectando el repositorio (Git)

1. Entra en **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Selecciona este repositorio y la rama.
3. Configura:
   - **Root directory (advanced):** `convive`
   - **Build command:** *(vacío)*
   - **Build output directory:** `public`
4. **Save and Deploy**. Cada push a la rama vuelve a desplegar automáticamente.

## Dominio propio

Una vez desplegado, en Cloudflare → tu proyecto → **Custom domains / Domains & Routes**,
añade `getconvive.com` (o el dominio que uses). Cloudflare gestiona el DNS y el SSL automáticamente.
