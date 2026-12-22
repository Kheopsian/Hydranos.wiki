🇬🇧 [[English|Docker-Install]] · 🇫🇷 [[Français|Docker-Install-FR]]

# Install with Docker

*Applies to Hydranos 4.4.*

This page is for anyone running Hydranos in a container: `docker run`, Docker Compose, Unraid, or a NAS container manager such as Synology's.
By the end, your container keeps its torrents and settings across upgrades, stops cleanly, writes files as your user, and is ready for the first-run screen. The words used here are explained in [[Concepts and Glossary|Concepts]].

**Short version:** pick a version tag, mount `/config` and one data folder, and keep `stop_grace_period: 150s` and `restart: unless-stopped`. The first gives Hydranos time to save when it stops; the second is what brings it back after you click a restart button in the web UI.

## Image

| | |
|---|---|
| Name | `ghcr.io/kheopsian/hydranos` |
| Tags | `vX.Y.Z` for each release (with the `v`, e.g. `v4.14.0`) and `sha-<short commit>`. A release does not move `latest`: that tag is only written by a manual run of the build on the default branch, so do not rely on it |
| Architectures | `linux/amd64`, `linux/arm64` |
| Base | `debian:bookworm-slim` |
| Entrypoint | `/usr/local/bin/entrypoint.sh`, which ends by `exec`-ing `hydranos`, so the daemon is PID 1 and receives Docker's SIGTERM directly |

**Use a version tag** (`:v4.14.0`) rather than `:latest`: you then decide when to upgrade, and you can take a backup first.

The older image name `ghcr.io/kheopsian/hydra` is deprecated: do not use it, pull `ghcr.io/kheopsian/hydranos`.

**Do not forget to mount `/config`.** Without it, your settings, your torrent list and your account disappear the next time the container is recreated. The image has no built-in health check either; one is given below.

```mermaid
flowchart LR
  subgraph HOST["Docker host"]
    P1["8199/tcp"]
    P2["16171/tcp + 16171/udp"]
    P3["16172/tcp + 16172/udp"]
    D1["./config"]
    D2["./data"]
  end
  subgraph CT["container"]
    EP["entrypoint.sh"] --> HY["hydranos process"]
    C1["/config"]
    C2["/data"]
    HY --- R["engine race<br/>listen 16171"]
    HY --- HO["engine hoard<br/>listen 16172"]
  end
  P1 -->|"web UI, REST API, qBittorrent shim, MCP"| HY
  P2 --> R
  P3 --> HO
  D1 --- C1
  D2 --- C2
  C1 -->|"config, store, resume state, log"| HY
  C2 -->|"torrent data, via category save paths"| HY
```

## Compose file

Start from this file. It follows the `docker-compose.yml` of the repository, with a fixed version tag instead of `:latest` and `PUID`/`PGID` filled in.

```yaml
services:
  hydranos:
    image: ghcr.io/kheopsian/hydranos:v4.14.0
    container_name: hydranos
    # The web UI's restart buttons exit with code 75 and rely on this.
    restart: unless-stopped
    # Time Docker waits after SIGTERM before it sends SIGKILL.
    # Hydranos tells the trackers it is leaving (5 s at most), then writes
    # every engine's resume state within HYDRANOS_STOP_TIMEOUT (120 s by
    # default). Keep this above that budget. See below.
    stop_grace_period: 150s
    # One open file per peer connection: the entrypoint raises the open-file
    # limit to 1000000, which only works if the hard limit allows it.
    ulimits:
      nofile:
        soft: 1048576
        hard: 1048576
    # Network mode "WireGuard, managed by Hydranos" only (see Managed WireGuard):
    # it needs NET_ADMIN; the sysctl keeps the IPv6 side of a dual-stack .conf.
    # With PUID/PGID, also set HYDRANOS_CAP_NET_ADMIN: "1" below.
    # cap_add:
    #   - NET_ADMIN
    # sysctls:
    #   net.ipv6.conf.default.disable_ipv6: 0
    ports:
      - "8199:8199/tcp"      # web UI, REST API, qBittorrent shim, MCP
      - "16171:16171/tcp"    # race engine, peers (TCP)
      - "16171:16171/udp"    # race engine, peers (uTP)
      - "16172:16172/tcp"    # hoard engine, peers (TCP)
      - "16172:16172/udp"    # hoard engine, peers (uTP)
    environment:
      # Run as your user (see "User and permissions"). Remove both lines to run as root.
      PUID: "1000"
      PGID: "1000"
      # Shutdown write budget: 120, 90s, 2m or 1m30s. Raise stop_grace_period with it.
      # HYDRANOS_STOP_TIMEOUT: "120"
      # Managed WireGuard with PUID/PGID: keep NET_ADMIN after the privilege drop.
      # HYDRANOS_CAP_NET_ADMIN: "1"
    # Docker's json-file driver keeps everything unless told otherwise.
    logging:
      driver: json-file
      options:
        max-size: "128m"
        max-file: "5"
    volumes:
      - ./config:/config     # config, store, resume state, log
      - ./data:/data         # your torrent data: ONE parent folder (see Volumes)
      # Migrating from qBittorrent? Use the container path qBittorrent had
      # (e.g. /downloads) instead of /data: see Migrating from qBittorrent.
```

