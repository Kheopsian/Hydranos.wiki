🇬🇧 [[English|Bare-Metal-Install]] · 🇫🇷 [[Français|Bare-Metal-Install-FR]]

# Install on Linux (bare metal)

*Applies to Hydranos 4.4.*

This page is for you if you want Hydranos on a Linux server or seedbox without Docker, managed by systemd.
By the end you will have downloaded and checked the release, installed it with the bundled script or by hand, and know how to update and uninstall it.

## Download and verify

Releases ship one static (musl) tarball per architecture, each with a SHA-256 file beside it:

| Machine (`uname -m`) | Asset |
|---|---|
| `x86_64` | `hydranos-<tag>-linux-amd64.tar.gz` + `.sha256` |
| `aarch64` | `hydranos-<tag>-linux-arm64.tar.gz` + `.sha256` |

`<tag>` keeps its `v` (`v4.14.0`). Download, check, unpack:

```sh
VER=v4.14.0
ARCH=amd64        # arm64 on aarch64
curl -fLO https://github.com/Kheopsian/Hydranos/releases/download/$VER/hydranos-$VER-linux-$ARCH.tar.gz
curl -fLO https://github.com/Kheopsian/Hydranos/releases/download/$VER/hydranos-$VER-linux-$ARCH.tar.gz.sha256
sha256sum -c hydranos-$VER-linux-$ARCH.tar.gz.sha256
tar xzf hydranos-$VER-linux-$ARCH.tar.gz
cd hydranos-$VER-linux-$ARCH
```

The folder contains:

| File | What it is |
|---|---|
| `hydranos` | the daemon: web UI, APIs and every engine, in one process |
| `hydranos-update` | the updater (see *Updating*) |
| `default.toml.example` | the config template (the same one `hydranos` writes itself when the config file is missing) |
| `hydranos.service` | the systemd unit |
| `install.sh` | the installer described below |

`./hydranos --version` prints the version. The command line is:

```text
usage: hydranos [--config <path/to/default.toml>] [--console]
       hydranos --version
       hydranos reset-password [- [path/to/default.toml]]
       hydranos hash-password [-]
The two password commands ask for the password, or read it from standard input.
```

`--help` prints it. A mistyped option does not stop Hydranos: it prints `hydranos: ignoring unknown argument …; starting anyway (see hydranos --help)` and starts. Details: [[Configuration: Environment and CLI|Configuration-Environment-and-CLI]].

## Install with the bundled script

Run it as root **from inside the unpacked folder** (it copies files by relative name):

```sh
sudo ./install.sh
```

What it does, in order:

1. Creates the system user `hydranos` (no login shell, home `/var/lib/hydranos`) if it does not exist.
2. Creates `/opt/hydranos`, `/etc/hydranos` and `/var/lib/hydranos`, owned by `hydranos`.
3. Copies `hydranos` and `hydranos-update` into `/opt/hydranos`.
4. On first install only, copies `default.toml.example` to `/etc/hydranos/default.toml` and sets `data_dir = "/var/lib/hydranos"`. An existing config is never overwritten.
5. Installs `hydranos.service` into `/etc/systemd/system/` **only if no unit is there yet**. If yours differs from the shipped one, yours is kept and the shipped one is put beside it as `hydranos.service.new` (`hydranos: kept your /etc/systemd/system/hydranos.service; the shipped one is at /etc/systemd/system/hydranos.service.new`). Then it runs `systemctl daemon-reload` and `systemctl enable --now hydranos`.

The result:

```mermaid
flowchart LR
    UNIT["hydranos.service"] -->|"ExecStart --config"| BIN
    subgraph OPT["/opt/hydranos"]
        BIN["hydranos"]
        UPD["hydranos-update"]
    end
    subgraph ETC["/etc/hydranos = config dir"]
        CFG["default.toml"]
        LOG["hydranos.log"]
        RACE["race/state.db<br/>race/resume/"]
        HOARD["hoard/state.db<br/>hoard/resume/"]
    end
    subgraph VAR["/var/lib/hydranos = data_dir"]
        STORE["hydra.db"]
        BENCH["bench.db"]
    end
    BIN --> CFG
    BIN --> LOG
    BIN --> RACE
    BIN --> HOARD
    BIN --> STORE
    BIN --> BENCH
    BIN -->|"torrent data"| SP["your save paths"]
```

