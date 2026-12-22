🇬🇧 [[English|Installation-and-First-Run]] · 🇫🇷 [[Français|Installation-and-First-Run-FR]]

# Installation and First Run

*Written for Hydranos 4.4, with the main changes up to 4.14 added.*

This page is for anyone installing Hydranos for the first time. It lists what you need and which ports to open, helps you pick between Docker, Linux and Windows, then walks through the first run, which is the same everywhere.

## What you need

- **A folder for Hydranos itself.** It holds the settings (`default.toml`), the log (`hydranos.log`) and the progress of each torrent. The list of your torrents is a database, the *store* (`hydra.db`), in the data dir (`[daemon] data_dir`): the same folder in Docker, `/var/lib/hydranos` with the bundled Linux script, `data` next to the config file on Windows. Keep both on a local disk.
- **A folder for your downloads.** Hydranos has **no default save path**: each torrent goes where its category says, or to a path you give. The folder only has to exist and be writable by Hydranos.
- **Open ports**, listed below.

The platform pages tell you where these folders are on each platform. [[Architecture]] explains what each file is.

## Ports

| Port | Protocol | Used by | Who must reach it |
|---|---|---|---|
| 8199 | TCP | Web UI, REST API (`/api`), qBittorrent shim (`/api/v2`), MCP server (`/mcp`), `/health`, `/metrics` | You, your browser, Sonarr/Radarr/autobrr/cross-seed, scripts. Keep it on your LAN or behind a VPN/reverse proxy. |
| 16171 | TCP + UDP | `race` engine: peer connections (TCP) and uTP (UDP, same port number) | BitTorrent peers. Forward it from the internet for incoming connections. |
| 16172 | TCP + UDP | `hoard` engine: peer connections (TCP) and uTP (UDP) | BitTorrent peers. Forward it from the internet. |
| your choice | TCP + UDP | each extra engine, on its own `listen_port` | BitTorrent peers. |
| 16371 / 16372 | TCP + UDP | `race` / `hoard` on a machine enrolled with the node enrolment script (it writes these ports instead of 16171/16172) | BitTorrent peers. See [Nodes and Multiple Machines](Nodes-and-Multiple-Machines). |

The values come from the config file: `[daemon] api_port`, `[race] listen_port`, `[hoard] listen_port`. By default (`auto_port_forward = true`) Hydranos also asks your router to forward each engine port, **TCP and UDP** (NAT-PMP, then UPnP; NAT-PMP on Linux only). When the router does not answer, forward both by hand. Details on [[Networking: Ports and Port Forwarding|Networking-Modes]].

## Choose your platform

All three run the same `hydranos` binary, with the same web UI, APIs and engines. Pick the one that matches the machine you already have.

| | Docker | Linux (bare metal) | Windows |
|---|---|---|---|
| Artefact | image `ghcr.io/kheopsian/hydranos` (tag `v4.14.0`), linux/amd64 and linux/arm64 | `hydranos-v4.14.0-linux-<amd64\|arm64>.tar.gz` + `.sha256` | `hydranos-v4.14.0-windows-amd64.zip` + `.sha256` |
| Config file | `/config/default.toml` (inside the container) | `/etc/hydranos/default.toml` (bundled install script) | `default.toml` beside `hydranos.exe` (e.g. `C:\Hydranos\default.toml`), or the path you pass with `--config` |
| Store (`hydra.db`) | `/config` (the image sets `data_dir` to the config folder) | `/var/lib/hydranos` | `data` next to the config file (e.g. `C:\Hydranos\data`) |
| Torrent data | a host folder you mount, e.g. `/data` | any local path | any local path |
| How it runs | container, `restart: unless-stopped` | systemd service `hydranos.service` | `hydranos.exe`, no console window, tray icon |
| Clean stop | `docker stop` (SIGTERM), within `stop_grace_period` | `systemctl stop hydranos` (SIGTERM), within `TimeoutStopSec` | tray **Quit Hydranos**, or Ctrl+C in a console |
| Interface pinning (`bind_interface`) | yes | yes | no (refused: an engine that has it stays off the network) |
| Managed WireGuard | yes, with `cap_add: NET_ADMIN` | yes, with `CAP_NET_ADMIN` and `ip`/`wg` installed | no |
| Updating | pull the new image, recreate the container | `/opt/hydranos/hydranos-update` (installed by the bundled script) | `hydranos-update.exe`, or tray **Check for updates** |

**Let Hydranos stop by itself.** When you stop it properly, it tells the trackers it is leaving and saves the progress of every torrent, which can take up to about two minutes with a very large library. If it is killed before that (Docker's or systemd's time limit, **End task** in Task Manager), it loses the last few minutes of progress and rechecks the torrents concerned. The restart buttons of the web UI stop it properly too, but need something to start it again: a Docker restart policy or systemd. On Windows, Hydranos restarts itself. Details: [[Operating Hydranos|Operating-Hydranos]].

Install guides, in no particular order of preference:

