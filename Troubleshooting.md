🇬🇧 [[English|Troubleshooting]] · 🇫🇷 [[Français|Troubleshooting-FR]]

# Troubleshooting

*Applies to Hydranos 4.4.*

Find your symptom, then follow the cause, the check and the fix. Text in `code` is exactly what Hydranos prints, so you can search your log for it.

First gather three facts:

- **Version**: in the web UI header, next to **Torrent Daemon**. Without the web UI: `hydranos --version`, or `docker exec hydranos hydranos --version`. On Windows, use the header: the command prints nothing there (read from the code, not tested).
- **Log**: `hydranos.log`, next to your `default.toml` (times are in UTC). Docker: `docker logs hydranos` or `/config/hydranos.log`. systemd: `journalctl -u hydranos` or `/etc/hydranos/hydranos.log`. Windows: for example `C:\Hydranos\hydranos.log`; follow it in PowerShell with `Get-Content C:\Hydranos\hydranos.log -Wait`. The **Logs** tab only keeps the last 2000 lines.
- **Health**: `curl -H "X-Api-Key: YOUR_API_KEY" http://127.0.0.1:8199/health` answers `starting`, `healthy`, `degraded` (one engine has a problem: read `problems`) or `unhealthy` (the database does not answer, or no engine can receive peers). In rescue mode it answers `ok` ([[Monitoring and Logs|Monitoring-and-Logs]]).

What does not work yet is listed on [[Known Limitations|Known-Limitations]].

## Install and login

### Right after a start, the web UI shows a progress screen and the API answers 503

*Cause:* Hydranos is still loading your torrents. Until it has finished, the API and your tools get **503** `Hydranos is starting (<phase>): <restored> of <total> torrents restored`. *Fix:* wait for the log line `hydra API ready`; your tools try again by themselves. If the connection is refused instead, Hydranos is not running: read the log. *See:* *While it starts* on [[Operating Hydranos|Operating-Hydranos]].

### A Docker health check passes while Hydranos is unhealthy

*Cause:* the check searches for `healthy`, which also matches `unhealthy`. *Fix:* use the health check given on [[Docker Install|Docker-Install]]. Docker does not restart an unhealthy container.

### The process exits at once with `reading <path>: …` or `parsing <path>: …`

*Cause:* the config file is unreadable or not valid TOML. On Windows, `"C:\Hydranos\data"` in double quotes is a TOML escape error. *Fix:* write `"C:/Hydranos/data"` or `'C:\Hydranos\data'`. *See:* [[Install on Windows|Windows-Install]], [[Configuration Reference|Configuration-Reference]].

### First run: **Create account** fails with `first-run setup only answers a local caller`

*Cause:* Hydranos thinks you are connecting from the internet. That happens through a reverse proxy, or from some VPN addresses such as Tailscale's (`100.64.0.0/10`). *Fix:* create the account from the machine itself or your LAN (`http://192.0.2.10:8199`), or run `hydranos reset-password` on the host and restart. *See:* [[Security and Access|Security-and-Access]].

### First run: `wrong or missing setup code`

*Cause:* since 4.6, creating the first account needs a code that changes at every start. *Fix:* take the latest one from the log (`docker logs hydranos | grep 'setup code'`, `journalctl -u hydranos | grep 'setup code'`, or `hydranos.log`). *See:* [[Security and Access|Security-and-Access]].

### Every page answers 403 `host not allowed`

*Cause:* since 4.14, Hydranos only answers under host names it knows, and you are using another one, usually a public domain. *Fix:* open it by IP address, or add the name to `allowed_hosts` under `[daemon]` in `default.toml` and restart. *See:* [[Security and Access|Security-and-Access]].

### Forgotten password, or `invalid credentials` at **Hydranos login**

*Fix:* run `hydranos reset-password` on the host (Docker: `docker exec -it hydranos hydranos reset-password`), type a new password of at least 8 characters, then restart Hydranos. On Windows, quit Hydranos first and use the command given under *First start* on [[Install on Windows|Windows-Install]]. If the right password is refused, wait: five failed logins block your address for a minute or more. The API key does not change. *See:* [[Security and Access|Security-and-Access]].

### Every API call answers 401 `{"error":"Invalid or missing API key"}`

