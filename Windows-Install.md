🇬🇧 [[English|Windows-Install]] · 🇫🇷 [[Français|Windows-Install-FR]]

# Install on Windows

*Applies to Hydranos 4.4.*

This page is for anyone running Hydranos on a Windows PC. It covers installing it in a folder of your choice, where its files go, how to stop and update it without losing progress, how to type the wiki's commands in PowerShell, and what works differently on Windows. The words used here are explained on [[Concepts and Glossary|Concepts]].

## Download

Releases are on [github.com/Kheopsian/Hydranos/releases](https://github.com/Kheopsian/Hydranos/releases). Windows has one build, 64-bit x86 (amd64):

- `hydranos-v4.14.0-windows-amd64.zip`
- `hydranos-v4.14.0-windows-amd64.zip.sha256`

Checking the download is optional but recommended. Open PowerShell in your Downloads folder (in Explorer: right-click an empty spot of the folder › **Open in Terminal**, or type `cd $HOME\Downloads` in PowerShell), then compare the hash with the first word of the `.sha256` file (case does not matter):

```powershell
(Get-FileHash .\hydranos-v4.14.0-windows-amd64.zip -Algorithm SHA256).Hash
Get-Content .\hydranos-v4.14.0-windows-amd64.zip.sha256
```

The zip holds one folder, `hydranos-v4.14.0-windows-amd64\`, with:

| File | What it is |
|---|---|
| `hydranos.exe` | The whole program: web UI, REST API, qBittorrent shim, MCP server and every engine, in one process. **This is the one you run.** |
| `hydranos-update.exe` | The updater. Keep it next to `hydranos.exe`: the tray's **Check for updates** looks for it there. |
| `default.toml.example` | The configuration template. Hydranos writes the same template itself on first start, so you can ignore this file (copied by hand, it keeps `data_dir = "/config"`, which Windows reads as `\config` on the current drive). |
| `README.md` | A copy of the package's Windows notes. |

Since 4.4 the zip no longer holds `hydranos-engine.exe`. An install updated from 4.3 still has that file: nothing uses it and you can delete it. There is no `--agent-only` mode; running several machines is done with nodes ([[Nodes and Multiple Machines|Nodes-and-Multiple-Machines]]).

Copy the contents of that folder into a folder you can write to without administrator rights, for example `C:\Hydranos` or `C:\Users\<you>\Hydranos`. **Not** under `C:\Program Files`: Hydranos writes its config, log and state next to the config file, and Program Files is read-only for normal programs.

**SmartScreen.** The release executables are not code-signed (the release build does no signing). The first time you start `hydranos.exe`, Windows may show "Windows protected your PC": click **More info** › **Run anyway**. The same can happen after an update replaces the files. Your antivirus may also ask; that is expected for an unsigned program downloaded from GitHub.

## Where the config goes

Most people never need a command-line option. `hydranos.exe` accepts `--config <path>`, `--console`, `--version` and `--help`, plus two commands, `reset-password` and `hash-password` (see [[Security and Access|Security-and-Access]]). A mistyped option does not stop Hydranos: it ignores it and starts.

**Without `--config`, the config is `default.toml` beside `hydranos.exe`.** Unzipped into `C:\Hydranos` and started by a double-click, every file lands in that folder:

| What | Where (`hydranos.exe` in `C:\Hydranos`, no `--config`; or `--config C:\Hydranos\default.toml`) |
|---|---|
| Config file | `C:\Hydranos\default.toml` (written on first start, with a new API key) |
| Log file | `C:\Hydranos\hydranos.log` (rotated at 128 MiB; the four previous files are kept as `hydranos.log.1` to `hydranos.log.4`) |
| Data dir (`data_dir`) | `C:\Hydranos\data`, stored in the file as `C:/Hydranos/data` |
| Store and telemetry | `C:\Hydranos\data\hydra.db`, `C:\Hydranos\data\bench.db` |
| Resume state per engine | `C:\Hydranos\race\`, `C:\Hydranos\hoard\` (each with `resume\` and `state.db`) |
| Your torrent data | wherever your category save paths point, e.g. `D:\Torrents\tv` |

What each file holds is on [[Architecture]].

**Coming from 4.3 started without `--config`.** 4.3 kept its files in `C:\config\` (or `\config\` on whichever drive you started it from). If there is no `default.toml` beside `hydranos.exe` and that old folder exists, Hydranos keeps using it, so nothing seems to vanish. To move to the new place: quit Hydranos, move the contents of `C:\config\` into `C:\Hydranos\`, change `data_dir` in `default.toml` from `"/config/data"` to `"C:/Hydranos/data"`, and start again. Or leave it where it is and start with `--config "C:\config\default.toml"`.

**To keep the config somewhere else**, pass `--config`. Create a shortcut: right-click `hydranos.exe` › **Create shortcut** (on Windows 11: **Show more options** first), open its **Properties**, and set **Target** to, for example:

```
"C:\Hydranos\hydranos.exe" --config "D:\HydranosData\default.toml"
```

Keep the quotes: they are required as soon as a folder name contains a space (`"C:\Users\Jean Dupont\Hydranos\hydranos.exe" --config "C:\Users\Jean Dupont\Hydranos\default.toml"`). Use that shortcut from now on. The log, `data` and the engine folders then follow the config file, not the `.exe`.

Two rules for this folder:

- **Keep it on a local disk.** Hydranos's database is less safe on a network drive (`\\server\share` or a mapped drive). If you move an existing install to one, Hydranos may start in rescue mode (see [[Operating Hydranos|Operating-Hydranos]]).
- **Paths inside `default.toml` need forward slashes or single quotes.** TOML treats `\` inside double quotes as an escape, so `data_dir = "C:\Hydranos\data"` fails to parse and Hydranos exits. Write `"C:/Hydranos/data"` or `'C:\Hydranos\data'`. This rule is for the TOML file only: in the web UI's fields (category **Save Path**, **Set location…**, watched folders) type normal Windows paths such as `D:\Media\Movies`. A workflow's **move files to a folder** action takes the same: a drive path (`D:\archive`) or a UNC path; `\archive`, without the drive, is refused (see [[Workflows]]).

### Editing default.toml

Two ways, pick one:

- **From the web UI (simplest):** Config › **Advanced settings (default.toml)**, change the value, click **Save settings**. Settings that need a restart are flagged when you save.
- **By hand:** quit Hydranos from the tray, open `C:\Hydranos\default.toml` in Notepad, edit, save, start Hydranos again. Hydranos reads the file only at start.

To restart, use a restart button of the web UI, or quit from the tray, wait until `hydranos.exe` is gone from Task Manager, and start it again. Both save your progress. If you run Hydranos as a service, see *Start with Windows* first.

## First start

Double-click `hydranos.exe` (or your shortcut). No window opens. A Hydranos icon appears next to the clock (it may be behind the hidden-icons arrow `^`), and the web UI answers on `http://127.0.0.1:8199`.

To see the log live:

- Start it from PowerShell or `cmd`: it attaches to that window and prints its log there.
- Or add `--console` to the shortcut's Target, and Hydranos opens a window of its own. **Quit from the tray, not with that window's X**: Windows only gives Hydranos a few seconds after you close the window, so the save may be cut short (see *Stopping cleanly*).

`--version`, `--help` and `hash-password` print nothing in the PowerShell or `cmd` window (read from the code, not tested on Windows). Send their output elsewhere to read it: `.\hydranos.exe --version | Out-String`, or `> out.txt`. `reset-password` cannot ask for the password on Windows either, so send it: `'YOUR_NEW_PASSWORD' | .\hydranos.exe reset-password`. Then check in Notepad that `[auth]` has a new `password_hash`, and start Hydranos.

If Hydranos does not seem to start, read `hydranos.log`, beside the config file. (It is not written if you set the environment variable `HYDRANOS_LOG_STDOUT`, to any value, even `0`.)

**Do this in order:**

1. **Create the admin account first.** Open `http://127.0.0.1:8199` on this PC and follow *First run* on [[Installation and First Run|Installation-and-First-Run]]. Until the account exists, anyone on your local network who has the setup code from `hydranos.log` can create it (see [[Security and Access|Security-and-Access]]). You do not need to answer the firewall prompt for this step: Windows Firewall does not filter connections from this PC to itself (Windows behaviour, not tested by the maintainer).
2. **Then answer the Windows Firewall prompt**, which appears in the first seconds. Tick **Private networks** only and click **Allow**. Do not click **Cancel**: Windows may then block `hydranos.exe`, and that block wins over any rule you add later (Windows behaviour, not tested by the maintainer; remove it in *Windows Defender Firewall with Advanced Security* › **Inbound Rules**).

Hydranos listens on port 8199 (TCP) for the web UI and APIs, and on 16171 (race) and 16172 (hoard), TCP and UDP, for peers; the full list is on [[Installation and First Run|Installation-and-First-Run]]. To create the rules yourself, open an elevated PowerShell (Start menu, type `PowerShell`, right-click › **Run as administrator**) and run, for the peer ports only:

```powershell
New-NetFirewallRule -DisplayName "Hydranos peers TCP" -Direction Inbound -Program "C:\Hydranos\hydranos.exe" -Protocol TCP -LocalPort 16171,16172 -Action Allow -Profile Private
New-NetFirewallRule -DisplayName "Hydranos peers UDP" -Direction Inbound -Program "C:\Hydranos\hydranos.exe" -Protocol UDP -LocalPort 16171,16172 -Action Allow -Profile Private
```

Add a rule for TCP 8199 only if you want the web UI from other machines on your network. If you only use it from this PC, also set `api_host = "127.0.0.1"` in `[daemon]` and restart; by default it listens on every interface (`api_host = "0.0.0.0"`). The tray icon opens `127.0.0.1` either way.

**Your router.** For peers outside your home to reach you, the listen ports must be forwarded on your router. Hydranos tries UPnP, which maps **TCP and UDP**; NAT-PMP to the router is not available on Windows (see *What does not work on Windows*). If your router has no UPnP, forward 16171 and 16172, TCP and UDP, to this PC on the router's admin page. See [[Networking: Ports, Port Forwarding and the Network Tab|Networking-Modes]].

## The tray icon

| Action | Result |
|---|---|
| Hover | `Hydranos 4.x.y` (the running version), the number of torrents, and `up … MB  down … MB`, refreshed every 2 s. The two figures are the summed lifetime upload/download counters of the torrents currently loaded, not this session's traffic. |
| Double-click | Opens `http://127.0.0.1:<api_port>` in your browser. |
| Right-click › **Open Hydranos** | The same. |
| Right-click › **Check for updates** | Opens a `cmd` window running `hydranos-update.exe --dir <folder of hydranos.exe>` (see *Updating*). |
| Right-click › **Quit Hydranos** | Stops Hydranos cleanly. |

## Stopping cleanly

A clean stop tells the trackers you are leaving and saves the progress of every torrent. These are the ways to stop Hydranos, and whether you can rely on them:

| Trigger | `<what>` in the log | Reliable? |
|---|---|---|
| tray › **Quit Hydranos** | `tray quit` (after `tray: quit chosen, stopping cleanly`) | Yes: the recommended way. |
| The updater's stop request (see *Updating*) | `tray quit` (after `stop requested by the updater`) | Yes. |
| The web UI's restart, `POST /api/restart`, `POST /api/settings/restart` | `restart request` | Yes; Hydranos then starts again by itself. |
| Ctrl+C in the console Hydranos runs in | `Ctrl+C` | Yes. |
| Ctrl+Break in that console | `Ctrl+Break` | Yes. |
| Closing that console window (its X) | `console closed` | Windows ends the process a few seconds after this event, so the save is a race: a partial save at best. |
| Signing out of Windows | `sign-out` | Not tested on Windows. These two events reach a program only through a console, and Microsoft documents that a program with a window (the tray is one) does not get them. Do not count on it. |
| Shutting down or restarting Windows | `system shutdown` | Same as sign-out. |

The tray icon disappears before the save is finished. It is done when `hydranos.exe` leaves Task Manager (or when `hydranos.log` says `shutdown flush complete`).

**End task** in Task Manager, `taskkill /F` and a crash end Hydranos **without** the save.

Without the save, you lose up to the last five minutes of progress, upload and download counters and seeding time. Only the torrents affected are rechecked at the next start, not your whole library. Details on [[Operating Hydranos|Operating-Hydranos]].

**If you turn the PC off every night**, click tray › **Quit Hydranos** first and wait until `hydranos.exe` is gone from Task Manager. Hydranos tries to save when Windows shuts down, but do not rely on it.

A stop takes about 130 s at most. The save itself stops after 120 s, which you can change with the environment variable `HYDRANOS_STOP_TIMEOUT` (`120`, `60s`, `2m` or `1m30s`). If it runs out of time, the log says `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved`.

## Start with Windows

**At sign-in (recommended for a desktop PC).** Press Win+R, type `shell:startup`, and put a shortcut to `hydranos.exe` (with your `--config`, if you use one) in the folder that opens. You get the tray icon and its clean **Quit Hydranos**.

**As a service (advanced, not tested by the maintainer).** A service wrapper such as NSSM (a separate download from its own website) can run `hydranos.exe`:

```
nssm install Hydranos "C:\Hydranos\hydranos.exe" "--config C:\Hydranos\default.toml"
nssm start Hydranos
```

Always pass `--config` with a full path. A service has no tray icon, so use the web UI. Stopping the service saves your progress only if the wrapper sends Ctrl+C or Ctrl+Break to Hydranos, and only if Hydranos has a console (`--console`); no wrapper has been checked. If losing up to five minutes of progress at each stop bothers you, use the Startup folder instead.

Under a service:

- **Restart through the service** (`nssm restart Hydranos`), not with the web UI's buttons. Those make Hydranos start a new copy by itself, and the service may start another: two copies on the same files (read from the code, not tested).
- **Stop the service before updating** (`nssm stop Hydranos`, run the updater, `nssm start Hydranos`). The updater can only stop a Hydranos running in your own Windows session, not a service (from Windows' rules, not tested).

## Environment variables on Windows

A shortcut cannot set an environment variable. Hydranos reads them only at start (examples: `RUST_LOG`, `HYDRANOS_LOG_STDOUT`, `TYPHON_ANNOUNCE_PROXY`; the full list is on [[Configuration: Environment Variables, CLI and Signals|Configuration-Environment-and-CLI]]).

- **For one start, from PowerShell:**
  ```powershell
  $env:RUST_LOG = "info"; & "C:\Hydranos\hydranos.exe" --config "C:\Hydranos\default.toml"
  ```
- **Permanently, for your account:** run `setx RUST_LOG info` in PowerShell, or use Start › type `environment` › **Edit environment variables for your account**. Programs already running keep the old values: quit Hydranos from the tray and start it again. If a Startup-folder start still does not see the value, sign out and back in.
- **To remove it:** delete it in the same **Edit environment variables for your account** window (`setx` cannot delete).

## Using the wiki's API examples in PowerShell

Most wiki pages show `curl` commands written for Linux, split over several lines with `\`. On Windows:

- Type **`curl.exe`**, not `curl`: in Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest`, which takes different options. `curl.exe` is included in Windows 10 and 11.
- Put the whole command **on one line** (drop the trailing `\`), or end each line with a backtick `` ` `` instead.
- Use `http://127.0.0.1:8199` and Windows paths.

Your API key is in Config › **Advanced settings (default.toml)** › **General** › `api_key`, or:

```powershell
Select-String -Path "C:\Hydranos\default.toml" -Pattern '^api_key'
```

A read-only call, with PowerShell's own command:

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8199/api/categories -Headers @{ "X-Api-Key" = "YOUR_API_KEY" }
```

Uploads (`-F` multipart forms) are easier with `curl.exe`: Windows PowerShell 5.1's `Invoke-RestMethod` has no `-Form` option.

### Example: seed a library already on D:\ without a full recheck

The rules (download, recheck or seed mode, and the exact folder layout) are on [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]]; read *Download, recheck, or seed mode* there first. In short: without seed mode, adding over existing data rechecks it (it reads every byte once). Seed mode, which starts seeding without reading the data, is asked with the Add tab's **Skip the hash check, the data is already on disk** box, or with `seed_mode=true` on the REST API, which is easier for a whole folder.

Windows form, for movies under `D:\Media\Movies`:

1. Create a category, e.g. `movies`, with **Mode** `hoard` and **Save Path** `D:\Media\Movies` (Categories tab).
2. Check the layout. A multi-file torrent named `Film (2020)` must find its files in `D:\Media\Movies\Film (2020)\`, under exactly that name. If your folder is named differently, the data is not found: rename the folder, or the torrent downloads again (with seed mode: it advertises data it does not have).
3. Add one `.torrent`:
   ```powershell
   curl.exe -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@C:\Torrents\Film (2020).torrent" -F "category=movies" -F "seed_mode=true" http://127.0.0.1:8199/api/torrents/upload
   ```
4. Or every `.torrent` in a folder:
   ```powershell
   Get-ChildItem "C:\Torrents\*.torrent" | ForEach-Object { curl.exe -s -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@$($_.FullName)" -F "category=movies" -F "seed_mode=true" http://127.0.0.1:8199/api/torrents/upload }
   ```

Only use `seed_mode=true` when you know the data is complete and in place; otherwise leave it out and let Hydranos recheck. Coming from qBittorrent, the import wizard does this for you: [[Migrating from qBittorrent|Migrating-from-qBittorrent]].

## Updating

**From the tray.** Click **Check for updates**. You can also run the updater yourself; always give it the Hydranos folder with `--dir`, or it looks in the wrong place and prints `installed: unknown`:

```
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos" --check
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos"
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos" --tag v4.14.0
```

`--check` only looks, `--tag <vX.Y.Z>` installs a given version, even an older one, and `--yes` skips the question. The updater reads `default.toml` so that its downloads take the same network route as Hydranos, VPN settings included (see [[VPN and Egress|VPN-and-Egress]]). If your config is not beside `hydranos.exe`, run the updater by hand with `--config <file>`: the tray does not pass it.

The updater shows the installed and available versions, downloads the new one and checks it. If the check fails, it installs nothing. It then asks `replace the binaries with <tag>? [y/N]` and replaces only the program files. Your settings, data and log are never touched.

Before replacing the files, the updater asks Hydranos to stop, with the same clean stop as tray › **Quit**, and waits up to 60 seconds. So:

1. Click **Check for updates** (or run the updater) and answer `y`.
2. Wait. Hydranos stops by itself, the updater replaces the binaries and prints `updated to <tag>. Start hydranos again.`
3. Start Hydranos again yourself: the updater does not (SmartScreen may ask again: **More info** › **Run anyway**).

> **Known bug in 4.4:** the updater cannot stop a Hydranos that is still on its startup screen. It ends with `still running after 60s` and replaces nothing. Found by reading the code, not reproduced. Wait for the startup screen to go before updating.

If it ends with `hydranos is still running after 60s -- stop it yourself, nothing was replaced`, nothing was changed. With a large library, Hydranos can need more than 60 s to save, and it is still stopping. Wait until `hydranos.exe` is gone from Task Manager and run the updater again.

**Updating from 4.3.x.** The old updater cannot stop Hydranos for you. Start the update, wait for the `[y/N]` question, click tray › **Quit Hydranos**, wait until `hydranos.exe` is gone from Task Manager, then answer `y`.

**Under a service**, stop the service before updating (see *Start with Windows*).

```mermaid
flowchart TD
    A["hydranos-update.exe<br/>tray Check for updates, or by hand"] --> R["Reads the route from --config<br/>(default: default.toml in --dir)"]
    R -- "file is not valid TOML" --> X0["Error, nothing replaced"]
    R -- "read, or no file" --> B["Prints installed and available tag"]
    B --> C{"--check given?"}
    C -- yes --> Z["Exit, nothing changed"]
    C -- no --> D{"Same tag installed<br/>and no --tag?"}
    D -- yes --> Z
    D -- no --> E["Download the release zip"]
    E --> F{"Matches its published .sha256?"}
    F -- "no, or no .sha256" --> X["Error, nothing replaced"]
    F -- yes --> G{"--yes given, or you answer y?"}
    G -- no --> Z2["Cancelled, nothing replaced"]
    G -- yes --> H{"hydranos.exe still running?"}
    H -- no --> J["Replace only the binaries<br/>already in the folder"]
    H -- yes --> K{"Stop event Local HydranosStop<br/>exists? (4.4 or later, torrents loaded)"}
    K -- yes --> S["Signal it: Hydranos does<br/>the clean stop, as tray Quit"]
    K -- "no: older Hydranos, or 4.4 still loading" --> T["taskkill without /F,<br/>ignored (no window)"]
    S --> L{"Gone within 60 s?"}
    T --> L
    L -- no --> X2["still running after 60s,<br/>nothing replaced"]
    L -- yes --> J
    J --> M["Start Hydranos again yourself"]
```

**By hand.** Quit from the tray, download and check the new zip, copy the files from its folder over the old ones in `C:\Hydranos`, start again. Your config and data stay where they are.

The **update** badge in the web UI header only tells you that a newer release exists; see [[Operating Hydranos|Operating-Hydranos]].

## VPN on Windows

The setup to use on Windows is a **system-wide VPN client** (your provider's app, or the official WireGuard/OpenVPN client) that makes the tunnel the default route for the whole PC. Hydranos then follows it like any other program. Turn on the client's kill switch if it has one: Hydranos's own kill switch cannot see a system-wide VPN (see below).

On the Network tab (Config › **Advanced settings (default.toml)** › **Network**), the five modes behave like this on Windows:

| Card | On Windows |
|---|---|
| **Direct** | The one to use with a system-wide VPN. There are no interface fields: **Interface per engine** shows `Pinning an engine to an interface is Linux-only: on this platform its peer connections would leave by the default route. Run your VPN client system-wide instead.` |
| **WireGuard, managed by Hydranos** | Greyed out and not selectable, with `Managed WireGuard needs Linux. On this system, bring the tunnel up yourself and pick its interface in Direct mode.` The API refuses it with 409. The second half of that message does not apply on Windows (there is no interface to pick): run the WireGuard client system-wide instead. See [Managed WireGuard](Managed-WireGuard). |
| **Gluetun** | Not refused, but do not pick it. It is meant for Hydranos running inside gluetun's network (Docker on Linux). A native `hydranos.exe` still leaves by the default route, while the kill switch reports every engine as covered (`inside gluetun's network: gluetun's firewall is the kill switch`). |
| **SOCKS5 proxy**, **SOCKS5 + PROXY-v2 relay** | Nothing in them depends on the platform (not tested by the maintainer on Windows). |

- **You cannot tie an engine to an interface on Windows** (`bind_interface`): that is Linux-only, and the web UI refuses it. If your `default.toml` still has this key in an engine's section, that engine stays **off the network** and the log says `… -- this engine will not announce, accept or dial any peer until the key is removed`. Remove the key and restart.
- **Leave Daemon interface empty.** The Network tab accepts a value, but on Windows Hydranos then refuses its own requests that go out directly or through `[proxy]` (tracker and IP filter lists, update check, webhooks, `.torrent` URLs) with `[daemon] bind_interface "…" cannot be applied on this platform; set a proxy instead (the request is refused rather than sent by the default route)`. Despite what the message says, setting a proxy is not enough: empty the field too. See [[VPN and Egress|VPN-and-Egress]].
- **The kill switch and a system-wide VPN.** Hydranos cannot see your VPN app, so rely on that app's own kill switch. Leave Hydranos's kill switch off, as **Direct** mode does. If you turn it on, or use a SOCKS5 mode, it blocks every engine without a proxy of its own unless you add `allow_direct = true` to that engine's section.
- **Forwarded port.** If your provider gives you a forwarded port, put it in `listen_port` under `[hoard]` (or `[race]`), and add `auto_port_forward = false` at the top of `default.toml` (before `[daemon]`); then restart.
- **Check.** With the VPN on, the header's **Exit IP** should show the VPN's address. Your tracker's profile page, which lists the address you announced from, is the definitive check.

What each part of Hydranos sends where, and why a system-wide tunnel is the safe setup, is on [[VPN and Egress|VPN-and-Egress]].

## What does not work on Windows

- **Interface pinning** (`bind_interface`): refused, and an engine that still has it in its file stays off the network. See *VPN on Windows* above.
- **Managed WireGuard**: Linux only; the card is greyed out. See *VPN on Windows* above.
- **`[daemon] bind_interface`**: accepted by the Network tab, then every daemon request that does not borrow an engine's route is refused. Leave **Daemon interface** empty.
- **NAT-PMP.** Automatic port forwarding (`auto_port_forward`, on by default) cannot find the gateway on Windows (`NAT-PMP: no default gateway`), so only UPnP (TCP and UDP) is tried. Behind a VPN that offers port forwarding through NAT-PMP, set the port by hand.
- **TRIM after drain.** Refused with `TRIM is not available on this system`, and the option is turned off for that volume until you turn it on again or restart. Windows already trims SSDs itself as files are deleted (Windows behaviour, not something Hydranos does). See [[Race, Drain and Graduation|Race-Drain-and-Graduation]].
- **IP filter list files.** A block-list source must be an `http(s)://` URL or a path starting with `/`; `C:\…` is refused. Use a URL.
- **Memory diagnostics.** The jemalloc allocator and its heap dumps are Linux-only; Windows uses the system allocator. No difference in normal use. System figures read from `/proc` on Linux (iowait, ZFS ARC, open-file count) are not measured on Windows.

Everything else (categories, race and hoard, the qBittorrent shim, workflows, nodes) behaves as on Linux. Problems specific to a platform are listed on [[Troubleshooting]].

## Next step

Now do *First run* on [[Installation and First Run|Installation-and-First-Run]]: create the admin account, find your API key, create a category and add your first torrent.
