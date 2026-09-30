**🇬🇧 English** · [🇫🇷 Français](Home-FR)

# Hydra Wiki

Hydra is a **BitTorrent client you drive from your browser**. It runs in the
background and its interface is a web page, so the same install works on a NAS
or a server you never look at, and on your own PC, there is a Windows build
with a tray icon.

It exists for one situation, a library that got too big for an ordinary
client, and that you want to keep **seeding** rather than download once and
forget.

Two things make it worth the switch:

- **Size.** One instance holds a library of a few hundred thousand torrents and
  keeps seeding them, on a normal desktop processor. Most clients start
  struggling long before that.
- **Nothing else has to change.** Hydra can answer as if it were qBittorrent,
  so Sonarr, Radarr, autobrr or cross-seed keep working without being
  reconfigured.

Inside, it is two programs: a Go part that decides what should happen, and a
purpose-built Rust engine ("Typhon") that does the actual talking to other
peers.

This wiki covers **how to run it** and the **edge cases** that are not obvious
from the README.

**New here?** Read **[[Concepts]]** first, five minutes, and the rest of the
wiki stops being cryptic. Then go to
**[[Installation and First Run|Installation-and-First-Run]]**.

## Understand
- **[[Concepts]]**, the three ideas behind Hydra: front vs agent, hoard vs race, how you talk to it.
- **[[Architecture]]**, the wiring: processes, sockets, persistence.

## Install & set up
- **[[Installation and First Run|Installation-and-First-Run]]**, Docker Compose, first boot, login, first torrent.
- **[[Bare-metal Install|Bare-Metal-Install]]**, running without Docker.
- **[[Windows install|Windows-Install]]**, the `.exe` path.
- **[[Networking Modes|Networking-Modes]]**, direct, SOCKS5 egress, PROXY-v2 relay, gluetun with hot port rebind.
- **[[Gluetun (VPN)|Gluetun-VPN]]**, the full recipe for running behind a VPN.
- **[[Deployment Topologies|Deployment-Topologies]]**, monolith, agent, front-only; sharding; which to pick.

## Use day-to-day
- **[[Categories and Routing|Categories-and-Routing]]**, what a category decides: the engine (its mode) and the save path.
- **[[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]]**, download vs seed, `skip_checking`, and **recheck** of on-disk data.
- **[[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]]**, autobrr, Sonarr/Radarr, cross-seed.

## Reference
- **[[Configuration Reference|Configuration-Reference]]**, `default.toml` sections and the Config tab.
- **[[Troubleshooting]]**, the gotchas people actually hit.