Start it:

```sh
mkdir -p config data      # create them yourself, so they belong to your user
docker compose up -d
docker compose logs -f hydranos
```

Create the two folders before the first start. Otherwise Docker creates them as root, and Hydranos running as your user cannot write into `/data`.

The same container with `docker run`:

```sh
docker run -d --name hydranos --restart unless-stopped \
  --stop-timeout 150 \
  --ulimit nofile=1048576:1048576 \
  --log-opt max-size=128m --log-opt max-file=5 \
  -p 8199:8199/tcp \
  -p 16171:16171/tcp -p 16171:16171/udp \
  -p 16172:16172/tcp -p 16172:16172/udp \
  -e PUID=1000 -e PGID=1000 \
  -v "$PWD/config:/config" -v "$PWD/data:/data" \
  ghcr.io/kheopsian/hydranos:v4.14.0
```

For the managed WireGuard mode, add `--cap-add NET_ADMIN --sysctl net.ipv6.conf.default.disable_ipv6=0` (and `-e HYDRANOS_CAP_NET_ADMIN=1` with `PUID`/`PGID`); the requirements are on [[Managed WireGuard|Managed-WireGuard]].

### Ports

Publish each engine's port on TCP **and** UDP, and keep the same number on both sides: Hydranos tells trackers its own port, so with `26171:16171` nobody could reach it. The full port list (including extra engines) is on [[Installation and First Run|Installation-and-First-Run]].

If you change `api_port` in `default.toml`, change the mapping too. Rescue mode (store cannot be opened) answers on the same `api_host`/`api_port` as normal mode.

In Docker's default network, Hydranos can rarely open the ports on your router by itself. If the log keeps saying `no automatic port forward; if you are not reachable, forward <port> (TCP and UDP) by hand`, forward 16171 and 16172 (TCP and UDP) on the router yourself. Details: [[Networking|Networking-Modes]].

### Stop grace period: why 150 s

When you stop Hydranos, it does three things before it exits:

1. it finishes the requests in progress (5 s at most);
2. it tells the trackers it is leaving (5 s at most);
3. it saves the progress of every torrent, for at most `HYDRANOS_STOP_TIMEOUT` (120 s by default; `120`, `90s`, `2m`, `1m30s` and `1h` are accepted). The log then says `shutdown flush complete`, with the time it took (`took_s`), or `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved` if it ran out of time.

That is 130 s at worst, so 150 s leaves some room. Docker's own default is **10 s**, after which it kills the container. Hydranos then restarts from its last regular save, up to five minutes old, and rechecks what was in progress.

With a large library, look at `took_s` after a stop. If you raise `HYDRANOS_STOP_TIMEOUT`, raise `stop_grace_period` too and keep it at least 10 s above. More on [[Operating Hydranos|Operating-Hydranos]].

A plain `docker stop hydranos` uses the 150 s too. `docker stop -t 10` does not: the number you type wins.

The restart buttons of the web UI (for example **Restart now** after an engine change) stop Hydranos the same way, then rely on `restart: unless-stopped` to bring it back. Without a restart policy, the container stays stopped. See [[Operating Hydranos|Operating-Hydranos]].

### Optional: a health check

You can add this one. It needs no API key, and uses `bash` because the image has no `curl` or `wget`. If you write your own, do not search for `healthy` alone: it also matches `unhealthy`.

