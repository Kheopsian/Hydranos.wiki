🇬🇧 [[English|Concepts]] · 🇫🇷 [[Français|Concepts-FR]]

# Concepts and Glossary

*Applies to Hydranos 4.4.*

This page explains the main ideas in about ten minutes, for someone who has never run Hydranos: what an engine, a category, a node and a job are, and where Hydranos keeps its files. The glossary at the bottom lists every word the wiki uses.

## One program, several engines

An **instance** is one running copy of `hydranos`, with its config file and its database of torrents (the *store*). The web UI, the APIs and all the torrents run in that single program, so there is nothing else to start or watch.

An **engine** is like a separate BitTorrent client inside that program. Each one has its own name (the **engine id**), its own port, its own peers and its own progress files. Each one also has its own **way out** to the internet: a network interface, a WireGuard tunnel or a proxy. Two engines on two VPN tunnels show two different addresses to trackers and peers (see [[VPN and Egress|VPN-and-Egress]]).

- Every instance has at least two engines, `race` and `hoard`, even if the config file does not mention them.
- You can add **extra engines** (for example `vpn1`) from Nodes › **This node** › **+ Add an engine**, or in the config file ([[Configuration: Engines and Race Drain|Configuration-Engines]]). A new engine starts after a restart.
- Each engine has a **role**, `race` or `hoard`, which decides how it behaves. An extra engine `vpn1` with `role = "race"` behaves like the race engine.

Details, defaults and extra-engine recipes: [[Engines: Race and Hoard|Engines-Race-and-Hoard]]. How the process is built: [[Architecture|Architecture]].

```mermaid
flowchart LR
    B["Browser (web UI)"] --> P
    A["Sonarr, Radarr, autobrr, cross-seed<br/>qBittorrent shim /api/v2"] --> P
    S["Scripts<br/>REST API /api"] --> P
    M["AI client<br/>MCP: POST /mcp"] --> P
    P["hydranos process<br/>port 8199, one API key"] --> R["engine race"]
    P --> H["engine hoard"]
    P --> X["extra engines (optional)"]
    R --> T["Trackers and peers"]
    H --> T
    X --> T
```

## Race and hoard

Torrents you grab and let go do not need the same treatment as torrents you keep, so Hydranos has an engine for each. Neither is faster: a race torrent downloads and uploads exactly like a hoard torrent. The difference is how they announce, and whether Hydranos may delete them to make room.

- **Race** is for new releases: you grab them as soon as they are posted, share them while everyone wants them, then let them go. It announces to every tracker of the torrent. When its disk fills up, the **race drain** makes room. It deletes torrents that have been seeded as long as their tracker requires, and moves the others to hoard if their category names a **Graduate to** category. A torrent that fits neither case stays where it is and is counted as stuck.
- **Hoard** is for the torrents you keep, whether you have a hundred or a million. To avoid flooding trackers, it stops at the first group of trackers that answers. The race drain never touches it. There is one automatic clean-up in hoard: in a category you marked **Transit area**, that another category graduates into, Hydranos deletes torrents with their data once the tracker's seeding requirement is met. An ordinary hoard category has no such clean-up; only a share limit or a workflow you set up yourself can remove its torrents.

**If unsure, file your categories as Hoard.** Race is for racing fresh uploads, and the race drain can delete race torrents together with their data. Torrents imported from qBittorrent or Transmission always land in hoard, whatever their category's mode.

| | race role | hoard role |
|---|---|---|
| Trackers announced on each pass | every tracker of every tier | stops at the first tier that answers |
| Torrent the tracker does not know yet ("unregistered") | retried every 5 s for `registration_retry_minutes` (6 min by default) while it downloads | normal schedule |
| Race drain (delete or graduate when a volume is full) | yes | no |
| Refuse an add when the volume lacks space (`[race_drain] add_block_enabled`, off by default) | yes, if enabled | never |

The full comparison is on [[Engines: Race and Hoard|Engines-Race-and-Hoard]]. The drain, graduation and seed obligations are on [[Race Drain and Graduation|Race-Drain-and-Graduation]].

