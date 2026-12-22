🇬🇧 [[English|Adding-Torrents-and-Existing-Data]] · 🇫🇷 [[Français|Adding-Torrents-and-Existing-Data-FR]]

# Adding Torrents and Existing Data

*Applies to Hydranos 4.4.*

This page covers every way to put a torrent into Hydranos: by hand, from Sonarr, Radarr or autobrr, from an RSS rule, a watched folder, a script or an AI client. It also explains how to seed files you already have without downloading them again, how to change the download order, and why an add can be refused. The words used here are explained on [[Concepts and Glossary|Concepts]].

## The add pipeline

The same rules apply however you add a torrent. A magnet takes one more step: Hydranos first has to fetch the torrent's details from other peers, in the background. The diagram shows the whole path; the list below it is the part most people need.

```mermaid
flowchart LR
    UI["Add tab: upload or server path"] --> SF
    REST["REST: POST /api/torrents/upload, POST /api/torrents (path or URL)"] --> SF
    QB["qBit shim: POST /api/v2/torrents/add"] --> SF
    RSS["RSS rule or the RSS tab's Download"] --> SF
    SF["Subfolder option: a single-file torrent<br/>gets a folder of its name"] --> P
    MCP["MCP tool add_torrent"] --> P
    WF["Watched folder: .torrent file"] --> P
    NF["Node fetch: bring it here"] --> P
    IMP["Import wizard"] --> P
    MIN["Magnet from the Add tab, REST, shim, RSS, MCP or a .magnet file"] --> MQ{"Link valid, save path known,<br/>not in the target engine?"}
    MQ -- no --> MR["Refused at once"]
    MQ -- yes --> MS["Stored, resolved in the background (BEP 9)"]
    MS -- "metadata arrives, shim subfolder option applied" --> P
    P["Parse the .torrent"] --> PL["Placement: explicit engine, else mode,<br/>else the category's mode, else race"]
    PL --> SP{"Save path: explicit, else the category's"}
    SP -- none --> R1["Refused: no save path"]
    SP -- found --> EN{"Engine exists?"}
    EN -- no --> R0["Refused: no engine"]
    EN -- yes --> RA{"race-role engine and add_block_enabled<br/>and projected space too short?"}
    RA -- yes --> R2["Refused: race disk full"]
    RA -- no --> PC{"Path claim: another torrent<br/>names these files with other bytes?"}
    PC -- "yes, refuse" --> R3["Refused: would overwrite"]
    PC -- "yes, isolate" --> ISO["Own folder NAME [hash8], held paused,<br/>seed mode dropped"]
    PC -- "no, legacy, or seed mode<br/>with every size matching" --> ST["Store row and content key written"]
    ISO --> ST
    ST --> DD{"[dedup] enabled?"}
    DD -- yes --> DL["Try to hardlink identical payload already held"]
    DD -- no --> EA
    DL --> EA{"Hash already in this engine?"}
    EA -- yes --> AA["Refused: already added"]
    EA -- no --> HOLD{"Held by the path claim?"}
    HOLD -- yes --> PR["Path-claim proof in the background,<br/>see Files another torrent already holds"]
    HOLD -- no --> SM{"Seed mode?"}
    SM -- yes --> SEED["Seeding, no hash check"]
    SM -- no --> DOD{"Any file present at the save path?"}
    DOD -- yes --> RC["Recheck: seed, or download the missing pieces"]
    DOD -- no --> DLD["Download"]
    PR --> WK
    SEED --> WK["Workflows 'when a torrent is added' fire<br/>(not for the import wizard)"]
    RC --> WK
    DLD --> WK
```

What the diagram means in practice:

- **The category decides which engine and which folder** (full rule on [[Categories and Routing|Categories-and-Routing]]). You can override it with a mode or, through the API, an engine name. A torrent with no category, or an unknown one, goes to `race` and has no save path, so it is refused unless you give one.
- **There is no default save path.** One exception: a tool that uses the qBittorrent API can set a default folder (`setPreferences` `save_path`), used when an add gives no save path and its category has none.
- **Hydranos does not overwrite another torrent's files**, unless you ask for the old behaviour (`legacy`). See [Files another torrent already holds](#files-another-torrent-already-holds).
- **The same torrent can be in two engines.** "Already added" only looks at the engine the torrent goes to. The import wizard and **bring it here** check every engine.
- **"When a torrent is added" workflows** fire for every path except the import wizard (see [[Workflows|Workflows]]); RSS adds included.

