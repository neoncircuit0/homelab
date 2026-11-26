# Homelab Documentation

Documentation for my self-hosted services running on Proxmox VE.

## Infrastructure

Proxmox VE hypervisor running on custom hardware with OPNsense firewall.

See [HARDWARE.md](HARDWARE.md) for full infrastructure specifications.

## Virtual Machines

| VM | Purpose |
|----|---------|
| vm-100 | Media Stack |
| vm-101 | Web Stack |

## Directory Structure

Mirrors production layout: `/srv/docker/<category>/<app>`

## Services

### vm100-media

#### Arr Stack (`/srv/docker/arr/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Bazarr](vm100-media/srv/docker/arr/bazarr/docker-compose.yml) ([GitHub](https://github.com/morpheus65535/bazarr)) | Subtitle management for Sonarr/Radarr | `docker-compose.yml` |
| [Jellyfin](vm100-media/srv/docker/arr/jellyfin/docker-compose.yml) ([GitHub](https://github.com/jellyfin/jellyfin)) | Media server with hardware transcoding | `docker-compose.yml` |
| [Seerr](vm100-media/srv/docker/arr/seerr/docker-compose.yml) ([GitHub](https://github.com/seerr-team/seerr)) | Content request management | `docker-compose.yml` |
| [Jellystat](vm100-media/srv/docker/arr/jellystat/docker-compose.yml) ([GitHub](https://github.com/cyfershepard/jellystat)) | Jellyfin statistics dashboard | `docker-compose.yml` |
| [Profilarr](vm100-media/srv/docker/arr/profilarr/docker-compose.yml) ([GitHub](https://github.com/dictionarry-hub/profilarr)) | Quality/profile sync across instances | `docker-compose.yml` |
| [Prowlarr](vm100-media/srv/docker/arr/prowlarr/docker-compose.yml) ([GitHub](https://github.com/Prowlarr/Prowlarr)) | Indexer manager | `docker-compose.yml` |
| [Radarr](vm100-media/srv/docker/arr/radarr/docker-compose.yml) ([GitHub](https://github.com/Radarr/Radarr)) | Movie automation | `docker-compose.yml` |
| [Sonarr](vm100-media/srv/docker/arr/sonarr/docker-compose.yml) ([GitHub](https://github.com/Sonarr/Sonarr)) | TV show automation | `docker-compose.yml` |

#### Data (`/srv/docker/data/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Syncthing](vm100-media/srv/docker/data/syncthing/docker-compose.yml) ([GitHub](https://github.com/syncthing/syncthing)) | Decentralized file synchronization | `docker-compose.yml` |

#### Media (`/srv/docker/media/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Navidrome](vm100-media/srv/docker/media/navidrome/docker-compose.yml) ([GitHub](https://github.com/navidrome/navidrome)) | Music streaming server | `docker-compose.yml` |

#### VPN (`/srv/docker/vpn/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Gluetun](vm100-media/srv/docker/vpn/docker-compose.yml) ([GitHub](https://github.com/qdm12/gluetun)) + [SABnzbd](https://github.com/sabnzbd/sabnzbd) | WireGuard VPN ([IVPN](https://www.ivpn.net/)) with Usenet downloader | `docker-compose.yml` |
| [Gluetun WebUI](https://github.com/scuzza/gluetun-webui) | Web UI for Gluetun monitoring | (included in vpn compose) |

### vm101-web

#### Utility (`/srv/docker/utility/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Dockhand](vm101-web/srv/docker/utility/dockhand/docker-compose.yml) ([GitHub](https://github.com/Finsys/dockhand)) | Docker container manager | `docker-compose.yml` |
| [Vaultwarden](vm101-web/srv/docker/utility/vaultwarden/docker-compose.yml) ([GitHub](https://github.com/dani-garcia/vaultwarden)) | Self-hosted password manager | `docker-compose.yml` |

#### Web (`/srv/docker/web/`)

| Service | Description | Compose File |
|---------|-------------|--------------|
| [Dockflare](vm101-web/srv/docker/web/dockflare/docker-compose.yml) ([GitHub](https://github.com/ChrispyBacon-dev/DockFlare)) | Cloudflare Tunnel manager | `docker-compose.yml` |
| [Linkstack](vm101-web/srv/docker/web/linkstack/docker-compose.yml) ([GitHub](https://github.com/LinkStackOrg/LinkStack)) | Link-in-bio page | `docker-compose.yml` |

## Philosophy

- Local-first architecture
- Data sovereignty
- Anti-surveillance economy
- FOSS wherever possible

## Support

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/U1U82AQ6S8)

If you find these configs useful and want to support independent FOSS work, consider buying me a coffee. All contributions go toward hardware and infrastructure costs.

## License

[GPL-3.0](LICENSE)
