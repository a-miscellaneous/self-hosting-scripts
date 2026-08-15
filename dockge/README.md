# Dockge

Web UI for Compose stacks ([louislam/dockge](https://github.com/louislam/dockge)).

Mounts `/root/projects` as the stacks directory (matches this repo’s server layout).

```bash
cp .env.example .env
mkdir -p data
docker compose up -d
```

Open `https://dockge.${MAIN_DOMAIN}`.
