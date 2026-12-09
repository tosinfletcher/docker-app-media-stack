# Media Stack Docker Setup

This project provides a complete Docker-based media management stack including torrenting, indexing, and automated library management.

## Overview

The stack consists of several integrated services:
- **qBittorrent**: Torrent client routed through a VPN (Gluetun).
- **qBittorrent Port Sync**: Automates port forwarding synchronization between the VPN and qBittorrent.
- **Prowlarr**: Indexer manager that synchronizes trackers across Sonarr and Radarr.
- **Sonarr**: TV show management and automation.
- **Radarr**: Movie management and automation.
- **seerr**: Request management for Sonarr and Radarr.
- **FlareSolverr**: Proxy server to bypass Cloudflare challenges for indexers.

## Architecture & Networking

The stack uses two different networking strategies:
1. **VPN Routed**: qBittorrent and the Port Sync service share the network stack of a `gluetun` container (managed externally) to ensure all traffic is encrypted and secure.
2. **Proxy Managed**: Prowlarr, Sonarr, Radarr, and seerr are attached to an external `proxy` network (name set via `TRAEFIK_NETWORK`), where Traefik handles SSL termination and routing via the FQDNs you define in `.env` (`PROWLARR_HOST`, `SONARR_HOST`, `RADARR_HOST`, `SEERR_HOST`).

## Services Detail

| Service | Image | Port (Internal) | Volume / Config | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **qBittorrent** | `linuxserver/qbittorrent` | 8080 | `${BASE_ETC}/qbittorrent/config`, `${DATA_DIR}` | N/A (VPN) |
| **Port Sync** | `mjmeli/qbittorrent-port...` | N/A | N/A | N/A (VPN) |
| **Prowlarr** | `linuxserver/prowlarr` | 9696 | `${BASE_ETC}/prowlarr/config` | `$PROWLARR_HOST` |
| **Sonarr** | `linuxserver/sonarr` | 8989 | `${BASE_ETC}/sonarr/config`, `${DATA_DIR}` | `$SONARR_HOST` |
| **Radarr** | `linuxserver/radarr` | 7878 | `${BASE_ETC}/radarr/config`, `${DATA_DIR}` | `$RADARR_HOST` |
| **seerr** | `seerr/seerr` | 5055 | `${BASE_ETC}/seerr/config` | `$SEERR_HOST` |
| **FlareSolverr** | `flaresolverr/flaresolverr` | N/A | N/A | Internal Only |

## Configuration

Everything environment-specific lives in a single `.env` file — you never need
to edit `docker-compose.yaml` or the `Jenkinsfile`. Copy the template and fill
in your values:

```bash
cp .env.example .env
```

| Variable | Required | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `PUID` / `PGID` | No | `1000` | UID/GID the containers run as |
| `TZ` | No | `Etc/UTC` | IANA timezone for all services |
| `BASE_ETC` | No | `/etc` | Parent dir for config: `<BASE_ETC>/<service>/config` |
| `DATA_DIR` | No | `/mnt/nas/data` | Media/downloads mounted as `/data` |
| `TRAEFIK_NETWORK` | No | `proxy` | Name of the external Traefik Docker network |
| `TRAEFIK_ENTRYPOINT` | No | `https` | Traefik entrypoint for the routers |
| `TRAEFIK_CERT_RESOLVER` | No | `cloudflare` | Traefik TLS cert resolver name |
| `PROWLARR_HOST` | **Yes** | — | FQDN for Prowlarr |
| `SONARR_HOST` | **Yes** | — | FQDN for Sonarr |
| `RADARR_HOST` | **Yes** | — | FQDN for Radarr |
| `SEERR_HOST` | **Yes** | — | FQDN for seerr |
| `WEBUI_PORT` | No | `8080` | qBittorrent WebUI port |
| `QBT_ADDR` / `QBT_USERNAME` / `QBT_PASSWORD` | **Yes** | — | qBittorrent API creds for port-sync |
| `GLUETUN_CONTAINER` | No | `gluetun` | Name of the externally-managed VPN container |
| `GTN_ADDR` / `GTN_USERNAME` / `GTN_PASSWORD` | **Yes** | — | Gluetun control-server creds for port-sync |
| `LOG_LEVEL` | No | `info` | seerr / FlareSolverr log level |

Validate your setup without deploying:

```bash
docker compose --env-file .env config --quiet
```

### Storage
- **Config**: All configuration is stored in `${BASE_ETC}/<service>/config` (default `/etc`).
- **Data**: Media and downloads are centralized at `${DATA_DIR}`.

## Deployment via Jenkins

The `Jenkinsfile` wraps `tosinlab-jenkinslib`:

1. `checkoutRepo(repo: 'docker-app-media-stack')` — clone `BRANCH_NAME` (default `main`).
2. `composeDeploy(composeFile: 'docker-compose.yaml', envFile: 'qbittorrent-env-file', preDeploy: <host staging>, ps: true)` — inject the env file, then stage host config dirs: `mkdir -p ${BASE_ETC:-/etc}/{qbittorrent,prowlarr,sonarr,radarr,seerr}/config` and `chown -R ${PUID}:${PGID}` + `chmod -R 755` for the four arr services (values read from the injected `.env`), then `pull` → `up -d --remove-orphans --force-recreate` → `ps`.
3. `post` — `pipelineDefaults()` cleans the workspace and removes `.env`; failure posts the Pumble alert.

⚠️ The `qbittorrent-env-file` credential must carry the full `.env.example` variable set — `PROWLARR_HOST`/`SONARR_HOST`/`RADARR_HOST`/`SEERR_HOST` are required (`:?` hard-fails in compose) and `PUID`/`PGID` drive the chown. If you change `PUID`/`PGID`, existing data under the mount points needs a manual `chown`.

Credentials: `github-access-token`, `qbittorrent-env-file`, `jenkins-job-webhook-url`.
# Create configuration directories and set permissions for all services
set -a; . ./.env; set +a
for service in qbittorrent prowlarr sonarr radarr seerr; do
  sudo mkdir -p "${BASE_ETC:-/etc}/${service}/config"
  sudo chown -R "${PUID:-1000}:${PGID:-1000}" "${BASE_ETC:-/etc}/${service}"
  sudo chmod -R 755 "${BASE_ETC:-/etc}/${service}/config"
done
```
3. **Lifecycle**: Pulls the latest images and performs a `docker compose up -d --remove-orphans --force-recreate`.
4. **Verification**: Runs `docker compose ps` to verify service health.
5. **Notifications**: Sends failure alerts to Pumble via webhook.

## Setup Instructions (Manual)

1. **Clone the repository**
2. **Create a `.env` file**: `cp .env.example .env`, then fill in the required values (hostnames and credentials).
3. **Ensure external dependencies are running**:
   - A VPN container named `gluetun` (or set `GLUETUN_CONTAINER`).
   - An external Docker network named `proxy` (or set `TRAEFIK_NETWORK`).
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
- **Permissions**: If services cannot write to config, ensure `${BASE_ETC}/<service>/config` is owned by `${PUID}`.
