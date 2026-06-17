# slinkylabs-infra

Four-node Linux homelab. Self-hosted user-oriented media, file serving, system monitoring, game servers, and a Discord bot, all on Docker Compose. This repo stands as an overview of the hardware and its deployment.

## Nodes

| Host | Role | Hardware |
|---|---|---|
| Nerdbox | Workstation (Win 11) | R7 9800X3D, 32GB, RTX 5070 Ti |
| Lil Lab | Plex, monitoring, tunnel | i3-13100, 16GB |
| Slinky | NAS + media pipeline | R5 5500, 16GB, 4x4TB Exos RAIDZ1 |
| Big John | Game servers, Discord bot, desktop | i5-13600KF, 32GB |

Flat /24 LAN. No open inbound ports: external access runs through a Cloudflare Tunnel, off-LAN admin over Tailscale.

## Stacks

**Slinky**
- **qbit-stack:** gluetun (ProtonVPN) + qBittorrent + port-sync
- **arr-stack:** Prowlarr, Sonarr, Radarr, FlareSolverr, Jellyseerr, Recyclarr
- **monitoring:** node_exporter

**Lil Lab**
- **media:** Plex, cloudflared, Filebrowser
- **monitoring:** Prometheus, Grafana, Uptime Kuma, node_exporter

**Big John**
- **minecraft:** Minecraft (Fabric) + playit
- **slinkybot:** Discord bot
- **monitoring:** node_exporter

## Media pipeline

On Slinky, the arr stack sends downloads to qBittorrent, which runs through a VPN. Completed files are hardlinked into the Plex library managed on Lil Lab. Plex reads the library over NFS from Slinky over 2.5GbE.

## Public services

| URL | Service |
|---|---|
| slinkylabs.dev | Homepage |
| files.slinkylabs.dev | Filebrowser (read-only) |
| requests.slinkylabs.dev | Jellyseerr |

## Setup

Each stack has a `.env.example`. Copy it to `.env`, fill in the values, then `docker compose up -d`.

See `docs/` for per-host notes.
