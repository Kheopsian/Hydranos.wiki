**🇬🇧 English** · [🇫🇷 Français](Deployment-Topologies-FR)

# Deployment Topologies

Hydra runs in three shapes. All three speak the same UI/API; the difference is
where the engines live.

## Monolith (default)

One process, race + hoard local. Simplest, one container. Use it whenever you
control real inbound ports (home router forwarding, or a VPS): race and hoard
each bind and forward their own port.

## Agent (`--agent-only`)

A headless node hosting one or more engines, exposed over gRPC (token + TLS) for
a remote front to drive. No local UI. Used to place engines on other machines.

It serves `GET /health` so an orchestrator can probe it, that listener answers
404 to everything else, because it is a probe and not an API. It can be moved
with `--health-addr`, or turned off entirely with `--health-addr off`.

An agent node does not need a config file: `HYDRA_ENGINE_ID`, `_ROLE`,
`_LISTEN_PORT` and `_ENABLE_IPV6` describe a single engine, `HYDRA_ENGINES`
several. Resolution is **flag > environment > TOML > default**.

**Windows agents are first-class.** A Windows box can host engines for a Linux
front, natively, see [[Windows install|Windows-Install]].

## Front-only (`--front-only`)

A UI/controller with no local engine. It dials remote agents and aggregates
them into one dashboard, one torrent list, one add/route surface.

## Sharding a monolith

A monolith can also register remote agents *and* add extra local engines to
spread load, via the UI (*Agents → Local engines*) or `[[engine]]` blocks in
the config. Each engine has an id and a role (`race`/`hoard`); you can run, say,
one race + several hoards on one box.

## Moving a torrent between nodes

Once a payload is on the wrong node, the disk filled up, or a machine is going
away, it can be transferred to another one. This does not copy files across a
network share: the two engines exchange the torrent **piece by piece**, the
destination verifies the result and starts it.

- **Duplicate**, the destination adopts the torrent and seeds it too.
- **Move**, the same, then the source releases it.

If the transfer fails after the destination adopted the torrent, the adopt is
undone rather than left behind. Details in
[[Jobs & Moving Data|Jobs-and-Moving-Data]].

> Each engine on an agent is addressed by its **own id**, not by its role. Two
> nodes can both have a `hoard`, and a torrent routed to one of them must reach
> that one.

## Choosing a deployment

- **You control real inbound ports** (home router, or a VPS) → **monolith**.
  race and hoard each forward their own port. One container, done.

- **Your VPN forwards a single port** (PIA, PrivateVPN, or ProtonVPN left at
  `VPN_PORT_FORWARDING_PORTS_COUNT=1`) → do **not** cram both engines behind one
  tunnel, one port cannot serve two engines. Instead:
  - a **front-only** controller, plus
  - **one `--agent-only` per engine, each in its own gluetun**, so each engine
    gets its own forwarded port.

  Each agent's gluetun `UP_COMMAND` pushes its rotated port to its local engine
  (`hydra set-listen-port …`), and the front-only node aggregates and drives
  them from one UI. This is the way to seed over a VPN tunnel without losing
  inbound on either engine, and it also gives each engine its own exit IP, which
  one tunnel cannot. gluetun can forward several ports on ProtonVPN, but Hydra
  follows only the first, so that does not replace the split yet: see
  [[Gluetun (VPN)|Gluetun-VPN]].

See [[Categories and Routing|Categories-and-Routing]] for how new torrents get
placed across engines/agents.


## Running it (Docker Compose)

The flags that select a shape live on the `hydra` binary:

| Flag | Where | Meaning |
|------|-------|---------|
| *(none)* | monolith | race + hoard local, full UI + API |
| `--front-only` | controller | UI/API, no engine; dials `[[agent]]`s from config |
| `--agent-only` | agent | engines + gRPC data-plane, **no HTTP API** |
| `--agent-addr :9090` | agent | **required** with `--agent-only`, gRPC listen addr |
| `--agent-token <tok>` | agent/front | shared bearer token (front sends it, agent checks it) |
| `--agent-tls-cert` / `--agent-tls-key` | agent | TLS for the gRPC data-plane |
| `--listen-port-hook <port>` | agent | opt-in loopback-only `POST /listen-port` so a co-netns gluetun can push the forwarded port (see below) |

### Monolith behind a single VPN

