# Screenshare

Self-hosted screenshare (nginx + node). Originally based on [fritz3n/Screenshare](https://github.com/fritz3n/Screenshare).

App source + Traefik wrap: [a-miscellaneous/screenshare](https://github.com/a-miscellaneous/screenshare) (private).

Deployed on the server under `/root/projects/screenshare/`.

```bash
cp .env.example .env
docker compose up -d --build
```

Open `https://screenshare.${MAIN_DOMAIN}`.