## Ways to add

| Path | Files | Magnets | `.torrent` URL | Category | Save path | Tags | Start stopped | Seed mode | Engine |
|---|---|---|---|---|---|---|---|---|---|
| **+ Add Torrent** tab, upload | yes, several (one request each) | — | — | yes | yes | — | yes | yes | **Mode** (Race / Hoard) |
| **+ Add Torrent** tab, **Torrent File Path** | a file on the daemon's disk | — | — | yes | yes | — | yes | yes | **Mode** |
| **+ Add Torrent** tab, **Magnet link** | — | yes | — | yes | yes | — | yes | yes | **Mode** |
| `POST /api/torrents/upload` (multipart) | one per request | — | — | `category` | `savepath` or `save_path` | `tags` | `paused` or `stopped` | `skip_checking`, `seed_mode` or `skip_recheck` | `engine` or `mode` (unknown → 400) |
| `POST /api/torrents` (JSON) | `torrent_path` (daemon's disk) | `magnet_uri` | `torrent_url` | `category` | `save_path` | `tags` | `stopped` or `paused` (bool) | `seed_mode` or `skip_recheck` (bool) | `engine` or `mode` (unknown → 400) |
| qBit shim `POST /api/v2/torrents/add` | `torrents`, `file` or `fileselect`, several | `urls` | `urls` | `category` | `savepath` | `tags` | `paused` or `stopped` | `skip_checking` | — |
| MCP tool `add_torrent` | `torrent_path` | `magnet` | `torrent_url` | **required**, must exist | `save_path` | `tags` (array) | `paused` | never | `engine` |
| Watched folder | `.torrent` | `.magnet` | — | the folder's (mandatory) | the category's | — | **Add stopped** | never | API only |

All these calls need the API key (`X-Api-Key` header) or a signed-in session, which is what Sonarr and Radarr use (see [[Security and Access|Security-and-Access]]). In a form, booleans are `true` or `1`; in JSON, use real booleans. An upload takes one `.torrent`: if you send several, only the last one is added. If you send both `mode` and `engine`, `engine` wins. Torrents from RSS follow the same rules and are never added in seed mode (see [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]]). Every route and field is on [[REST API|REST-API]], and the MCP endpoint is on [[MCP Server|MCP-Server]].

Two more paths reuse the pipeline: **bring it here** on a declared node's torrent ([[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]]) and the import wizard ([[Migrating from qBittorrent|Migrating-from-qBittorrent]]).

Examples, against an instance on port 8199:

```bash
# Upload a .torrent into the "tv" category, trusting the data already on disk
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "torrent=@release.torrent" -F "category=tv" -F "seed_mode=true" \
  http://localhost:8199/api/torrents/upload

# Upload into an extra engine, with an explicit save path, stopped
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "torrent=@release.torrent" -F "engine=vpn1" \
  -F "save_path=/data/vpn1" -F "stopped=true" \
  http://localhost:8199/api/torrents/upload

# Add a magnet (answers 202 {"info_hash":...,"status":"resolving"})
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"magnet_uri":"magnet:?xt=urn:btih:0123456789abcdef0123456789abcdef01234567&tr=https%3A%2F%2Ftracker.example.org%2Fannounce","category":"tv"}' \
  http://localhost:8199/api/torrents

# Add from a tracker's .torrent URL into the hoard engine, stopped
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"torrent_url":"https://tracker.example.org/download/123.torrent","mode":"hoard","category":"movies","stopped":true}' \
  http://localhost:8199/api/torrents
```

On Windows, in PowerShell, call `curl.exe` (plain `curl` is an alias of `Invoke-WebRequest` in Windows PowerShell 5.1) and keep it on one line; Windows paths are fine after `@`:

