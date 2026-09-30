**🇬🇧 English** · [🇫🇷 Français](qBittorrent-Shim-and-Automation-FR)

# qBittorrent Shim & Automation

Hydra exposes a **qBittorrent v4 WebUI-compatible API** under `/api/v2/*` so the
usual automation stack talks to it unchanged: **autobrr**, **Sonarr / Radarr /
Lidarr**, **cross-seed**, etc.

## Pointing tools at Hydra

Configure the tool's "qBittorrent" download client with:

- **Host / port** → your Hydra host, port `8199`.
- **Category** → picks the engine (by its mode) and the save path
  ([[Categories and Routing|Categories-and-Routing]]).

> **The shim does not check the native API key.** `/api/v2/*` uses
> qBittorrent's own cookie login (it always succeeds); the `X-Api-Key` guard is
> only on the native `/api/*`. Don't expose `8199` to the internet unprotected.

## Supported operations

Add, list (`torrents/info`), properties, files, trackers, stop/start,
delete, categories, and **recheck**. Two add-time behaviours worth knowing:

- **`skip_checking=true`** → seed data already on disk without re-hashing
  (trust-fast). The cross-seed / hardlink path.
- **`POST /api/v2/torrents/addTrackers`** / **`removeTrackers`** → edit a
  torrent's trackers, which is what cross-seed uses to graft a second tracker
  onto data you already hold. The same list is what the
  [[Trackers panel|Editing-Trackers]] shows.
- **`POST /api/v2/torrents/reannounce`** → force an announce now, instead of
  waiting for the next scheduled one.
- **`POST /api/v2/torrents/recheck`** (with `hashes=<infohash>`) → force a
  hash-check of on-disk data. Hoard engine only; `hashes=all` is ignored on
  purpose (no mass-recheck storms). See
  [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

## Stop / start, and the states you get back

qBittorrent 5 renamed pause/resume to **stop/start**, and Hydra follows it:
`POST /api/v2/torrents/stop` and `/torrents/start`. The older `pause` and
`resume` verbs still work, so tools written before 5.x need no changes.

A halted torrent comes back as one of two things, and the difference matters to
your automation:

| state | meaning |
|---|---|
| `stoppedUP` / `stoppedDL` | **you** stopped it, it stays stopped across restarts, and nothing automatic will start it |
| `queuedUP` / `queuedDL` | a Hydra scheduler is holding it back, normal, temporary, and it comes back on its own |

Sonarr treats those very differently: `stopped` reads as a deliberate halt,
`queued` reads as "waiting its turn, all is well". Reporting a scheduler hold as
stopped would make it think a human intervened.

The `paused` and `stopped` filters both select the same set, so either spelling
works: `torrents/info?filter=stopped` and `?filter=paused` return the torrents
you stopped.

Stopping also sends an `event=stopped` announce, so the tracker stops counting
you as an active peer right away rather than when your entry goes stale.

## cross-seed

cross-seed injects matches via the qBit API with `skip_checking=true` and an
explicit save-path pointing at your existing data. That's the intended
trust-fast path, Hydra starts seeding the linked data immediately. If you'd
rather have it verified, drop `skip_checking` and let the recheck run.

## autobrr

autobrr filters push new releases to the qBit client with a category; Hydra
routes them per that category. Nothing Hydra-specific to configure beyond the
category setup.
