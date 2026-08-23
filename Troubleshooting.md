**🇬🇧 English** · [🇫🇷 Français](Troubleshooting-FR)

# Troubleshooting

The gotchas people actually hit.

## An add fails with `save path … is not writable`

Hydra checks the destination before accepting a torrent, so this is refused up
front rather than sitting in *downloading* forever:

```
save path "/data/movies" is not writable (running as uid 99): ...permission denied
```

The uid in the message is who Hydra actually runs as. Either that directory
belongs to someone else, or you set `PUID`/`PGID` on an installation whose data
was written while the container ran as root. Fix the ownership on the host:

```bash
chown -R 99:100 /path/to/data
```

See [[Installation & First Run|Installation-and-First-Run]] for the full
PUID/PGID story, including the migration warning.

## Everything Hydra writes is owned by root

That is the default: with no `PUID`/`PGID` set the container runs as root. Set
them if your *arr stack needs to hardlink or move Hydra's files - and read the
migration warning first, because flipping them on an existing install leaves the
old files unreachable.

## Credentials regenerate on every restart

**Cause:** the config volume isn't mounted at `/config` (singular). The image
reads/writes config, resume data and the durable store under `/config`; if you
mount your host folder elsewhere, each boot starts from an empty config and
regenerates the admin password and API key.
**Fix:** mount your host folder at `/config` exactly. Grab the admin password
from `docker logs` after the first (correct) boot.

## qBit import / a LAN qBittorrent can't be reached (behind a VPN)

**Cause:** when Hydra runs inside a VPN container (gluetun), its egress goes out
the tunnel, so it can't reach a qBittorrent on your LAN (e.g. the import wizard).
**Fix:** allow the LAN subnet out of gluetun - on the **gluetun** service set
`FIREWALL_OUTBOUND_SUBNETS=192.168.x.0/24` (exact name, plural, with `/24`), then
`up -d`. Also remember `localhost` is the VPN netns, not your host - use the
LAN IP.

## Recheck / verify returns an error on a race torrent

**By design.** Verify/recheck is **hoard-only** - the race engine has no piece
picker to record per-piece verification. Recheck the torrents you intend to
seed. See [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

## Recheck reports `0/N` on data I'm sure exists

Almost always a **save-path mismatch** - the file is one directory level off
from where the engine looks. Single-file torrents read `save_path/<name>`;
multi-file read `save_path/<name>/<files…>`. Line up the save path with the
actual location.

## qBit `recheck` with `hashes=all` does nothing

**Intentional.** A mass recheck over a 100k-torrent hoard would be a disk storm,
so `all` is ignored. Pass explicit info-hashes.

## Can't seed on both engines behind one VPN port

**One forwarded port serves one engine** (two engines = two processes, can't
share an inbound TCP port). Run one engine per gluetun with a front-only
controller - see [[Deployment Topologies|Deployment-Topologies]].

## Torrents re-check after a restart, or a finished one drops back to 0%

The engine was killed before it could flush its resume data, so Hydra came back
without the record of which pieces it already had.

Almost always this is the supervisor's stop timeout, not Hydra. Docker kills a
container ten seconds after SIGTERM by default, which is not enough for both
engines. Set `stop_grace_period: 30s` in your compose file (`--stop-timeout 30`
with `docker run`, `TimeoutStopSec=30` under systemd) and stop it with
`docker stop -t 30 hydra` rather than the bare `docker stop`.

If the log shows `engine did not exit in time, killing it`, the engine ran past
its own budget too: raise `HYDRA_STOP_TIMEOUT` (10s by default, per engine) and
keep the grace period above twice that. See
[[Stopping Hydra cleanly|Installation-and-First-Run]].

A hard power loss has the same effect and nothing can prevent it - the engines
also flush every five minutes, so at worst you lose that window.

## The UI is briefly unreachable right after a restart

The API comes up **after** the engines load. On a large hoard that reload takes
a bit (resume + durable-store import), so give it a minute after a restart
before the web UI answers. This is normal and doesn't re-hash your data.

## The container exits with `unexpected argument "hydra"` after an upgrade

Your compose `command:` repeats the binary name. The image entrypoint already
runs `hydra --config <config> "$@"`, so `command:` carries the **extra flags
only**:

```yaml
command: ["--agent-only", "--agent-addr", ":9090"]   # not: hydra --config ... --agent-only
```

Before v3.99.0 this did not fail, it failed **silently**: `flag.Parse` stops at
the first positional argument and drops every flag behind it, so `--agent-only`
/ `--front-only` never took effect and the container booted as a monolith --
the agent never opened its gRPC data-plane, the front came up with engines of
its own, and nothing was logged either side. Hydra now refuses to start
instead. Fix the `command:` and it boots as the node you meant.

## A front-only node shows no agents, and logs nothing about it

Check that every `[[agent]]` block in the front's config has a **`name`** as
well as an `addr`. The name is the agent's identity for placement, `agents.json`
and the UI, so a block without one cannot be dialed. Up to v3.98.x it was
skipped in silence, which looks exactly like having no agents configured;
v3.99.0 logs the block and the field at fault.

## First web login fails / "auth not configured"

The `[auth]` block has no `password_hash` yet. On a fresh install Hydra
generates one and prints the plaintext once in the logs; grab it there. To set
your own: `docker run --rm --entrypoint hydra <image> hash-password '<pw>'` and
paste the hash into `[auth] password_hash`.
