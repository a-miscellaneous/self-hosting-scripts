# Prometheus

Metrics store. Scrapes itself + Traefik (adjust `prometheus.yml` targets for your network).

Protected with Traefik `logs-auth`.

```bash
cp .env.example .env
mkdir -p prometheus_data
docker compose up -d
```

Open `https://prometheus.${MAIN_DOMAIN}`.
