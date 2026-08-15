# Grafana

Dashboards ([Grafana](https://grafana.com/)). Uses Traefik `logs-auth`.

Anonymous admin is enabled in this template for convenience — tighten for any exposed host.

```bash
cp .env.example .env
mkdir -p grafana_volume provisioning
docker compose up -d
```

Open `https://grafana.${MAIN_DOMAIN}`.
