**🇬🇧 English** · [🇫🇷 Français](Categories-and-Routing-FR)

# Categories & Routing

A **category** in Hydra is a label with two consequences: it decides *which
engine* hosts a new torrent (through its **mode**) and *where on disk* the
torrent is saved (through its **save path**).

## What a category holds

- **mode**, `race` or `hoard`: the engine a new torrent in this category is
  added to.
- **save path**: the folder its torrents are saved in. Required.
- **graduate to** (race categories only): the hoard category a torrent moves
  to when it has to leave the race disk but still owes its tracker seeding
  time.
- **transit** (hoard categories only): a torrent that lands here is deleted
  once its tracker's seed obligation is paid. Leave it off for a library.

Categories are edited from the **Categories** tab in the UI, or via the API
(`/api/categories`).

> **Not applied in 4.x: placement, strategy, per-agent save path, free-space
> reserve.** These 3.x multi-agent routing fields (`placement`, `strategy` such
> as `all` or `least_torrents`, `agents`, `min_free_bytes`) are still accepted
> by the API and kept in the stored category, but **nothing reads them**: a
> category routes on its mode alone. Older 4.x releases still showed them in the
> category form; setting them changed nothing.

## How routing works

For every add, native, UI or qBit shim alike:

- **Engine**: an explicit engine given with the add wins. Otherwise the
  category's mode picks the `race` or `hoard` engine. An **unknown category
  goes to race**, which is what 3.x did and what `*arr` / autobrr setups expect.
- **Save path**: an explicit save path given with the add wins. Otherwise the
  category's save path. With neither, the add is **refused**: Hydra does not
  guess a folder you would then have to hunt for.
- **qBit shim** (`/api/v2/torrents/add`): the `category` field drives the same
  routing, so autobrr / `*arr` just set a category and Hydra places it.

To put a torrent on a specific engine, name the engine when adding, or use
**Move to engine** from the right-click menu afterwards.

Changing a category's save path affects **new** torrents only; existing
torrents are not moved automatically.

See [[Deployment Topologies|Deployment-Topologies]] for how engines/agents are
wired, and [[Adding Torrents and Existing Data|Adding-Torrents-and-Existing-Data]]
for how data-on-disk interacts with the save path.
