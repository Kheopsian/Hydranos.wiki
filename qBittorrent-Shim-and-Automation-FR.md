[🇬🇧 English](qBittorrent-Shim-and-Automation) · **🇫🇷 Français**

# Shim qBittorrent & automatisation

Hydra expose une **API compatible qBittorrent v4 WebUI** sous `/api/v2/*` pour que
la stack d'automatisation habituelle lui parle sans changement : **autobrr**,
**Sonarr / Radarr / Lidarr**, **cross-seed**, etc.

## Pointer les outils sur Hydra

Configure le download client « qBittorrent » de l'outil avec :

- **Host / port** → ton host Hydra, port `8199`.
- **Catégorie** → choisit le moteur (par son mode) et le chemin de sauvegarde
  ([[Catégories & routage|Categories-and-Routing-FR]]).

> **Le shim ne vérifie pas la clé API native.** `/api/v2/*` utilise le login
> cookie de qBittorrent (qui réussit toujours) ; le garde `X-Api-Key` n'est que
> sur le `/api/*` natif. N'expose pas `8199` sur Internet sans protection.

## Opérations supportées

Add, list (`torrents/info`), properties, files, trackers, pause/resume, delete,
categories, et **recheck**. Deux comportements à l'ajout à connaître :

- **`skip_checking=true`** → seede des données déjà sur disque sans re-hash
  (trust-rapide). Le chemin cross-seed / hardlink.
- **`POST /api/v2/torrents/addTrackers`** / **`removeTrackers`** → modifier les
  trackers d'un torrent, ce dont cross-seed se sert pour greffer un second
  tracker sur des données que tu as déjà. C'est la même liste que montre le
  [[panneau Trackers|Editing-Trackers-FR]].
- **`POST /api/v2/torrents/reannounce`** → forcer une annonce tout de suite, au
  lieu d'attendre la prochaine.
- **`POST /api/v2/torrents/recheck`** (avec `hashes=<infohash>`) → force un
  hash-check des données sur disque. Hoard uniquement ; `hashes=all` est ignoré
  volontairement (pas de tempête de recheck de masse). Voir
  [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].

## Stop / start, et les états renvoyés

qBittorrent 5 a renommé pause/resume en **stop/start**, et Hydra suit :
`POST /api/v2/torrents/stop` et `/torrents/start`. Les anciens verbes `pause` et
`resume` fonctionnent toujours, donc les outils écrits avant la 5.x n'ont rien à
changer.

Un torrent à l'arrêt revient sous l'une de deux formes, et la différence compte
pour ton automatisation :

| état | signification |
|---|---|
| `stoppedUP` / `stoppedDL` | **tu** l'as arrêté, ça survit aux redémarrages, et rien d'automatique ne le relancera |
| `queuedUP` / `queuedDL` | un ordonnanceur Hydra le retient, normal, temporaire, il repart tout seul |

Sonarr traite les deux très différemment : `stopped` se lit comme un arrêt
délibéré, `queued` comme « il attend son tour, tout va bien ». Rapporter une
retenue d'ordonnanceur en stopped lui ferait croire à une intervention humaine.

Les filtres `paused` et `stopped` désignent le même ensemble, les deux
orthographes marchent : `torrents/info?filter=stopped` et `?filter=paused`
renvoient les torrents que tu as arrêtés.

L'arrêt envoie aussi une annonce `event=stopped`, donc le tracker cesse
immédiatement de te compter comme peer actif, au lieu d'attendre l'expiration de
ton entrée.

## cross-seed

cross-seed injecte les matches via l'API qBit avec `skip_checking=true` et un
save-path explicite pointant sur tes données existantes. C'est le chemin
trust-rapide voulu, Hydra seede immédiatement les données linkées. Si tu préfères
les faire vérifier, retire `skip_checking` et laisse le recheck tourner.

## autobrr

autobrr pousse les nouvelles releases filtrées au client qBit avec une catégorie ;
Hydra les route selon cette catégorie. Rien de spécifique à Hydra à configurer
au-delà du setup des catégories.
