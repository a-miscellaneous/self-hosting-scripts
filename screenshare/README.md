# Screenshare

Self-hosted screenshare (nginx + node). Originally based on a `fritz3n` screenshare app.

**Status: compose template only.** Needs:

- `./nginx/`
- `./nodejs/`

Deployed on the server under `/root/projects/screenshare/`.

```bash
cp .env.example .env
docker compose up -d --build
```

Open `https://screenshare.${MAIN_DOMAIN}`.
