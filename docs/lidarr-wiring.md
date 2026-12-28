# Lidarr wiring

How Cuearr sits next to Lidarr and the three ways to trigger it. Step-by-step setup, including the optional import request, is in the [Lidarr / Plex demo path](lidarr-plex-demo.md).

## Typical *arr wiring

```text
download client
    → incomplete / staging (image + .cue)
        → Cuearr watch  OR  Lidarr Connect webhook
            → /out (per-track FLACs)
                → Lidarr import
                    → Plex Music library
```

**Lidarr webhook:** Settings → Connect → Webhook  
`POST http://<cuearr>:8787/api/v1/hooks/lidarr` with header `X-Api-Key: <key>`  
Triggers: On Download / On Import. Full walkthrough: [Lidarr/Plex demo path](lidarr-plex-demo.md). Path keys: [Lidarr Connect](#lidarr-connect).

**Custom script:** [`scripts/lidarr-custom-script.sh`](../scripts/lidarr-custom-script.sh) with `CUEARR_URL` + `CUEARR_API_KEY` (same endpoint as the webhook).

**Queue poller (no webhook):** Settings → Lidarr connector → *Queue poller interval* (`lidarr_queue_poll_interval_sec`, off by default, minimum 30 s). Cuearr reads Lidarr's `GET /api/v1/queue`, keeps only finished downloads in `importPending`, `importBlocked` or `importFailed`, maps `outputPath` back through the path map, and enqueues the folder when it holds a CUE+image album. Items Lidarr can already import are never touched, and the same folder is enqueued once (fingerprint dedup). After the split is imported, Lidarr still shows its original download as `importFailed`; Cuearr never edits Lidarr's queue, so remove that item from Activity yourself. Live proof: [docs/lidarr-queue-proof-2026-12-12.md](lidarr-queue-proof-2026-12-12.md).

| | Webhook / custom script | Queue poller |
|---|---|---|
| Latency | Immediate | Up to one interval |
| Lidarr setup | Connect entry per instance | None beyond URL + API key |
| Missed events (Cuearr down, webhook never set) | Lost until a rescan | Picked up on the next poll |
| Metrics | – | `cuearr_lidarr_queue_*` in `/api/v1/metrics`, `lidarr_queue_poller` in diagnostics |

Both can be on at once; the second trigger for the same album is a no-op.

Response: `{"job_id":"…","created":true|false}` (idempotent per album fingerprint).

## Lidarr Connect

1. Lidarr → **Settings → Connect** → **Webhook**
   - URL: `http://<cuearr-host>:8787/api/v1/hooks/lidarr`
   - Header: `X-Api-Key: <cuearr-api-key>`
   - On Download and/or On Import
   - Path keys (first match): `path`, `DownloadPath`, `DownloadFolder`, `lidarr_trackfile_path`, `lidarr_release_path`, `Lidarr_AddedTrackPaths` (first), `trackFiles[0].path`, then the same under `environment` / `env`. Files are reduced to the album directory.

2. Optional script: [`scripts/lidarr-custom-script.sh`](../scripts/lidarr-custom-script.sh) — prefers `Lidarr_AddedTrackPaths`, `lidarr_trackfile_path`, `lidarr_release_path`.