## Categories decide where a torrent goes

A **category** is a name with a **Mode** (`race` or `hoard`) and a **Save Path**. You manage them on the **Categories** tab. When a torrent is added:

- a category with mode `hoard` sends it to the `hoard` engine; any other mode sends it to `race`;
- an **unknown category** (or no category) sends it to `race`;
- the save path is the one given in the request, else the category's save path;
- **there is no default save path**: with neither, the add is refused (`no save path: …`).

A category can only choose between `race` and `hoard`. To send a torrent to an extra engine such as `vpn1`, name the engine when you add it through the REST API or MCP, or in a watched folder set up through the API: that choice wins over the category. Sonarr, Radarr and other tools that use the qBittorrent API cannot name an engine. If the engine you name does not exist, the add is refused, except for a magnet added through MCP, or a watched folder whose engine was removed later: those fall back to the category.

```mermaid
flowchart TD
    A["Torrent added, with or without a category"] --> E{"Explicit engine given?<br/>(REST, MCP, watched folder)"}
    E -- "yes, and it exists" --> EX["That engine"]
    E -- "yes, but unknown" --> UK{"Which add path?"}
    UK -- "native add routes, MCP file, saving a watched folder" --> R400["Refused: no engine with that name"]
    UK -- "MCP magnet, watched folder whose engine was removed" --> K
    E -- no --> MO{"mode given?<br/>(native routes, Add tab)"}
    MO -- yes --> ROLE["The engine with that role"]
    MO -- no --> K{"Category known?"}
    K -- "yes, mode hoard" --> HO["Engine hoard"]
    K -- "yes, any other mode" --> RA["Engine race"]
    K -- no --> RA
    EX --> SP{"Save path in the request?"}
    ROLE --> SP
    HO --> SP
    RA --> SP
    SP -- yes --> U["Use it"]
    SP -- no --> CP{"Category has a save path?"}
    CP -- yes --> UC["Use the category save path"]
    CP -- no --> REF["Refused: no save path"]
```

The complete placement rule, including the race add-block refusal and the path claim (a torrent whose files another torrent already holds), is on [[Categories and Routing|Categories-and-Routing]].

## Downloading vs seeding what you already have

Hydranos looks at the save path and does one of three things:

- **Download.** No file of the torrent exists at the save path: the engine downloads it.
- **Recheck existing data.** At least one file is already there: Hydranos checks it, seeds the parts that are good and downloads the rest. This is what happens unless you ask otherwise, so pointing a torrent at existing data is safe.
- **Seed mode.** You tell Hydranos the data is complete, and it starts seeding at once without checking anything, not even that the files exist. Only use it when you are sure. On the **+ Add Torrent** tab it is the box **Skip the hash check, the data is already on disk**; in the API it is `seed_mode`, or `skip_checking` for tools that speak qBittorrent. The import wizard uses it for torrents that are complete in your old client and whose data it finds.