```yaml
    healthcheck:
      test:
        - CMD
        - bash
        - -c
        - exec 3<>/dev/tcp/127.0.0.1/8199 && printf 'GET /health HTTP/1.0\r\n\r\n' >&3 && grep -qE '"status":"(healthy|degraded|starting)"' <&3
      interval: 60s
      timeout: 10s
      retries: 3
```

The check passes while Hydranos loads (`starting`), when all is well (`healthy`) and when one engine has a problem (`degraded`). It fails when the database does not answer, when no engine can receive peers, in rescue mode, and when nothing answers. Remove `degraded` from the pattern if you want to be told about a single engine too. Docker only marks the container unhealthy; it does not restart it. The states are explained on [[Monitoring and Logs|Monitoring-and-Logs]].

This check speaks plain HTTP: if you turn on Hydranos's own HTTPS, it fails: remove it, or write one that uses `https://`.

## Volumes

| Container path | What it holds |
|---|---|
| `/config` | `default.toml` (config file), `hydra.db` (the store, with `-wal`/`-shm` beside it), `bench.db`, one folder per engine (`race/`, `hoard/`, and any extra engine) holding `state.db` (resume state) and `resume/`, `hydranos.log`. `jeprof.*` heap profiles appear only if you send the process SIGUSR1. |
| `/data` | Nothing by default. It is only a mount point for your torrent data. |

What the store and the resume state are, and how they differ: [[Architecture]].

On the first start, Hydranos puts its settings and its database in `/config`. That whole folder is what you back up, with the container stopped: [[Operating Hydranos|Operating-Hydranos]]. The setting `data_dir` points to `/config` too; it has nothing to do with the `/data` mount.

**There is no default save path.** Nothing in Hydranos writes to `/data` on its own: a torrent is refused unless it has a save path or a category that has one. Create categories whose save paths are **container paths** inside a mounted volume, for example `/data/race` and `/data/library`. A save path outside every mount writes into the container layer and disappears on recreate. See [[Categories and Routing|Categories-and-Routing]].

