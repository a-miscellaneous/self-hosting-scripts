# Traefik

Reverse proxy + automatic TLS (HTTP ACME challenge) + Docker provider on network `traefik_proxy`.

## Setup

1. `cd traefik`
2. `cp .env.example .env` and set:
   - `MAIN_DOMAIN` — e.g. `example.com`
   - `USER_AUTH` — htpasswd user for the dashboard / shared `logs-auth` middleware:

```bash
htpasswd -nb username "password" | sed -e 's/\$/\$\$/g'
```

3. `docker compose up -d`

Dashboard: `https://traefik.${MAIN_DOMAIN}` (basic auth).

## Files

| File | Purpose |
| --- | --- |
| `docker-compose.yml` | Traefik service + `traefik_proxy` network |
| `traefik.yaml` | Static config (entrypoints, ACME, providers) |
| `config.yaml` | Optional file provider (security headers, etc.) |

`letsencrypt/` and `logs/` are runtime-only (gitignored).
