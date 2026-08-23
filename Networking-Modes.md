**🇬🇧 English** · [🇫🇷 Français](Networking-Modes-FR)

# Networking Modes

Each engine reaches the swarm one of four ways. Pick per your setup; they're
per-engine, so a monolith's race and hoard can differ.

## Pick one in the UI

The **Network mode** tab is the place to do this, because these four setups are
**mutually exclusive** and a flat settings list cannot say so. Nobody runs a VPN
and a SOCKS5 relay at once, yet the config file will happily hold the keys of
both — and then a half-abandoned attempt from last week is indistinguishable
from a deliberate setup.

Picking a mode writes its keys **and clears the others**, so what the file says
is what you chose. The mode itself is never stored: it is deduced from the keys
that are set.

The tab also shows when an **environment variable silently outranks** a field on
the page. Without that, it would confidently display a setting the daemon is not
using — the same class of lie as the announce leak below.

## Direct (default)

Set `listen_port` and forward it on your router. Nothing else. This is what the
template ships.

## SOCKS5 egress

Set `socks5_outbound_host` / `socks5_outbound_port`. Inbound is still direct, so
you still forward `listen_port`. Good for routing egress through a VPS without
touching inbound.

> ⚠️ **`socks5_outbound_*` covers peer dials only — announces ignore it.**
> Announces are issued by the Go side and never consult those keys, so a relay
> setup that sets only them keeps announcing from the host's own address, and
> the tracker records it. No error, nothing in the logs: the leak is silent.
>
> Route announces with **`announce_proxy`** (`socks5h://user:pass@host:port`),
> per engine. Note that UDP trackers are skipped while it is set — SOCKS5
> carries TCP only, and falling back to a direct datagram would leak the address
> you asked us to hide.

## PROXY-v2 relay (change your public IP without a VPN)

Put the companion **[hydra-relay](https://github.com/Kheopsian/hydra-relay)** on
a cheap VPS. Inbound peers hit the VPS (haproxy + PROXY protocol v2) and land on
Hydra with their **real IP preserved**; `socks5_outbound_*` sends egress out the
same VPS. Net effect: your seedbox advertises the VPS IP, in both directions,
with **no L3/VPN tunnel** — just 12 bytes of PROXY-v2 header, no MTU or kernel
module cost.

Keys: `listen_port_proxy_v2`, `listen_addr_proxy_v2`, `proxy_v2_trusted_sources`
(the relay's IP, so the header is trusted).

Why it beats a WireGuard tunnel for this job: no tunnel to keep up, no MTU
issues, and peers' real IPs survive (a plain SOCKS/VPN egress hides them).

## gluetun / dynamic forwarded port

Run an engine inside a VPN container whose forwarded port rotates. Hydra
**rebinds the listener without a restart** — torrents and live peer connections
stay up. Two ways to push the new port, no extra component:

- CLI (works on any node, including a headless `--agent-only` with no HTTP API):
  `hydra set-listen-port <engine-socket> <port>`
- HTTP (monolith / front): `POST /api/{race,hoard}/listen-port {"port":N}`

Wire it to gluetun's own hook, exactly like people do for qBittorrent:

```yaml
# gluetun service
environment:
  - VPN_PORT_FORWARDING=on
  - VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh -c 'hydra set-listen-port /config/hoard.sock {{PORTS}}'
```

> ⚠️ **One forwarded port serves one engine.** Two engines are two processes and
> cannot share an inbound TCP port. If your VPN forwards only a single port, do
> **not** point it at both — run one engine per gluetun instead
> ([[Deployment Topologies|Deployment-Topologies]]).

## Which address family you announce with

`[announce_ip_modes]` sets this per tracker: `v4`, `v6`, or `auto` (the
default). `auto` sends one announce per available family under the **same
peer_id**, the way libtorrent does, so the tracker keeps **one** peer reachable
at both addresses.

Force `v4` or `v6` only for a tracker that counts the two addresses as two
peers, or that caps peers per account. Getting this wrong is how a node ends up
announcing exclusively over IPv6 and stays invisible to every v4-only peer —
without a single error anywhere.

Related: `announce_ip` advertises a specific address in the BEP-7 `ip=`
parameter. Leave it empty unless announces leave by a different path than the
one peers reach you on, **and** the tracker honours the parameter — many ignore
it.

Advanced keys (`listen_port_proxy_v2`, `socks5_outbound_*`, …) are opt-in and
off by default.
