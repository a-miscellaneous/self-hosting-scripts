# Glances

Host + Docker metrics UI ([nicolargo/glances](https://github.com/nicolargo/glances)).

Protected with Traefik `logs-auth` middleware.

```bash
cp .env.example .env
docker compose up -d
```

Open `https://glances.${MAIN_DOMAIN}`.
