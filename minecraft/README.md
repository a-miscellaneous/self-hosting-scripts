# Minecraft

Vanilla Minecraft server ([itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server)).

Exposes **TCP 25565** directly — not routed through Traefik.

```bash
cp .env.example .env
# set a strong RCON_PASSWORD in docker-compose.yml or via env override
mkdir -p data/world data/config
docker compose up -d
```

Connect: `your.domain:25565` (or the host IP).