- [[Install with Docker|Docker-Install]]: Compose, Unraid, `PUID`/`PGID`.
- [[Install on Linux (bare metal)|Bare-Metal-Install]]: release tarball and systemd.
- [[Install on Windows|Windows-Install]]: zip, tray icon, starting with Windows.

Come back here for *First run* once the process is running.

## First run

The first time Hydranos starts, it creates its config file if there is none, generates an API key and opens port 8199. **No admin account and no password exist yet:** you create the account yourself in the browser, with a one-time setup code that Hydranos prints in its log.

While it loads, the page shows a startup screen that goes away by itself, within seconds on a new install. You cannot log in or create the account until then. If **Create account** fails with `Setup failed (<status>)` or `Hydranos is starting …`, wait for the startup screen to go and try again.

Open `http://<host>:8199` (for example `http://192.0.2.10:8199`, or `http://localhost:8199` on the same machine).

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as hydranos on port 8199
    B->>H: GET /
    H-->>B: web UI page
    B->>H: GET /api/setup
    H-->>B: needs_setup = true (no password_hash yet)
    Note over B: Welcome to Hydranos screen
    B->>H: POST /api/setup with username, password and setup code
    alt torrents still loading
        H-->>B: refused, the startup router only routes GET /api/setup
    else caller not on loopback or a private network
        Note over H: socket peer first, then the first X-Forwarded-For address
        H-->>B: 403 first-run setup only answers a local caller, run hydranos reset-password on the host
    else wrong or missing setup code
        H-->>B: refused, the code is in the Hydranos log
    else password under 8 characters
        H-->>B: 400 password must be at least 8 characters
    else accepted
        H->>H: write [auth] username and password_hash to default.toml
        H-->>B: 200 with status ok, username, api_key
    end
    Note over B: API key stored in this browser, page reloads
    B->>H: later API calls carry the X-Api-Key header
    B->>H: any later POST /api/setup
    H-->>B: 409 admin account already configured
```

### Create the admin account

The page shows **Welcome to Hydranos** with the text **Create your admin account to get started.**

1. Pick a **Language** if you want (it reloads the page).
2. **Username** is prefilled with `admin`; change it if you like. An empty name also becomes `admin`.
3. Type a password in **Password (min 8 characters)** and again in **Confirm password**. Fewer than 8 characters is refused.
4. Type the **Setup code**. Hydranos prints it in its log at every start: `docker logs hydranos | grep 'setup code'` with Docker, `journalctl -u hydranos | grep 'setup code'` with systemd, or `hydranos.log` beside `default.toml` on Windows.
5. Click **Create account**.

If the data dir is on network storage, the same screen shows a warning (**Config on network storage detected …**), because the database is less safe there. Move `data_dir` to a local disk, or keep backups of it.

Hydranos saves the username and a scrambled form of the password (a hash) in `default.toml`, then the page reloads and you are signed in. There is one admin account and no other users. On another browser, the **Hydranos login** screen asks for the same username and password.

On a fresh instance a window **Import an existing library** (qBittorrent / Transmission) may open by itself after the reload. Click **Skip** in both cases. If you are migrating from qBittorrent, read *Your API key* and *Do not expose port 8199* below, then follow [[Migrating from qBittorrent|Migrating-from-qBittorrent]] instead of the *Create your first category* and *Add your first torrent* sections: that page tells you which categories to create so that they match your old client.

> Want another password later? Use the **Change password** card under **Config** (at least 8 characters; you stay signed in). Lost it? Run `hydranos reset-password` on the host (`hydranos reset-password - path/to/default.toml` if the config is elsewhere), then restart Hydranos. Details per platform on [[Security and Access|Security-and-Access]].

### Your API key

The API key is what your scripts and tools use to talk to Hydranos: the REST API, the MCP server, and Sonarr or Radarr if you prefer it to the admin password. Hydranos generates it at the first start and writes it into `default.toml`. Treat it like a password: it opens everything.

To see it: **Config** › **Advanced settings (default.toml)** › **General** › `api_key` (with a copy button). You can also read it in the config file. Send it as the `X-Api-Key` header:

```sh
curl -H "X-Api-Key: YOUR_API_KEY" http://192.0.2.10:8199/api/categories
```

The `curl` examples on this page are written for a Linux or macOS shell. On Windows, type `curl.exe` (in PowerShell, plain `curl` is a different command) and put the whole command on one line, without the trailing `\`.

If Hydranos cannot write its config file, no key is generated and every call that needs one is refused with 401. Worse, if the file still holds the old placeholder `change-me-in-production`, that public value keeps working as the key. Fix the file permissions and restart.

### Do not expose port 8199 before this step

Until the admin account exists, anyone on your network who has the setup code from the log can create it and receive the API key. Hydranos refuses callers from the internet (403), with two things to know:

- behind a reverse proxy that does **not** send `X-Forwarded-For`, or anything else that rewrites the visitor's address to a private one, every visitor looks local;
- some VPN addresses, such as Tailscale's (`100.64.0.0/10`), are refused: create the account from the LAN or the machine itself, or use `hydranos reset-password` on the host.

So create the account from home **before** you forward port 8199 or put it behind a public reverse proxy. Details on [[Security and Access|Security-and-Access]].

## Create your first category

*Migrating from qBittorrent? Skip this section and the next one; follow [[Migrating from qBittorrent|Migrating-from-qBittorrent]] instead.*

A torrent with no save path is refused (`no save path: category "…" is unknown and no savepath was given`), and there is no default folder. The easiest way to give every torrent a save path is a **category**: a name, a **Mode** (`race` or `hoard`, which picks the engine) and a **Save Path**.

In the web UI:

1. Open the **Categories** tab and click **+ New**.
2. **Name**: for example `movies`.
3. **Mode**: if unsure, choose **Hoard**. Hoard is for the torrents you keep, and the race drain never touches it. Race is for racing fresh uploads, and its automatic drain can delete torrents together with their data when a disk fills. Torrents imported from qBittorrent also land in hoard. The difference is explained on [[Engines: Race and Hoard|Engines-Race-and-Hoard]].
4. **Save Path**: a folder the process can write to, **as seen by Hydranos**:

   | Platform | Example save path |
   |---|---|
   | Docker | `/data/movies` (inside the container, on your `/data` mount) |
   | Linux | `/srv/torrents/movies` |
   | Windows | `D:\Torrents\movies` |

5. Leave **Graduate to (hoard category)** empty for now, and click **Save**.

The same with the REST API (answers 201 with the category):

```sh
curl -X POST http://192.0.2.10:8199/api/categories \
  -H "X-Api-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"movies","mode":"hoard","save_path":"/srv/torrents/movies"}'
