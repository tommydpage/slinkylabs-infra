# Slinky

NAS and media pipeline.

- Ryzen 5 5500, 16GB
- Inland 256GB boot
- 4x Seagate Exos 4TB, ZFS RAIDZ1

## Storage

ZFS, RAIDZ1. Media lives in a single flat dataset so downloads and the library share one filesystem and hardlinks work without copying. Snapshots via Sanoid.

## Stacks

**qbit-stack:** qBittorrent routed entirely through gluetun (ProtonVPN WireGuard), so torrent traffic stays on the VPN. A helper container keeps the forwarded port in sync.

**arr-stack:** Prowlarr, Sonarr, Radarr, FlareSolverr, Jellyseerr, Recyclarr. All mount the media dataset so imports hardlink into the library. Recyclarr syncs TRaSH quality profiles daily.

**monitoring:** node_exporter, scraped by Prometheus on Lil Lab.

NFS exports the media dataset to Lil Lab for Plex.
