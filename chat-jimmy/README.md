# ChatJimmy wrapper

Rust proxy + web UI for [chatjimmy.ai](https://chatjimmy.ai) behind Traefik.

**Source lives in** `PROJECTS/chat_jimmy` — this folder only documents the Traefik wrap used on the host.

- Live pattern: `/root/projects/chat_jimmy` with `MAIN_DOMAIN` in `.env`

## Deploy (on server)

```bash
# sync chat_jimmy repo into /root/projects/chat_jimmy
cp .env.example .env   # MAIN_DOMAIN=your.domain
docker compose up -d --build
```

Open `https://chatjimmy.${MAIN_DOMAIN}`.

Add a hub tile: ops-hub `subdomains` += `chatjimmy` + `public/chatjimmy.svg`, rebuild hub.
