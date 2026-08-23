**🇬🇧 English** · [🇫🇷 Français](Installation-and-First-Run-FR)

# Installation & First Run

## Docker Compose (recommended)

A ready image is published to GHCR: `ghcr.io/kheopsian/hydra`. Pin a version
(`:v3.127.1`) for production; `:latest` tracks `main`.

```yaml
services:
  hydra:
    image: ghcr.io/kheopsian/hydra:latest
    container_name: hydra
    restart: unless-stopped
    stop_grace_period: 30s # let the engines flush before the kill -- see below
    ports:
      - "8199:8199"        # web UI / API
      - "16171:16171"      # race listen port (forward on your router)
      - "16172:16172"      # hoard listen port
    volumes:
      - ./config:/config   # config, resume data, durable store
      - /path/to/data:/data
```

> **Volume convention is `/config` (singular).** The image reads and writes its
> config, resume data and durable store under `/config`. Mounting your host
> folder anywhere else means the container starts from scratch on **every**
> restart: a new API key, and the first-run form asking for an admin account
> again. See [[Troubleshooting]].

## Stopping Hydra cleanly

Hydra needs a moment on the way down. When it gets SIGTERM it saves its durable
store, then asks each engine in turn to flush its resume data - the record of
which pieces are already on disk.

Docker's default is to kill the container **ten seconds** after SIGTERM, for the
whole container. That is not enough to get through both engines, so the flush is
cut short and the next start re-checks pieces that were already complete. On a
large instance that is a long, pointless hash pass; on a torrent that just
finished, it can drop back to 0%.

Give it a real budget:

```yaml
services:
  hydra:
    stop_grace_period: 30s
```

With `docker run`, the equivalent is `--stop-timeout 30`, and an ad-hoc stop
takes `docker stop -t 30 hydra`. Under systemd (see [[Bare-Metal-Install]]),
`TimeoutStopSec=30`.

Each engine gets **10 seconds** of that budget by default, and the two are
stopped one after the other - which is why the container needs more than twice
one engine's share. The default suits an ordinary instance: a full resume sweep
runs at roughly 36 000 torrents per second on an SSD. If you hold several
hundred thousand torrents, raise it and raise the grace period with it:

```yaml
services:
  hydra:
    stop_grace_period: 120s
    environment:
      HYDRA_STOP_TIMEOUT: 45s   # per engine; accepts "45s", "2m", or a bare 45
```

If an engine overruns its share you get a warning in the log - `engine did not
exit in time, killing it` - which is the signal to raise both numbers.

## Running as a non-root user (PUID/PGID)

By default the container runs as **root**, so everything it writes - the config,
the resume data, the payload - is owned by `0:0`. Set `PUID` and `PGID` and
Hydra drops privileges at start instead, which is what Sonarr, Radarr and
friends need in order to hardlink or move what Hydra downloaded.

```yaml
services:
  hydra:
    environment:
      PUID: 1000      # id -u
      PGID: 1000      # id -g
```

On Unraid the usual pair is `PUID: 99` / `PGID: 100` (`nobody:users`).

What happens on start: the config directory is chowned to that user (it is
small - config, resume data, store), the file-descriptor limit is raised
*before* the drop so it is still inherited, and the daemon plus both engines run
as your user. Leaving both variables unset keeps the previous behaviour exactly.

> ⚠️ **Switching an existing installation from root to PUID/PGID.** Everything
> Hydra already wrote belongs to `root`, and your new user cannot write to it.
> Hydra will not be able to finish downloads, write resume data or recheck those
> torrents - and it fails torrent by torrent, not loudly at boot. **Chown your
> payload directory first**, then set the variables:
>
> ```bash
> chown -R 1000:1000 /path/to/data
> ```
>
> Hydra deliberately does **not** do this for you: a payload directory can hold
> millions of files across several mount points, and touching it is your call,
> not the container's. The config directory is chowned automatically; skip even
> that with `HYDRA_SKIP_CHOWN=1` if you have already sorted the permissions out.

If an add fails with `save path "…" is not writable (running as uid …)`, this is
exactly what happened: the destination belongs to someone else.

**VPN with an fwmark.** Dropping privileges also drops `CAP_NET_ADMIN`, which
the fwmark routing path needs to set `SO_MARK` on outbound sockets. If you use
it, keep the capability:

```yaml
    environment:
      PUID: 1000
      PGID: 1000
      HYDRA_CAP_NET_ADMIN: 1
    cap_add:
      - NET_ADMIN
```

Without both of those, Hydra still starts and logs that the capability is
missing - but fwmark-based VPN routing will not work. See [[Gluetun VPN|Gluetun-VPN]].

## First boot

On the first start, with no credentials configured, Hydra:

1. generates a random **API key** and writes it into `default.toml`,
2. leaves `[auth] password_hash` empty, which means *first run*: **no password
   is generated**, so none can be lost or leaked through a log.

Open `http://<host>:8199` and the UI asks you to create the admin account. That
first-run form is only accepted **from localhost or a private network** - a node
reachable from the internet cannot have its account claimed by whoever finds it
first.

Once the hash is set, it is set: a restart regenerates nothing.

> An `--agent-only` node serves no web UI, so there is nothing to set up there.
> Its access control is the agent token.

If you'd rather set the password yourself:

```bash
docker run --rm --entrypoint hydra ghcr.io/kheopsian/hydra:latest hash-password 'yourpassword'
# paste the printed bcrypt hash into [auth] password_hash in ./config/default.toml
```

## Adding your first torrent

Use the **Add Torrent** button in the UI, or point an automation tool at the
[[qBittorrent shim|qBittorrent-Shim-and-Automation]]. If the data already
exists on disk, read [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]]
first - it decides whether Hydra trusts or verifies it.

## Build from source

Requires Rust (2021+) and Go 1.25. The multi-stage `Dockerfile` builds both and
is the recommended path; see the README for the manual `cargo`/`go build`
commands.