**Back up both folders.** `/etc/hydranos` holds the settings, the log and the progress of your torrents; `/var/lib/hydranos` holds the list of torrents, with every `.torrent`. More on the files: [[Architecture|Architecture]].

At the end the script prints how to finish:

- Create the admin account in the browser. The first-run screen only answers callers on the same machine or a private network (see [[Installation and First Run|Installation-and-First-Run]]).
- On a remote host, set the password from the shell instead, as root: `/opt/hydranos/hydranos reset-password - /etc/hydranos/default.toml` asks for it (at least 8 characters), then `systemctl restart hydranos` (read from the code, not tested by the maintainer).
- Its upgrade hint leaves out `--config`. Without it, the updater does not follow Hydranos's VPN or proxy settings, so use the full command under *Updating*.

The `install.sh` at the root of the repository is a **different script**: it turns a new machine into a node of a Hydranos you already run. See [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]].

## Install by hand

Same layout as the script, step by step. Only `hydranos` is required; add `hydranos-update` if you want the updater.

```sh
sudo useradd --system --home-dir /var/lib/hydranos --shell /usr/sbin/nologin hydranos
sudo install -d -o hydranos -g hydranos /opt/hydranos /etc/hydranos /var/lib/hydranos
sudo install -m 0755 hydranos hydranos-update /opt/hydranos/
sudo install -m 0644 -o hydranos -g hydranos default.toml.example /etc/hydranos/default.toml
sudo sed -i 's#^data_dir = .*#data_dir = "/var/lib/hydranos"#' /etc/hydranos/default.toml
```

Things to know:

- **The `hydranos` user must be able to write the config file.** Hydranos saves the API key there on the first start, and later the settings you change in the web UI. If it cannot, there is no key and every API call is refused.
- **Always pass `--config`.** If the file does not exist, Hydranos creates it there, with a `data` folder beside it. Without `--config` it looks for `/config/default.toml`, which rarely exists on a Linux host.
- **Save paths.** There is no default download folder. Every torrent needs a save path, usually from its category, and the `hydranos` user must be able to write there:
  ```sh
  sudo install -d -o hydranos -g hydranos /srv/torrents
  ```
- **Firewall.** Open the engines' listen ports, TCP **and** UDP (16171 for race, 16172 for hoard). Keep port 8199 on your LAN or behind a tunnel. The full port table is on [[Installation and First Run|Installation-and-First-Run]].
- **Trying it first without root:** `./hydranos --config "$HOME/hydranos/default.toml"` runs in the foreground with everything under `~/hydranos`. Stop it with Ctrl+C (that is a clean stop, see below).

Then install the unit from the next section.

## The systemd unit

The unit shipped in the tarball (and installed by the script) is the one to run. If you install by hand, copy it as it is:

```sh
sudo install -m 0644 hydranos.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now hydranos
```

