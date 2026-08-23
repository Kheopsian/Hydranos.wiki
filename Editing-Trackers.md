**🇬🇧 English** · [🇫🇷 Français](Editing-Trackers-FR)

# Editing a torrent's trackers

A torrent's tracker list is not fixed. A private tracker changes its announce
host, a URL rots, you cross-seed the same data to a second tracker — all of it
means editing the list of a torrent that is already running.

Open a torrent's detail panel and use the **Trackers** section: add, remove or
rename, tier by tier.

## What the panel shows

Next to each tracker:

- **When it last answered** — only a *successful* announce moves this, so a
  tracker that has been failing for a day shows a day-old timestamp instead of
  looking healthy.
- **When the next announce is due.**

Those two are what make the list usable: a URL that looks right but never
answers is otherwise indistinguishable from one that works.

Tiers are shown as tiers. Earlier versions listed only the first URL of each
tier, which hid every fallback you had configured.

## What happens when you save

An edit touches two places that must not disagree: the **running engine**,
which decides what gets announced next cycle, and the **stored `.torrent`**,
which decides what comes back after a restart. Writing one without the other
gives an edit that works until the daemon restarts, or one that only appears
after it — both look like random breakage.

So every edit is: read the live list, transform it, hand the **whole list** to
the engine, and only if that succeeded rewrite the stored file. The engine is
the one that can refuse; the store cannot, so it goes second.

Applying the same list twice is a no-op, by construction.

### Your infohash does not change

Rewriting the stored `.torrent` copies every value through as raw bytes and
rebuilds only the announce keys. The info dictionary is never re-encoded, so
**editing trackers cannot change a torrent's infohash**. That invariant has a
test — and the test has a test proving it can fail.

### It survives a restart

The tracker list lives in the resume record and wins over what the `.torrent`
file parses to. Without that, an edit applied, saved correctly, and was silently
undone by the next restart.

## URLs are taken literally

Hydra trims whitespace and validates the URL, and that is all. Trackers are
compared as exact strings everywhere else — announce counters, per-tracker
passkeys, client spoofing, the Trackers tab — so silently rewriting a URL would
make the entry you see differ from the one we announce to, and from the key your
passkey is filed under.

Which means a trailing slash or a different case is a **different tracker** to
the announce counters and the Trackers tab. The per-tracker override tables are
keyed by host instead, matched exactly or on a dot boundary — so a path change
does not lose your passkey, but a host change does.

## API

| Endpoint | What it does |
|---|---|
| `GET /api/torrents/:info_hash/trackers` | The live list, in tiers |
| `POST /api/torrents/:info_hash/trackers` | Replace it |
| `GET /api/trackers` | Every tracker Hydra knows about, across the catalogue |

Add, remove and rename are read-modify-write above the replace: exactly one path
can change what gets announced.

## See also

- [[Configuration Reference|Configuration-Reference]] — per-tracker passkeys, client spoofing, announce IP modes
- [[Networking Modes|Networking-Modes]] — where announces leave from
