# God's Eye View

[bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) behind Traefik.

**Source lives in** `PROJECTS/gods-eye-view` — this folder only documents the Traefik wrap used on the host.

- Live pattern: `/root/projects/gods-eye-view` with `MAIN_DOMAIN` in `.env`

## Deploy (on server)

```bash
# sync gods-eye-view repo into /root/projects/gods-eye-view
cp .env.example .env   # MAIN_DOMAIN=your.domain
docker compose up -d --build
```

Open `https://godseye.${MAIN_DOMAIN}`.

Add a hub tile: ops-hub `subdomains` += `godseye` + `public/godseye.svg`, rebuild hub.
