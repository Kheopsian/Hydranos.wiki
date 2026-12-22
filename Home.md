🇬🇧 [[English|Home]] · 🇫🇷 [[Français|Home-FR]]

# Hydranos Wiki

*Written for Hydranos 4.4, with the main changes up to 4.14 added.*

Hydranos is a BitTorrent client built to keep a very large library seeding. One program (`hydranos`) runs two engines out of the box: **race** for torrents that come and go (racing new releases, then letting them leave), and **hoard** for the torrents you keep (if unsure, file your categories as Hoard). You drive it from a web UI, a native REST API, a qBittorrent-compatible API (so Sonarr, Radarr, autobrr and cross-seed keep working) and an MCP endpoint for AI clients. All four answer on one port (8199 by default) and accept the same API key. Hydranos can also follow a tracker's RSS feed, queue and limit torrents per engine, and put each engine behind its own VPN tunnel. The words are explained in [[Concepts and Glossary|Concepts]]. This page sends you to the right page.

## Start here

| I am… / I want to… | Go to |
|---|---|
| On Docker or a NAS (Synology and similar) | [Install with Docker](Docker-Install), then *First run* on [Installation and First Run](Installation-and-First-Run) |
| On Unraid, maybe behind gluetun | [Install with Docker](Docker-Install) (sections *Unraid* and *Unraid behind gluetun*), then [VPN and Egress](VPN-and-Egress) |
| On Linux without Docker (systemd) | [Install on Linux (bare metal)](Bare-Metal-Install) |
| On a Windows PC (zip, tray icon) | [Install on Windows](Windows-Install) |
| Replacing qBittorrent behind Sonarr/Radarr | [Migrating from qBittorrent](Migrating-from-qBittorrent), then [qBittorrent Shim and Automation](qBittorrent-Shim-and-Automation) |
| Running Hydranos 3.x today | [Upgrading from 3.x](Upgrading-from-3x) |
| Running Hydranos 4.3 today | [Upgrading from 4.3 to 4.4](Upgrading-from-3x#upgrading-from-43-to-44) |
| Seeding data I already have on disk | [Adding Torrents and Existing Data](Adding-Torrents-and-Existing-Data) |
| Grabbing new episodes from a tracker's RSS feed | [RSS and Automatic Downloads](RSS-and-Automatic-Downloads) |
| Capping active torrents, stopping seeds after a ratio or a time, limiting speed | [Queue, Share and Speed Limits](Queue-Share-and-Speed-Limits) |
| Putting a VPN in front | [VPN and Egress](VPN-and-Egress) (read it before you rely on a tunnel) |
| One WireGuard tunnel per engine, built by Hydranos from a provider `.conf` | [Managed WireGuard](Managed-WireGuard) |
| Opening ports, port forwarding | [Networking: Ports and Port Forwarding](Networking-Modes) |
| Planning a large library or several machines | [Deployment Topologies](Deployment-Topologies), then [Nodes and Multiple Machines](Nodes-and-Multiple-Machines) |
| Watching it (health, logs) | [Monitoring and Logs](Monitoring-and-Logs) |
| Scraping it with Prometheus, alert rules | [Prometheus Metrics](Prometheus-Metrics) |
| Automating seeding rules | [[Workflows]] |
| Scripting it, or plugging in an AI client | [REST API](REST-API) · [MCP Server](MCP-Server) |
| Running Hydranos 4.4 to 4.13 today | [Upgrading from 4.4 to 4.14](Upgrading-from-3x#upgrading-from-44-to-414) |
| Serving the web UI over HTTPS | [Security and Access](Security-and-Access#https) |
| Seeding over I2P (experimental) | [VPN and Egress](VPN-and-Egress#i2p-engines-experimental) |
| Bringing over a qBittorrent or Transmission library | [Adding Torrents and Existing Data](Adding-Torrents-and-Existing-Data) |
| Fixing a problem | [[Troubleshooting]], then [Known Limitations](Known-Limitations) |

New install, step by step:

```mermaid
flowchart TD
    A{"Running Hydranos 3.x today?"} -- yes --> U["Upgrading from 3.x"]
    A -- no --> P{"Which platform?"}
    P -- "Docker, NAS, Unraid" --> D["Install with Docker"]
    P -- "Linux with systemd" --> L["Install on Linux (bare metal)"]
    P -- Windows --> W["Install on Windows"]
    D --> F["Installation and First Run<br/>admin account, first category"]
    L --> F
    W --> F
    F --> Q{"Replacing qBittorrent<br/>behind Sonarr or Radarr?"}
    Q -- yes --> M["Migrating from qBittorrent"]
    Q -- no --> C["Categories and Routing"]
    M --> V{"VPN in front?"}
    C --> V
    V -- yes --> E["VPN and Egress"]
    V -- no --> K["Known Limitations"]
    E --> K
```

## What is new since 4.4

The changes you are most likely to notice up to 4.14. What to do before upgrading is on [[Upgrading from 4.4 to 4.14|Upgrading-from-3x#upgrading-from-44-to-414]].

- **HTTPS**: Hydranos can serve the web UI and the API over HTTPS with your own certificate. See [[Security and Access|Security-and-Access#https]].
- **Safer by default**: creating the first account asks for a code from the log, repeated failed logins are blocked, `/metrics` needs the API key, and a public host name has to be declared. See [[Security and Access|Security-and-Access]].
- **Nodes over HTTPS**: a machine enrolled with the script gets its own certificate, and Hydranos refuses to send a key over plain HTTP on an untrusted network. See [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]].
- **One peer id per torrent**: each torrent keeps its own identity across restarts and moves between engines. See [[Trackers and Announces|Trackers-and-Announces]].
- **I2P** (experimental): an engine can run over I2P only. See [[VPN and Egress|VPN-and-Egress#i2p-engines-experimental]].

## What was new in 4.4

For someone coming from 4.3. What changes for an existing install (keys now read, new defaults, restart exit code) is on [[Upgrading from 4.3 to 4.4|Upgrading-from-3x#upgrading-from-43-to-44]]; the full history is in the changelog (*Project links*).

- **RSS**: feeds, folders and download rules in a new **RSS** tab, also over the qBittorrent API (`rss/*`). See [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]].
- **Queue, share and speed limits**: per-engine download and seed ceilings, ratio and seeding-time limits (stop or remove), upload and download caps per torrent, per engine and client-wide, and an optional choker. See [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].
- **Download order**: file priorities (normal, high, maximal), sequential download and first-and-last piece first. See [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data#download-order]].
- **The five network modes are real**: Direct, managed WireGuard, Gluetun, SOCKS5 and SOCKS5 + PROXY-v2 relay, with a kill switch, an engine's interface pinning every one of its sockets, and a separate way out for the daemon's own requests. See [[VPN and Egress|VPN-and-Egress]] and [[Managed WireGuard|Managed-WireGuard]].
- **The shim reports real figures**: Sonarr, Radarr and autobrr see the real `uploaded` and `ratio`, so their seed goals now act. See [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]].
- **Fixed controls**: the web UI's restart buttons stop cleanly, **Change password** stores the password, `hydranos reset-password` exists, the header has **Sign out**, and the Add tab's **Mode**, subfolder (not for a magnet) and skip-check options are applied. See [[Operating Hydranos|Operating-Hydranos]], [[Security and Access|Security-and-Access]], [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

## How the wiki is organised

The sidebar follows the order a newcomer reads in.

- **Start**: this page, [[Concepts and Glossary|Concepts]], [[Web UI Tour|Web-UI-Tour]].
- **Install**: [[Installation and First Run|Installation-and-First-Run]] (ports, first run), [[Docker|Docker-Install]], [[Linux (bare metal)|Bare-Metal-Install]], [[Windows|Windows-Install]], [[Migrating from qBittorrent|Migrating-from-qBittorrent]], [[Upgrading from 3.x|Upgrading-from-3x]].
- **Use**: [[Categories and Routing|Categories-and-Routing]], [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]], [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]], [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]], [[Engines: Race and Hoard|Engines-Race-and-Hoard]], [[Race Drain, Graduation and Seed Obligations|Race-Drain-and-Graduation]], [[Trackers and Announces|Trackers-and-Announces]], [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]], [[Workflows]].
- **Integrate**: [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]], [[REST API|REST-API]], [[MCP Server|MCP-Server]].
- **Network & machines**: [[Deployment Topologies|Deployment-Topologies]], [[Networking: Ports and Port Forwarding|Networking-Modes]], [[VPN and Egress|VPN-and-Egress]], [[Managed WireGuard|Managed-WireGuard]], [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]].
- **Operate**: [[Operating Hydranos|Operating-Hydranos]] (stop, restart, backup, updates), [[Monitoring and Logs|Monitoring-and-Logs]], [[Prometheus Metrics|Prometheus-Metrics]], [[Security and Access|Security-and-Access]], [[Troubleshooting]], [[Known Limitations|Known-Limitations]].
- **Reference**: [[Architecture]], [[Configuration Reference|Configuration-Reference]], [[Configuration: Daemon, Auth and Global Sections|Configuration-Global]], [[Configuration: Engines and Race Drain|Configuration-Engines]], [[Configuration: Environment Variables, CLI and Signals|Configuration-Environment-and-CLI]].

## What Hydranos does not do yet

The gaps you are most likely to hit. Each is explained on the page linked; the full list is on [[Known Limitations|Known-Limitations]].

- No search, no selective download (every file is always downloaded: priority 0 is refused), no alternative or scheduled speed limits, one user only. See [[Migrating from qBittorrent|Migrating-from-qBittorrent]] and [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].
- No queue positions: the priority calls answer 409. To run a torrent past the queue, use **Force download** (Sonarr's or Radarr's **Force Start** does the same). See [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].
- Saving an RSS rule from the web form erases the tags it got through the API or a qBittorrent client, and the form has no priority or tags field. See [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]].
- The web UI never shows whether peers can reach an engine; read `GET /api/port-forward`. See [[Networking: Ports and Port Forwarding|Networking-Modes]].

## Project links

- Repository: [github.com/Kheopsian/Hydranos](https://github.com/Kheopsian/Hydranos)
- Releases: [github.com/Kheopsian/Hydranos/releases](https://github.com/Kheopsian/Hydranos/releases)
- Changelog: [CHANGELOG.md](https://github.com/Kheopsian/Hydranos/blob/main/CHANGELOG.md)
- BitTorrent conformance (what the client sends to trackers, with the tests that check it): [docs/BITTORRENT-CONFORMANCE.md](https://github.com/Kheopsian/Hydranos/blob/main/docs/BITTORRENT-CONFORMANCE.md)
- Licence: GNU Affero General Public License v3.0 (AGPL-3.0)
