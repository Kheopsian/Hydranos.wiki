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
  from a removed torrent, where your library was imported from, and the content
  layout of each torrent.

Since v3.50.0 there are no JSON files beside the database any more. If you
upgrade from an older version, the ones you had are imported on first boot and
renamed to `*.migrated` — kept, not deleted, so nothing is lost if you roll
back.

## Sections

| Section | What it does |
|---|---|
| `[daemon]` | API host/port, `data_dir`, auto-generated `api_key`, content layout default |
| `[race]` | Race engine (aggressive): ports, connection caps, choking |
| `[race.custom_choking]` | Fine-grained choking policy for the race engine |
| `[hoard]` | Hoard engine (seeding): ports, upload slots, queue limits |
| `[auth]` | `username` + bcrypt `password_hash` (login returns the api_key) |
| `[race_drain]` | Auto-purge of the race scratch disk by watermark |
| `[vpn_speedtest]` | Periodic egress capacity check against a public iperf3 server |
| `[proxy]` | SOCKS5 for outbound peer traffic |
| `[announce_passkeys]` | Per-tracker passkey override |
| `[announce_clients."<host>"]` | Per-tracker client spoof (peer_id prefix + User-Agent) |
| `[announce_secondary_stats]` | Per-tracker mode for the dual-stack secondary announce |
| `[[agent]]` | Remote engine hosts, for multi-node setups |

The shipped template contains the common sections; the rest are optional and
only need to exist if you use them.

## Announce overrides

Three per-tracker tables, all keyed by a **substring of the tracker URL** — so
`myanonamouse` matches, and a short key can match more trackers than you meant:

```toml
[announce_passkeys]
"tracker.example.org" = "your-passkey"

[announce_clients."t.myanonamouse.net"]
peer_id_prefix = "-qB5220-"      # exactly 8 characters
user_agent = "qBittorrent/5.2.2"

[announce_secondary_stats]
"tracker.example.org" = "zero"   # zero | off | clone (default)
```

They can also be set over the API (`POST /api/announce/passkeys`, `/clients`,
`/secondary-stats`), which applies them on the next announce and writes them
back here. `secondary_stats = "zero"` matters on trackers that sum statistics
per peer_id: without it the dual-stack announce double-counts your downloads.

## Credentials

- `api_key` (`[daemon]`) — the `X-Api-Key` header for the native `/api/*` API.
  Empty (or the old `change-me-in-production`) means Hydra generates one on boot
  and writes it back.
- `[auth]` `username` / `password_hash` — the UI login. An empty hash on first
  boot generates a random admin password, printed once in the logs. Set your own
  with `hydra hash-password <pw>`, or recover with
  `hydra reset-password <new> <config>`.

## Editing safely from the UI

The Config tab writes keys **in place** (your comments survive) and validates
the whole file before saving, so a bad value is rejected instead of bricking the
daemon. Tables and arrays are shown read-only in the generic editor — edit those
in the file.

## Advanced / networking keys

`listen_port_proxy_v2`, `listen_addr_proxy_v2`, `proxy_v2_trusted_sources`,
`socks5_outbound_host` / `_port` — all opt-in, off by default. See
[[Networking Modes|Networking-Modes]].
