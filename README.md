# qBittorrent with VPN Docker Setup

This project provides a complete Docker-based setup for running qBittorrent with VPN protection.

## Overview

This Docker Compose configuration sets up a complete torrent client environment with:
- qBittorrent as the main torrent client
- VPN service (configured externally) for secure connectivity

## Services

### 1. qBittorrent
- **Image**: `lscr.io/linuxserver/qbittorrent:latest`
- **Purpose**: The main torrent client
- **Network**: Shares network with external VPN service
- **Configuration**:
  - Web UI port: 8080
  - User ID (PUID): 1000
  - Group ID (PGID): 1000
  - Timezone: America/Edmonton

### 2. qBittorrent Port Sync
- **Image**: `mjmeli/qbittorrent-port-forward-gluetun-server:latest`
- **Purpose**: Synchronizes port forwarding between qBittorrent and external VPN service
- **Network**: Shares network with external VPN service

## Configuration Requirements

### Environment Variables (`.env` file)

Create a `.env` file in the project root with the following variables:

```env
# VPN Service Authentication
VPN_ADDR=http://localhost:8000
VPN_USERNAME=control_username
VPN_PASSWORD=control_password

# qBittorrent Configuration
QBT_ADDR=http://localhost:8080
QBT_USERNAME=admin
QBT_PASSWORD=adminadmin #change this after first login!
```

Note: The VPN service must be running in a separate environment or docker-compose setup. The VPN configuration variables are expected to be provided by the VPN service itself.

## Port Exposures

- **8080**: qBittorrent Web UI
- **8000**: VPN service control server

## Volumes

- **/etc/qbittorrent/config**: qBittorrent configuration directory
- **/etc/qbittorrent/downloads**: Download directory for torrents

## Dependencies

- Docker and Docker Compose
- Properly configured environment variables
- VPN credentials for your chosen VPN provider
- The VPN service must be running in a separate environment or docker-compose setup

## Setup Instructions

1. **Clone the repository**
2. **Create `.env` file** with required environment variables
3. **Ensure VPN service is running** (this service references a container named "vpn")
4. **Run the services**: `docker-compose up -d`
5. **Access qBittorrent**: Navigate to `http://<server_ip>:8080`
6. **Configure VPN settings** in the VPN service

## Security Considerations

- All services are configured with restart policies set to always
- VPN connection is required for qBittorrent to function
- Web UI authentication is required for qBittorrent
- Environment variables should be kept secure and not committed to version control

## Customization

### Modifying qBittorrent Settings
Adjust environment variables in the `qbittorrent` service to change:
- User ID (PUID)
- Group ID (PGID)
- Timezone
- Web UI port

### Network Configuration
The services share the VPN network, ensuring all traffic is routed through the VPN.

## Troubleshooting

### Common Issues
1. **VPN connection failures**: Check VPN credentials and provider settings
2. **Port forwarding issues**: Ensure VPN port forwarding is enabled and configured properly
3. **Web UI not accessible**: Verify port 8080 is not blocked and qBittorrent is running
4. **VPN container not found**: Ensure the VPN service is running in a separate environment

### Logs
Check container logs using:
```bash
docker-compose logs qbittorrent
docker-compose logs qbittorrent-port-sync
```

## Notes

- This setup requires a valid VPN subscription for the chosen provider
- All containers are configured to restart automatically
- The qBittorrent service depends on VPN service being healthy before starting
- The VPN service must be running in a separate docker-compose environment