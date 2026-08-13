# Media Stack Docker Setup

This project provides a complete Docker-based media management stack including torrenting, indexing, and automated library management.

## Overview

The stack consists of several integrated services:
- **qBittorrent**: Torrent client routed through a VPN (Gluetun).
- **qBittorrent Port Sync**: Automates port forwarding synchronization between the VPN and qBittorrent.
- **Prowlarr**: Indexer manager that synchronizes trackers across Sonarr and Radarr.
- **Sonarr**: TV show management and automation.
- **Radarr**: Movie management and automation.
- **Jellyseerr**: Request management for Sonarr and Radarr.
- **FlareSolverr**: Proxy server to bypass Cloudflare challenges for indexers.

## Architecture & Networking

The stack uses two different networking strategies:
1. **VPN Routed**: qBittorrent and the Port Sync service share the network stack of a `gluetun` container (managed externally) to ensure all traffic is encrypted and secure.
2. **Proxy Managed**: Prowlarr, Sonarr, Radarr, and FlareSolverr are attached to an external `proxy` network, where Traefik handles SSL termination and routing via the following domains:
   - Prowlarr: `prowlarr.tosinfletcher.com`
   - Sonarr: `sonarr.tosinfletcher.com`
   - Radarr: `radarr.tosinfletcher.com`
   - Jellyseerr: `jellyseerr.tosinfletcher.com`

## Services Detail

| Service | Image | Port (Internal) | Volume / Config | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **qBittorrent** | `linuxserver/qbittorrent` | 8080 | `/etc/qbittorrent/config`, `/mnt/nas/data` | N/A (VPN) |
| **Port Sync** | `mjmeli/qbittorrent-port...` | N/A | N/A | N/A (VPN) |
| **Prowlarr** | `linuxserver/prowlarr` | 9696 | `/etc/prowlarr/config` | `prowlarr.tosinfletcher.com` |
| **Sonarr** | `linuxserver/sonarr` | 8989 | `/etc/sonarr/config`, `/mnt/nas/data` | `sonarr.tosinfletcher.com` |
| **Radarr** | `linuxserver/radarr` | 7878 | `/etc/radarr/config`, `/mnt/nas/data` | `radarr.tosinfletcher.com` |
| **Jellyseerr** | `fallenbagel/jellyseerr` | 5055 | `/etc/jellyseerr/config` | `jellyseerr.tosinfletcher.com` |
| **FlareSolverr** | `flaresolverr/flaresolverr` | N/A | N/A | Internal Only |

## Configuration

### Environment Variables (`.env`)

The following variables are required for the Port Sync service to function correctly:

```env
# qBittorrent API Settings
QBT_ADDR=http://localhost:8080
QBT_USERNAME=admin
QBT_PASSWORD=your_password

# Gluetun (VPN) Control Settings
GTN_ADDR=http://localhost:8000
GTN_USERNAME=control_username
GTN_PASSWORD=control_password
```

### Storage
- **Config**: All configuration is stored in `/etc/<service>/config`.
- **Data**: Media and downloads are centralized at `/mnt/nas/data`.

## Deployment via Jenkins

This project is deployed using a Jenkins pipeline defined in the `Jenkinsfile`. 

**Deployment Process:**
1. **Environment Injection**: The pipeline injects the `.env` file from a Jenkins secret (`qbittorrent-env-file`).
2. **Provisioning**: Automatically creates configuration directories in `/etc/` and sets ownership to User 1000:1000.
```bash
# Create configuration directories and set permissions for all services
for service in qbittorrent prowlarr sonarr radarr jellyseerr; do
  sudo mkdir -p "/etc/${service}/config"
  sudo chown -R 1000:1000 "/etc/${service}"
  sudo chmod -R 755 "/etc/${service}"
done
```
3. **Lifecycle**: Pulls the latest images and performs a `docker compose up -d --remove-orphans --force-recreate`.
4. **Verification**: Runs `docker compose ps` to verify service health.
5. **Notifications**: Sends failure alerts to Pumble via webhook.

## Setup Instructions (Manual)

1. **Clone the repository**
2. **Create a `.env` file** with the variables listed above.
3. **Ensure external dependencies are running**:
   - A VPN container named `gluetun`.
   - An external Docker network named `proxy`.
4. **Run the stack**: 
   ```bash
   docker compose up -d
   ```

## Troubleshooting

### Logs
Check logs for specific services:
```bash
docker compose logs -f qbittorrent
docker compose logs -f prowlarr
```

### Common Issues
- **VPN Failures**: If qBittorrent is unreachable, verify the `gluetun` container status.
- **Traefik 404/502**: Ensure the `proxy` network exists and Traefik is running.
- **Permissions**: If services cannot write to config, ensure `/etc/<service>/config` is owned by UID 1000.
