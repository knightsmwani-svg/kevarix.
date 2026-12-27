# KEVARIX Technologies — public site

Brand-aligned landing (Intelligence Line, diagnose-first). Commercial front door is **Request an Assessment**. Existing clients enter through the Client portal.

## Hosting

Deployed as Cloudflare **Workers Static Assets** (`kevarix-site`).

**Live hostnames:**

- Site: https://kervarix.com · https://www.kervarix.com
- Client portal: authenticated entry for existing clients

Brand domain `kevarix.com` purchase is **canceled** — keep the live edge on `kervarix.com` until Kelvin opens a new decision. See Project vault `docs/vault/03-product/cloudflare-connect-checklist.md`.

## Public site

The marketing page does **not** render scored dashboards or fabricated KII results. Contact is email, WhatsApp, and LinkedIn. The Client portal is a subtle authenticated entry only.

Keep `index.html` and `public/index.html` byte-identical. Static assets (`favicon.svg`, `apple-touch-icon.png`, `og-image.png`, `robots.txt`, `sitemap.xml`) live in `public/`.

## Local / deploy

```bash
npx wrangler deploy
```

Source of truth: Project vault `docs/vault/01-brand/` + `docs/vault/04-website/`.
