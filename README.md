# Stremio Local File Server

Stream local media files in Stremio via an HTTP file server.

## Architecture

```
Stremio → Addon (Node.js:7001) → File Server (Python:3003) → Local Disk
```

- **Addon** serves the Stremio protocol (catalog, streams)
- **File Server** serves video files with range request support and thumbnail extraction

## Quick Start

```bash
# 1. Configure
cp .env.example .env
# Edit .env: set MEDIA_DIR and DOMAIN (DNS A/AAAA -> host; open ports 80/443)

# 2. Run (starts file server, addon, and Caddy with automatic HTTPS)
docker compose up -d --build

# 3. Install in Stremio
# Open: https://<DOMAIN>/addon/manifest.json
```

## Manual Setup

### File Server

```bash
cd file-server
pip install -r requirements.txt
python server.py /path/to/media --port 3003 --api-key mysecret
```

### Addon

```bash
cd addon
npm install
FILE_SERVER_URL=http://localhost:3003 FILE_SERVER_API_KEY=mysecret PORT=7001 node index.js
```

## API

### File Server

| Endpoint | Description |
|---|---|
| `GET /health` | Health check |
| `GET /api/list` | List video files |
| `GET /api/thumbnail/{filename}` | Video thumbnail (`?shape=poster` for a 2:3 card, default `landscape` 16:9) |
| `GET /{path}` | Stream video (range requests) |

### Authentication

API key via:
- `X-API-Key` header
- `Authorization: Bearer <key>`
- `?key=<key>` query param

## Configuration

| Variable | Description | Default |
|---|---|---|
| `MEDIA_DIR` | Media directory path (single) | `/path/to/media` |
| `SOURCE_DIRS` | Multiple directories (comma-separated, overrides `MEDIA_DIR`) | (none) |
| `API_KEY` | Shared API key | (none) |
| `PORT` | Addon port | `7001` |
| `DOMAIN` | Public hostname served by Caddy; also builds `FILE_SERVER_PUBLIC_URL` | `localhost` |
| `FILE_SERVER_PUBLIC_URL` | Client-facing file-server base URL | `https://<DOMAIN>/media` |

## Supported Formats

**Video:** `.mp4` `.mkv` `.avi` `.mov` `.wmv` `.flv` `.webm` `.m4v` `.mpg` `.mpeg` `.3gp` `.ogv` `.ts` `.m2ts`

**Subtitles:** `.srt` `.ass` `.sub` `.ssa`

## Series Support

Folder-based season/episode parsing. Addon exposes both "movie" and "series" catalogs.

### Folder Structure

```
Media/
├── Movies/
│   └── Inception.mp4          # → movie
├── Breaking Bad/
│   ├── Season 1/
│   │   ├── S01E01 - Pilot.mkv   # → series, S1E1
│   │   └── S01E01.eng.srt       # → subtitle
│   └── Season 2/
│       └── S02E03.mkv           # → series, S2E3
├── Anime/
│   └── S01E05.mkv              # → series (SxxExx in filename)
└── S02E10.mkv                   # → series (root level)
```

### Detection Rules

- `SxxExx` or `01x01` in filename → series
- 3+ path levels + season folder (`Season N`, `S01`, `Temporada N`, `Saison N`, `Staffel N`, `Stagione N`) → series
- Season folder supports English, Spanish, French, German, Italian

### Subtitle Detection

Subtitle files matched to videos by filename stem prefix in same directory:

```
Movie.mp4          + Movie.eng.srt      → English subtitle
Movie.mp4          + Movie.spa.srt      → Spanish subtitle
Movie.mp4          + Movie.srt          → language from filename
```

Language codes: `.eng` → English, `.es`/`.spa` → Spanish, `.fr` → French, `.de` → German, `.pt` → Portuguese, `.ja` → Japanese, `.ko` → Korean, `.zh` → Chinese, and more.

## Multi-Directory Support

