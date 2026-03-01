# qBittorrent with VPN and Tailscale Docker Setup

This project provides a complete Docker-based setup for running qBittorrent with VPN protection and Tailscale networking using Gluetun as the VPN provider.

## Overview

This Docker Compose configuration sets up a complete torrent client environment with:
- qBittorrent as the main torrent client
- Gluetun as a VPN service provider (supports WireGuard and other VPN protocols)
- Tailscale for secure networking
- Port forwarding synchronization between qBittorrent and Gluetun

## Services

### 1. Gluetun VPN Service
- **Image**: `qmcgaw/gluetun:latest`
- **Purpose**: Provides secure VPN connectivity for qBittorrent
- **Features**:
  - Supports WireGuard VPN
  - HTTP control server for configuration
  - Port forwarding capabilities
  - Multiple VPN service providers support

### 2. qBittorrent
- **Image**: `lscr.io/linuxserver/qbittorrent:latest`
- **Purpose**: The main torrent client
- **Network**: Shares network with Gluetun service
- **Configuration**:
  - Web UI port: 8080
  - User ID (PUID): 1000
  - Group ID (PGID): 1000
  - Timezone: America/Edmonton

### 3. qBittorrent Port Sync
- **Image**: `mjmeli/qbittorrent-port-forward-gluetun-server:latest`
- **Purpose**: Synchronizes port forwarding between qBittorrent and Gluetun
- **Network**: Shares network with Gluetun service

### 4. Tailscale
- **Image**: `tailscale/tailscale:latest`
- **Purpose**: Provides secure networking and remote access
- **Features**:
  - Secure peer-to-peer networking
  - Remote access to the qBittorrent instance
  - Node name: qbittorrent-node

## Configuration Requirements

### Environment Variables (`.env` file)

Create a `.env` file in the project root with the following variables:

```env
# Gluetun VPN Configuration
VPN_SERVICE_PROVIDER=provider_name
VPN_TYPE=wireguard
WIREGUARD_PRIVATE_KEY=your_private_key
WIREGUARD_ADDRESSES=your_addresses
SERVER_COUNTRIES=country
VPN_PORT_FORWARDING=on
VPN_PORT_FORWARDING_PROVIDER=provider_name

# Gluetun HTTP Control Server Authentication
GTN_ADDR=http://localhost:8000
GTN_USERNAME=control_username
GTN_PASSWORD=control_password

# qBittorrent Configuration
QBT_ADDR=http://localhost:8080
QBT_USERNAME=admin
QBT_PASSWORD=adminadmin #change this after first login!

# Tailscale Configuration
TS_AUTHKEY=your_tailscale_authkey
```

## Port Exposures

- **8080**: qBittorrent Web UI
- **8000**: Gluetun HTTP control server

## Volumes

- **/etc/qbittorrent/config**: qBittorrent configuration directory
- **/etc/qbittorrent/downloads**: Download directory for torrents
- **qbittorent_tailscale_state**: Tailscale state directory

## Dependencies

- Docker and Docker Compose
- Properly configured environment variables
- VPN credentials for your chosen VPN provider
- Tailscale auth key for secure networking

## Setup Instructions

1. **Clone the repository**
2. **Create `.env` file** with required environment variables
3. **Run the services**: `docker-compose up -d`
4. **Access qBittorrent**: Navigate to `http://qbittorrent-node:8080` OR `http://<server_ip>:8080`
5. **Configure VPN settings** in Gluetun via the HTTP control server
6. **Access Tailscale** for secure remote access

## Security Considerations

- All services are configured with restart policies set to always
- VPN connection is required for qBittorrent to function
- Tailscale provides secure networking capabilities
- Web UI authentication is required for qBittorrent
- Environment variables should be kept secure and not committed to version control

## Customization

### Changing VPN Provider
Update `VPN_SERVICE_PROVIDER` in the `.env` file to use different VPN providers supported by Gluetun.

### Modifying qBittorrent Settings
Adjust environment variables in the `qbittorrent` service to change:
- User ID (PUID)
- Group ID (PGID)
- Timezone
- Web UI port

### Network Configuration
The services share the Gluetun network, ensuring all traffic is routed through the VPN.

## Troubleshooting

### Common Issues
1. **VPN connection failures**: Check VPN credentials and provider settings
2. **Port forwarding issues**: Ensure `VPN_PORT_FORWARDING` is enabled and configured properly
3. **Web UI not accessible**: Verify port 8080 is not blocked and qBittorrent is running
4. **Tailscale connectivity**: Ensure valid auth key is provided

### Logs
Check container logs using:
```bash
docker-compose logs gluetun
docker-compose logs qbittorrent
docker-compose logs qbittorent-port-sync
docker-compose logs tailscale
```

## Notes

- This setup requires a valid VPN subscription for the chosen provider
- Tailscale requires a valid auth key for setup
- All containers are configured to restart automatically
- The qBittorrent service depends on Gluetun being healthy before starting