Torrents that download wait for a free slot when the engine runs a **queue** (`active_downloads`, [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]]). Details, magnets, watched folders and duplicate-data hardlinking: [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

## Where Hydranos keeps its state

| What | File | Holds |
|---|---|---|
| Config file | `default.toml`, given by `--config` (default `/config/default.toml`; on Windows `default.toml` beside `hydranos.exe`) | settings, engines, network mode, the API key, the admin account |
| Store | `<data_dir>/hydra.db` | the catalogue: every torrent's `.torrent` bytes, category, tags, stopped state, force-download pins, per-torrent share limits, lifetime counters, workflows, jobs, magnets, RSS feeds and rules, nodes, settings saved from the UI (IP filter, watched folders, client-wide speed caps) |
| Resume state | `<config dir>/<engine id>/state.db`, one per engine | progress (which pieces are verified), save path, edited trackers, bytes up and down, seeding time, per-torrent speed caps, download order |

`data_dir` is a setting in `[daemon]`. In Docker it is `/config`, so everything sits in that one folder. When Hydranos creates its own config file elsewhere, `data_dir` is the `data` folder next to it.

**Back up `hydra.db` and the engine folders together.** `hydra.db` holds the only copy of your `.torrent` files that Hydranos uses, so losing it means adding every torrent again. How to back up and stop cleanly: [[Operating Hydranos|Operating-Hydranos]]. Which file is where on each platform: [[Architecture|Architecture]].

## Talking to Hydranos

Everything answers on **port 8199** (`[daemon] api_port`), and one **API key** opens all of it. Hydranos generates the key at the first start (`[daemon] api_key`). In a browser or in Sonarr, you can log in with the admin username and password instead; the MCP server only takes the key.

| Interface | Path | For | Page |
|---|---|---|---|
| Web UI | `/` | you, in a browser; log in with the admin account | [Web UI Tour](Web-UI-Tour) |
| Native REST API | `/api/*` | scripts; header `X-Api-Key: YOUR_API_KEY` | [REST API](REST-API) |
| qBittorrent shim | `/api/v2/*` | Sonarr, Radarr, autobrr, cross-seed configured as "qBittorrent" | [qBittorrent Shim and Automation](qBittorrent-Shim-and-Automation) |
| MCP server | `POST /mcp` | AI clients that speak the Model Context Protocol | [MCP Server](MCP-Server) |

```bash
curl -s -H 'X-Api-Key: YOUR_API_KEY' http://127.0.0.1:8199/api/categories
```

How the key, the admin account and the shim login fit together: [[Security and Access|Security-and-Access]].

## Nodes: more than one machine

A **node** is another Hydranos on another machine, with its own engines, torrents and API key. The Hydranos where you added it is its **controller**. To add one, either **enrol** a new machine (**+ Enrol a machine** gives you an install command with a one-time token) or **declare** a Hydranos that already runs (**+ Declare an existing one** asks for its URL and API key).

The controller shows each node's health, lists its torrents in your Hoard tab, and can send torrents to a node or bring them back. The data itself travels over BitTorrent. The controller contacts the nodes; a node only contacts the controller once, to register at the end of its enrolment. A few actions (**Edit tags ›**, **Force download**, **Share limits…**) do not work on another node's torrents: see [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines#what-works-across-nodes]].

## Automation

- **Workflows** (tab **Workflows**): a trigger (**on a timer**, **when a download completes**, **when a torrent is added**), conditions in a **When** tree, and actions in **Then**. See [[Workflows|Workflows]].
- **RSS** (tab **RSS**): feeds fetched on their own interval, and **automatic download rules** that add matching articles through the normal add pipeline. See [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]].
- **Queue and share limits**: per engine, how many torrents run at once and when a seed is stopped or removed (ratio, seeding time). See [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].
- **Jobs** (tab **Jobs**): data moves that run in the background and carry on after a restart. In this wiki, "job" means only these.
- **Bulk actions**: what you do to a selection of torrents from the right-click menu. A panel shows the progress. They are not listed on the Jobs tab, and a restart ends them.

Jobs and bulk actions: [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

## Glossary

One name per concept; every page of this wiki uses the **Term** column. "UI label" is what you click; "Config / API name" is what you type.

| Term | Meaning | UI label | Config / API name |
|---|---|---|---|
| Hydranos | the product | `HYDRANOS` header, **Hydranos Torrent Daemon** footer | binary `hydranos` |
| instance | one running `hydranos` process with its config and store | — | — |
| node | an instance seen from another instance; "this node" is the local one | tab **Nodes**, **This node**, **Other nodes** | `/api/nodes*`, store table `nodes` |
| controller | the instance where a node was enrolled or declared | — | — |
| enrol | add a new machine with a one-time token and the install script | **+ Enrol a machine** | `POST /api/nodes/enrol`, `/install.sh` |
| declare | add an already-running instance by URL and API key | **+ Declare an existing one** | `POST /api/nodes` |
| engine | one BitTorrent session inside the process | Nodes › This node: column **Engine**, **+ Add an engine** | `[race]`, `[hoard]`, `engine` blocks, `/api/engines/:id/…` |
| engine id | the engine's name: `race`, `hoard`, or your own (e.g. `vpn1`) | field **Id** | `engine_id` / `name`, `?engine=` |
| role | race or hoard behaviour of an engine | **Role** ("how it behaves") | `role` |
| race engine | the engine with id `race` ("a race-role engine" for extras) | tab **Race** (heading **Race Torrents**; lists every race-role engine) | `[race]` |
| hoard engine | the engine with id `hoard` | tab **Hoard** (heading **Hoard Torrents**) | `[hoard]` |
| extra engine | any engine other than `race` and `hoard` | Nodes › This node › **+ Add an engine** | `engine` block (TOML array of tables) |
| copy | the same torrent present in more than one engine | **Duplicate to engine ›**, **Move to engine ›** (context-menu group **Node**) | key `(info_hash, session)` |
| category | named mode and save path that place a torrent | tab **Categories** | `/api/categories`, qBit `category` |
| category mode | `race` or `hoard`; picks the engine | **Mode** | `mode` |
| save path | folder where a torrent's data lives | **Save Path** | `save_path`, qBit `savepath` |
| graduation | moving a torrent and its data to the engine of another mode (race → hoard by the drain or a category change; any direction via **Change category + move files ›**), with its resume record; rolled back if it fails | **Graduate to (hoard category)**, Race tab **Graduating** | `graduate_to`, job `graduate` |
| transit area | hoard category flag: when another category graduates into it, the **transit sweep** deletes its torrents and data once their seed obligation is met | **Transit area** | `transit` |
| race drain | automatic freeing of race volumes | Race tab volume cards (**Auto drain**, **Drain now**, **History**), red badge on the **Race** tab | `[race_drain]`, `/api/drain/*` |
| volume | a filesystem holding race data; the drain works per volume, optionally against a declared quota | Race tab volume card | `/api/drain/policy` |
| quota (volume) | a size declared for a race volume (a shared seedbox slot): the drain's percentages are of the quota, not the disk ([Race Drain and Graduation](Race-Drain-and-Graduation)) | volume card **Quota** | `quota_gb` |
| TRIM after drain | Linux: tell the SSD which blocks a drain pass freed | volume card **TRIM after drain** | `trim_after_drain` |
| stuck torrent | race torrent the drain can neither delete nor graduate | red badge on the **Race** tab | — |
| seed obligation | hours a tracker requires before deletion | Trackers › **Minimum seed** | `[announce_min_seed_hours]` |
| passkey override | per-tracker passkey substitution | Trackers › **Passkey** | `[announce_passkeys]` |
| announce IP family | v4, v6 or auto per tracker host | Trackers › **Announce** (`auto` / `v4 only` / `v6 only`) | `[announce_ip_modes]` |
| mute / hide (tracker) | silence a tracker's errors / hide it from the list | **Mute** / **Hide** | `[announce_muted]` / `[announce_hidden]` |
| announce | a request to a tracker | **Reannounce** (context menu) | `/api/torrents/:info_hash/reannounce` |
| scrape | seeder and leecher counts asked of a tracker for torrents not announced yet; starts and stops nothing ([Trackers and Announces](Trackers-and-Announces)) | column **Scrape** | BEP 48 (HTTP), BEP 15 (UDP) |
| tier | group of tracker URLs tried together; a blank line separates tiers in the editor | **Edit trackers** | announce-list |
| peer id | the 20-byte id sent to trackers and peers (`-HY`, the version, `-`, then 12 random characters). Since 4.14 each torrent has its own and keeps it across restarts and engine moves | **Announced as**, **Next announce** (detail panel) | — |
| recheck | hash-check of the data on disk | **Recheck** | `verify` routes, qBit `recheck` |
| seed mode | add that trusts the data on disk without hashing | **Skip the hash check, the data is already on disk** (Add tab); the import wizard applies it to complete torrents | `seed_mode`, `skip_checking` |
| stop / start | your stop intent, kept across restarts | **Stop** / **Start** | qBit `stop`/`pause`, `start`/`resume` |
| force download | pin: marks an incomplete hoard torrent as forced (filter chip **Forced**): the queue runs it past its ceiling | **Force download** / **Stop forcing** | `pin` / `unpin`, `pinned` |
| download slots / queue | max simultaneous downloads per engine, applied every 30 s by the queue manager ([Queue, Share and Speed Limits](Queue-Share-and-Speed-Limits)) | Config › **Advanced settings (default.toml)** › **Session Race** / **Session Hoard** | `active_downloads` |
| queued | a torrent the queue stopped until a slot frees | state **queued** (tooltip *Waiting for a slot*) | — |
| seeding queue | qBittorrent's switch that also caps running seeds and the total | — | `queueing`, `active_seeds`, `active_limit` |
| share limits | stop or remove a seed past a ratio, a seeding time or an inactive time, per engine or per torrent | **Share limits…** (context menu) | `max_ratio`, `max_seeding_time`, `max_inactive_seeding_time`, `share_limit_action`; `…/share-limits`, qBit `setShareLimits` |
| speed caps | upload and download limits per torrent, per engine, and client-wide | **Limit rate…** (context menu) | `upload_rate_limit`, `download_rate_limit`; `…/limits`, `…/rate-limits`, qBit `setUploadLimit` |
| choker | optional per-torrent upload-slot ranking, off by default | — | `choking`, `max_uploads_per_torrent` |
| startup pause | an engine held at start: no dial, no announce until released | banner, **Start now** | `start_paused`, `/api/startup-pause` |
| magnet | magnet link, resolved to metadata by BEP 9 | **Magnet link** | `magnet_uri`, `/api/magnets` |
| watched folder | folder polled for `.torrent` and `.magnet` files | **Watched folders** | `/api/watch` |
| RSS feed / RSS rule | a feed fetched on its own interval / an automatic download rule that adds matching articles ([RSS and Automatic Downloads](RSS-and-Automatic-Downloads)) | tab **RSS**: **RSS feeds**, **Automatic download rules** | `/api/rss/*`, qBit `/api/v2/rss/*` |
| duplicate data (dedup) | hardlink an identical payload already held on add | **Duplicate data** | `[dedup] enabled` |
| path claim / path collision | the add-time check that keeps a torrent from writing into files another torrent holds with other bytes ([Adding Torrents and Existing Data](Adding-Torrents-and-Existing-Data)) | — | `[dedup] path_collision` (`isolate`, `refuse`, `legacy`) |
| import | one-shot import from qBittorrent or Transmission | **Import from another client**, **Import…** | `/api/import/*` |
| facet | a filter list of the Hoard tab (**Trackers**, **Categories**, **Tags**, **Tracker errors**): click a chip to include, right-click to exclude | Hoard tab chips | — |
| tag | free label on a torrent, no effect on placement | **Edit tags ›**, Hoard **Tags** facet | `tags`, qBit `addTags` |
| workflow | trigger, conditions and actions | tab **Workflows** | `/api/workflows` |
| trigger | when a workflow runs | **Runs**: **on a timer** / **when a download completes** / **when a torrent is added** | `schedule` / `completed` / `added` |
| condition | a field comparison in the **When** tree | **When**, **+ Condition**, **+ Group** | `when` tree |
| action | a step in **Then** | **Then**, **+ Action** | `actions[]` |
| job | persistent background data move, listed on the Jobs tab | tab **Jobs** | `/api/jobs`, `move_data`, `graduate` |
| bulk action / bulk task | context-menu action on a selection; runs as an in-memory bulk task, lost on restart | context menu | `/api/selection/:action`, `/api/selection/jobs/:id` (literal route name) |
| set location | move a torrent's data to another folder | **Set location…** | `…/location` |
| handoff | push a local torrent to a node's engine | **Duplicate to engine ›** / **Move to engine ›** (node targets) | selection `handoff` |
| fetch | pull a node's torrent into a local engine | **bring it here** | selection `node-fetch` |
| local row / remote row | a list row held by this instance / merged from a declared node | row label `local-<id>` / `<node>-<engine>` | `?agent=` (legacy parameter name, kept verbatim) |
| store | `<data_dir>/hydra.db`, the catalogue including `.torrent` bytes | — | `hydra.db` |
| resume state | per-engine `<config dir>/<engine id>/state.db` | — | `state.db` |
| config file | `default.toml` | **Advanced settings (default.toml)** | `--config` |
| config dir | the folder containing `default.toml` | — | — |
| data dir | where the store lives | — | `[daemon] data_dir` |
| API key | the one credential for every interface | Config › Advanced settings › General › `api_key` | `[daemon] api_key`, header `X-Api-Key` |
| admin account | the single web UI user | first run: **Welcome to Hydranos**, button **Create account**; later: **Hydranos login** | `[auth]` |
| web UI | the browser app on port 8199 | — | `/` |
| native API / REST API | Hydranos's own HTTP API | — | `/api` |
| qBittorrent shim | qBittorrent-compatible HTTP API | — | `/api/v2` |
| MCP server | endpoint for AI clients | — (no UI) | `/mcp`, `[mcp]` |
| Add tab | the tab for adding torrents | **+ Add Torrent** (heading **Add Torrent**) | — |
| listen port | an engine's TCP and uTP port | **Listen port** | `listen_port` |
| network mode | how the engines reach the network: Direct, managed WireGuard, Gluetun, SOCKS5 proxy, SOCKS5 + PROXY-v2 relay ([Networking](Networking-Modes)) | Config › Advanced settings › **Network**, mode cards | `[network] mode`, `/api/network/mode` |
| interface pinning | binding every socket of an engine (peers, announces, DHT, LSD, webseeds, scrapes) to a network interface, Linux only | **Interface** / **Race engine interface** | `bind_interface` |
| managed WireGuard tunnel | a tunnel `wg-<engine>` Hydranos brings up itself from a provider `.conf`, one per engine ([Managed WireGuard](Managed-WireGuard)) | mode **WireGuard, managed by Hydranos**, **Way out** | `wg-<engine>`, `<data_dir>/wireguard` |
| kill switch | keeps an engine with no way out of its own off the network instead of letting it use the default route; armed by default in every mode but Direct ([VPN and Egress](VPN-and-Egress)) | card **Kill switch and the daemon's own requests** | `[daemon] kill_switch`, `allow_direct` |
| egress (daemon) | the route of the daemon's own requests (lists, update check, webhooks, `.torrent` URLs) | **External requests of the daemon** | `[daemon] egress`, `/api/network/egress` |
| dial queue | the queue that opens an engine's outgoing peer connections; one per engine, with its own binding | — | — |
| LSD | local peer discovery (BEP 14) on the engine's network | — | `enable_lsd` |
| exit IP | public address seen from outside | **Exit IP** | `/api/public-ip`, `/api/network/engines` |
| port forwarding | automatic NAT-PMP / UPnP mapping, or the port a managed tunnel or gluetun grants | — | `auto_port_forward`, `/api/port-forward` |
| IP filter | block lists and bans | **IP filter** | `/api/ipfilter` |
| seed size | total size of what is seeded, before hardlink sharing | Overview › **Storage** › **Seed size** | — |
| rescue mode | minimal server when the store cannot open | — (no web UI; `/` answers the text `hydra: the store could not be opened`) | `/api/store/repair` |
| graceful stop | SIGTERM, Ctrl+C, a Windows console event (Ctrl+Break, console closed, sign-out, shutdown), tray quit or a restart from the UI: drain, `stopped` to the trackers, resume-state flush within `HYDRANOS_STOP_TIMEOUT` | **Quit Hydranos** (Windows tray) | `HYDRANOS_STOP_TIMEOUT` |

