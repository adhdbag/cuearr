<p align="center">
  <img src="docs/branding/cuearr-wordmark.svg" alt="Cuearr" width="420"/>
</p>

<p align="center">
  <strong>Split lossless image+CUE albums into per-track files</strong><br/>
  so Lidarr and Plex can import and play them correctly.
</p>

<p align="center">
  <a href="https://github.com/marcatos/cuearr/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/marcatos/cuearr?include_prereleases&amp;label=release"/></a>
  <a href="https://github.com/marcatos/cuearr/pkgs/container/cuearr"><img alt="ghcr" src="https://img.shields.io/badge/ghcr-cuearr-0B3D4A"/></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-3ECFB2"/></a>
  <a href="https://github.com/marcatos/cuearr/issues"><img alt="issues" src="https://img.shields.io/github/issues/marcatos/cuearr"/></a>
</p>

---

Many music downloads still ship as **one big FLAC, WAV, APE, or WavPack image plus a `.cue` sheet**. Lidarr sees that as one track and Plex shows one long file. Cuearr watches for those albums (or gets a Lidarr webhook), splits them into per-track FLACs, proves the split is bit-exact, and publishes an `Artist - Album (Year)` folder where Lidarr imports it. Your originals are never changed.

**Current release: v1.0.0** · [binaries + notes](https://github.com/marcatos/cuearr/releases/tag/v1.0.0) · container [`ghcr.io/marcatos/cuearr:v1.0.0`](https://github.com/marcatos/cuearr/pkgs/container/cuearr) (`:latest` tracks the newest tag) · [changelog](CHANGELOG.md)

## Try it on your own album

Follow **[first album in 10 minutes](docs/onboarding.md)**: install from Unraid Community Applications or with a Compose file you paste, run `cuearr check` on an album you already have, then drop it in the watch folder for the first split. No repo clone, no Lidarr.

Just curious what Cuearr would do with an album? This is read-only and needs nothing but Docker:

```bash
docker run --rm --entrypoint cuearr -v "/path/to/music:/music:ro" \
  ghcr.io/marcatos/cuearr:latest check "/music/Artist - Album"
```

## What it does

- **Watch folders and Lidarr triggers:** a watch folder, the Lidarr Connect webhook, a custom script, or a Lidarr queue poller ([Lidarr wiring](docs/lidarr-wiring.md)).
- **Verified completion:** a job is `completed` only after track count, decode, duration, tags and a bit-exact PCM hash against the image all match. Output is staged, then published in one rename ([how it works](docs/how-it-works.md)).
- **Inputs:** FLAC, WAV, APE and WavPack images with a `.cue`, embedded cue sheets, multi-`FILE` sheets, hi-res audio and multi-disc box sets ([corpus policies](docs/corpus-policies.md)).
- **Optional Lidarr import** after the split, plus Plex, Jellyfin and Navidrome refreshes ([media servers](docs/media-servers.md)).
- **Web UI** on port 8787 with queue, history, logs, settings and retry; password, API key or OIDC login.
- **Operator tools:** `cuearr check` (read-only preflight) and `cuearr support-bundle` (redacted bug report) ([command line](docs/cli.md)).

Cuearr does **not** replace Lidarr (matching and metadata), does not transcode to lossy, and does not manage your library beyond the split queue. When Unpackerr, Splittarr or Flacon fits better: [competitive comparison](docs/competitive-comparison.md).

## Install

| Platform | Start here |
|----------|------------|
| **Unraid** | [Community Applications](https://ca.unraid.net/apps?category=all&q=Cuearr) · [steps](docs/install.md#unraid) · [support thread](https://forums.unraid.net/topic/201591-support-cuearr-split-imagecue-albums-for-lidarrplex/) |
| **Docker Compose** | [paste-in Compose file](docs/onboarding.md#docker-compose) · [`deploy/docker`](deploy/docker) for a checkout |
| **Proxmox VE** | [LXC install script](docs/install.md#proxmox) |
| **Kubernetes** | [Helm chart](docs/install.md#helm) |
| **Bare metal / LXC binary** | [Releases](https://github.com/marcatos/cuearr/releases) · [binary notes](docs/install.md#binary) |

Image: [`ghcr.io/marcatos/cuearr`](https://github.com/marcatos/cuearr/pkgs/container/cuearr) (`linux/amd64`, `linux/arm64`), with `shntool`, `cuetools`, `flac` and `ffmpeg` inside. The container runs as UID 1000.

## Documentation

- **Start:** [first album](docs/onboarding.md) · [install](docs/install.md) · [Lidarr / Plex demo path](docs/lidarr-plex-demo.md) · [troubleshooting](docs/troubleshooting.md)
- **Reference:** [how it works](docs/how-it-works.md) · [settings](docs/settings.md) · [command line](docs/cli.md) · [Lidarr wiring](docs/lidarr-wiring.md) · [media servers](docs/media-servers.md) · [reverse proxy](docs/reverse-proxy.md) · [SQLite backup](docs/sqlite-backup.md) · [v1 compatibility contract](docs/compatibility.md)
- **Evidence:** [compatibility matrix](docs/compatibility-matrix.md) · [corpus report](docs/corpus-report.md) · [v1.0.0 soak](docs/soak-2026-12-21.md) · [Lidarr Path C proof](docs/lidarr-pathc-proof-2026-12-10.md) · [multi-disc proof](docs/lidarr-multidisc-proof-2026-12-14.md)
- **Project:** [beta](docs/beta.md) · [roadmap batches](docs/roadmap-batches.md) · [project board](https://github.com/users/marcatos/projects/1) · [milestones](https://github.com/marcatos/cuearr/milestones) · [releasing](docs/releasing.md)

## Development

```bash
go test ./...
node --test web/app.test.js
bash scripts/generate_fixture.sh   # or pwsh scripts/generate_fixture.ps1
bash scripts/generate_fixture.sh testdata/e2e_album_wav wav
go test ./internal/app -run 'TestE2E_RunJobSplits' -count=1
```

The E2E split tests **skip** if `shntool` or the synthetic fixture is missing. CI sets `CUEARR_REQUIRE_SHNTOOL=1`, which turns that skip into a failure. No copyrighted audio is used. Building from source: [install → binary](docs/install.md#binary).

Design / plan: [`docs/superpowers/specs/2026-09-10-cuearr-design.md`](docs/superpowers/specs/2026-09-10-cuearr-design.md) · Branding: [`docs/branding`](docs/branding)

## Contributing & support

Homelabbers and *arr users welcome. Tracker is **[GitHub Issues](https://github.com/marcatos/cuearr/issues)** only (bug / feature / split-failure templates). See [CONTRIBUTING.md](CONTRIBUTING.md). Security: [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
