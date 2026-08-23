**🇬🇧 English** · [🇫🇷 Français](Bare-Metal-Install-FR)

# Bare-metal install (no Docker)

Prefer not to run Docker? Tagged releases ship a self-contained Linux tarball.
The web UI is embedded in the binary, so there is nothing to keep next to it -
just two binaries, a config, and a systemd unit.

## Download

Grab the tarball for your architecture from the
[Releases](https://github.com/Kheopsian/Hydra/releases) page:

- `hydra-vX.Y.Z-linux-amd64.tar.gz` (Intel/AMD)
- `hydra-vX.Y.Z-linux-arm64.tar.gz` (ARM, e.g. a Pi 4/5 or ARM VPS)

Each ships with a `.sha256` to verify: `sha256sum -c hydra-*.tar.gz.sha256`.

## Install as a service (recommended)

```bash
tar xzf hydra-vX.Y.Z-linux-amd64.tar.gz
cd hydra-vX.Y.Z-linux-amd64
sudo ./install.sh
```

`install.sh` puts the binaries in `/opt/hydra`, the config in `/etc/hydra`, the
data in `/var/lib/hydra`, creates a dedicated `hydra` system user, and runs
`systemctl enable --now hydra`. Hydra then starts on boot and restarts on
failure.

The UI is on `http://<host>:8199`. Open it and the first-run screen asks you to
create the admin account.

That screen only answers callers on the same machine or a private network. It
hands out the API key along with the account, so an instance port-forwarded to
the internet before its owner finished setting it up would otherwise belong to
whoever found it first.

**On a remote host - a seedbox, a VPS - you are not on a private network, so
set the password on the host instead:**

```bash
/opt/hydra/hydra reset-password '<newpassword>' /etc/hydra/default.toml
systemctl restart hydra
```

> The config path is **positional**, and `--config <path>` works too. What does
> not work is putting the path before the subcommand: `hydra --config … 
> reset-password …` is read as a request to start the daemon. Since v3.61.5 it
> says so instead of starting silently.

Then log in with the username in `[auth]` of your config, `admin` by default.

Manage it with standard systemd commands:

```bash
systemctl status hydra
systemctl restart hydra
journalctl -u hydra -f          # live logs
```

## Run it manually (no systemd)

For a quick test, a NAS without systemd, or your own supervisor:

```bash
./hydra --config ./default.toml.example
```

Hydra finds its engine (`hydra-engine`) sitting next to the `hydra` binary
automatically. To put it elsewhere, set `HYDRA_ENGINE_BIN=/path/to/hydra-engine`.

## Without root (a shared seedbox)

`install.sh` needs root, which a shared seedbox will not give you. Nothing in
Hydra requires it: put the binaries and the config wherever you can write.

```bash
mkdir -p ~/.local/bin ~/.config/hydra ~/hydra-data
cp hydra hydra-engine ~/.local/bin/
cp default.toml.example ~/.config/hydra/default.toml
# point data_dir at a directory you own
sed -i 's#^data_dir = .*#data_dir = "'"$HOME"'/hydra-data"#' ~/.config/hydra/default.toml
~/.local/bin/hydra --config ~/.config/hydra/default.toml
```

Set the admin password the same way, giving your own config path:

```bash
~/.local/bin/hydra reset-password '<newpassword>' ~/.config/hydra/default.toml
```

Two things to know:

- **Nothing defaults to your paths.** With neither a path argument nor
  `HYDRA_CONFIG_DIR` set, `reset-password` looks for `/config/default.toml`,
  which does not exist here. Export `HYDRA_CONFIG_DIR=~/.config/hydra` if you
  would rather not repeat the path.
- **Pick ports you are allowed to bind.** Below 1024 needs root; seedbox
  providers usually allocate you a range. Set `api_port` and the engines'
  `listen_port` accordingly.

## Contents of the tarball

```
hydra                  # the Go control-plane binary (UI + API, assets embedded)
hydra-engine           # the Typhon (Rust) BitTorrent engine
default.toml.example   # commented sample config
hydra.service          # the systemd unit install.sh uses
install.sh             # the installer above
```

## Upgrading

Download the newer tarball, unpack it, and re-run `sudo ./install.sh`. It
upgrades the binaries in place and **never touches** `/etc/hydra` or
`/var/lib/hydra`, so your config, resume data and torrent store carry over.

## Notes

- **Data lives in `/var/lib/hydra`** (the config's `data_dir`), separate from the
  binaries - that separation is what makes upgrades safe.
- The same binary runs every topology: drop `--front-only` or
  `--agent-only ...` into the `ExecStart=` line of `hydra.service` (or the manual
  command) to run a controller or an agent node instead of a monolith. See
  [[Deployment Topologies|Deployment-Topologies]].
- Behind a VPN you don't need Docker's network gymnastics - the process sees the
  host interfaces directly. See [[Gluetun (VPN)|Gluetun-VPN]] for the port
  story.

## Build from source

Requires Rust and Go 1.25:

```bash
cargo build --release --manifest-path typhon-engine/Cargo.toml --bin typhon-engine
go build -ldflags="-s -w" -o hydra ./cmd/hydra
```

Then place `typhon-engine/target/release/typhon-engine` next to `hydra` as
`hydra-engine` (or point `HYDRA_ENGINE_BIN` at it).
