# First album in 10 minutes

Run **Cuearr v1.0.0**, ask it what it would do with an album you already own, then let it split that album. You do not need to clone this repo, install Go, or set up Lidarr. Lidarr comes after, in the [demo path](lidarr-plex-demo.md).

## What you need

- Docker: the Unraid **Apps** tab (Community Applications), or Docker with Compose on any Linux host.
- One album in its own folder: a single lossless image (FLAC, WAV, APE or WavPack) plus its `.cue` sheet. A FLAC or WavPack with the sheet embedded works without a `.cue`, and so do box sets with one folder per disc (`CD1/`, `CD2/`).
- About 10 minutes.

No album at hand? [Make a synthetic one](#no-album-at-hand-use-a-synthetic-one) and use it in steps 2 and 3.

## 1. Install

### Unraid (Community Applications)

1. **Apps** tab → search `Cuearr` → **Install**.
2. Keep or change the three paths: **Appdata** → `/data` (default `/mnt/user/appdata/cuearr`), **Watch folder** → `/watch` (default `/mnt/user/music/cue-incoming`), **Output folder** → `/out` (default `/mnt/user/music/cue-ready`).
3. Set `CUEARR_INITIAL_PASSWORD`.
4. Leave **Extra Parameters** at `--user 99:100`. Without it Cuearr cannot write to Unraid shares and stops with `unable to open database file`.
5. **Apply**. The container reports `healthy` within a minute.

The manual template and more detail are in [install → Unraid](install.md#unraid).

### Docker Compose

Make an empty folder, for example `~/cuearr`, and save this in it as `compose.yaml`:

```yaml
services:
  cuearr:
    image: ghcr.io/marcatos/cuearr:latest
    container_name: cuearr
    ports:
      - "8787:8787"
    environment:
      CUEARR_INITIAL_PASSWORD: ${CUEARR_INITIAL_PASSWORD:?set CUEARR_INITIAL_PASSWORD}
    volumes:
      - cuearr-data:/data
      - ./watch:/watch
      - ./out:/out
    restart: unless-stopped

volumes:
  cuearr-data:
```

Then start it:

```bash
cd ~/cuearr
mkdir -p watch out
sudo chown 1000:1000 watch out   # the container runs as uid 1000
export CUEARR_INITIAL_PASSWORD='choose-a-strong-password'
docker compose up -d
```

`:latest` tracks the newest release (today v1.0.0). Pin `ghcr.io/marcatos/cuearr:v1.0.0` if you prefer fixed versions. If you run a checkout of this repo, [`deploy/docker`](../deploy/docker/docker-compose.yml) has the same service with a `build:` entry.

### Log in

Open **http://\<host\>:8787** and log in with the password you set. There is no username. The Queue is empty.

## 2. Check your album (read-only)

`cuearr check` runs the same detection as the watcher and prints what a split would produce. It writes nothing: no database, no output folder, no temp files, and the image is not hashed. Run it in a throwaway container that mounts your music **read-only**. Replace `/path/to/music` with the folder that holds the album folder:

```bash
docker run --rm --entrypoint cuearr \
  -v "/path/to/music:/music:ro" \
  ghcr.io/marcatos/cuearr:latest \
  check "/music/Artist - Album"
```

On Unraid, run it in the terminal (the **>_** icon in the top bar) with a share path such as `/mnt/user/music`. Mount the parent folder, not the album folder itself: for box sets, disc folder names such as `CD2` are part of what Cuearr reads. If the output says `permission denied`, the container user (uid 1000) cannot read the files; add `--user "$(id -u):$(id -g)"` (on Unraid `--user 99:100`).

An album Cuearr would split ends with `Result:   OK` and exit code `0`:

```text
Folder:   /music/Cuearr Test - Fixture Album
CUE:      /music/Cuearr Test - Fixture Album/album.cue (sidecar, utf-8)
Album:    Cuearr Test — Fixture Album (2026)
Image:    album.wav wav 44100 Hz 16-bit 2 ch 6.00s
Output:   Cuearr Test - Fixture Album (2026)
Tracks:   2 (pregap: drop)
  00:00:00 01 - Track One.flac  [3.00s]
  00:03:00 02 - Track Two.flac  [3.00s]
Result:   OK, Cuearr would split this album (nothing was written)
```

Read the `Album`, `Output` and `Tracks` lines: that is the folder and the file names Lidarr will see. `Warning:` lines do not stop the split; read them before you go on.

`Result:   REJECTED: …` (exit code `1`) means Cuearr would not queue the folder, and the reason says why: no `.cue`, two `.cue` files, an image the sheet names but the folder lacks, a data track. [Troubleshooting](troubleshooting.md#the-job-is-failed) maps each message to a fix. Fix the folder (or a copy of it) and run the check again.

Options: `--out DIR` (mount that output folder too) also previews the output path and multi-disc joins against albums already published there, `--pregap keep` shows the hidden-track pregap as its own track, and `--json` prints the report as JSON. Once Cuearr is running, the same check works inside it, for example before you retry a failed job: `docker exec cuearr cuearr check --out /out "/watch/Artist - Album"`. All options: [command line](cli.md).

## 3. First split

Copy the album folder into the watch folder. Copy, do not move: Cuearr never changes a source folder, but a copy leaves your library exactly as it was.

- **Compose:** `cp -r "/path/to/music/Artist - Album" ~/cuearr/watch/`
- **Unraid:** copy it into the share mapped to `/watch` (default `/mnt/user/music/cue-incoming`), for example with `cp -r` in the terminal.

For a large album on a slow disk or over the network, copy it to a temporary folder on the same disk first and then `mv` it into the watch folder, so Cuearr sees the complete folder at once. If a job did start on a half-copied folder and failed, press **Retry** once the copy has finished.

What to expect:

1. **Queue:** the job moves `queued` → `running` → `publishing` → **`completed`**. `completed` means the split was verified, not just that a tool exited 0: track count, FLAC decode, duration and tags match the sheet, and the decoded tracks hash to the same PCM as the image.
2. **Output:** the folder from the check, for example `out/Artist - Album (Year)/`, holds `01 - Title.flac`, `02 - …` (box sets: `1-01 - …`, `2-01 - …`) and a hidden `.cuearr-publication.json` manifest.
3. **History / logs:** the job log has `pcm_verified=true` and no error text.
4. **Source:** the copy in the watch folder is untouched. You can delete it once you are happy with the tracks; Cuearr will not split the same album twice, because jobs are deduplicated by content fingerprint.

## 4. When the job fails

- The job page shows a short hint, and [troubleshooting](troubleshooting.md) has the full table. Fix the cause, then press **Retry** on the job; it keeps the attempt history.
- To report it, make a support bundle and open a [split-failure issue](https://github.com/marcatos/cuearr/issues/new/choose). The bundle redacts keys, passwords and secrets and reduces paths to file names; read the JSON files before you attach it, and never attach audio.

```bash
docker exec cuearr cuearr support-bundle --out /data/bundle.tar.gz
docker cp cuearr:/data/bundle.tar.gz .   # Compose: copy it out of the data volume
```

On Unraid the container is called `Cuearr` (`docker exec Cuearr …`) and the archive appears in the appdata folder.

## 5. Next: Lidarr

When the job is `completed` and the tracks are in `out/`, wire Lidarr:

**[Lidarr / Plex demo path](lidarr-plex-demo.md)**: folder layout, webhook URL, API key, custom script, and the optional Lidarr import (Path C). CI checks the webhook and the import-request payload. It does not run your Lidarr or Plex. The Plex step is [documented](plex-after-import.md), not automated. Background on the triggers: [Lidarr wiring](lidarr-wiring.md).

For other installers (Proxmox, Helm, binary), see [install](install.md).

## No album at hand? Use a synthetic one

The repo's fixture script builds a copyright-free two-track album (two 3-second tracks, FLAC image + CUE). It needs `bash` and `flac` plus `ffmpeg` or `sox` on the host, and runs without a clone:

```bash
curl -fsSLO https://raw.githubusercontent.com/marcatos/cuearr/main/scripts/generate_fixture.sh
bash generate_fixture.sh /tmp/cuearr-fixture/e2e_album
```

Check it with `-v /tmp/cuearr-fixture:/music:ro` and `check /music/e2e_album`, then copy `/tmp/cuearr-fixture/e2e_album` into the watch folder. The job ends `completed` with `out/Cuearr Test - Fixture Album/01 - Track One.flac` and `02 - Track Two.flac`; the fixture has no date, so the folder has no year. This is the same fixture CI splits ([compatibility matrix](compatibility-matrix.md)). On Windows, `pwsh scripts/generate_fixture.ps1` does the same from a clone.