```powershell
curl.exe -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@D:\Torrents\Film (2020).torrent" -F "category=movies" -F "seed_mode=true" http://localhost:8199/api/torrents/upload
```

Answers:

- **Upload route**: 200 `{"info_hash","name","engine","mode"}` (`engine` is the engine the torrent went to, `mode` its role); 409 `{"error"}` when that engine already holds it; 400 `{"error"}` for every other refusal.
- **JSON route**: 200 `{"info_hash","name","engine","mode"}` for a file or URL, 202 `{"info_hash","status":"resolving"}` for a magnet. A refusal carries `{"error","targets":[{"agent":"local","error"}]}`: 409 when the engine already holds it and for the other refusals (race disk full, `path_collision = "refuse"`), 404 when `torrent_path` does not exist, 400 for the bad requests listed in [When an add is refused](#when-an-add-is-refused) (a malformed, missing or v2-only magnet hash included), 500 only for a store failure.
- **Shim**: `Ok.` or `Fails.` like qBittorrent; see [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]].

You can also give the web address of a `.torrent`. Hydranos downloads it itself, through its own network route (see [[VPN and Egress|VPN-and-Egress]]). The address must start with `http://` or `https://`, the file can be at most 15 MiB, and Hydranos gives up after 30 s. It sends no cookies, so an address that only works when you are signed in to the tracker will fail. The address is hidden in the log, since it usually contains your passkey.

## Download, recheck, or seed mode

When a torrent is added, Hydranos decides what to do with the save path:

