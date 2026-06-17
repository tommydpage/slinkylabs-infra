# Lil Lab

Media and file serving, monitoring, and the Cloudflare Tunnel.

- Intel i3-13100 (Quick Sync iGPU), 16GB
- Samsung 870 EVO boot
- Toshiba HDD for backups

## Stacks

**media:** Plex with hardware transcoding via the iGPU, cloudflared, and Filebrowser. Plex reads the media library over NFS from Slinky. Filebrowser allows for credential gated file browsing and downloading.

**monitoring:** Prometheus, Grafana, Uptime Kuma, node_exporter. Prometheus scrapes node_exporter on all three servers, Grafana dashboards on top, Uptime Kuma for up/down alerts connected to Discord.

## Cloudflare Tunnel

`slinkylabs.dev` runs through an outbound-only tunnel, so nothing needs an open inbound port. It fronts Filebrowser, Jellyseerr, and the homepage.
