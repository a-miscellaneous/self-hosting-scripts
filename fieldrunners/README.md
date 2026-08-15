# Fieldrunners

HTML5 Fieldrunners preservation build behind Traefik.

**Game assets + Dockerfile live in a private repo** — this folder only documents the Traefik wrap used on the host.

- Private source: `a-miscellaneous/fieldrunner-private`
- Live pattern: `/root/projects/fieldrunners` with `MAIN_DOMAIN` in `.env`

## Deploy (on server)

```bash
# clone or sync the private game repo into /root/projects/fieldrunners
cp .env.example .env   # MAIN_DOMAIN=your.domain
docker compose up -d --build
```

Compose below matches the Traefik labels in the private repo’s `docker-compose.yml`.

Open `https://fieldrunners.${MAIN_DOMAIN}`.

Add a hub tile: hub `subdomains` += `fieldrunners` + `public/fieldrunners.svg`, rebuild hub.