If Sonarr, Radarr or another tool reads the same files, mount the same host folder at the same container path in both containers, so the paths Hydranos reports exist on their side too: [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]]. If you are moving from qBittorrent, keep the container path it used: [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

### One parent mount, for hardlinks

Hardlinks and instant moves only work inside **one** mount. Linux refuses them between two mounts, even when both are on the same disk. This matters for Hydranos's own **Duplicate data** option and moves, and for the hardlinks Sonarr and Radarr create when they import.

So mount one parent folder that holds both downloads and media, at the same container path in every container:

```text
host:  /srv/data/torrents/...   /srv/data/media/...
mount: /srv/data:/data          in Hydranos AND in Sonarr/Radarr
```

Then point Hydranos categories under it (for example `/data/torrents/tv`) and the *arr library under `/data/media`. Two separate mounts such as `/srv/downloads:/data/downloads` and `/srv/media:/data/media` make every link and rename between them fail.

## User and permissions

By default the container runs as **root**, and everything Hydranos writes is owned by root.

Set `PUID` and `PGID` to run as your own user. At each start, the container then:

1. uses that user and group for Hydranos (if you set only one, the other is `1000`);
2. gives them ownership of `/config`. Set `HYDRANOS_SKIP_CHOWN=1` to skip this if the permissions are already right;
3. starts Hydranos.

It **never** changes the owner of `/data`, which can hold millions of files. Make sure your user can write to the folders your save paths point to.

If you use Docker's own `--user` instead, `PUID` and `PGID` are ignored (the log says `already running as uid <N>, ignoring PUID/PGID`) and you have to set the owner of `/config` yourself.

**File permissions.** New files can normally be changed only by the user Hydranos runs as (folders `755`, files `644`). If Sonarr or Radarr must rename or delete them, run them with the same `PUID`/`PGID`. The image has no `UMASK` setting.

**Finding your ids.** On a Linux host, `id -u` and `id -g` (over SSH on a NAS). On Unraid use `99`/`100` (see below). On Synology the first user created is usually uid `1026` and the group `users` is `100`, not `1000`; check with `id` over SSH if you can.

## Environment variables

Read only by `entrypoint.sh`:

| Variable | Default | Effect |
|---|---|---|
| `PUID` | unset | uid to run as. Setting `PUID` or `PGID` turns privilege dropping on. |
| `PGID` | unset | gid to run as. |
| `HYDRANOS_SKIP_CHOWN` | unset | `1` skips the `chown -R` of the config dir. Any other value does not. |
| `HYDRANOS_CONFIG_DIR` | `/config` | Config dir inside the container. The entrypoint always passes `--config <dir>/default.toml`, and a freshly seeded config gets `data_dir = "<dir>"`. Mount your volume there instead of `/config`. Heap profiles still go to `/config/jeprof.*`. |
| `HYDRANOS_CAP_NET_ADMIN` | unset | `1` keeps `CAP_NET_ADMIN` across the `PUID`/`PGID` privilege drop, as an ambient capability inherited by `ip` and `wg`. Needed for the managed WireGuard mode when `PUID`/`PGID` are set; the container must also have `cap_add: NET_ADMIN`, otherwise the entrypoint prints `CAP_NET_ADMIN not available, add --cap-add=NET_ADMIN for managed WireGuard and fwmark routing` and starts without it. Running as root, `cap_add` alone is enough. See [Managed WireGuard](Managed-WireGuard). |
| `HYDRANOS_ENGINE_ID`, `HYDRANOS_ENGINES` | unset | 3.x agent switches. The entrypoint refuses them: it prints `hydranos: ignoring <VAR>: the 3.x agent mode was removed in 4.x …` and starts a normal instance on `<dir>/default.toml`. Remove them to silence the message ([Upgrading from 3.x](Upgrading-from-3x)). |

The daemon itself reads a few more variables, among them `HYDRANOS_STOP_TIMEOUT` (the shutdown write budget, default 120 s, see *Stop grace period* above), `HYDRANOS_LOG_STDOUT` and `RUST_LOG`. Their exact parsing is on [[Configuration: Environment and CLI|Configuration-Environment-and-CLI]].

## Unraid

The repository ships no Unraid template. Add the container by hand: **Docker** tab → **Add Container**, switch to the advanced view, and fill in (Unraid field names as they usually appear; not tested by the maintainer):

| Unraid field | Value |
|---|---|
| Name | `hydranos` |
| Repository | `ghcr.io/kheopsian/hydranos:v4.14.0` |
| Network Type | `Bridge` (behind gluetun: see *Unraid behind gluetun* below) |
| WebUI | `http://[IP]:[PORT:8199]/` |
| Extra Parameters | `--restart=unless-stopped --stop-timeout=150 --ulimit nofile=1048576:1048576` |
| Port (TCP) | Container `8199`, Host `8199` |
| Port (TCP) | Container `16171`, Host `16171` |
| Port (UDP) | Container `16171`, Host `16171` |
| Port (TCP) | Container `16172`, Host `16172` |
| Port (UDP) | Container `16172`, Host `16172` |
| Path | Container `/config`, Host `/mnt/<pool>/appdata/hydranos` (e.g. `/mnt/cache/appdata/hydranos`) |
| Path | Container `/data`, Host one parent share, e.g. `/mnt/user/data` (the same mapping as in Sonarr/Radarr, see *One parent mount, for hardlinks*) |
| Variable | `PUID` = `99` |
| Variable | `PGID` = `100` |

`99:100` is Unraid's usual `nobody:users`, which is what files on user shares are normally owned by. Run Sonarr and Radarr with the same ids.

**Restart policy.** Unraid's Autostart usually only starts containers when the server boots. The restart buttons of the Hydranos web UI need Docker to start the container again, so without `--restart=unless-stopped` Hydranos stays down after the first click.

**Stop timeout.** `--stop-timeout=150` gives Hydranos the 150 s it may need to save. To limit the size of Docker's log as in the compose file, add `--log-opt max-size=128m --log-opt max-file=5`, unless your Docker settings already do it.

**Array stop.** When you stop the array or the Docker service, Unraid stops the containers itself and may apply its own timeout rather than the container's 150 s (not tested by the maintainer). After an array stop, check the last lines of the log with `docker logs hydranos 2>&1 | grep "shutdown flush"`: `shutdown flush complete` means nothing was lost. If the line is missing, stop Hydranos by hand first (Docker tab → **Stop**, or `docker stop -t 150 hydranos`), then stop the array. Behind gluetun, stop Hydranos before gluetun; the order does not affect the save itself, which only writes to `/config`.

### Keep /config off /mnt/user

**Put `/config` on a pool path such as `/mnt/cache/appdata/hydranos`, not on `/mnt/user/...`** (derived from code, not tested on Unraid). `/mnt/user` behaves like a network drive, where Hydranos's databases are slower and less safe:

- the torrent list (`hydra.db`) is written more slowly;
- if you move an existing `hydra.db` there, it may not open, and Hydranos starts in rescue mode;
- **the progress files of the engines (`<engine>/state.db`) have no protection there.** This is the main reason to keep `/config` on a pool path.

An "exclusive" share (Unraid 6.12 and later) should behave like a pool path. `/data` can be a user share.

### Unraid behind gluetun

To run Hydranos inside an existing gluetun container (the network mode **Gluetun**; the managed WireGuard mode is the other way, see [[Managed WireGuard|Managed-WireGuard]]), change the template above as follows. Unraid field names vary between versions; not tested by the maintainer.

1. **Network Type**: `Container`, then pick `gluetun` as the container network, if your Unraid version offers it. Otherwise set Network Type to `None` and add `--net=container:gluetun` to **Extra Parameters**. Keep `--restart=unless-stopped --stop-timeout=150` and the ulimit there.
2. **Remove every Port row** from the hydranos template. A container that shares another's network has no ports of its own; Docker refuses to publish ports on it.
3. In the **gluetun** template, add the Port rows instead: `8199/tcp` for the web UI and APIs, and the peer ports. Which peer port to open and how to set it in Hydranos (the VPN's forwarded port): [[VPN and Egress|VPN-and-Egress]].
4. **WebUI**: the `[IP]:[PORT:8199]` link may not resolve once the container has no ports. Open `http://<your-unraid-ip>:8199/` directly; it reaches Hydranos through gluetun's published port.
5. Sonarr, Radarr and autobrr then reach Hydranos at the Unraid address and port 8199, not at the name `hydranos`.

## Synology and other NAS container managers

Synology's **Container Manager** can create a **Project** from a compose file: paste the compose file above, adapt the host paths (for example `/volume1/docker/hydranos` for `/config` and `/volume1/data` for `/data`) and the ids (see *Finding your ids*). Using a project keeps `stop_grace_period`, the ulimit and the log cap, which the single-container wizard may not expose (not tested by the maintainer). Create the host folders first in File Station.

## Behind a VPN container

Two ways:

- **Inside gluetun.** The whole Hydranos container runs in the VPN container's network namespace (`network_mode: "service:gluetun"`), with the ports published on the VPN container instead. With the network mode **Gluetun**, Hydranos reads the forwarded port from gluetun's control server and follows it. Recipe and what it does and does not protect: [[VPN and Egress|VPN-and-Egress]].
- **Managed WireGuard.** Hydranos brings up one WireGuard tunnel per engine itself, from a provider `.conf`; the container needs `cap_add: NET_ADMIN` (see the commented lines of the compose file above): [[Managed WireGuard|Managed-WireGuard]].

Unraid users: see *Unraid behind gluetun* above.

## Logs

Hydranos always writes its log to the console, which is what `docker logs hydranos` (or `docker compose logs -f hydranos`) shows, capped by the `logging:` block above.

It **also** appends the same log to `/config/hydranos.log`. That file rotates itself at 128 MiB, keeping four old files (`hydranos.log.1` to `.4`), so it takes at most about 640 MiB. Setting `HYDRANOS_LOG_STDOUT` to **any** value, including `0`, turns the file off and leaves only the console. See [[Monitoring and Logs|Monitoring-and-Logs]].

## Updating

1. Read the release notes in the [changelog](https://github.com/Kheopsian/Hydranos/blob/main/CHANGELOG.md).
2. Back up `/config` with the container stopped ([[Operating Hydranos|Operating-Hydranos]]).
3. Change the tag in your compose file, e.g. `:v4.14.0` → the new version.
4. `docker compose pull && docker compose up -d`

Compose stops the old container with your `stop_grace_period`, so resume state is written before the new one starts. On Unraid, edit the Repository tag and click **Apply**. Nothing inside the container updates itself.

Coming from 3.x? The image name changed: read [[Upgrading from 3.x|Upgrading-from-3x]] first.

## The shipped docker-compose.yml

The `docker-compose.yml` at the root of the repository works too, but it uses `:latest`, which a release does not move: put a version tag instead, as above.

If something does not start, see [[Troubleshooting|Troubleshooting]].

## Next step

Now do *First run* on [[Installation and First Run|Installation-and-First-Run]]: open `http://<your-docker-host>:8199`, create the admin account and your first category. Do this before port 8199 is reachable from the internet ([[Security and Access|Security-and-Access]]).
