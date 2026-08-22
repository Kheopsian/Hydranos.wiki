**🇬🇧 English** · [🇫🇷 Français](Jobs-and-Moving-Data-FR)

# Jobs & moving data

Some work does not fit inside an HTTP request. Relocating a torrent's payload
across filesystems takes minutes to hours: the caller cannot hold a connection
open for that, a restart would lose track of what was half-done, and nothing
else in Hydra could ask what is currently running.

So that work becomes a **job**: a row in the database, with a state, a progress
counter and a cancel button. The **Jobs** tab in the UI is the list of them.

## What you see

| Column | Meaning |
|---|---|
| Type | What kind of work it is. `move` today |
| Torrent | The name of the torrent being acted on, and its full hash |
| State | `pending`, `running`, `verifying`, `done`, `failed`, `cancelled` |
| Progress | Bytes copied out of the total |
| Error | Why it failed, when it did |

A job outlives the torrent it acted on, which is why the name is copied into
the job when it is created — a hash alone is not something anyone can read or
search for.

## Moving a payload

A move is triggered from the UI: **change a torrent's category**, and if that
category maps to a different path, Hydra offers to move the data with it. The
torrent keeps seeding from wherever the bytes actually are.

### On the same filesystem

It is a rename. Atomic, instant, no bytes copied, and **every hardlink
survives** — which matters if your `*arr` setup hardlinks the payload into a
media library.

### Across filesystems

The bytes have to be copied, and the order is the whole design:

1. Copy into a **staging directory** on the target.
2. **Verify** what landed.
3. Swap it into place, stopping the torrent only for the instant the swap takes.
4. Point the engine at the new path and restart the torrent.
5. **Only then** remove the source.

The source is never removed before the destination is verified. An interruption
at any point leaves the payload intact where the torrent is still seeding from
it, plus a staging directory that the next attempt reuses — or that you can
simply delete.

### Hardlinks

A cross-filesystem move **breaks hardlinks** by definition: the copy is a new
inode, and whatever else pointed at the old one keeps pointing at the old one.
Hydra counts the hardlinked files first and **asks before proceeding**. Your
answer is stored in the job, so a job resumed after a restart does not silently
re-answer the question for you.

### Throughput

A move reads and writes the same disks the torrents are served from, greedily
and sequentially. Left uncapped, seeding feels it. So the copy is capped at
**200 MB/s** by default — `move_max_mb_per_sec` in `[daemon]`, where an explicit
`0` means uncapped. A 100 GB move takes about eight minutes at that rate.

The honest way to tune it is to watch your first real move.

## Moving between nodes

With several nodes, a payload can move from one to another. This one does not
copy files: it transfers the torrent **piece by piece** between the two engines,
verifies the result on the destination, and starts it there.

Two shapes, from the same machinery:

- **Duplicate** — the destination adopts the torrent and starts seeding it. The
  source keeps it too.
- **Move** — the same, then the source releases it. Releasing is the only
  difference between the two.

If the transfer fails after the destination has already adopted the torrent, the
adopt is undone rather than left behind.

## Resuming after a restart

Jobs are in SQLite, so a restart does not lose them. What happens next is up to
the job type, because only it knows whether half its work on disk can be picked
up: a move resumes into its staging directory, reusing what already landed.

## API

| Endpoint | What it does |
|---|---|
| `GET /api/jobs` | List jobs |
| `GET /api/jobs/:id` | One job |
| `DELETE /api/jobs/:id` | Cancel a running job |
| `POST /api/jobs/move-remote` | Start a move or duplicate between nodes |

## More kinds of job later

The shape is deliberately general. A move is the first kind of job, not the only
one: the same records and the same runner back anything that has to survive a
restart, report progress and be cancellable.

## See also

- [[Categories & Routing|Categories-and-Routing]] — what a category maps to
- [[Deployment Topologies|Deployment-Topologies]] — running the nodes a payload moves between
- [[Configuration Reference|Configuration-Reference]] — `move_max_mb_per_sec`
