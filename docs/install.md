# Install

Every way to run Cuearr. New here? The [first-album guide](onboarding.md) takes you from install to a verified split of your own album without cloning this repo.

Pick what you already run:

| Platform | Start here |
|----------|------------|
| **Docker Compose** | [`deploy/docker`](../deploy/docker) |
| **Unraid** | [Community Applications](https://ca.unraid.net/apps?category=all&q=Cuearr) · [support thread](https://forums.unraid.net/topic/201591-support-cuearr-split-imagecue-albums-for-lidarrplex/) · [`deploy/unraid/cuearr.xml`](../deploy/unraid/cuearr.xml) · [CA install check](unraid-ca-install-2026-12-12.md) |
| **Proxmox VE** | [`deploy/proxmox/cuearr-install.sh`](../deploy/proxmox/cuearr-install.sh) |
| **Kubernetes** | [`deploy/helm/cuearr`](../deploy/helm/cuearr) |
| **Bare metal / LXC binary** | [Releases](https://github.com/marcatos/cuearr/releases) or build below |

Image: [`ghcr.io/marcatos/cuearr`](https://github.com/marcatos/cuearr/pkgs/container/cuearr) (`linux/amd64`, `linux/arm64`) — includes `shntool`, `cuetools`, `flac`.

## Docker Compose (from a checkout)

No checkout? Use the [paste-in Compose file](onboarding.md#docker-compose) from the first-album guide. From a clone of this repo:

```bash
cd deploy/docker
export CUEARR_INITIAL_PASSWORD='choose-a-strong-password'
docker compose up -d --build
```

Open **http://\<host\>:8787**. Volumes: `cuearr-data` → `/data`, `./watch` → `/watch`, `./out` → `/out` (paths relative to `deploy/docker`). Override with `CUEARR_WATCH_DIR` / `CUEARR_OUT_DIR`. Container user is **UID 1000**. The image has a native `HEALTHCHECK` (`cuearr healthcheck`, no curl or wget), so `docker ps` shows `healthy` once `/api/v1/health` answers with SQLite ok.

## Unraid

**Recommended: Community Applications.** Cuearr is in the [Unraid Community Applications catalog](https://ca.unraid.net/apps?category=all&q=Cuearr) (marcatos' Repository). Support thread: [[Support] Cuearr](https://forums.unraid.net/topic/201591-support-cuearr-split-imagecue-albums-for-lidarrplex/).

1. **Apps** tab → search `Cuearr` → **Install**.
2. Map **appdata** → `/data` (default `/mnt/user/appdata/cuearr`), incoming image+CUE → `/watch`, Lidarr-ready tracks → `/out`.
3. Set `CUEARR_INITIAL_PASSWORD` (required on first boot unless you set `CUEARR_API_KEY`).
4. Leave **Extra Parameters** at `--user 99:100`. The image runs as uid 1000, and Unraid creates the share folders as `nobody:users` (99:100), so without it Cuearr stops with `unable to open database file`.
5. **Apply**. The container reports `healthy` within a minute; the Web UI is on port 8787.

A fresh install from the live CA feed was checked on Unraid 7.4.1 Pro on 2026-12-12 ([record](unraid-ca-install-2026-12-12.md)).

**Manual template (without CA):** Docker → Add Container → Template URL `https://raw.githubusercontent.com/marcatos/cuearr/main/deploy/unraid/cuearr.xml`, or copy [`cuearr.xml`](../deploy/unraid/cuearr.xml) into `/boot/config/plugins/dockerMan/templates-user/`, then follow steps 2–5. Docker Compose (above) also works on Unraid.

Icon URL (CA / template):  
`https://raw.githubusercontent.com/marcatos/cuearr/main/docs/branding/cuearr-icon.png`

## Proxmox

On the **PVE host** (root):

```bash
bash deploy/proxmox/cuearr-install.sh
```

Creates a Debian LXC, installs split tools, pulls the latest GitHub release binary, enables `cuearr.service`, data under `/var/lib/cuearr`, UI on **:8787**. Inside an existing CT: `bash cuearr-install.sh --inside`.

## Helm

```bash
helm upgrade --install cuearr ./deploy/helm/cuearr \
  --set auth.initialPassword='choose-a-strong-password' \
  --set persistence.watch.hostPath=/srv/cuearr/watch \
  --set persistence.out.hostPath=/srv/cuearr/out
```

Defaults to UID/GID **1000** + `fsGroup`; hostPath installs can use the chart’s ownership init container (`hostPathOwnershipInit`). Prefer PVC when you can. Details in [`values.yaml`](../deploy/helm/cuearr/values.yaml).

## Binary

From [Releases](https://github.com/marcatos/cuearr/releases) (linux/macOS/Windows amd64 & arm64 where built), or:

```bash
go build -o bin/cuearr ./cmd/cuearr   # Go 1.27.5+ (see go.mod)
cp configs/cuearr.example.yaml cuearr.yaml
export CUEARR_INITIAL_PASSWORD='choose-a-strong-password'
./bin/cuearr serve -config cuearr.yaml
```

Host needs `shntool` (and friends) on `PATH` unless you only use the Docker image.
