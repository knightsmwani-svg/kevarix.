# KEVARIX Technologies — public site

Brand-aligned landing (Intelligence Line, diagnose-first). Live CTAs and thin portal entry point at the interim API edge.

## Hosting

Deployed as Cloudflare **Workers Static Assets** (`kevarix-site`).

**Interim live hostnames (locked):**

- Site: https://kervarix.com · https://www.kervarix.com
- API edge: https://api.kervarix.com (Worker proxy → Render)

Brand domain `kevarix.com` purchase is **canceled** — keep live edge on `kervarix.com` until Kelvin opens a new decision. See Project vault `docs/vault/03-product/cloudflare-connect-checklist.md`.

## Honest API wire

Public site does **not** render scored dashboards. It links honestly to:

| Entry | URL | Purpose |
| --- | --- | --- |
| Client portal | https://api.kervarix.com/portal | Thin authenticated founder/client overview (JWT) |
| API reference | https://api.kervarix.com/docs | OpenAPI / Swagger |
| Live health | https://api.kervarix.com/health | Service readiness |

Commercial front door remains **Request an Intelligence Assessment** (email / WhatsApp / LinkedIn). Portal is authenticated entry only — no fabricated KII scores on the marketing page.

## Local / deploy

```bash
npx wrangler deploy
```

Source of truth: Project vault `docs/vault/01-brand/` + `docs/vault/04-website/`.
