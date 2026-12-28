# Command line

Besides `cuearr serve`, the binary has read-only helpers for operators. In the container, prefix them with `docker exec cuearr` (the Unraid container is called `Cuearr`). There, give `support-bundle` an `--out` path under `/data`: the container's working directory is `/`, which the cuearr user cannot write, so a bare `docker exec cuearr cuearr support-bundle` fails with `permission denied`.

## Preflight a folder: `cuearr check`

Before pointing Cuearr (or Lidarr) at a folder, ask what would happen, without writing anything:

```bash
cuearr check "/watch/Artist - Album"            # human-readable report
cuearr check --json --pregap keep --out /out "/watch/Artist - Album"
docker exec cuearr cuearr check "/watch/Artist - Album"
```

It runs the same detection as the scanner (sidecar `.cue`, a FLAC with an embedded `CUESHEET`, or a WavPack with an APEv2 `Cuesheet` tag), reports the sheet encoding, artist/album/year/discs, every track with its start, length and output file name, the image header (FLAC STREAMINFO or WAV format and duration), pregap handling and the output folder, and lists warnings. `--out` also previews multi-disc grouping against that output root: `Joins: disc [1] …` (`joins_discs` in `--json`) when the album folder already holds other discs of the same box set, or the rejection when they belong to a different one. It is strictly read-only: no SQLite, no staging folder, no output, no temp files, and the image is not hashed. Exit code `0` = would split, `1` = rejected or not an album (the reason is printed), `2` = usage error.

## Bug-report bundle: `cuearr support-bundle`

```bash
cuearr support-bundle                                   # reads $CUEARR_DB_PATH, else $CUEARR_DATA_DIR/cuearr.db, else /data/cuearr.db
cuearr support-bundle --db /data/cuearr.db --out /tmp/bundle.tar.gz --recent 20
cuearr support-bundle --album <job id>                  # adds album.json for one failed album
docker exec cuearr cuearr support-bundle --out /data/bundle.tar.gz
```

Writes `cuearr-support-bundle-<UTC timestamp>.tar.gz` with one folder `cuearr-support-bundle/` holding `summary.json` (cuearr, Go, OS/arch, schema version, `shntool`/`flac`/`metaflac` versions), `settings.redacted.json`, `env.redacted.json` (`CUEARR_*` only) , `jobs-summary.json` (counts by status plus the last N failed or rejected jobs with their attempts) and `mounts.json` (data, output and watch folders: exists, readable/writable by this user, free space, warnings). `--album <job id>` adds `album.json` with that job's attempts, output folder name and the last 200 log lines. Every API key, token, password, password hash, OIDC/webhook/session secret, URL user-info and query value is replaced with `[REDACTED]`; unknown `CUEARR_*` variables are listed with a redacted value; job paths are reduced to file names. The database is opened with SQLite `mode=ro`, so it works while the server is stopped or will not start, and nothing in the data, watch or output folders is written. It never overwrites an existing archive. Exit code `0` = created, `1` = runtime error (missing database, unwritable output), `2` = usage error. Read the JSON before attaching it to a public issue.
