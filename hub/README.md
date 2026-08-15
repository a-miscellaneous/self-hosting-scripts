# Hub

Apex + `hub.` link dashboard (Next.js behind nginx).

**Status: compose template only.** Needs local app sources:

- `./nextjs-hub/` — Next.js app (`NEXT_PUBLIC_MAIN_DOMAIN`)
- `./nginx/` — reverse proxy to the Next container

On the server these live under `/root/projects/hub/`. This repo does not vendor that source.

## Traefik

- `https://hub.${MAIN_DOMAIN}` → hub nginx
- Apex `https://${MAIN_DOMAIN}/…` → permanent redirect to `https://hub.${MAIN_DOMAIN}/…`

```bash
cp .env.example .env
# ensure nextjs-hub/ and nginx/ exist, then:
docker compose up -d --build
```

Add a new tile: edit `nextjs-hub/src/app/page.tsx` `subdomains` array and drop `public/<name>.svg`, then rebuild.