| Situation | What happens |
|---|---|
| Seed mode not asked, no file of the torrent present | Normal download. |
| Seed mode not asked, at least one file present | **Recheck** in the background: every piece is hashed; the torrent ends seeding if all pieces verify, or downloads only what is missing. |
| Seed mode asked (`skip_checking` / `seed_mode` / `skip_recheck`, the Add tab's **Skip the hash check…**) | Starts seeding at once. **Nothing is checked**: not whether the files exist, not their size. |
| Another torrent names some of these files with other bytes, or files on disk are hardlinked elsewhere | With `path_collision = "isolate"` (default): moved to its own folder, held paused while the same-size files are proven, then rechecked. `refuse`: refused. `legacy`: rechecked over them. Seed mode over same-size files only: trusted, added at once. Files on disk hardlinked elsewhere and named by no torrent: held in place until proven (not in seed mode). See [Files another torrent already holds](#files-another-torrent-already-holds). |

Rechecking is the safe default. If you already have all the data, Hydranos reads it once and downloads nothing. A torrent added **stopped** is rechecked too and stays stopped, so you can see what is on disk before it goes online.

Use seed mode only when you **know** the data is complete and in the right place, for example for cross-seeding. If you are wrong, the torrent offers pieces it does not have. When in doubt, add without seed mode, or run **Recheck** later from the right-click menu (shown when the selection holds a hoard torrent), or with `POST /api/hoard/torrents/<hash>/verify`, which works for any engine. If another torrent uses the same files, see [Files another torrent already holds](#files-another-torrent-already-holds).

Layout on disk, which must match exactly for a recheck or seed mode to find the data:

- multi-file torrent: `<save path>/<torrent name>/<files>`
- single-file torrent: `<save path>/<file>`
- single-file torrent with the subfolder option: `<save path>/<file name without its extension>/<file>`

**Folder and file names must be exactly those in the `.torrent`.** If yours are different, for example after Plex renamed them, Hydranos does not find the data. Without seed mode it downloads everything again into a new folder; with seed mode it offers data it does not have. Rename the folder to the torrent's name before you add it.

The subfolder option only matters for a torrent with a single file. It is **Put the payload in its own subfolder** on the Add tab, `create_subfolder` in the REST API, and `contentLayout` or `root_folder` for qBittorrent tools; `[daemon] create_torrent_folder` sets the default (`false`). A torrent with several files always keeps its folder, and `contentLayout=NoSubfolder` is refused for it.

Example on Windows: you already have `D:\Media\Movies\Film (2020)\Film.2020.mkv` and a multi-file torrent named `Film (2020)` holding `Film.2020.mkv`. Give the category **Save Path** `D:\Media\Movies` (the parent, not the film's folder) and add the `.torrent` with the PowerShell line in *Ways to add* above. With `seed_mode=true` it seeds at once; without it, Hydranos reads the whole file once to check it (time ≈ data size ÷ the disk's read speed) and then seeds. In UI fields (save path, watched folder, **Torrent File Path**) type Windows paths with backslashes as usual; the forward-slash advice on [[Install on Windows|Windows-Install]] is for strings inside `default.toml`.

> **Accepted but ignored in 4.4:** the subfolder option has no effect on a magnet added from the Add tab or `POST /api/torrents`, nor on watched folders, MCP adds, RSS magnets, torrents brought from a node and the import wizard. Upload the `.torrent` instead, or add the magnet through the qBittorrent API with `contentLayout=Subfolder`.

Seed mode also works for a magnet: Hydranos applies it once it has the torrent's details. Magnets from a watched folder, MCP or RSS are never added in seed mode.

## Download order

A torrent always downloads **every** file; you can only change the **order**. Hydranos has no "do not download" on purpose, because an incomplete torrent can never be fully seeded.

- **File priorities**: **Normal**, **High** or **Maximum**. Files with a higher priority download first.
- **First/last piece first**: the first and last piece of **every file** come before everything else, above any priority (as in qBittorrent).
- **Sequential download**: files of the same priority download roughly from beginning to end instead of rarest piece first.
- **Default**: the rarest pieces first.
- A change applies at once, survives a restart and follows the torrent to another engine.

Where to set it:

| Where | What |
|---|---|
| Detail panel › **Content** tab | **Priority** column, one selector per file (**Normal** / **High** / **Maximum**). The summary line adds `sequential` and `first/last piece first` when set. A row from another node shows priorities read-only. A failure shows *Priority not changed: …*. |
| Context menu, **Torrent** group | **Sequential download** and **First/last piece first**, ticked when every selected torrent has it on (read for up to 50 selected torrents; a larger, filter-wide or remote selection shows unticked); a click sets the opposite on the whole selection. There is no bulk file priority. |
| `GET` / `POST /api/torrents/<hash>/download-order` | GET answers `{"info_hash","copies":[{"engine","sequential","first_last_piece","file_priorities","complete"}]}`. POST takes any of `sequential`, `first_last_piece`, and `file_ids` (indices from `GET /api/torrents/<hash>/files`, field `index`) together with `priority`. Applies to every local copy unless `?engine=` names one. Priority `0` → **409** (*Hydranos always downloads the whole torrent…*); any other bad body → 400 saying why; unknown hash → 404. |
| Selection action `download_order` | `{"sequential","first_last_piece"}` (at least one); see [REST API](REST-API). |
| qBit shim | `torrents/filePrio` (1, 6, 7; 0 → 409), `torrents/toggleSequentialDownload`, `torrents/toggleFirstLastPiecePrio`; on add, `sequentialDownload` and `firstLastPiecePrio`, kept with a magnet until its metadata arrives. See [qBittorrent Shim and Automation](qBittorrent-Shim-and-Automation). |

```bash
# Play file 2 first, and fetch each file's ends early
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"file_ids":[2],"priority":7,"first_last_piece":true}' \
  http://localhost:8199/api/torrents/<hash>/download-order
```

> **Not implemented in 4.4:** you cannot choose the download order while adding a torrent, except through the qBittorrent API. Set it right after the add, from the right-click menu or with `download-order`.

## The Add tab

The tab labelled **+ Add Torrent** (heading **Add Torrent**) has these fields:

| Field | What it really does |
|---|---|
| **Category** (with **+ New**) | Sent with the add. Picking one replaces **Save Path** with the category's path (empty if it has none) and switches **Mode** to the category's mode. The first entry is `- none -`. |
| **Torrent File Path** | Path of a `.torrent` **on the machine running Hydranos** (in Docker: inside the container), not on your computer. On a Windows install, a normal path such as `D:\Torrents\release.torrent` works. |
| **Or Upload .torrent** | One or several files from your computer, sent one request each. Takes priority over the path and magnet fields. |
| **Preview contents before adding** | Reads the selected files in your browser and shows them in the **Contents** column. Nothing is sent. |
| **Magnet link** | Used only when no file is selected and **Torrent File Path** is empty. |
| **Advanced, override mode & save path** › **Save Path** | Sent as the save path; overrides the category's. Whatever the field shows is what is sent. |
| **Mode** (**Race** / **Hoard**) | Sent with every add (`mode`); picks the engine of that role, the one named `race` or `hoard` first. Starts on **Race**; it follows the category you pick, and wins over it if you change it afterwards. |
| **Put the payload in its own subfolder** | `create_subfolder`: a single-file torrent goes to `<save path>/<file name without extension>/`. Pre-ticked from `[daemon] create_torrent_folder` (read through `GET /api/torrents/add-defaults`; if that read fails, nothing is sent and the daemon setting applies). Not applied to a **Magnet link**. |
| **Skip the hash check, the data is already on disk** | Seed mode, for an upload, a path or a magnet. Starts unticked. |
| **Add without starting** | Added stopped, for an upload, a path or a magnet. A stopped add over existing data is still rechecked. |

The success line reads `Added <name> → <mode>[ · <category>]`, with the role of the engine the torrent went to. An error is shown as the server sent it.

The tab has no field for tags or for a link to a `.torrent`. A link typed into **Torrent File Path** is refused with `no such file`; use `torrent_url` on `POST /api/torrents` instead. With `- none -` and an empty **Save Path**, the add is refused.

> **Known bug in 4.4:** going back to `- none -` in **Category** does not reset the form. **Save Path** and **Mode** keep the previous category's values and are sent. Clear **Save Path** and pick the mode by hand.

> **Known bug in 4.4:** two help texts under the boxes are wrong. **Put the payload in its own subfolder** says it applies "on the hoard agent", but it applies to any engine. **Skip the hash check…** says the add is refused when a file is missing or has the wrong size, but nothing is checked.

## Magnets

A magnet is accepted in seconds. Hydranos then works in the background:

1. **Checked at once.** It is refused if the link is invalid, if there is no save path, if the engine you name does not exist, or if that engine already has the torrent. (Through MCP, an unknown engine is ignored and the category decides.) Magnets that only have a v2 hash (`urn:btmh:`) are refused with *add the .torrent file instead*.
2. **Saved**, with its category, save path, tags and options, so a restart does not lose it.
3. **Details fetched** from other peers, found through the magnet's trackers and the DHT. If the engine is off the network and the magnet is more than 10 minutes old, it fails.
4. **Tried again** if needed: 4 attempts in all, waiting 1, 5 then 15 minutes. After that the magnet is marked `failed`, with the reason.
5. **Added** like any other torrent, with the options you chose. If the add is refused at this point, the magnet is marked `failed` at once; if the engine got the same torrent in the meantime, the magnet just disappears from the list.

```mermaid
stateDiagram-v2
    state "Refused at once" as Refused
    state "resolving: fetching metadata" as Fetching
    state "waiting to retry" as Waiting
    state "failed" as Failed
    state "Added through the add pipeline" as Added
    state "Request dropped, already in the engine" as Dropped
    [*] --> Refused: bad link, no save path, already there
    [*] --> Fetching: stored in the store, resolution started
    Fetching --> Added: metadata hashes to the info hash, add accepted
    Fetching --> Dropped: the add says already added
    Fetching --> Waiting: no metadata, or metadata does not match
    Waiting --> Fetching: after 1, 5 then 15 min
    Fetching --> Failed: 4th failed attempt, NoSubfolder on a multi-file torrent, or the add refused it
    Fetching --> Failed: engine off the network, request over 600 s old
    Failed --> Fetching: Retry, attempts back to 0
    Failed --> [*]: Remove
    Waiting --> [*]: Remove
    Fetching --> [*]: Remove
    Added --> [*]
    Dropped --> [*]
    Refused --> [*]
```

On the Add tab, the **Magnets** card (hidden when empty) lists pending requests with **Name**, **Engine** and **State** (`fetching metadata...`, `waiting to retry (N min)`, `failed: …`), a **Retry** button on failed ones and **Remove**. The same through the API:

```bash
curl -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets
curl -X POST -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets/<hash>/retry
curl -X DELETE -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets/<hash>
```

**Retry** starts again from the first attempt. The 10-minute limit of step 3 still counts from when you added the magnet.

## Watched folders

Config tab › **Watched folders**: each row has **Folder**, **Category**, **Add stopped**, **On** and **Status**; **+ Folder** adds a row and **Save** replaces the whole list (`PUT /api/watch`).

- **Category is mandatory** and must exist when you save; it decides the engine and the save path. The folder must be an absolute path to a directory the daemon can see (Linux/macOS: starts with `/`; Windows: `X:\…`, `C:/…` or a UNC share `\\server\share\watch`).
- **Scanned every 10 seconds**, without subfolders, for files ending in `.torrent` or `.magnet`. Hydranos waits until a file has stopped changing, so allow 10–20 s. Files larger than 64 MiB are refused.
- If a network share stops answering, only its own row shows an error (`no answer from this folder for 60 s …`). The other folders go on.
- A `.magnet` file holds the link on its first non-empty line.
- **Outcome**: an added file, or one already in the engine, moves to `<folder>/added/` (name clashes get ` (2)`, ` (3)`…). A refused file is renamed `<name>.invalid` with `<name>.invalid.txt` beside it giving the reason. Nothing is deleted. For a `.magnet`, "added" means the request was accepted; resolution follows as in *Magnets*.
- Never seed mode: existing data is always rechecked. No tags, no subfolder option.
- **Status** shows `seen N · added N · refused N` and the last refusal: *seen* is how many `.torrent` and `.magnet` files the last scan found in the folder. A folder not scanned since the start shows `not scanned yet`. These counters are kept in memory and reset on restart.
- The API also accepts an `engine` per folder. The UI does not show it, but keeps it when you save the list from the Config tab.

In Docker, the folder is a path inside the container: mount it. On Windows, type it as `D:\Watch\movies` (or `\\server\share\watch`) in the **Folder** field.

**A folder on a network share, in Docker.** If the host mounts the share after the container started, the container only sees an empty folder: **Status** says `seen 0` while you drop files in. Restart the container once the share is mounted. To avoid the problem for good, mount the parent folder with `rslave` (`- /mnt/remotes:/remotes:rslave`, then use the folder `/remotes/share/watch`).

```mermaid
flowchart TD
    S["Every 10 s: each enabled folder, top level only"] --> F{"Name ends in .torrent or .magnet?"}
    F -- no --> IGN["Ignored"]
    F -- yes --> ST{"Same size and mtime<br/>as at the previous scan?"}
    ST -- no --> WAIT["Remembered, looked at next scan"]
    ST -- yes --> BIG{"Larger than 64 MiB?"}
    BIG -- yes --> INV["Renamed NAME.invalid,<br/>reason in NAME.invalid.txt"]
    BIG -- no --> K{"A .magnet file?"}
    K -- yes --> MAG["Magnet request, first non-empty line,<br/>folder's category"]
    K -- no --> ADD["Add pipeline, folder's category,<br/>never seed mode"]
    MAG --> R{"Accepted, or already added?"}
    ADD --> R
    R -- yes --> OK["Moved to FOLDER/added/"]
    R -- no --> INV
```

## Duplicate data (dedup on add)

If you add a torrent whose files you **already have** under another torrent (the same release on another tracker, or under another name), Hydranos links to the existing files instead of downloading them again. The link (a hardlink) takes no extra disk space.

- **On by default**: `[dedup] enabled = true` applies even when the section is absent (the shipped `default.toml` has none).
- The contents must be exactly the same: same piece hashes, same file sizes. Hydranos does not link part of a torrent.
- Both folders must be on **the same disk or volume**. Hydranos never overwrites a file this way: if files are already at the save path, it rechecks them instead.
- If a link cannot be made, the torrent simply downloads normally.

**Docker, Sonarr and Radarr.** Linux refuses a hardlink between two mounts, even on the same disk. With two separate mounts (`/mnt/user/downloads:/data/downloads` and `/mnt/user/media:/data/media`), Hydranos downloads the files again instead of linking them. Mount the common parent **once** (for example `/mnt/user/data:/data`) and put every category's save path under it. Give Sonarr and Radarr the same mount at the **same container path**, so that their own hardlinks work and they can open the paths Hydranos gives them (see [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]] and [[Install with Docker|Docker-Install]]).
- Hydranos still reads the linked files once before seeding, although the card says it "seeds at once".

Config tab › **Duplicate data** › **On adding a torrent we already hold**: checkbox **Link it instead of downloading**, button **Save and restart**. The setting is written to `default.toml` and applied immediately; the button restarts Hydranos anyway (see [[Operating Hydranos|Operating-Hydranos]] for what a restart from the UI does). The card also shows counts of identical-payload groups. API: `POST /api/dedup/config` `{"enabled": false}`, `GET /api/dedup/stats`. The key is listed on [[Configuration: Daemon, Auth and Global Sections|Configuration-Global]].

## Files another torrent already holds

Two different torrents can want the same file name: a release uploaded again under the same name, or a REPACK that kept the old one. Before 4.4, the second one could overwrite the first one's file. Since 4.4, Hydranos checks every new torrent against the files of all the others, in every engine, before writing anything (the wiki calls this the **path claim**). For each file:

- nobody else names the path: nothing to do;
- another torrent names it with the same pieces and the same file list (cross-seeding the very same bytes): shared, as always;
- another torrent names it with **another size**: a conflict, the file cannot be both;
- another torrent names it with **the same size**: unproven, since the same size is not the same bytes; it is hashed before anything is shared.

```mermaid
flowchart TD
    A["Add after race admission:<br/>this torrent's files at its save path"] --> C{"Another torrent in any engine names one of these paths,<br/>not with the same pieces and file list?"}
    C -- no --> F{"Files present on disk, named by no torrent,<br/>with a hardlink count above 1?"}
    F -- "no, or seed mode" --> GO["Added where it asked"]
    F -- yes --> HP["Added paused where it asked"]
    HP --> PV{"Every such file verifies<br/>against this torrent's pieces?"}
    PV -- yes --> RS["Recheck; started unless the add asked stopped;<br/>what is missing downloads"]
    PV -- no --> ER["Stays paused in error, nothing written"]
    C -- yes --> SZ{"Seed mode, and every shared path<br/>at the size this torrent expects?"}
    SZ -- yes --> GO
    SZ -- no --> M{"[dedup] path_collision"}
    M -- legacy --> LG["Added where it asked: the recheck may overwrite,<br/>reported as shared"]
    M -- refuse --> RF["Refused: would overwrite them"]
    M -- isolate --> IS["Added paused in SAVE/TOP [hash8],<br/>seed mode dropped"]
    IS --> PI["Same-size files hashed against its pieces,<br/>those that verify hardlinked in"]
    PI --> RS
```

`[dedup] path_collision` decides the conflict case:

| Value | What happens |
|---|---|
| `isolate` (default) | The torrent gets a folder of its own beside the one it asked for: `<save path>/<first component of its name> [<first 8 hex digits of its info hash>]`, for example `/data/tv/Show.S01 [1a2b3c4d]`. Same-size files that hash to its pieces are hardlinked in, so only the files that really differ are downloaded. Seed mode is dropped (the new folder starts empty). The torrent reports this folder as its save path, to the shim's clients too. |
| `refuse` | The add is refused: `N file(s) of this torrent are already another torrent's with other bytes (path, path, path, ...); adding it there would overwrite them`. |
| `legacy` | The behaviour before 4.4: shared path, the recheck overwrites what differs. Logged and reported every time. |

The key is not in the shipped `default.toml` and the **Duplicate data** card writes only `enabled`: add `path_collision = "refuse"` (or `"legacy"`) under `[dedup]` by hand and restart.

- **Seed mode** over another torrent's files of the same size is trusted, as cross-seed needs it: the torrent is added where you asked. If the sizes differ, the setting above applies even in seed mode.
- **Your library is protected too.** If a file at the save path is hardlinked elsewhere, typically because Sonarr or Radarr imported it, Hydranos adds the torrent paused and checks the file first. If it does not match, the torrent stays paused with `N file(s) on disk differ from this torrent and are hardlinked elsewhere; held paused rather than overwrite them`. Seed mode skips this check.
- These checks run in the background. If Hydranos restarts in the middle, the torrent stays paused: run **Recheck**, then **Start**. Nothing is overwritten.
- If you add two torrents for the same folder at the same moment, Hydranos checks them one after the other. After 30 s it stops waiting and logs `path claim: waited too long on another add, going ahead`.
- On Windows, paths are compared without regard to case.
- **Rechecks are protected the same way**, whatever `path_collision` says. If another torrent's file does not match, the torrent stays paused with the message above.
- **Where to see it**: in the log, on lines starting with `path collision: …`, or with `GET /api/health/anomalies` (see [[Monitoring and Logs|Monitoring-and-Logs]]). Hydranos only checks when you add, recheck or **Start** a torrent.

## When an add is refused

| Message (abridged) | Cause | Fix |
|---|---|---|
| `no save path: category "x" is unknown and no savepath was given` | No explicit save path, and the category is unknown, empty, or has an empty save path (for example one created through the shim's `createCategory` without `savePath`). | Create the category with a save path ([Categories and Routing](Categories-and-Routing)) or send a save path. |
| `no save path: give one, or a category that has one` | The subfolder option on a single-file torrent, with no save path to put the folder in. | As above. |
| `no engine …` / `no engine named … on this node` | The target engine does not exist. Both native routes refuse an unknown `engine` (400), magnets included; MCP magnets fall back to the category; a watched folder refuses an unknown `engine` when it is saved (400), and falls back only if that engine was removed afterwards. | Check the engine id on the Nodes tab. |
| `mode must be race or hoard, not "x"` / `no engine has the hoard role` | `mode` is neither `race` nor `hoard`, or no engine carries that role. | Send `race` or `hoard`, or name the `engine`. |
| `give exactly one of torrent_path, torrent_url or magnet_uri` | `POST /api/torrents` got none or several. | Send one. |
| `<path>: no such file` (404) | `torrent_path` does not exist on the daemon's disk (a URL typed as a path ends here too). | Give a path the daemon sees, or use `torrent_url`. |
| `torrent_url must be an http(s) URL` / `<url> answered 404 …` | The `.torrent` URL is not http(s), or the fetch failed. | Check the link and its passkey. |
| `race disk full: … GB free of disk, … GB already promised …` | Race admission: only for a race-role engine, only when `[race_drain] add_block_enabled = true` (default `false`). Free space (of the race quota when one is set: `of N.N TB quota`) minus what accepted downloads still have to write minus `reserve_free_gb` (default `0`) is smaller than the torrent. An unreadable volume lets the add through. | Free space, or see [Race Drain, Graduation and Seed Obligations](Race-Drain-and-Graduation). |
| `N file(s) of this torrent are already another torrent's with other bytes (…); adding it there would overwrite them` | `[dedup] path_collision = "refuse"` and another torrent names these files with other bytes. | Pick the release, give another save path, or use `isolate`. |
| `torrent already added` / `already added` | That engine already holds the hash. | Nothing to do. The shim answers `Ok.`, a watched folder moves the file to `added/`, a resolved magnet is dropped quietly; the native routes (409) and MCP report it as an error. |
| `torrent file did not parse` | Not a valid `.torrent`. | — |
| `this magnet has only a v2 info hash (btmh)` | v2-only magnet. | Add the `.torrent` file. |
| `contentLayout NoSubfolder on a multi-file torrent is not supported` | Shim add (or its magnet, once resolved) asking to strip a multi-file torrent's folder. | Use `Original` or `Subfolder`. |

## Importing a whole library

To bring an existing qBittorrent or Transmission library in one go (categories, stopped states, seed mode for complete torrents whose data is found), use the import wizard: Config › **Advanced settings (default.toml)** › **Import** tab › **Import…** (under the heading *Import from another client*). It is described step by step on [[Migrating from qBittorrent|Migrating-from-qBittorrent]].