```ini
# /etc/systemd/system/hydranos.service (as shipped)
[Unit]
Description=Hydranos BitTorrent client
Documentation=https://github.com/Kheopsian/Hydranos/wiki
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=hydranos
Group=hydranos
ExecStart=/opt/hydranos/hydranos --config /etc/hydranos/default.toml
# A restart asked from the UI exits with 75, which on-failure brings back.
Restart=on-failure
RestartSec=5
# On SIGTERM Hydranos tells the trackers it is leaving (5 s at most), then
# flushes every engine's resume data, in parallel, within
# HYDRANOS_STOP_TIMEOUT (120 s by default). Keep this above both, or systemd
# kills the flush and the next start re-checks what was already complete.
TimeoutStopSec=150
# Peer connections and files at scale -> raise the fd limit.
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

**Restarts.** The restart buttons of the web UI stop Hydranos cleanly, and `Restart=on-failure` makes systemd start it again. `systemctl stop hydranos` stops it for good.

**Stop time.** Before it exits, Hydranos tells the trackers it is leaving and saves the progress of every torrent. That takes 130 s at worst (5 s to finish requests, 5 s for the trackers, up to 120 s to save), so `TimeoutStopSec=150` leaves some room. If systemd kills it earlier, you lose up to five minutes of progress and the torrents concerned are rechecked. To see how long your own saves take:

```sh
journalctl -u hydranos | grep "shutdown flush"
```

`shutdown flush complete took_s=…` gives the time. `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved` means it ran out of time: raise `HYDRANOS_STOP_TIMEOUT` (`120`, `90s`, `2m`, `1m30s`, `1h`), and `TimeoutStopSec` with it, at least 10 s above. The next section shows how.

**Open files.** `LimitNOFILE=1048576` is high because every peer and every open file counts towards it.

**WireGuard.** The mode **WireGuard, managed by Hydranos** needs a permission this service does not have by default (`CAP_NET_ADMIN`), and the packages `iproute2` and `wireguard-tools`. Until then the Network tab shows why it is refused. See [[Managed WireGuard|Managed-WireGuard]].

### Your changes: use a drop-in

`install.sh` keeps an existing unit (a newer shipped one lands beside it as `hydranos.service.new`), but changes are easier to carry across upgrades in a drop-in, which nothing touches. For example, a longer flush budget for a large library:

```sh
sudo mkdir -p /etc/systemd/system/hydranos.service.d
sudo tee /etc/systemd/system/hydranos.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment=HYDRANOS_STOP_TIMEOUT=5m
TimeoutStopSec=330
# Managed WireGuard only (not tested by the maintainer):
# AmbientCapabilities=CAP_NET_ADMIN
EOF
sudo systemctl daemon-reload
sudo systemctl restart hydranos
```

### Logs

`journalctl -u hydranos -f` follows the log. Hydranos also writes it to `/etc/hydranos/hydranos.log`, starts a new file at 128 MiB and keeps four old ones. To keep only the systemd journal, add `Environment=HYDRANOS_LOG_STDOUT=1` to the `[Service]` section; any value turns the file off, even `0`. More: [[Monitoring and Logs|Monitoring-and-Logs]].

### Pinning an engine to an interface

`bind_interface` sends all of one engine's traffic through a network interface, for example a VPN tunnel `wg0`. How it works and what it covers is on [[VPN and Egress|VPN-and-Egress]]. If the engine does not listen after you set it, your kernel may be older than 5.7: add `AmbientCapabilities=CAP_NET_RAW` to the drop-in (not tested by the maintainer). Hydranos can also bring the tunnels up itself: see [[Managed WireGuard|Managed-WireGuard]].

## First run

Open `http://<server>:8199/`. On a headless server, tunnel the port instead of opening it:

```sh
ssh -L 8199:127.0.0.1:8199 you@hydranos.example.org
```

then browse to `http://localhost:8199/`. The first-run steps (admin account, API key, first category) are the same on every platform: see *First run* on [[Installation and First Run|Installation-and-First-Run]].

## Updating

Read the release notes on the [releases page](https://github.com/Kheopsian/Hydranos/releases) first. Two ways, both keep your config and data:

**With `hydranos-update`** (installed in `/opt/hydranos` by the script):

```sh
sudo /opt/hydranos/hydranos-update --dir /opt/hydranos --config /etc/hydranos/default.toml --check   # what is installed, what is available
sudo /opt/hydranos/hydranos-update --dir /opt/hydranos --config /etc/hydranos/default.toml           # download, verify, replace
sudo systemctl restart hydranos
```

Always give both `--dir` and `--config`. The updater downloads the latest release (`--tag v4.14.0` for a specific one, `--yes` to skip the question), checks it, and refuses to install it if the check fails. With `--config`, it also uses the same network route as Hydranos, so it respects your VPN settings. It does **not** restart Hydranos: the old version keeps running until `systemctl restart`.

**With a new download:** download and check it as above, run `sudo ./install.sh` from the new folder, then `sudo systemctl restart hydranos`. The script keeps your service file and puts the new one beside it as `hydranos.service.new` if they differ.

Coming from 3.x: paths, names and the unit changed; follow [[Upgrading from 3.x|Upgrading-from-3x]]. Backups and the clean-stop details: [[Operating Hydranos|Operating-Hydranos]].

## Uninstall

```sh
sudo systemctl disable --now hydranos
sudo rm -rf /etc/systemd/system/hydranos.service /etc/systemd/system/hydranos.service.d
sudo systemctl daemon-reload
sudo rm -rf /opt/hydranos
# Only if you do not want to keep the config, the catalogue and the resume state:
sudo rm -rf /etc/hydranos /var/lib/hydranos
sudo userdel hydranos
```

Your torrent data in the save paths is not touched. Deleting `/var/lib/hydranos/hydra.db` loses the catalogue (every `.torrent` is stored there, nowhere else).

## Next step

Now do *First run* on [[Installation and First Run|Installation-and-First-Run]].
