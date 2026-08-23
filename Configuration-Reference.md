**🇬🇧 English** · [🇫🇷 Français](Configuration-Reference-FR)

# Configuration Reference

Hydra keeps its configuration in a single `default.toml` under `/config`
(template: [`configs/default.toml`](https://github.com/Kheopsian/Hydra/blob/main/configs/default.toml)).
Most settings are also editable from the **Config** tab: scalar settings apply
live; engine-level ones write the file and offer an **Apply & restart** button.

## What lives where

This is worth knowing before you go looking for something in the wrong place:

- **The TOML is the daemon's configuration** — ports, limits, credentials,
  announce overrides. Things you decide.
- **The database (`hydra.db`) holds everything that describes torrents** —
  categories, tags, which ones you stopped, the upload counters carried over
  from a removed torrent, where your library was imported from, the content
  layout of each torrent, and since v3.100.0 the resume data and the job queue.

Since v3.50.0 the per-torrent JSON files are gone: the ones you had are imported
on first boot and renamed `*.migrated` — kept, not deleted, so nothing is lost
if you roll back. Two small documents do still live beside the database, both
written by the UI rather than by hand: `categories.json` and `agents.json` (the
runtime counterpart of the `[[agent]]` blocks, editable from the Agents menu
without a restart).

## Sections

| Section | What it does |
|---|---|
| `[daemon]` | API host/port, `data_dir`, `api_key`, agent token, move throughput cap |
| `[race]` | Race engine (aggressive): ports, connection caps, egress, choking |
| `[race.custom_choking]` | Fine-grained choking policy for the race engine |
| `[hoard]` | Hoard engine (seeding): same keys as `[race]`, different defaults |
| `[hoard.disk_slots]` | Per-disk seed-slot regulation (HDD quiet mode) |
| `[auth]` | `username` + bcrypt `password_hash` (login returns the api_key) |
| `[race_drain]` | Auto-purge of the race scratch disk, by watermark or by age/ratio |
| `[arr_cleanup]` | Radarr/Sonarr cleanup |
| `[vpn_speedtest]` | Periodic egress capacity check against an iperf3 server |
| `[proxy]` | SOCKS5 used by the orchestrator itself (public-IP probe, speedtest) |
| `[notify]` | Discord webhook notifications |
| `[bench]` | Retention and sampling for the telemetry database |
| `[announce_passkeys]` | Per-tracker passkey override |
| `[announce_clients."<host>"]` | Per-tracker client spoof (peer_id prefix + User-Agent) |
| `[announce_secondary_stats]` | Per-tracker mode for the dual-stack secondary announce |
| `[announce_ip_modes]` | Per-tracker address family for announces |
| `[[agent]]` | Remote engine hosts, for multi-node setups |
| `[[engine]]` | Explicit engine list, replacing the `[race]`/`[hoard]` pair |

The shipped template contains the common sections; the rest are optional and
only need to exist if you use them.

## `[daemon]`

| Key | Default | What it does |
|---|---|---|
| `api_host` | `0.0.0.0` | Address the web UI and REST API bind to |
| `api_port` | `8199` | Port for the UI, the native API and the qBittorrent shim |
| `api_key` | *(generated)* | `X-Api-Key` for `/api/*`. Empty (or the old `change-me-in-production`) is regenerated on boot and written back |
| `agent_token` | *(empty)* | Bearer token the agent data-plane requires from a front. `--agent-token` and `$HYDRA_AGENT_TOKEN` override it. Empty everywhere = the data-plane serves **without authentication** |
| `data_dir` | `/config` | Where the store, resume data and logs live |
| `create_torrent_folder` | `false` | Wrap single-file torrents in a folder of their own |
| `update_check_disabled` | `false` | Stop checking GitHub for a newer release |
| `move_max_mb_per_sec` | `200` | Throughput cap for a payload copy, in MB/s. An explicit `0` means uncapped; unset means 200. Only affects moves that cross filesystems — a same-filesystem move is a rename and copies nothing |

## `[race]` and `[hoard]`

Both sections take the same keys; only the defaults differ. `race` is tuned for
aggressive, low-latency downloads, `hoard` for long-term seeding at scale.

### Listening and address family

| Key | race | hoard | What it does |
|---|---|---|---|
| `listen_port` | `16171` | `16172` | TCP/uTP port peers connect to |
| `listen_interfaces` | *(empty)* | *(empty)* | Explicit listen addresses |
| `bind_interface` | *(empty)* | *(empty)* | Interface **name** (e.g. `wg0`), resolved to its IP at engine start |
| `enable_ipv6` | `false` | `false` | Add a v6 listener beside the v4 one and accept the v6 peers trackers and PEX offer. v4 peers keep their v4 addresses either way |
| `listen_port_proxy_v2` | `0` | `0` | Second TCP listener speaking HAProxy PROXY protocol v2 (real peer IP in the header). `0` = disabled |
| `listen_addr_proxy_v2` | *(empty)* | *(empty)* | Explicit bind address for that listener. Empty = `[::]` wildcard, which can pick the wrong source with several v6 addresses |
| `proxy_v2_trusted_sources` | *(empty)* | *(empty)* | Addresses allowed to speak PROXY v2 to it |

### Egress: peers, announces, VPN

| Key | Default | What it does |
|---|---|---|
| `socks5_outbound_host` / `_port` / `_user` / `_pass` | *(empty)* | SOCKS5 for **peer dials only** |
| `announce_proxy` | *(empty)* | SOCKS5 for **tracker announces** (`socks5h://user:pass@host:port`). Deliberately separate from `socks5_outbound_*`, which announces never consult — setting only those keeps announcing from the host's own address, and the tracker records it. **UDP trackers are skipped while this is set**: SOCKS5 carries TCP only, and a direct datagram would leak the very address you are hiding |
| `announce_ip` | *(empty)* | Address advertised in the BEP-7 `ip=` parameter. Empty lets the tracker observe the source address, which is right whenever announces already leave by the path peers reach you on. Set it only when the two differ **and** the tracker honours the parameter — many ignore it |
| `announce_rate_limit` | `0` | Announces per second, `0` = unlimited. A large hoard announces in waves; behind a VPN that wave is a burst of new flows through one tunnel, and some providers throttle its tail. Fractional values allowed (`0.5` = one every two seconds) |
| `max_dials_per_sec` | `0` | New outbound peer connections per second, `0` = unlimited. `announce_rate_limit` alone is not enough: one announce asks for 200 peers and the engine dials all of them, so 20 announces/s can still mean thousands of flows a second. This is the knob that bounds what a tunnel actually sees |
| `start_paused` | `false` | Hold this session's outbound traffic at boot — no announces, no dials — until released from the UI or the API. For large libraries behind a VPN, where the boot wave is what knocks the tunnel over. Process-level only: releasing it never resumes torrents you paused deliberately |
| `gluetun_port_forward` | `false` | Take the listen port from gluetun instead of `listen_port`. While on, announces and dials are **held at startup** until the port is known — announcing first would publish a dead port to every tracker for a whole cycle |
| `gluetun_url` | `http://127.0.0.1:8000` | gluetun's control server |
| `gluetun_api_key` | *(empty)* | Key for that server; recent gluetun versions refuse every request without one. The role needs `GET /v1/portforward` |

### Limits and timeouts

| Key | race | hoard | What it does |
|---|---|---|---|
| `max_connections` | `4000` | `8000` | Peer connections for the session |
| `max_uploads_per_torrent` | `100` | `20` | Concurrent upload slots per torrent |
| `upload_rate_limit` | `0` | `0` | Upload cap in bytes/s, `0` = unlimited |
| `peer_timeout` | `30` | `90` | Seconds before an unresponsive peer is dropped |
| `inactivity_timeout` | `20` | `90` | Seconds before an idle connection is dropped |
| `active_seeds` | `50` | `-1` | Seeding torrents allowed at once, `-1` = no limit |
| `active_limit` | `100` | `-1` | Active torrents in total, `-1` = no limit |
| `active_downloads` | `20` | `-1` | Downloading torrents at once, `-1` = no limit |
| `file_pool_size` | `500` | `5000` | Open file handles kept cached |

### `[race.custom_choking]`

Which peers the race engine unchokes, and how often it reconsiders.

| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | Use the custom algorithm instead of the stock one |
| `tick_interval_seconds` | `2.0` | How often the choke set is recomputed |
| `strategy` | `rarity_captive` | Selection strategy |
| `max_unchoked` | `30` | Peers unchoked at once |
| `rarity_weight` | `0.7` | Weight given to how rare a peer's missing pieces are |
| `speed_weight` | `0.3` | Weight given to measured peer speed |

### `[hoard.disk_slots]`

Advanced, off by default: caps how many torrents seed from each physical disk
so a spinning array stays quiet instead of thrashing every head at once.

| Key | Default | What it does |
|---|---|---|
| `enabled` | `false` | Turn the regulation on |
| `default_max_active` | — | Active torrents per disk when the disk has no entry of its own |
| `super_seed_threshold` | — | Above this demand a torrent keeps its slot |
| `cycle_seconds` | — | How often slots are rotated |
| `pause_cooldown_sec` | — | Minimum time a torrent stays paused once it loses its slot |
| `wake_cooldown_sec` | — | Minimum time before a woken torrent can be paused again |
| `warmup_sec` | — | Grace period given to a freshly woken torrent |
| `wake_aging_bonus_per_min` | — | Priority a waiting torrent gains per minute, so nothing starves |
| `[[hoard.disk_slots.disk]]` | — | One block per disk: `key`, `type`, `max_active`, `wake_below` |

## `[race_drain]`

Keeps the race scratch disk from filling. Two independent triggers: disk
pressure, and an age/ratio policy.

| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | Run the drain at all |
| `check_interval_seconds` | `60` | How often free space is checked |
| `race_path` | `/race` | The disk being watched |
| `high_watermark_pct` | `95` | Start evicting above this usage |
| `low_watermark_pct` | `85` | Stop evicting once back under it |
| `min_age_minutes` | `10` | Never evict a torrent younger than this |
| `age_ratio_enabled` | `false` | Turn on the age/ratio trigger, independently of the thresholds below |
| `max_age_hours` | `0` | Age at which a torrent becomes eligible |
| `min_ratio` | `0` | Ratio below which a torrent becomes eligible |
| `age_ratio_mode` | `and` | `and` = both conditions must hold, `or` = either |
| `age_ratio_action` | `delete` | `delete`, or `hoard` to graduate the torrent to the seeding set |
| `add_block_enabled` | `true` | Refuse new race adds when the disk is (nearly) full |
| `reserve_free_gb` | `0` | Space to keep free for that guard |

## `[arr_cleanup]`, `[vpn_speedtest]`, `[proxy]`, `[notify]`

| Section | Key | Default | What it does |
|---|---|---|---|
| `[arr_cleanup]` | `radarr_url`, `radarr_api_key`, `sonarr_url`, `sonarr_api_key` | *(empty)* | Where to reach your `*arr` instances |
| | `min_score` | `0.6` | Match confidence below which a cleanup candidate is left alone |
| `[vpn_speedtest]` | `enabled` | `false` | Run the periodic egress test |
| | `iperf3_server`, `iperf3_port` | *(empty)* | Target server |
| | `interval_secs`, `duration_secs` | — | How often, and how long each run lasts |
| `[proxy]` | `socks5_host`, `socks5_port`, `socks5_user`, `socks5_pass` | *(empty)* | SOCKS5 used by the **orchestrator** — the public-IP probe and the speedtest — so the IP it reports and the bandwidth it measures match the path torrents actually take |
| `[notify]` | `enabled` | `false` | Send Discord notifications |
| | `webhook_url` | *(empty)* | The webhook |

## `[bench]`

Bounds on `bench.db`, the telemetry database behind the Benchmark tab.

| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | `false` stops every bench writer. Reads keep working on what is already stored |
| `retention_days` | `365` | Retention for the low-rate tables. Negative = keep everything |
| `race_snapshot_retention_days` | `7` | Retention for `race_snapshots`, which records one row per racing torrent per sample and would otherwise reach multiple GB under the year-long window |
| `snapshot_interval_secs` | `5` | Race sampling cadence |
| `prune_interval_mins` | `60` | How often retention runs |
| `vacuum` | `false` | Reclaim the file after a prune. Off by default: `VACUUM` rewrites the whole database and needs as much free space again |

## Announce overrides

Four per-tracker tables, all keyed by a **host**. The match is exact or on a dot
boundary, longest key first — so `tr4ker.net` also covers `tk.tr4ker.net`, and a
more specific key always wins over a shorter one:

```toml
[announce_passkeys]
"tracker.example.org" = "your-passkey"

[announce_clients."t.myanonamouse.net"]
peer_id_prefix = "-qB5220-"      # exactly 8 characters
user_agent = "qBittorrent/5.2.2"

[announce_secondary_stats]
"tracker.example.org" = "zero"   # zero | off | clone (default)

[announce_ip_modes]
"tracker.example.org" = "v4"     # v4 | v6 | auto (default)
```

They can also be set over the API (`POST /api/announce/passkeys`, `/clients`,
`/secondary-stats`, `/ip-modes`), which applies them on the next announce and
writes them back here.

- `secondary_stats = "zero"` matters on trackers that sum statistics per
  peer_id: without it the dual-stack announce double-counts your downloads.
- `ip_modes` defaults to `auto`: one announce per available family, same
  peer_id, the way libtorrent does it, so the tracker keeps **one** peer
  reachable at both addresses. Force `v4` or `v6` only for a tracker that counts
  the two addresses as two peers, or that caps peers per account.

## `[[agent]]` and `[[engine]]`

`[[agent]]` blocks describe remote nodes the front dials. The node's own engines
need no entry.

| Key | What it does |
|---|---|
| `name` | Display name |
| `addr` | `host:port` of the agent data-plane |
| `token` | Bearer token, matching that node's `agent_token` |
| `tls_ca` | CA for the transport. Empty = plaintext |
| `[[agent.engine]]` | Sparse per-engine exceptions to the fleet profile, keyed by engine `id` |

`[[engine]]` blocks replace the `[race]`/`[hoard]` pair when a node runs an
arbitrary set of engines. Each takes an `id`, a `role` (`race` or `hoard`) and
every key from the session tables above. **If any `[[engine]]` block is present
it wins**, and `[race]`/`[hoard]` are ignored; with none, the two sections are
synthesised into two engines named `race` and `hoard`. Ids and listen ports must
be unique — a duplicate port leaves an engine dead at boot, so Hydra refuses it.

## Environment variables

The config file covers everything an ordinary install needs; these exist for
the cases it cannot reach — most of them for an agent node that is handed its
identity by the container runtime rather than by a mounted file. Precedence is
**flag > environment > TOML > default**.

| Variable | What it does |
|---|---|
| `HYDRA_CONFIG_DIR` | Where to look for the config, instead of the default |
| `HYDRA_AGENT_TOKEN` | Overrides `[daemon] agent_token` |
| `HYDRA_STOP_TIMEOUT` | Per-engine shutdown budget (default `10s`). Raise it when you hold several hundred thousand torrents — see the README's shutdown section |
| `HYDRA_LOG_STDOUT` | Send the log to stdout instead of `hydra.log`. Any value but `0`/`false`/`no`/`off` turns it on. The file mirror rotates itself at 128 MiB × 5; on stdout **nothing rotates unless your supervisor says so**, and this log is chatty |
| `HYDRA_DATA_DIR` | Overrides `[daemon] data_dir` |
| `HYDRA_AGENT_ADDR` | Address the agent data-plane listens on |
| `HYDRA_AGENT_TLS_CERT` / `HYDRA_AGENT_TLS_KEY` | TLS material for that data-plane |
| `HYDRA_HEALTH_ADDR` | Address the `/health` probe listens on, on an agent-only node |
| `HYDRA_ENGINE_ID`, `HYDRA_ENGINE_ROLE`, `HYDRA_ENGINE_LISTEN_PORT`, `HYDRA_ENGINE_ENABLE_IPV6` | Define the node's single engine without a config file — the one-engine-per-container case |
| `HYDRA_ENGINES` | Define several engines on one node, for the same purpose |
| `HYDRA_LISTEN_PORT_HOOK` | Command run when the listen port changes |
| `HYDRA_ENGINE_BIN` | Path to the engine binary |
| `HYDRA_ENGINE_TCP` | Talk to the engine over TCP instead of a unix socket |
| `HYDRA_PPROF_ADDR` | Expose the Go pprof endpoints on this address, for profiling |
| `HYDRA_NTFY_TOPIC` | ntfy topic for health alerts |
| `TYPHON_ANNOUNCE_PROXY` | Legacy fallback for `announce_proxy`, for every engine without one of its own |
| `TYPHON_ANNOUNCE_PASSKEY` | Legacy single-tracker passkey; prefer `[announce_passkeys]` |
| `TYPHON_ANNOUNCE_V6_PROXY` | Fires a **second** announce through this proxy (legacy name; it is the secondary-announce path, see `[announce_secondary_stats]`) |
| `TYPHON_SELF_IPS` | Addresses that are us, so we never dial ourselves |
| `TYPHON_DISABLE_UTP` | Turn uTP off |

## Command-line flags

| Flag | What it does |
|---|---|
| `--config <path>` | Config file to use. A missing file is seeded with the template |
| `--addr <host:port>` | Override the API listen address |
| `--front-only` | Run the controller alone: UI, API, orchestration, no local engine |
| `--agent-only` | Run engines alone, driven by a remote front. Serves `/health` so an orchestrator can probe the node |
| `--agent-addr <host:port>` | Address the agent data-plane listens on |
| `--agent-token <token>` | Data-plane token, overriding the config |
| `--agent-tls-cert` / `--agent-tls-key` | TLS for the data-plane |
| `--boot-from-store` | Load torrents from the SQLite store rather than re-reading the `.torrent` files. **On by default**; `--boot-from-store=false` falls back to the old path |
| `--health-addr <host:port>` | agent-only: where `GET /health` is served. Empty = `api_host:api_port`, `off` = no HTTP listener at all |
| `--listen-port-hook <port>` | agent-only: serve a loopback-only `POST /listen-port` hook, so a gluetun sharing the network namespace can push the forwarded port in |
| `--version` | Print the version and exit |

Unknown flags are **refused at startup** rather than ignored: a typo used to
leave you with a node quietly running the wrong role.

## Credentials

- `api_key` (`[daemon]`) — the `X-Api-Key` header for the native `/api/*` API.
  Empty (or the old `change-me-in-production`) means Hydra generates one on boot
  and writes it back.
- `[auth]` `username` / `password_hash` — the UI login. An **empty hash means
  first run**: nothing is generated, and the UI asks you to create the account,
  accepting that form only from localhost or a private network. Set a hash
  yourself with `hydra hash-password <pw>`, or recover with
  `hydra reset-password <new> <config>`.
- `agent_token` (`[daemon]`) — authenticates a front against an agent's
  data-plane. Empty on both sides means **no authentication at all**, which is
  only reasonable on a trusted link.

## Editing safely from the UI

The Config tab writes keys **in place** (your comments survive) and validates
the whole file before saving, so a bad value is rejected instead of bricking the
daemon. Tables and arrays are shown read-only in the generic editor — edit those
in the file.

New keys added by a Hydra upgrade are appended to your file on first boot, with
their defaults, so they show up in the editor without you hand-editing anything.
Existing lines are never touched or reordered.

## See also

- [[Networking Modes|Networking-Modes]] — which egress keys go together
- [[Gluetun VPN|Gluetun-VPN]] — the port-forwarding keys in context
- [[Deployment Topologies|Deployment-Topologies]] — `[[agent]]` and `[[engine]]` in practice
