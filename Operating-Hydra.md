**🇬🇧 English** · [🇫🇷 Français](Operating-Hydra-FR)

# Operating Hydra

Running it day to day: logs, probes, shutdown, profiling.

## Logs

Hydra logs to the **Logs tab** in the UI and mirrors the stream to a file,
`hydra.log`, next to your config. The console stays quiet on purpose - only
errors reach it.

The file mirror **rotates itself at 128 MiB × 5**. That cap exists because this
log is chatty: one line per inbound peer connection, which reached 41 GB in
production before the mirror was capped.

Set `HYDRA_LOG_STDOUT=1` to send the stream to stdout instead - `docker logs
hydra`, or your supervisor's journal. Any value but `0`/`false`/`no`/`off` turns
it on.

> **On stdout, nothing rotates unless you say so.** Docker's default `json-file`
> driver caps nothing at all. The bundled `docker-compose.yml` sets
> `max-size: 128m` and `max-file: 5` to match the file mirror; if you run a
> plain `docker run`, pass the same or the 41 GB comes back.

## Health probe

An `--agent-only` node serves `GET /health`, so an orchestrator can probe a node
that has no REST API of its own. Everything else on that listener 404s - it is a
probe, not an API.

Where it listens:

- Unset - `api_host:api_port` from `[daemon]`.
- `--health-addr <host:port>` or `HYDRA_HEALTH_ADDR` - somewhere else.
- `--health-addr off` - no HTTP listener at all.

A full node exposes `GET /api/status`, which is what the UI itself polls.

## Shutting down

On SIGTERM Hydra saves its store, then asks each engine to flush its resume
data, one after the other. **Each engine gets its own budget** - ten seconds by
default, `HYDRA_STOP_TIMEOUT` to change it.

Docker kills a container ten seconds after SIGTERM, which is not enough for two
engines: the flush is cut short and the next start re-checks pieces that were
already complete. Keep the supervisor's grace period **above twice**
`HYDRA_STOP_TIMEOUT`:

```yaml
stop_grace_period: 30s     # docker compose
```

```bash
docker run --stop-timeout 30 ...      # and: docker stop -t 30 hydra
```

At several hundred thousand torrents the sweep takes longer - raise both.

## Profiling

The Go pprof endpoints listen on **127.0.0.1:6061** by default;
`HYDRA_PPROF_ADDR` moves them. Localhost only.

> 6060 is deliberately not the default: it is a popular port - CrowdSec owns it
> on the production host - and the bind failed silently for two weeks, leaving
> no profiler exactly when one was wanted. A failed bind is now logged loudly.

## Alerts

Hydra scans for anomalies every five minutes and can push edge-triggered alerts
to [ntfy](https://ntfy.sh). Set `HYDRA_NTFY_TOPIC` to your topic; empty disables
the push entirely, and the scan still runs.

The first scan is one interval after boot, not at boot: announces need a moment
to converge, and scanning before that is mostly noise.

## Update checks

Hydra asks GitHub for a newer release every six hours and shows it in the UI.
Best-effort - a failure is silent. Opt out with `update_check_disabled = true`
in `[daemon]`.

## Where the state lives

Everything durable is in `data_dir`:

| | |
|---|---|
| `hydra.db` | The store: torrents, categories, tags, counters, resume data, jobs |
| `bench.db` | Throughput history behind the Benchmark tab |
| `default.toml` | Your configuration |
| `hydra.log` | The log mirror, unless it went to stdout |

Back up `hydra.db` and your TOML and you can rebuild a node.

## See also

- [[Configuration Reference|Configuration-Reference]] - every key, flag and variable
- [[Troubleshooting]] - when something is actually wrong
- [[Deployment Topologies|Deployment-Topologies]] - front-only and agent-only nodes