Simplest when you only need inbound on one engine. Hydra runs in gluetun's
network namespace; gluetun pushes the rotated forwarded port to Hydra's
**native** endpoint (`/api/hoard/listen-port`, `X-API-Key` auth), not the qBit
shim.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add: [NET_ADMIN]
    devices: [/dev/net/tun]
    environment:
      VPN_SERVICE_PROVIDER: protonvpn
      VPN_TYPE: wireguard
      # ... your WIREGUARD_* credentials ...
      VPN_PORT_FORWARDING: "on"
      FIREWALL_INPUT_PORTS: "8199"          # let the LAN reach the UI
      VPN_PORT_FORWARDING_UP_COMMAND: >
        /bin/sh -c 'wget -qO- --header="X-API-Key: ${HYDRA_API_KEY}"
        --post-data "{\"port\":{{PORTS}}}"
        http://127.0.0.1:8199/api/hoard/listen-port'
    ports:
      - "8199:8199"                          # UI, published via gluetun
    restart: unless-stopped

  hydra:
    image: ghcr.io/kheopsian/hydra:latest
    network_mode: "service:gluetun"
    depends_on: [gluetun]
    volumes:
      - ./config:/config
      - /path/to/data:/data
    restart: unless-stopped
```

`HYDRA_API_KEY` is the key from `./config/default.toml` (printed once on first
boot, see [[Installation and First Run|Installation-and-First-Run]]).

### Front-only + one agent per engine (single-port VPNs, recommended)

A single VPN tunnel forwards **one** port, which can't serve two engines. Give
each engine its own gluetun, run it as an `--agent-only` node, and aggregate
them from a `--front-only` controller. Each agent enables the
`--listen-port-hook` so its own gluetun can push its forwarded port, the agent
has no HTTP API otherwise.

```yaml
services:
  # ---- HOARD agent, behind its own VPN ----
  gluetun-hoard:
    image: qmcgaw/gluetun
    cap_add: [NET_ADMIN]
    devices: [/dev/net/tun]
    environment:
      VPN_SERVICE_PROVIDER: protonvpn
      VPN_TYPE: wireguard
      # ... your WIREGUARD_* credentials ...
      VPN_PORT_FORWARDING: "on"
      FIREWALL_INPUT_PORTS: "9090"          # let the front reach the gRPC data-plane
      VPN_PORT_FORWARDING_UP_COMMAND: >
        /bin/sh -c 'wget -qO- --header="X-API-Key: ${AGENT_TOKEN}"
        --post-data "{\"port\":{{PORTS}}}"
        http://127.0.0.1:9091/listen-port'
    ports:
      - "9090:9090"                          # HydraAgent gRPC, reached by the front
    restart: unless-stopped

  hydra-agent-hoard:
    image: ghcr.io/kheopsian/hydra:latest
    network_mode: "service:gluetun-hoard"
    depends_on: [gluetun-hoard]
    # The image entrypoint already runs `hydra --config /config/default.toml "$@"`,
    # so `command:` carries the EXTRA FLAGS ONLY. Repeating the binary name here
    # makes it a positional argument: every flag behind it is dropped, and the
    # container boots as a monolith instead of an agent. Hydra refuses to start
    # on that since v3.99.0, rather than come up as the wrong kind of node.
    command: >
      --agent-only
      --agent-addr :9090
      --agent-token ${AGENT_TOKEN}
      --listen-port-hook 9091
    volumes:
      - ./agent-hoard:/config
      - /path/to/data:/data
    restart: unless-stopped

  # ---- Front-only controller (no engine) ----
  hydra-front:
    image: ghcr.io/kheopsian/hydra:latest
    command: ["--front-only"]           # extra flags only, see the note above
    ports:
      - "8199:8199"                          # the one UI for everything
    volumes:
      - ./front:/config
    restart: unless-stopped
```

`./agent-hoard/default.toml`, one engine so the tunnel's single port serves it:

```toml
[[engine]]
id   = "hoard"
role = "hoard"
```

`./front/default.toml`, the front dials the agent through gluetun's published port:

```toml
[[agent]]
name   = "hoard"       # REQUIRED: the agent's identity for agents.json, Move
                       # to engine and the UI. A block without one cannot be dialed; Hydra
                       # logs it and moves on, so a front configured without it
                       # looks exactly like a front with no agents at all.
addr   = "gluetun-hoard:9090"
token  = "same value as AGENT_TOKEN"
tls_ca = ""            # path to the CA if you set --agent-tls-cert/-key on the agent
```

Notes:
- **Two different ports on the agent**: `9090` is the gRPC data-plane, *published*
  so the front can reach it; `9091` is the loopback hook, **never** in `ports:` -
  it is bound to `127.0.0.1` in hard code and reachable only from inside the
  shared netns (gluetun + the agent), never over the VPN or the LAN.
- **Add a race engine** by duplicating the pair (`gluetun-race` +
  `hydra-agent-race`) with its own gRPC port (e.g. `9092`), its own hook (`9093`),
  a `[[engine]] id="race" role="race"` config, and a second `[[agent]]` block on
  the front.
- See [[Gluetun (VPN)|Gluetun-VPN]] for provider-specific port-forwarding details.
