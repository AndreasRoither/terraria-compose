<a name="readme-top"></a>

<br />
<div align="center">
  <h1>Terraria Server Compose</h1>

  <p align="center">
    A self hostable Terraria dedicated server setup for Docker Compose with persistent world storage :)
    <br />
    <br />
  </p>

  <p>
    <img src="https://img.shields.io/badge/status-Self--Hostable-green" alt="Status: Self-Hostable" />
    <img src="https://img.shields.io/badge/runtime-Docker%20Compose-blue" alt="Runtime: Docker Compose" />
  </p>
</div>

## About The Project

This repository packages a vanilla Terraria server into a small Docker Compose setup that can run locally or on a server. It uses the [`hexlo/terraria-server-docker`](https://github.com/hexlo/terraria-server-docker) image and exposes the standard Terraria server port directly. 

## Quick Start

### Prerequisites

- Docker with `docker compose`
- A server that can expose one public game port, default `7777`
- Firewall access to open `7777/tcp` and `7777/udp`

### Local Docker Compose

```bash
cp .env.example .env
source .env
docker compose up -d
docker compose logs -f terraria
```

To stop the server:

```bash
docker compose down
```

### Deployment

- Set the environment variables from [`.env.example`](./.env.example).
- Open the public game port in your firewall:
   - `7777/tcp`
   - `7777/udp`
- Point a DNS record such as `terraria.example.com` to your server's public IP if you want a dedicated hostname.
- Deploy the app

If you use `ufw`, allow the Terraria port with:

```bash
sudo ufw allow 7777/tcp comment 'Terraria server'
sudo ufw allow 7777/udp comment 'Terraria server'
sudo ufw reload
sudo ufw status
```

If you use Docker together with `ufw-docker`, also allow forwarded Docker traffic for the published Terraria port:

```bash
sudo ufw route allow proto tcp to any port 7777 comment 'Terraria Docker forward'
sudo ufw route allow proto udp to any port 7777 comment 'Terraria Docker forward'
sudo ufw reload
sudo ufw status
```

### Join The Server

In Terraria, use **Multiplayer -> Join via IP** and connect with:

- **Host:** your server IP or DNS name, for example `terraria.example.com`
- **Port:** `7777` or your configured `TERRARIA_PORT`
- **Password:** `TERRARIA_SERVER_PASSWORD`, if set (please do it, unless you want to allow anyone)

## Configuration

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `TERRARIA_SERVER_PASSWORD` | Password required for players to join. Leave empty for no password. | *(empty)* |
| `TERRARIA_WORLD_NAME` | World file name. Keep this stable after first deploy or the server will create/load a different world file. | `MyWorld` |
| `TERRARIA_WORLD_SIZE` | World size: `1` = small, `2` = medium, `3` = large. | `2` |
| `TERRARIA_DIFFICULTY` | World difficulty: `0` = classic, `1` = expert, `2` = master, `3` = journey. | `0` |
| `TERRARIA_MAX_PLAYERS` | Maximum number of players. | `8` |
| `TERRARIA_MOTD` | Message shown to players when joining. | `Welcome!` |
| `TERRARIA_SEED` | World generation seed. Leave empty for a random seed. | *(random)* |
| `TERRARIA_PORT` | Public host port to publish for Terraria traffic. | `7777` |
| `TERRARIA_LANGUAGE` | Server language/locale used by the Terraria server. | `en-US` |
| `TERRARIA_NPCSTREAM` | NPC streaming distance setting passed through to the server. | `60` |

For explanations on these settings, see the [Terraria Wiki](https://terraria.fandom.com/wiki/Guide:Setting_up_a_Terraria_server).

## Persistence

World files are stored in a bind mount so they survive restarts and redeployments and remain accessible on the server filesystem. Especially useful if you need to access the world files directly. If you want to switch worlds, simply use a new world name.

### Downloading The World Later

You can retrieve the world by:
- connecting to the host via SSH and copying the files from the app's `files/terraria/worlds` directory

To create an archive on the server:

```bash
# This command assumes the container is named 'terraria', depending on your setup (like doploy) we don't know the exact container name, hence this dynamic lookup
CONTAINER_ID="$(sudo docker ps --filter label=com.docker.compose.service=terraria --format '{{.ID}}' | head -n1)"
[ -n "$CONTAINER_ID" ] || { echo "No running Terraria container found"; exit 1; }
WORLD_DIR="$(sudo docker inspect "$CONTAINER_ID" --format '{{range .Mounts}}{{if eq .Destination "/root/.local/share/Terraria/Worlds"}}{{.Source}}{{end}}{{end}}')"
[ -n "$WORLD_DIR" ] || { echo "Could not resolve Terraria world directory"; exit 1; }
ARCHIVE_PATH="/tmp/terraria-worlds.tar.gz"
sudo tar -czf "$ARCHIVE_PATH" -C "$(dirname "$WORLD_DIR")" "$(basename "$WORLD_DIR")"
echo "Download with:"
echo "scp user@your-server:$ARCHIVE_PATH ."
```

Now copy the last line output and use it to download the zip file, but replace `user@your-server:` with your actual server credentials.

## Troubleshooting

### The Server Starts But Players Cannot Connect

Check these first:

- Docker is publishing `7777/tcp` and `7777/udp`
- your host firewall allows `7777/tcp` and `7777/udp`
- your cloud or provider firewall also allows `7777`
- if you use `ufw-docker`, forwarded Docker traffic is allowed for `7777`
- if this is a home server, your router forwards `7777`
- if you use DNS through Cloudflare, the record is `DNS only`, not proxied

Helpful commands:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo ss -lntup | grep 7777
sudo ufw status
nc -vz <server-ip> 7777
```

### I Want Admin Users

Vanilla Terraria does not provide that but you can use something like TShock or the console.

## Contributing

Contributions are welcome if they keep the project small, clear, and focused on self-hosted Terraria deployment.

Useful areas for improvement:

- better operational docs
- optional TShock support
- backup and restore helpers
- deployment examples for common VPS providers

## Built With

- [`hexlo/terraria-server-docker`](https://github.com/hexlo/terraria-server-docker)

<div align="center">
  Built With ❤️ and Tea 🍵
</div>