```

Replace `/srv/torrents/movies` with the save path for your platform from the table above.

The mode must be `race` or `hoard` (any case); any other value is refused with 400 (`mode must be race or hoard, not "…"`). Categories, tags and the full placement rule are on [[Categories and Routing|Categories-and-Routing]].

## Add your first torrent

1. Open the **+ Add Torrent** tab.
2. Choose your category in **Category**. Its save path and mode apply automatically.
3. Select a file under **Or Upload .torrent** (several files are accepted). With **Preview contents before adding** ticked, the right-hand column shows the files and trackers, read in your browser.
4. Click **Add Torrent**.

A green line confirms it (**Added …** for one file, **N torrents added** for several). The torrent then shows on the **Race** tab or the **Hoard** tab, depending on the category's mode. If files of that torrent already exist in the save path, Hydranos hash-checks them first and only downloads what is missing; otherwise it downloads everything.

Leave the **Advanced, override mode & save path** section alone for now: its fields (**Save Path**, **Mode**, **Put the payload in its own subfolder**, **Skip the hash check, the data is already on disk**, **Add without starting**) override what the category decides. Magnets, watched folders, seeding existing data without a hash check, and those fields are covered on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

The same upload with the REST API:

```sh
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "file=@example.torrent" \
  -F "category=movies" \
  http://192.0.2.10:8199/api/torrents/upload
```

The file field may be named `file`, `torrent` or `torrents`; all three are accepted. It answers `{"info_hash":"…","name":"…","engine":"hoard","mode":"hoard"}` on success (`engine` is the engine the torrent went to, `mode` that engine's role), 409 with `{"error":"…"}` when the torrent is already added, or 400 with `{"error":"…"}`.

## Check that it works

- **Header figures**: the header shows the version, **Upload** and **Download** rates, and on a desktop-width window **Exit IP**, the public address the engines are seen from (click it to refresh).
- **Health endpoint**, no key needed:

  ```sh
  curl http://192.0.2.10:8199/health
  ```

  `status` is `starting` while Hydranos loads, `healthy` when all is well, `degraded` when one engine has a problem, and `unhealthy` (HTTP 503) when the database does not answer or no engine can receive peers. Send your API key too to get the list of `problems`; see [[Monitoring and Logs|Monitoring-and-Logs]].
- **Logs**: the **Logs** tab shows recent lines, with filters and a **Live** mode. The same lines go to `hydranos.log` in the config folder (`/config/hydranos.log` in Docker, `/etc/hydranos/hydranos.log` with the bundled Linux script, `C:\Hydranos\hydranos.log` on Windows with the config at `C:\Hydranos\default.toml`) and to `docker logs`. The line `hydra API ready` means the start is finished.
- **Peers**: after a few minutes a downloading torrent shows peers and a download rate. If it stays at zero, check the engine ports above and [[Troubleshooting]].

## Next steps

- Replacing qBittorrent behind Sonarr/Radarr: [[Migrating from qBittorrent|Migrating-from-qBittorrent]].
- Learn the screens: [[Web UI Tour|Web-UI-Tour]].
- Organise where torrents go: [[Categories and Routing|Categories-and-Routing]].
- Add magnets, watched folders or data you already have: [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].
- Before exposing anything to the internet: [[Security and Access|Security-and-Access]].
- Something does not work: [[Troubleshooting]].
