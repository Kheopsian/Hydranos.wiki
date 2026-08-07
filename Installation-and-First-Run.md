**🇬🇧 English** · [🇫🇷 Français](Installation-and-First-Run-FR)

# Installation & First Run

## Docker Compose (recommended)

A ready image is published to GHCR: `ghcr.io/kheopsian/hydra`. Pin a version
(`:v3.3.0`) for production; `:latest` tracks `main`.

```yaml
services:
  hydra:
    image: ghcr.io/kheopsian/hydra:latest
    container_name: hydra
    restart: unless-stopped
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
> folder anywhere else means the container regenerates the admin password and
> API key on **every** restart. See [[Troubleshooting]].

## Running as a non-root user (PUID/PGID)

By default the container runs as **root**, so everything it writes — the config,
the resume data, the payload — is owned by `0:0`. Set `PUID` and `PGID` and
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
small — config, resume data, store), the file-descriptor limit is raised
*before* the drop so it is still inherited, and the daemon plus both engines run
as your user. Leaving both variables unset keeps the previous behaviour exactly.

> ⚠️ **Switching an existing installation from root to PUID/PGID.** Everything
> Hydra already wrote belongs to `root`, and your new user cannot write to it.
> Hydra will not be able to finish downloads, write resume data or recheck those
> torrents — and it fails torrent by torrent, not loudly at boot. **Chown your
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
missing — but fwmark-based VPN routing will not work. See [[Gluetun VPN|Gluetun-VPN]].

## First boot

On the first start, with no credentials configured, Hydra:

1. generates a random **API key** and writes it into `default.toml`,
2. generates a random **admin password**, bcrypt-hashes it into `[auth]`, and
   **prints the plaintext once** in the logs (level WARN, `username=admin
   password=…`).

Grab that password from `docker logs hydra`, then log in at
`http://<host>:8199` as `admin`. You can change it later from the UI
(*Config → Account*). Both are idempotent: a reboot with the hash already set
does **not** regenerate anything.

If you'd rather set the password yourself:

```bash
docker run --rm --entrypoint hydra ghcr.io/kheopsian/hydra:latest hash-password 'yourpassword'
# paste the printed bcrypt hash into [auth] password_hash in ./config/default.toml
```

## Adding your first torrent

Use the **Add Torrent** button in the UI, or point an automation tool at the
[[qBittorrent shim|qBittorrent-Shim-and-Automation]]. If the data already
exists on disk, read [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]]
first — it decides whether Hydra trusts or verifies it.

## Build from source

Requires Rust (2021+) and Go 1.25. The multi-stage `Dockerfile` builds both and
is the recommended path; see the README for the manual `cargo`/`go build`
commands.
