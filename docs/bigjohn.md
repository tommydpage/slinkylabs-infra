# Big John

Game servers, Discord bot, and a remote Linux desktop.

- Intel i5-13600KF, 32GB
- Crucial P3 Plus 1TB boot

## Stacks

**minecraft:** Cobbleverse Fabric server in Docker. Player connections come in through a playit tunnel instead of router port forwarding.

**slinkybot:** a Python Discord bot that tails the server logs and relays status and console output to Discord, and relays Discord messages and console commands back to the game server.

**monitoring:** node_exporter, scraped by Prometheus on Lil Lab.

## Desktop

KDE Plasma, accessed remotely from the workstation over RDP.

## Backups

World data is backed up to Slinky nightly.
