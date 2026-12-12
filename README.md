# mediastack

A self-hosted media server and its supporting infrastructure, run with Docker Compose.

The repo holds two Compose projects:

| Project | File | Purpose |
|---|---|---|
| `mediastack` | `docker-compose.yml` | Downloading, organising, transcoding and streaming media |
| `infra` | `infra/docker-compose.yml` | Reverse proxy, dashboard, monitoring, notifications, disk health, update alerts |

## Services

### Media (`docker-compose.yml`)

| Service | Port | What it does |
|---|---|---|
| gluetun | 8080 (qBittorrent UI) | WireGuard VPN client (Mullvad). qBittorrent shares its network. |
| qbittorrent | (via gluetun) | Torrent client. All its traffic goes through the VPN. |
| prowlarr | 9696 | Indexer manager for the *arr apps |
| flaresolverr | – | Gets Prowlarr past Cloudflare-protected indexers |
| sonarr | 8989 | TV shows |
| radarr | 7878 | Movies |
| lidarr | – | Music |
| bazarr | 6767 | Subtitles |
| jellyfin | 8096 | Media server, with hardware transcoding through `/dev/dri` |
| jellyseerr | 5055 | Request management (Seerr) |
| jellystat + jellystat-db | – | Jellyfin statistics (Postgres 16 backend) |
| minidlna | host network | DLNA server so TVs on the LAN can find the library (read-only) |
| tdarr | – | Library transcoding with an internal node, using `/dev/dri` |

Services without a published port can be reached through Caddy (see below).

### Infrastructure (`infra/docker-compose.yml`)

| Service | Hostname | What it does |
|---|---|---|
| caddy | port 80 | Reverse proxy. Serves every app at `http://<app>.$LAN_DOMAIN` |
| homepage | `dash.` | Dashboard with service widgets |
| uptime-kuma | `status.` | Uptime monitoring |
| ntfy | `ntfy.` | Push notifications (auth required, deny-all by default) |
| scrutiny | `disks.` | S.M.A.R.T. disk health for `/dev/sda` and `/dev/sdb` |
| diun | – | Checks for image updates every 6 hours and notifies through ntfy |
| socket-proxy | – | Read-only Docker socket proxy |

The Caddy hostnames for the media apps are `jellyfin.`, `requests.` (Jellyseerr), `sonarr.`, `radarr.`, `lidarr.`, `prowlarr.`, `bazarr.`, `qbit.`, `jellystat.` and `tdarr.`. The `Caddyfile` also has routes for apps that are not part of this repo (Immich, Paperless, Syncthing and others). Those routes return `502 Bad Gateway` until the app is running.

## Layout

```
.
├── docker-compose.yml        # media stack
├── .env.template             # variables for the media stack
├── config/<service>/         # per-service app config (bind-mounted to /config)
└── infra/
    ├── docker-compose.yml    # infra stack
    ├── Caddyfile
    └── config/<service>/
```

Media lives under `DATA_ROOT` (for example `/mnt/hdd1_my/data`). The *arr apps and qBittorrent mount all of it at `/data`. Downloads and the library are on the same filesystem, so imports can use hardlinks and atomic moves. Jellyfin, MiniDLNA and Tdarr mount only `${DATA_ROOT}/media`.

Only config that is safe and useful to version is committed. Databases, logs, caches, generated metadata and any file that embeds API keys or passwords are excluded by `.gitignore`.

## Setup

### Requirements

- Docker with the Compose plugin
- `/dev/net/tun` for Gluetun
- `/dev/dri` (Intel/AMD GPU) for Jellyfin and Tdarr hardware transcoding
- A Mullvad WireGuard key

### 1. Media stack

```sh
cp .env.template .env
# edit .env: DATA_ROOT, PUID/PGID, TZ, WireGuard key/address, Jellystat secrets, API keys
docker compose up -d
```

Gluetun has to be healthy before qBittorrent starts. If qBittorrent doesn't come up, check `docker logs gluetun`.

Variables used by `docker-compose.yml`:

| Variable | Used by |
|---|---|
| `DATA_ROOT` | All media services |
| `PUID`, `PGID`, `TZ` | Most services |
| `WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES` | gluetun |
| `JELLYSTAT_DB_PASSWORD`, `JELLYSTAT_JWT_SECRET` | jellystat, jellystat-db |
| `TDARR_API_KEY` | tdarr |

Tdarr writes its transcode cache to `/mnt/hdd1_my/tdarr-cache`, which is hard-coded in the compose file.

### 2. Infrastructure stack

The infra stack joins the media stack's network (`mediastack_default`), so bring the media stack up first. Then create the shared proxy network once:

```sh
docker network create proxy
```

Create `infra/.env` with:

| Variable | Purpose |
|---|---|
| `LAN_DOMAIN` | Base domain for Caddy hostnames, e.g. `192-168-2-50.sslip.io` |
| `PUID`, `PGID`, `TZ` | User, group and timezone |
| `JELLYFIN_URL`, `JELLYFIN_KEY`, `JELLYSEERR_KEY`, `SONARR_KEY`, `RADARR_KEY`, `LIDARR_KEY`, `PROWLARR_KEY`, `TDARR_KEY`, `BAZARR_KEY`, `GLUETUN_KEY` | Homepage widgets |
| `QBIT_USER`, `QBIT_PASS` | Homepage qBittorrent widget |
| `NTFY_TOKEN` | diun → ntfy notifications |

Then:

```sh
cd infra
docker compose up -d
```

Open `http://dash.$LAN_DOMAIN`.

## Common tasks

```sh
docker compose pull && docker compose up -d     # update images (run in each stack directory)
docker compose logs -f <service>                # follow a service's logs
docker exec gluetun wget -qO- https://am.i.mullvad.net/connected   # check the VPN
```

## Notes

- Everything is plain HTTP on the LAN (`auto_https off` in the Caddyfile). Don't expose port 80 to the internet as it is.
- The qBittorrent web UI is published on the **gluetun** container, not on qbittorrent itself. In Caddy it is `gluetun:8080`.
- `FIREWALL_OUTBOUND_SUBNETS=192.168.2.0/24` lets the VPN container reach the LAN. Change it if your subnet is different.