Serve multiple media directories. Set `SOURCE_DIRS` env var:

```bash
SOURCE_DIRS=/media/tv,/media/movies,/media/anime
```

Each path must be mounted in `docker-compose.yml`:

```yaml
volumes:
  - /host/tv:/media/tv:ro
  - /host/movies:/media/movies:ro
  - /host/anime:/media/anime:ro
environment:
  - SOURCE_DIRS=/media/tv,/media/movies,/media/anime
```

## TODO

- [x] Series type support (folder-based season/episode parsing)
- [x] Subtitle detection (`.srt`/`.ass` alongside videos)
- [x] Multi-directory support
- [x] TMDB metadata support
- [x] OpenSubtitles subtitle support

## LinuxServer.io-style variant (optional all-in-one)

Single-container LSIO variant with s6-overlay supervision, PUID/PGID permission
model and `/config` persistence. Runs **both** services (file-server + Stremio
addon) in one container — addon talks to the file server via `localhost:3003`.

Files:

- `Dockerfile.alpine` / `Dockerfile.ubuntu` — dual-base, multi-arch (amd64/arm64)
- `root/etc/s6-overlay/...` — `init-stremio-file-server` (oneshot: PUID/PGID + `/config`) plus
  longrun services `svc-file-server` (port 3003) and `svc-addon` (port 7001)
- `docker-bake.hcl` — build targets for both bases
- `docker-compose.lsio.yml` — ready-to-run compose example
- `.github/workflows/build.yml` — bake-plan validation + per-variant build checks
- `.github/workflows/docker-publish.yml` — `lsio-build` (per-arch bake, digest push)
  + `lsio-merge` (multi-arch manifest)

Published tags (multi-arch `amd64`/`arm64`):

| Tag | Meaning |
|-----|---------|
| `:latest` | split file-server (unchanged) |
| `:alpine` | all-in-one, Alpine base |
| `:ubuntu` | all-in-one, Ubuntu noble base |
| `:lsio-latest` | alias for `:alpine` on `main` |
| `:<base>-sha-<short>` | per-commit |
| `:<base>-vX.Y.Z` | release tags |

`latest` deliberately stays on the split file-server image so existing
two-container deployments are never silently swapped for the all-in-one one.

Run:

```bash
# published image (LSIO_BASE=alpine|ubuntu)
docker compose -f docker-compose.lsio.yml up -d

# build from source instead
docker compose -f docker-compose.lsio.yml up -d --build
LSIO_BASE=ubuntu docker compose -f docker-compose.lsio.yml up -d --build

# or pick base explicitly
docker build -f Dockerfile.ubuntu -t stremio-file-server:ubuntu .
```

Install as Stremio addon: `http://localhost:7001/manifest.json` (same protocol as
the two-container setup). Media stays read-only under `/media`; persistent app
state lives in `/config`.

## Troubleshooting

### `container name "/stremio-file-server" is already in use`

```
Error response from daemon: Conflict. The container name "/stremio-file-server"
is already in use by container "<id>". You have to remove (or rename) that
container to be able to reuse that name.
```

Cause: container names are globally unique in Docker, including stopped
(`Exited`) containers. Both deployment shapes hard-code
`container_name: stremio-file-server` — the split shape on its `file-server`
service, the LSIO shape on its `stremio-file-server` service. After switching
shapes (or after a `stop` that never removed the container), the old exited
container still owns the name, and Compose will not adopt or remove it because
it belongs to a service the current compose file no longer defines. The new
container then fails to create.

Fix: confirm the holder is the stopped leftover, remove it, start again:

```bash
docker ps -a --filter name=stremio-file-server   # holder shows Exited + old image/service
docker rm <id>                                   # no -v: keeps named volumes (subtitle cache)
docker compose up -d --remove-orphans            # also clears other split-shape orphans (e.g. stremio-addon)
```

Do not use `docker rm -v` unless you also want the
`stremio-file-server_subtitle-cache` volume deleted.