*Cause:* the key is wrong or old, or your tool sends it as `?apikey=` in the address, which is refused since 4.6 (use the `X-Api-Key` header). *Fix:* copy `[daemon] api_key` from `default.toml` into your tools. If the key is empty there and the log says `the API stays closed`, Hydranos cannot write the file: fix its permissions and restart. *See:* [[Security and Access|Security-and-Access]].

### WARN lines `config: … is ignored: …. Instead: ….` at every start

*Cause:* `default.toml` has keys known to do nothing (3.x leftovers, `listen_interfaces`, `[bench]`…). *Fix:* do what `Instead:` says, delete the key. *See:* [[Upgrading from 3.x|Upgrading-from-3x]], [[Configuration Reference|Configuration-Reference]].

## Importing from qBittorrent

### The **Import an existing library** window opens at every sign-in

*Cause:* it opens until you click **Skip** in that browser (the choice is stored per browser) or an import adds at least one torrent. *Fix:* click **Skip** once; the wizard stays under **Config** › **Advanced settings (default.toml)** › **Import** › **Import…**. *See:* [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

### The preview says no data was found, or a path shows ✗ after **Re-check paths**

*Cause:* the folders qBittorrent reports are not visible at the same path to Hydranos (another container, another mount). *Fix:* in the path mapping, set the right-hand column to the folder as Hydranos sees it, then **Re-check paths** until every row shows ✓. Hydranos inside gluetun cannot reach a LAN qBittorrent unless gluetun allows your LAN range. *See:* Step 3 on [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

### Imported torrents are not where you expect, are stopped, or recheck

*Cause:* every imported torrent goes to **Hoard**, whatever its category's mode, stopped by default. Only a torrent complete in qBittorrent whose content path exists after mapping skips the hash check. A re-run skips torrents already imported. *Fix:* look in **Hoard**, **Start** what should seed; for rechecks, fix the mapping. *See:* [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

### The import counts every torrent as `failed`

*Check:* the list of failures shown at the end, or the log line `import: torrent not added` and its error; `export … http 404` means this qBittorrent does not offer the export endpoint, `http 409 (no metadata yet in qBittorrent)` a magnet still without metadata there, `(gave up after 4 attempts)` a failure that kept coming back. *Fix:* fix the cause, then **Retry the {n} failed**. *See:* [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

## Sonarr, Radarr, autobrr, cross-seed

### The client's **Test** gets HTTP 403 with the body `Forbidden.`, or login answers `Fails.`

*Cause:* the login failed: wrong username, password or API key. *Check:* `curl -i --data-urlencode 'username=admin' --data-urlencode 'password=YOUR_PASSWORD' http://127.0.0.1:8199/api/v2/auth/login` must answer `Ok.` with `Set-Cookie: SID=…`. *Fix:* use the admin account, or any username with the API key as the password. The port is 8199 and the URL base stays empty. *See:* [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]].

### The client cannot connect at all, Hydranos being behind gluetun

*Cause:* inside gluetun, Hydranos has no network of its own: the name `hydranos` resolves to nothing. *Fix:* host `gluetun`, port 8199, when the client shares a user-defined Docker network with gluetun; on Docker's default bridge network, the host's LAN address. *See:* [[VPN and Egress|VPN-and-Egress]].

### Adds fail with `no save path: category "tv" is unknown and no savepath was given` (the shim says `Fails.`)

*Cause:* the category does not exist in Hydranos or has no save path, and the tool gave none. *Fix:* create the category on the **Categories** tab first, with a save path and the right **Mode**. *See:* [[Categories and Routing|Categories-and-Routing]].

### Sonarr or Radarr cannot import: the path does not exist

*Cause:* Hydranos reports its own (container) paths. *Fix:* mount the same host folder at the same container path in both containers, or set a remote path mapping in the client. *See:* [[Docker Install|Docker-Install]], [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

### A seed goal from the client does not stop the torrent; queue priorities are refused

*Cause:* Hydranos keeps the torrent until the tracker's **Minimum seed** is served, and for good if you never set one (log `share limit reached, held: …`). *Fix:* set **Minimum seed** on the **Trackers** tab, `0` included. Queue positions do not exist in Hydranos (409): use **Force Start** to run a torrent past the queue. Files cannot be skipped (priority 0 is refused). *See:* [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]], [[qBittorrent Shim and Automation|qBittorrent-Shim-and-Automation]].

## Adding torrents

### An add is refused

*Check:* the message (`no save path: …`, `no engine …`, `mode must be race or hoard …`, `<path>: no such file`, `race disk full: …`, `N file(s) of this torrent are already another torrent's with other bytes …`, `torrent already added`, `torrent file did not parse`, `this magnet has only a v2 info hash (btmh) …`). *Fix:* see *When an add is refused* on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

### A torrent landed in a folder named `<name> [1a2b3c4d]`

*Cause:* another torrent already uses some of the same file names with different contents. To protect its files, Hydranos gave the new torrent a folder of its own. *Fix:* nothing to do. If you would rather have such torrents refused, set `path_collision = "refuse"` under `[dedup]` and restart. *See:* [[Files another torrent already holds|Adding-Torrents-and-Existing-Data#files-another-torrent-already-holds]].

### A torrent is stopped in error: `… hardlinked elsewhere; held paused rather than overwrite them`

*Cause:* the files at its save path do not match this torrent, and they are also used elsewhere, for example by Sonarr's or Radarr's library or by another torrent. Hydranos will not overwrite them. *Check:* the log line `path collision: …`. *Fix:* decide which version you want to keep, then use **Set location…** to give this torrent another folder, or remove it. *See:* [[Files another torrent already holds|Adding-Torrents-and-Existing-Data#files-another-torrent-already-holds]].

### A torrent rechecks although the data is there

*Cause:* Hydranos checks existing files unless you ask it not to (**Skip the hash check, the data is already on disk** on the Add tab). It also rechecks after a stop that was cut short. *Fix:* let it finish; good data is not downloaded again. *See:* [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

### A recheck finds nothing and the torrent downloads everything again

*Cause:* the save path is not where the files are. Single file: `<save path>/<file>`; multi-file: `<save path>/<torrent name>/…`. *Fix:* **Set location…** to the folder that holds the data (for multi-file, the parent of the torrent's folder). *See:* [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### No **Recheck** in the menu

*Cause:* the item is shown only when the selection holds at least one hoard row; once shown, it rechecks race copies too. *Fix:* include a hoard row, or use the REST verify route or the shim's `torrents/recheck`. *See:* [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### A magnet stays in the **Magnets** card or ends `failed: …`

*Cause:* no metadata: no reachable peer through its trackers, `x.pe` or DHT, or the engine is off the network. After the last attempt the log says `magnet given up`. *Fix:* **Retry**, or add the `.torrent` file. *See:* *Magnets* on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

### Watched-folder files are renamed `.invalid`

*Cause:* the add was refused; the reason is in `<name>.invalid.txt` beside it. *Fix:* fix the category or its save path, rename the file back. *See:* *Watched folders* on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

### A watched folder picks nothing up

*Check:* the folder's **Status** on the Config tab. `not scanned yet` right after a start is normal. `seen 0` while files are in the folder means Hydranos does not see them: in Docker, a network share mounted on the host after the container started leaves the container on the empty mountpoint. An error `no answer from this folder for 60 s …` means the share stopped answering; the other folders are still scanned. *Fix:* mount the share's parent with `rslave` propagation, or restart the container once the share is mounted; for a share that hangs, fix the mount on the host. *See:* *Watched folders* on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]].

### Torrents wait and do not start downloading

*Cause:* with `active_downloads` above 0 (`hoard` ships with 10), an engine downloads at most that many at once; under `queueing = true`, `active_limit` also counts seeds. A torrent you stopped stays stopped. *Fix:* **Start** what you stopped; **Force download** a torrent that must not wait; raise `active_downloads` (0 = no ceiling) or set `dont_count_slow_torrents = true`; both apply live. *See:* [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].

### Seeds stop by themselves

*Cause:* a share limit was reached (log `share limit reached: stopped`, or `…: removed` with `share_limit_action = "remove"`), or, with `queueing = true`, `active_seeds` / `active_limit` parked the seed (`queuedUP` over the shim). *Fix:* raise or clear the share limits (engine, or **Share limits…** per torrent), or the queue ceilings. *See:* [[Queue, Share and Speed Limits|Queue-Share-and-Speed-Limits]].

### An RSS rule adds nothing

*Check:* the feed's **State** (`blocked by the kill switch`, last error), the **Workflows** tab's **Activity** (`RSS: <rule>`), the rule's **Preview**. *Causes:* rule disabled or not watching the feed; article already taken (once only, refusals included); a title without episode number never matches an episode filter; **Ignore later matches for**; or no category with a save path and no **Save path**: every add is refused with `no save path: …`, for good. *Fix:* give the rule such a category; re-add a refused article with **Download**. *See:* [[RSS and Automatic Downloads|RSS-and-Automatic-Downloads]].

### After an upgrade some torrents are stopped, with a WARN starting `client spoofing has been removed from Hydranos`

*Cause:* the config still had `[announce_clients]` tables; matching torrents were stopped once. *Fix:* check each tracker accepts Hydranos, then **Start** them. *See:* [[Upgrading from 3.x|Upgrading-from-3x]].

## Network and VPN

### Not connectable: no incoming peers

*Check:* (1) `GET /api/port-forward` shows the `listen_port` of each engine. If yours was already in use, Hydranos took another one (log `listen_port missing or taken: using a free one`). (2) Your router forwards that port in **TCP and UDP**, and Docker publishes it with the same number on both sides. (3) The log line `no automatic port forward; … forward <port> (TCP and UDP) by hand` means your router did not open the port by itself, which is usual with Docker. *Fix:* forward the port by hand, set `auto_port_forward = false`, then test from outside. *See:* *Checking reachability* on [[Networking|Networking-Modes]], ports table on [[Installation and First Run|Installation-and-First-Run]].

### Behind gluetun, peers stopped arriving after the VPN got a new forwarded port

*Cause:* Hydranos cannot read the port from gluetun: it is not in **Gluetun** mode, **Take the listen port from gluetun** is off, or gluetun refuses (log `gluetun port forward: cannot read the port`, or `set the gluetun API key, with GET /v1/portforward allowed`). Until it has the port, that engine announces nothing. *Fix:* on the Network tab, pick **Gluetun**, tick the box, set the **Gluetun API key**, then **Apply & restart**. *See:* *With gluetun* on [[VPN and Egress|VPN-and-Egress]].

### Behind gluetun, Hydranos lost its network and web UI after gluetun restarted or updated

*Cause:* the Hydranos container keeps gluetun's old, dead network namespace (Docker's behaviour, not tested by the maintainer); a tunnel reconnect inside a running gluetun is not affected. *Fix:* restart Hydranos after gluetun: `docker restart -t 150 hydranos`. *See:* [[VPN and Egress|VPN-and-Egress]].

### The tracker sees your home address although you use a VPN

*Cause:* that engine has no VPN of its own and the kill switch is off, which is the default in **Direct** mode, so it uses your normal connection. Its line on the Network tab says `NOT covered`. *Fix:* give the engine an interface, a tunnel or a proxy, or set `[daemon] kill_switch = true` so that it is blocked instead. Then check from outside. *See:* *The kill switch* on [[VPN and Egress|VPN-and-Egress]].

### **Check what actually happens** shows `warn` on every row, never `LEAK`

*Cause:* while the kill switch is on (every mode but Direct, by default), Hydranos does not measure your normal connection, so it has nothing to compare with and can only say "a leak cannot be ruled out" (known bug in 4.4). *Fix:* check from outside (*Verify, do not trust the UI* on [[VPN and Egress|VPN-and-Egress]]).

### An engine is `BLOCKED` and seeds nothing

*Cause:* the kill switch is on and this engine has no VPN way out, so Hydranos keeps it off the network. In WireGuard mode, its **Way out** is **Not assigned (blocked by the kill switch)**; in Gluetun mode, it is tied to another interface. The log says `kill switch: BLOCKED, kept off the network …`. *Fix:* give the engine a way out, tick **Direct on purpose** if it may use your normal connection, or turn the kill switch off. Then restart. *See:* [[VPN and Egress|VPN-and-Egress]].

### The daemon's own requests are refused (lists, update check, webhooks, `.torrent` URLs)

*Cause:* the kill switch is armed and `[daemon] egress` (`auto`) has no way to borrow: no tunnel (WireGuard), no proxy (SOCKS5), or nothing set in Direct with `kill_switch = true` (`kill switch on in direct mode: set [daemon] egress …`); an `engine:<id>` that is blocked is refused too. *Fix:* give race a tunnel or proxy, or set **External requests of the daemon** to `proxy`, `direct` or `engine:<id>`. *See:* *The daemon's own requests* on [[VPN and Egress|VPN-and-Egress]].

### **WireGuard, managed by Hydranos** is greyed out or answers 409

*Cause:* the card names what is missing: Linux, the `NET_ADMIN` capability, or the `ip` and `wg` commands. *Fix:* Docker: `cap_add: [NET_ADMIN]`, plus `HYDRANOS_CAP_NET_ADMIN=1` with `PUID`/`PGID`; bare metal: grant the capability to the unit; elsewhere, run the VPN system-wide. Tunnel up but no port (`wireguard: no port yet; the engine starts with its announces held`), no handshake, name leak: *Troubleshooting* on [[Managed WireGuard|Managed-WireGuard]].

### UDP trackers never answer

*Cause:* the engine's announces go through a SOCKS5 proxy (its own, or `TYPHON_ANNOUNCE_PROXY`): the tracker status says `UDP trackers do not go through a SOCKS5 proxy (no UDP ASSOCIATE): they will not be announced while this proxy is active`; or `enable_udp_trackers = false`, or the URL has no port. *See:* [[Trackers and Announces|Trackers-and-Announces]].

### A pinned engine does not listen

*Cause:* its interface did not exist at start (log: `refusing to listen on the default route`); **+ Add an engine** refuses a down interface with `no interface named <name> is up`. *Fix:* bring the interface up before Hydranos, restart. *See:* [[VPN and Egress|VPN-and-Egress]].

### A live port change answers 409 or 503

*Cause:* 409: the port is another engine's or cannot be bound (the old one is kept), or the engine follows gluetun or its WireGuard tunnel; 503: the engine is off the network. `persisted: false`: moved, but `default.toml` not written. *See:* *Changing the port without a restart* on [[Networking|Networking-Modes]].

## Trackers

### Torrents show **Dead on the tracker**

*Cause:* the tracker does not know the torrent (deleted, replaced), or not yet: right after an upload a race-role engine retries every 5 s for `registration_retry_minutes` (6 by default). *Fix:* if it persists, remove or replace the torrent. *See:* [[Trackers and Announces|Trackers-and-Announces]].

**Other error classes** (**Bad passkey**, **Rate-limited**, **Tracker unreachable**): see the troubleshooting table on [[Trackers and Announces|Trackers-and-Announces]].

### A tracker edit is gone

*Cause:* a copy made by **Duplicate to engine ›** (it starts from the stored `.torrent`'s trackers), or a move made under 4.4.0: see *After a move, tracker edits…* below.

## Moves and jobs

### Set location or **Change category + move files ›** answers 409

*Cause:* `shared` (another torrent, or this torrent's own copy in another engine, reads the same files), `destination_taken` (files already at the destination would be overwritten), `hardlinks` (a copy would break a hardlink; the UI asks first), `space`, `unsafe_path`, or a move already queued. *See:* *Checks before a move is queued* on [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### The Jobs tab **Cancel** answers that a running move cannot be interrupted

*Cause:* a running `move_data` job is never interrupted (409 `a running move cannot be interrupted safely; it will finish`); a queued job is dropped, a running `graduate` job stops after the current file and is rolled back. *Fix:* let it finish. *See:* [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### After a move, tracker edits and the uploaded/downloaded figures are gone

*Cause:* under 4.4.0, a `move_data` job (**Set location…**, a same-mode category move, workflow **move files to a folder**) re-added the torrent in seed mode from the stored `.torrent`: tracker edits, counters, caps and download order were lost, and an incomplete torrent was marked complete. Since 4.4.1 every move keeps them, but what a 4.4.0 move lost stays lost. A copy made by **Duplicate to engine ›** always starts with the `.torrent`'s trackers and its counters at 0. *Fix:* redo the edits; **Recheck** a torrent that was moved unfinished under 4.4.0. *See:* [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### A graduation failed with `ROLLBACK FAILED, re-add it by hand at <folder>: …`

*Cause:* a failed or cancelled graduation is rolled back; only a failed rollback leaves the torrent in no engine. (**Move to engine ›** never does: the target adopts first.) *Fix:* add the `.torrent` again at that folder, from **Download .torrent files (.zip)** or a backup. *See:* [[Jobs, Bulk Actions and Moving Data|Jobs-and-Moving-Data]].

### The race drain deleted torrents you still had to seed

*Cause:* the tracker's **Minimum seed** was wrong: `0` means "delete when needed". A tracker with nothing declared is protected (moved or left in place, never deleted). *Fix:* declare only the **Minimum seed** you mean, for every tracker you race on. *See:* [[Race Drain, Graduation and Seed Obligations|Race-Drain-and-Graduation]].

## Automation and nodes

### A new workflow never runs

*Cause:* the editor saves a **new** workflow switched off (saving an edit keeps its state). *Fix:* tick **Enabled** in the list after the first save; **Run now** runs a timer workflow once, enabled or not. *See:* [[Workflows]].

### A menu action on another node's row is skipped or fails with `<node>: …`

*Cause:* **Edit tags ›**, **Force download** / **Stop forcing** and **Share limits…** are not relayed to nodes (`{n} not on this node`); the other actions are relayed and a refusal comes back as `<node>: <the node's error>`. `no declared node holds <label>` means the row's node is no longer declared. *Fix:* **Open** the node from the Nodes tab and act in its own UI. *See:* [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]].

### The enrolment script stops with `a container named hydranos already exists and was not made by this script`

*Cause:* it replaces only a container it made (label `io.hydranos.enrolled=true`). *Fix:* `--container <another-name>`, or remove that container yourself. A name already declared is refused (409) without spending the token: rerun with `--name`. *See:* [[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]].

## Docker, Unraid and permissions

### Permission errors in the log, or downloads that write nothing

*Cause:* Hydranos runs as your user (`PUID`/`PGID`) but the folder belongs to someone else, often to root because Docker created it. The container fixes `/config` by itself, never `/data`. *Check:* `ls -ln` on the folders behind your save paths. *Fix:* give them to your user; on Unraid that is usually `99:100`. If the log says `hydranos: already running as uid <N>, ignoring PUID/PGID`, remove Docker's `--user`. *See:* *User and permissions* on [[Docker Install|Docker-Install]].

### New API key and setup screen after recreating the container

*Cause:* `/config` is not mounted, so everything was lost with the old container. *Fix:* mount a folder of the host at `/config`. *See:* [[Docker Install|Docker-Install]].

### `HYDRANOS_LOG_STDOUT=0` still turns the log file off

*Cause:* any value of `HYDRANOS_LOG_STDOUT`, `0` included, turns the file off and leaves only the console. *Fix:* remove the variable. *See:* [[Docker Install|Docker-Install]].

### On Unraid the store is slow, or Hydranos starts in rescue mode

*Cause:* `/config` on `/mnt/user/…` (FUSE, treated as a network filesystem). *Fix:* map `/config` to a pool path such as `/mnt/cache/appdata/hydranos`. *See:* *Unraid* on [[Docker Install|Docker-Install]].

## Windows

### `default.toml`, the log or the data are not next to the `.exe`

*Cause:* 4.3 started without `--config` used `\config\default.toml` on the current drive (`C:\config\`); with no `default.toml` beside `hydranos.exe`, 4.4 keeps using it. *Fix:* quit Hydranos, move `C:\config\`'s contents beside `hydranos.exe` and fix `data_dir`, or start with `--config`. *See:* *Where the config goes* on [[Install on Windows|Windows-Install]].

### The updater says `hydranos is still running after 60s -- stop it yourself, nothing was replaced`

*Cause:* Hydranos needed more than 60 s to stop, which happens with a large library, or it is older than 4.4 and cannot be stopped by the updater. *Fix:* use tray › **Quit Hydranos** if it is still running, wait until `hydranos.exe` leaves Task Manager, then update again. *See:* *Updating* on [[Install on Windows|Windows-Install]].

### Torrents recheck after Windows shut down

*Cause:* Windows only gives Hydranos a few seconds to save when the PC shuts down, when you sign out or when you close its console window (not tested on Windows). *Fix:* use tray › **Quit Hydranos** first, and wait until `hydranos.exe` leaves Task Manager. *See:* *Stopping cleanly* on [[Install on Windows|Windows-Install]].

### On Windows an engine stays off the network, or the daemon's requests fail with `[daemon] bind_interface … cannot be applied on this platform`

*Cause:* `bind_interface` is Linux-only: refused (400) by the Network tab and **+ Add an engine**; an engine whose file still sets it starts off the network. **Daemon interface** is accepted, then every daemon request that does not borrow an engine's route is refused, `[proxy]` included (known bug in 4.4). *Fix:* remove the key and restart; leave **Daemon interface** empty; run the VPN system-wide. *See:* *VPN on Windows* on [[Install on Windows|Windows-Install]].

## Operations

### `/` answers `hydra: the store could not be opened` instead of the web UI

*Cause:* rescue mode: Hydranos could not open its database, `hydra.db`. The log gives the reason (`the store could not be opened: <why> -- starting in rescue mode`). *Fix:* back up the config folder first. If `data_dir` is on a network drive, move it to a local disk. `curl http://127.0.0.1:8199/api/store/repair` tells you whether the built-in repair applies (`needed`). *See:* *Rescue mode* on [[Operating Hydranos|Operating-Hydranos]].

### A restart button in the UI and Hydranos never came back

*Cause:* the restart buttons stop Hydranos and count on Docker or systemd to start it again. Without a Docker restart policy (Unraid's Autostart is not one), or if you started it by hand on Linux, nothing does. *Fix:* start it by hand, then add `restart: unless-stopped` (`--restart=unless-stopped`). *See:* *Restart from the UI* on [[Operating Hydranos|Operating-Hydranos]].

### Rechecks or lost progress after every stop

*Cause:* Hydranos is killed before it has finished saving, so it restarts from its last regular save, up to five minutes old. *Check:* after a good stop, the log says `shutdown flush complete` with the time it took (`took_s`). `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved` means Hydranos ran out of its own time (120 s by default); no line at all means it was killed. *Fix:* raise `HYDRANOS_STOP_TIMEOUT` above `took_s`, and the limit of Docker (`stop_grace_period`, `docker stop -t`) or systemd (`TimeoutStopSec`) at least 10 s above that. *See:* [[Operating Hydranos|Operating-Hydranos]].

### The disk holding the config fills up

*Cause:* `bench.db`, which stores the statistics, grows without limit. The log does not: it stops at about 640 MiB. *Fix:* watch the size of `bench.db`; for a smaller log, lower its level with `RUST_LOG`. *See:* [[Monitoring and Logs|Monitoring-and-Logs]].

### `/health` says `degraded`

*Cause:* one engine has a problem and `problems` says which (send your API key to see it): its port is not open or its tunnel is down, the kill switch blocks it, or `start_paused` holds it. The other engines keep seeding. *See:* [[Monitoring and Logs|Monitoring-and-Logs]].

### The update badge never appears

*Cause:* the check is turned off (`update_check_disabled = true`), or Hydranos could not reach GitHub. After a successful check it waits 6 hours before looking again. *Fix:* look at the releases on `github.com/Kheopsian/Hydranos`. *See:* [[Operating Hydranos|Operating-Hydranos]].

## Memory and CPU

Measured references: [[Deployment Topologies|Deployment-Topologies]].

### Resident memory is high or does not drop after removing torrents

*Cause:* memory grows with the number of torrents and connected peers, and Hydranos keeps some freed memory for later. *Fix:* set `max_connections` for each engine (there is no limit without it). On Linux, `kill -USR2 <pid>` makes it give unused memory back. *See:* [[Monitoring and Logs|Monitoring-and-Logs]], [[Configuration: Engines|Configuration-Engines]].

### CPU or disk busy after a start

*Cause:* Hydranos is loading your torrents, contacting trackers and, after a stop that was cut short, rechecking files. *Fix:* let it settle, and stop it cleanly next time. *See:* [[Configuration: Environment and CLI|Configuration-Environment-and-CLI]].

### CPU high in steady state

*Check:* `store held long` warnings; `HYDRANOS_WORKER_THREADS` (default `min(cores, 32)`). The anomaly pass runs every 5 minutes on its own; polling `/api/health/anomalies` only reads its last result. *See:* [[Monitoring and Logs|Monitoring-and-Logs]].

## Reporting a bug

Open an issue on **`github.com/Kheopsian/Hydranos/issues`** (the Logs tab's **Report issue** link opens one). Include:

1. the version and how you run it (image tag, systemd, Windows);
2. what you did, expected and got;
3. the `hydranos.log` lines around the problem (UTC);
4. `default.toml` without secrets (`api_key`, `password_hash`, `[announce_passkeys]`, node keys, tracker URLs with a passkey);
5. for performance: the `jemalloc …` and `store held long` lines, torrents per engine.

Before you paste a log, look for passkeys: Hydranos hides tracker addresses on some lines only.
