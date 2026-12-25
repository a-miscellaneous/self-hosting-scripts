# Self-hosting scripts

Docker Compose stacks behind [Traefik](https://traefik.io/), one folder per app. Layout mirrors the live host layout under `/root/projects/<stack>/`.

Repo: [a-miscellaneous/self-hosting-scripts](https://github.com/a-miscellaneous/self-hosting-scripts)

## Model

| Piece | Role |
| --- | --- |
| This git repo | Source of truth for `docker-compose.yml`, Traefik config, and setup notes |
| Server `/root/projects/<stack>/` | Running copies + local `.env`, volumes, and app source builds |
| Wildcard DNS `*.your.domain` → server | Lets every `Host(\`<app>.${MAIN_DOMAIN}\`)` get TLS via HTTP challenge |

**Do not commit secrets.** Each stack has `.env.example`. Copy to `.env` on the server only.

## Boot order

1. Point DNS A/AAAA (and `*.domain`) at the host.
2. Start Traefik first (creates `traefik_proxy` network + ACME).
3. Copy any other stack folder to `/root/projects/<name>/`, add `.env`, `docker compose up -d`.

```bash
# On the server (example)
cd /root/projects/traefik
cp .env.example .env   # set MAIN_DOMAIN + USER_AUTH
docker compose up -d

cd /root/projects/whoami
cp .env.example .env
docker compose up -d
```

## Traefik contract (every HTTP app)

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.APP.entrypoints=websecure"
  - "traefik.http.routers.APP.rule=Host(`APP.${MAIN_DOMAIN}`)"
  # if not port 80:
  - "traefik.http.services.APP.loadbalancer.server.port=PORT"
  # optional shared basic-auth middleware from Traefik stack:
  - "traefik.http.routers.APP.middlewares=logs-auth"
networks:
  traefik_proxy:
    external: true
```

Shared middleware `logs-auth` is defined on the Traefik container (basic auth from `USER_AUTH`).

Validate before deploy:

```bash
cd /root/projects/APP && docker compose config
```

## Stacks

| Folder | Subdomain | Notes |
| --- | --- | --- |
| [traefik/](traefik/) | `traefik.` | Reverse proxy + TLS + dashboard (auth) |
| [whoami/](whoami/) | `whoami.` | Traefik smoke test |
| [dockge/](dockge/) | `dockge.` | Stack UI; mounts `/root/projects` |
| [glances/](glances/) | `glances.` | Host metrics (auth) |
| [grafana/](grafana/) | `grafana.` | Dashboards (auth) |
| [prometheus/](prometheus/) | `prometheus.` | Metrics (auth) |
| [hub/](hub/) | `hub.` (+ apex → hub) | Link dashboard; **needs Next.js source** |
| [screenshare/](screenshare/) | `screenshare.` | **Needs app source** (nginx + node) |
| [minecraft/](minecraft/) | _(TCP 25565)_ | Direct port; not via Traefik |
| [fieldrunners/](fieldrunners/) | `fieldrunners.` | Compose only — game lives in private repo |
| [chat-jimmy/](chat-jimmy/) | `chatjimmy.` | Compose only — Rust wrapper in `chat_jimmy` repo |
| [gods-eye-view/](gods-eye-view/) | `godseye.` | Compose only — app lives in `gods-eye-view` repo |

## Adding an app

1. New folder `appsname/` with `docker-compose.yml`, `.env.example`, short `README.md`.
2. Join `traefik_proxy`, set labels per contract above.
3. On server: copy folder → set `.env` → `docker compose up -d --build`.
4. Optionally add a tile on the hub (`hub` Next.js `subdomains` list + `public/<name>.svg`).
