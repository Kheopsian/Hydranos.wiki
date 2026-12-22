🇬🇧 [[English|Adding-Torrents-and-Existing-Data]] · 🇫🇷 [[Français|Adding-Torrents-and-Existing-Data-FR]]

# Ajouter des torrents et des données existantes

*S'applique à Hydranos 4.4.*

Cette page couvre toutes les façons de mettre un torrent dans Hydranos : à la main, depuis Sonarr, Radarr ou autobrr, par une règle RSS, un dossier surveillé, un script ou un client IA. Elle explique aussi comment seeder des fichiers que vous avez déjà sans les retélécharger, comment changer l'ordre de téléchargement, et pourquoi un ajout peut être refusé. Les mots employés ici sont expliqués sur [[Concepts & glossaire|Concepts-FR]].

## Le pipeline d'ajout

Les mêmes règles s'appliquent quelle que soit la façon d'ajouter un torrent. Un magnet demande une étape de plus : Hydranos doit d'abord récupérer les détails du torrent auprès d'autres pairs, en arrière-plan. Le schéma montre tout le parcours ; la liste qui suit est ce dont la plupart des gens ont besoin.

```mermaid
flowchart LR
    UI["Onglet d'ajout : envoi ou chemin serveur"] --> SF
    REST["REST : POST /api/torrents/upload, POST /api/torrents (chemin ou URL)"] --> SF
    QB["Shim qBit : POST /api/v2/torrents/add"] --> SF
    RSS["Règle RSS ou Téléchargement de l'onglet RSS"] --> SF
    SF["Option sous-dossier : un torrent mono-fichier<br/>reçoit un dossier à son nom"] --> P
    MCP["Outil MCP add_torrent"] --> P
    WF["Dossier surveillé : fichier .torrent"] --> P
    NF["Rapatriement depuis un nœud : bring it here"] --> P
    IMP["Assistant d'import"] --> P
    MIN["Magnet depuis l'onglet d'ajout, REST, shim, RSS, MCP ou un fichier .magnet"] --> MQ{"Lien valide, chemin de sauvegarde connu,<br/>absent du moteur cible ?"}
    MQ -- non --> MR["Refusé immédiatement"]
    MQ -- oui --> MS["Enregistré, résolu en arrière-plan (BEP 9)"]
    MS -- "métadonnées arrivées, option sous-dossier du shim appliquée" --> P
    P["Analyse du .torrent"] --> PL["Placement : moteur explicite, sinon mode,<br/>sinon mode de la catégorie, sinon race"]
    PL --> SP{"Chemin de sauvegarde : explicite, sinon celui de la catégorie"}
    SP -- aucun --> R1["Refusé : no save path"]
    SP -- trouvé --> EN{"Le moteur existe ?"}
    EN -- non --> R0["Refusé : no engine"]
    EN -- oui --> RA{"Moteur de rôle race, add_block_enabled<br/>et espace projeté insuffisant ?"}
    RA -- oui --> R2["Refusé : race disk full"]
    RA -- non --> PC{"Revendication de chemin : un autre torrent<br/>nomme ces fichiers avec d'autres octets ?"}
    PC -- "oui, refuse" --> R3["Refusé : écraserait"]
    PC -- "oui, isolate" --> ISO["Dossier propre NAME [hash8], retenu en pause,<br/>mode seed abandonné"]
    PC -- "non, legacy, ou mode seed<br/>avec toutes les tailles identiques" --> ST["Ligne du store et clé de contenu écrites"]
    ISO --> ST
    ST --> DD{"[dedup] enabled ?"}
    DD -- oui --> DL["Tenter un hardlink du contenu identique déjà détenu"]
    DD -- non --> EA
    DL --> EA{"Hash déjà dans ce moteur ?"}
    EA -- oui --> AA["Refusé : already added"]
    EA -- non --> HOLD{"Retenu par la revendication de chemin ?"}
    HOLD -- oui --> PR["Preuve de revendication en arrière-plan,<br/>voir Fichiers qu'un autre torrent détient déjà"]
    HOLD -- non --> SM{"Mode seed ?"}
    SM -- oui --> SEED["Seed, sans vérification des hashs"]
    SM -- non --> DOD{"Un fichier présent au chemin de sauvegarde ?"}
    DOD -- oui --> RC["Revérification : seed, ou téléchargement des pièces manquantes"]
    DOD -- non --> DLD["Téléchargement"]
    PR --> WK
    SEED --> WK["Les workflows 'quand un torrent est ajouté' se déclenchent<br/>(pas pour l'assistant d'import)"]
    RC --> WK
    DLD --> WK
```

Ce que le diagramme signifie en pratique :

- **La catégorie décide du moteur et du dossier** (règle complète sur [[Catégories & routage|Categories-and-Routing-FR]]). Vous pouvez passer outre avec un mode ou, par l'API, un nom de moteur. Un torrent sans catégorie, ou avec une catégorie inconnue, va dans `race` et n'a pas de chemin de sauvegarde : il est donc refusé, sauf si vous en donnez un.
- **Il n'y a pas de chemin de sauvegarde par défaut.** Une exception : un outil qui passe par l'API qBittorrent peut définir un dossier par défaut (`setPreferences` `save_path`), utilisé quand un ajout ne donne pas de chemin de sauvegarde et que sa catégorie n'en a pas.
- **Hydranos n'écrase pas les fichiers d'un autre torrent**, sauf si vous demandez l'ancien comportement (`legacy`). Voir [Fichiers qu'un autre torrent détient déjà](#fichiers-quun-autre-torrent-détient-déjà).
- **Le même torrent peut être dans deux moteurs.** « Déjà ajouté » ne regarde que le moteur où va le torrent. L'assistant d'import et **bring it here** vérifient tous les moteurs.
- **Les workflows « quand un torrent est ajouté » (when a torrent is added)** se déclenchent pour tous les chemins sauf l'assistant d'import (voir [[Workflows|Workflows-FR]]) ; ajouts RSS compris.

## Façons d'ajouter

| Chemin | Fichiers | Magnets | URL `.torrent` | Catégorie | Chemin de sauvegarde | Tags | Démarrer arrêté | Mode seed | Moteur |
|---|---|---|---|---|---|---|---|---|---|
| Onglet **+ Ajouter un torrent**, envoi | oui, plusieurs (une requête chacun) | — | — | oui | oui | — | oui | oui | **Mode** (Race / Hoard) |
| Onglet **+ Ajouter un torrent**, **Chemin du fichier torrent** | un fichier sur le disque du démon | — | — | oui | oui | — | oui | oui | **Mode** |
| Onglet **+ Ajouter un torrent**, **Lien magnet** | — | oui | — | oui | oui | — | oui | oui | **Mode** |
| `POST /api/torrents/upload` (multipart) | un par requête | — | — | `category` | `savepath` ou `save_path` | `tags` | `paused` ou `stopped` | `skip_checking`, `seed_mode` ou `skip_recheck` | `engine` ou `mode` (inconnu → 400) |
| `POST /api/torrents` (JSON) | `torrent_path` (disque du démon) | `magnet_uri` | `torrent_url` | `category` | `save_path` | `tags` | `stopped` ou `paused` (bool) | `seed_mode` ou `skip_recheck` (bool) | `engine` ou `mode` (inconnu → 400) |
| Shim qBit `POST /api/v2/torrents/add` | `torrents`, `file` ou `fileselect`, plusieurs | `urls` | `urls` | `category` | `savepath` | `tags` | `paused` ou `stopped` | `skip_checking` | — |
| Outil MCP `add_torrent` | `torrent_path` | `magnet` | `torrent_url` | **obligatoire**, doit exister | `save_path` | `tags` (tableau) | `paused` | jamais | `engine` |
| Dossier surveillé | `.torrent` | `.magnet` | — | celle du dossier (obligatoire) | celui de la catégorie | — | **Ajouter arrêté** (*Add stopped*) | jamais | API seulement |

Tous ces appels demandent la clé API (en-tête `X-Api-Key`) ou une session connectée, ce qu'utilisent Sonarr et Radarr (voir [[Sécurité & accès|Security-and-Access-FR]]). Dans un formulaire, les booléens sont `true` ou `1` ; en JSON, utilisez de vrais booléens. Un envoi prend un seul `.torrent` : si vous en envoyez plusieurs, seul le dernier est ajouté. Si vous envoyez à la fois `mode` et `engine`, `engine` l'emporte. Les torrents venus du RSS suivent les mêmes règles et ne sont jamais ajoutés en mode seed (voir [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]]). Chaque route et chaque champ sont sur [[API REST|REST-API-FR]], et le point d'accès MCP sur [[Serveur MCP|MCP-Server-FR]].

Deux autres chemins réutilisent le pipeline : **bring it here** sur le torrent d'un nœud déclaré ([[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]]) et l'assistant d'import ([[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]]).

Exemples, avec une instance sur le port 8199 :

```bash
# Envoyer un .torrent dans la catégorie "tv", en faisant confiance aux données déjà sur disque
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "torrent=@release.torrent" -F "category=tv" -F "seed_mode=true" \
  http://localhost:8199/api/torrents/upload

# Envoyer vers un moteur supplémentaire, avec un chemin de sauvegarde explicite, arrêté
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "torrent=@release.torrent" -F "engine=vpn1" \
  -F "save_path=/data/vpn1" -F "stopped=true" \
  http://localhost:8199/api/torrents/upload

# Ajouter un magnet (répond 202 {"info_hash":...,"status":"resolving"})
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"magnet_uri":"magnet:?xt=urn:btih:0123456789abcdef0123456789abcdef01234567&tr=https%3A%2F%2Ftracker.example.org%2Fannounce","category":"tv"}' \
  http://localhost:8199/api/torrents

# Ajouter depuis l'URL .torrent d'un tracker dans le moteur hoard, arrêté
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"torrent_url":"https://tracker.example.org/download/123.torrent","mode":"hoard","category":"movies","stopped":true}' \
  http://localhost:8199/api/torrents
```

Sous Windows, dans PowerShell, appelez `curl.exe` (`curl` tout court est un alias de `Invoke-WebRequest` dans Windows PowerShell 5.1) et gardez la commande sur une seule ligne ; les chemins Windows fonctionnent après `@` :

```powershell
curl.exe -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@D:\Torrents\Film (2020).torrent" -F "category=movies" -F "seed_mode=true" http://localhost:8199/api/torrents/upload
```

Réponses :

- **Route d'envoi** : 200 `{"info_hash","name","engine","mode"}` (`engine` est le moteur où le torrent est allé, `mode` son rôle) ; 409 `{"error"}` quand ce moteur le détient déjà ; 400 `{"error"}` pour tout autre refus.
- **Route JSON** : 200 `{"info_hash","name","engine","mode"}` pour un fichier ou une URL, 202 `{"info_hash","status":"resolving"}` pour un magnet. Un refus porte `{"error","targets":[{"agent":"local","error"}]}` : 409 quand le moteur le détient déjà et pour les autres refus (disque race plein, `path_collision = "refuse"`), 404 quand `torrent_path` n'existe pas, 400 pour les mauvaises requêtes listées dans [Quand un ajout est refusé](#quand-un-ajout-est-refusé) (y compris un hash de magnet mal formé, absent ou uniquement v2), 500 seulement pour une panne du store.
- **Shim** : `Ok.` ou `Fails.` comme qBittorrent ; voir [[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]].

Vous pouvez aussi donner l'adresse web d'un `.torrent`. Hydranos le télécharge lui-même, par sa propre route réseau (voir [[VPN & sortie réseau|VPN-and-Egress-FR]]). L'adresse doit commencer par `http://` ou `https://`, le fichier peut faire 15 MiB au plus, et Hydranos abandonne au bout de 30 s. Il n'envoie pas de cookies : une adresse qui ne fonctionne que si vous êtes connecté au tracker échouera donc. L'adresse est masquée dans le journal, car elle contient en général votre passkey.

## Téléchargement, revérification ou mode seed

Quand un torrent est ajouté, Hydranos décide quoi faire du chemin de sauvegarde :

| Situation | Ce qui se passe |
|---|---|
| Mode seed non demandé, aucun fichier du torrent présent | Téléchargement normal. |
| Mode seed non demandé, au moins un fichier présent | **Revérification** (recheck) en arrière-plan : chaque pièce est hachée ; le torrent finit en seed si toutes les pièces sont valides, ou ne télécharge que ce qui manque. |
| Mode seed demandé (`skip_checking` / `seed_mode` / `skip_recheck`, la case **Skip the hash check…** de l'onglet d'ajout) | Commence à seeder immédiatement. **Rien n'est vérifié** : ni l'existence des fichiers, ni leur taille. |
| Un autre torrent nomme certains de ces fichiers avec d'autres octets, ou des fichiers sur disque ont un hardlink ailleurs | Avec `path_collision = "isolate"` (par défaut) : déplacé dans son propre dossier, retenu en pause le temps de prouver les fichiers de même taille, puis revérifié. `refuse` : refusé. `legacy` : revérifié par-dessus. Mode seed sur des fichiers de même taille uniquement : fait confiance, ajouté tout de suite. Fichiers sur disque ayant un hardlink ailleurs et nommés par aucun torrent : retenu sur place jusqu'à preuve (pas en mode seed). Voir [Fichiers qu'un autre torrent détient déjà](#fichiers-quun-autre-torrent-détient-déjà). |

La revérification est le choix par défaut, sans risque. Si vous avez déjà toutes les données, Hydranos les lit une fois et ne télécharge rien. Un torrent ajouté **arrêté** est revérifié aussi et reste arrêté : vous voyez donc ce qui se trouve sur le disque avant qu'il n'aille en ligne.

N'utilisez le mode seed que si vous **savez** que les données sont complètes et au bon endroit, par exemple pour le cross-seed. Si vous vous trompez, le torrent propose des pièces qu'il n'a pas. En cas de doute, ajoutez sans mode seed, ou lancez plus tard **Vérifier à nouveau** (*Recheck*) depuis le menu du clic droit (affiché quand la sélection contient un torrent hoard), ou avec `POST /api/hoard/torrents/<hash>/verify`, qui fonctionne pour tous les moteurs. Si un autre torrent utilise les mêmes fichiers, voir [Fichiers qu'un autre torrent détient déjà](#fichiers-quun-autre-torrent-détient-déjà).

La disposition sur disque, qui doit correspondre exactement pour qu'une revérification ou le mode seed trouve les données :

- torrent multi-fichiers : `<save path>/<torrent name>/<files>`
- torrent mono-fichier : `<save path>/<file>`
- torrent mono-fichier avec l'option sous-dossier : `<save path>/<file name without its extension>/<file>`

**Les noms de dossiers et de fichiers doivent être exactement ceux du `.torrent`.** S'ils sont différents, par exemple après un renommage par Plex, Hydranos ne trouve pas les données. Sans mode seed, il retélécharge tout dans un nouveau dossier ; avec le mode seed, il propose des données qu'il n'a pas. Renommez le dossier au nom du torrent avant de l'ajouter.

L'option sous-dossier ne concerne que les torrents à un seul fichier. C'est **Put the payload in its own subfolder** sur l'onglet d'ajout, `create_subfolder` dans l'API REST, et `contentLayout` ou `root_folder` pour les outils qBittorrent ; `[daemon] create_torrent_folder` règle la valeur par défaut (`false`). Un torrent à plusieurs fichiers garde toujours son dossier, et `contentLayout=NoSubfolder` lui est refusé.

Exemple sous Windows : vous avez déjà `D:\Media\Movies\Film (2020)\Film.2020.mkv` et un torrent multi-fichiers nommé `Film (2020)` contenant `Film.2020.mkv`. Donnez à la catégorie le **Chemin d'enregistrement** (*Save Path*) `D:\Media\Movies` (le parent, pas le dossier du film) et ajoutez le `.torrent` avec la ligne PowerShell de *Façons d'ajouter* ci-dessus. Avec `seed_mode=true`, il seed immédiatement ; sans, Hydranos lit le fichier en entier une fois pour le vérifier (durée ≈ taille des données ÷ vitesse de lecture du disque), puis seed. Dans les champs de l'interface (chemin de sauvegarde, dossier surveillé, **Chemin du fichier torrent** (*Torrent File Path*)), tapez les chemins Windows avec des barres obliques inverses comme d'habitude ; le conseil sur les barres obliques de [[Windows|Windows-Install-FR]] concerne les chaînes à l'intérieur de `default.toml`.

> **Accepté mais ignoré en 4.4 :** l'option sous-dossier n'a aucun effet sur un magnet ajouté depuis l'onglet d'ajout ou `POST /api/torrents`, ni sur les dossiers surveillés, les ajouts MCP, les magnets RSS, les torrents rapatriés d'un nœud et l'assistant d'import. Envoyez plutôt le `.torrent`, ou ajoutez le magnet par l'API qBittorrent avec `contentLayout=Subfolder`.

Le mode seed fonctionne aussi pour un magnet : Hydranos l'applique une fois qu'il a les détails du torrent. Les magnets venus d'un dossier surveillé, de MCP ou du RSS ne sont jamais ajoutés en mode seed.

## Ordre de téléchargement

Un torrent télécharge toujours **tous** ses fichiers ; vous ne pouvez changer que l'**ordre**. Hydranos n'a volontairement pas de « ne pas télécharger », car un torrent incomplet ne pourra jamais être seedé en entier.

- **Priorités de fichiers** : **Normale** (*Normal*), **Haute** (*High*) ou **Maximale** (*Maximum*). Les fichiers de plus haute priorité se téléchargent d'abord.
- **Première/dernière pièce d'abord** (*First/last piece first*) : la première et la dernière pièce de **chaque fichier** passent avant tout le reste, au-dessus de toute priorité (comme dans qBittorrent).
- **Téléchargement séquentiel** (*Sequential download*) : les fichiers de même priorité se téléchargent à peu près du début à la fin, au lieu des pièces les plus rares d'abord.
- **Par défaut** : les pièces les plus rares d'abord.
- Un changement s'applique tout de suite, survit à un redémarrage et suit le torrent dans un autre moteur.

Où le régler :

| Où | Quoi |
|---|---|
| Panneau de détail › onglet **Contenu** (*Content*) | Colonne **Priorité** (*Priority*), un sélecteur par fichier (**Normale** / **Haute** / **Maximale**). La ligne de résumé ajoute `séquentiel` et `première/dernière pièce d'abord` quand ils sont réglés. Une ligne venant d'un autre nœud affiche les priorités en lecture seule. Un échec affiche *Priorité inchangée : …* (*Priority not changed: …*). |
| Menu contextuel, groupe **Torrent** | **Téléchargement séquentiel** et **Première/dernière pièce d'abord**, cochés quand tous les torrents sélectionnés l'ont activé (lu pour 50 torrents sélectionnés au plus ; une sélection plus grande, par filtre ou distante s'affiche décochée) ; un clic règle l'inverse sur toute la sélection. Il n'y a pas de priorité de fichier groupée. |
| `GET` / `POST /api/torrents/<hash>/download-order` | GET répond `{"info_hash","copies":[{"engine","sequential","first_last_piece","file_priorities","complete"}]}`. POST prend n'importe lesquels de `sequential`, `first_last_piece`, et `file_ids` (indices venant de `GET /api/torrents/<hash>/files`, champ `index`) accompagné de `priority`. S'applique à toutes les copies locales sauf si `?engine=` en nomme une. Priorité `0` → **409** (*Hydranos always downloads the whole torrent…*) ; tout autre corps invalide → 400 qui dit pourquoi ; hash inconnu → 404. |
| Action de sélection `download_order` | `{"sequential","first_last_piece"}` (au moins un) ; voir [API REST](REST-API-FR). |
| Shim qBit | `torrents/filePrio` (1, 6, 7 ; 0 → 409), `torrents/toggleSequentialDownload`, `torrents/toggleFirstLastPiecePrio` ; à l'ajout, `sequentialDownload` et `firstLastPiecePrio`, conservés avec un magnet jusqu'à l'arrivée de ses métadonnées. Voir [Shim qBittorrent & automatisation](qBittorrent-Shim-and-Automation-FR). |

```bash
# Lire le fichier 2 en premier, et récupérer tôt les extrémités de chaque fichier
curl -H "X-Api-Key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"file_ids":[2],"priority":7,"first_last_piece":true}' \
  http://localhost:8199/api/torrents/<hash>/download-order
```

> **Non implémenté en 4.4 :** vous ne pouvez pas choisir l'ordre de téléchargement au moment de l'ajout, sauf par l'API qBittorrent. Réglez-le juste après l'ajout, depuis le menu du clic droit ou avec `download-order`.

## L'onglet d'ajout

L'onglet intitulé **+ Ajouter un torrent** (*+ Add Torrent*) (titre **Ajouter un torrent** (*Add Torrent*)) comporte ces champs :

| Champ | Ce qu'il fait réellement |
|---|---|
| **Catégorie** (*Category*) (avec **+ Nouveau** (*+ New*)) | Envoyée avec l'ajout. En choisir une remplace **Chemin d'enregistrement** par le chemin de la catégorie (vide si elle n'en a pas) et bascule **Mode** sur le mode de la catégorie. La première entrée est `- none -`. |
| **Chemin du fichier torrent** (*Torrent File Path*) | Chemin d'un `.torrent` **sur la machine qui exécute Hydranos** (sous Docker : dans le conteneur), pas sur votre ordinateur. Sur une installation Windows, un chemin normal comme `D:\Torrents\release.torrent` fonctionne. |
| **Ou envoyer un .torrent** (*Or Upload .torrent*) | Un ou plusieurs fichiers depuis votre ordinateur, envoyés une requête chacun. Prioritaire sur les champs chemin et magnet. |
| **Prévisualiser le contenu avant d'ajouter** (*Preview contents before adding*) | Lit les fichiers sélectionnés dans votre navigateur et les affiche dans la colonne **Contenu** (*Contents*). Rien n'est envoyé. |
| **Lien magnet** (*Magnet link*) | Utilisé seulement si aucun fichier n'est sélectionné et que **Chemin du fichier torrent** est vide. |
| **Avancé : forcer le mode et le chemin** (*Advanced, override mode & save path*) › **Chemin d'enregistrement** (*Save Path*) | Envoyé comme chemin de sauvegarde ; remplace celui de la catégorie. Ce qu'affiche le champ est ce qui est envoyé. |
| **Mode** (**Race** / **Hoard**) | Envoyé avec chaque ajout (`mode`) ; choisit le moteur de ce rôle, en priorité celui nommé `race` ou `hoard`. Commence sur **Race** ; il suit la catégorie choisie, et l'emporte sur elle si vous le changez ensuite. |
| **Put the payload in its own subfolder** | `create_subfolder` : un torrent mono-fichier va dans `<save path>/<file name without extension>/`. Pré-cochée d'après `[daemon] create_torrent_folder` (lu par `GET /api/torrents/add-defaults` ; si cette lecture échoue, rien n'est envoyé et le réglage du démon s'applique). Non appliquée à un **Lien magnet**. |
| **Skip the hash check, the data is already on disk** | Mode seed, pour un envoi, un chemin ou un magnet. Décochée au départ. |
| **Add without starting** | Ajouté arrêté, pour un envoi, un chemin ou un magnet. Un ajout arrêté par-dessus des données existantes est quand même revérifié. |

La ligne de succès affiche `Added <name> → <mode>[ · <category>]`, avec le rôle du moteur où le torrent est allé. Une erreur est affichée telle que le serveur l'a envoyée.

L'onglet n'a pas de champ pour les tags ni pour un lien vers un `.torrent`. Un lien tapé dans **Chemin du fichier torrent** (*Torrent File Path*) est refusé avec `no such file` ; utilisez plutôt `torrent_url` sur `POST /api/torrents`. Avec `- none -` et un **Chemin d'enregistrement** vide, l'ajout est refusé.

> **Bug connu en 4.4 :** revenir à `- none -` dans **Catégorie** ne réinitialise pas le formulaire. **Chemin d'enregistrement** et **Mode** gardent les valeurs de la catégorie précédente et sont envoyés. Videz **Chemin d'enregistrement** et choisissez le mode à la main.

> **Bug connu en 4.4 :** deux textes d'aide sous les cases sont faux. **Put the payload in its own subfolder** dit qu'elle s'applique « on the hoard agent », mais elle s'applique à tout moteur. **Skip the hash check…** dit que l'ajout est refusé quand un fichier manque ou n'a pas la bonne taille, mais rien n'est vérifié.

## Magnets

Un magnet est accepté en quelques secondes. Hydranos travaille ensuite en arrière-plan :

1. **Vérifié immédiatement.** Il est refusé si le lien est invalide, s'il n'y a pas de chemin de sauvegarde, si le moteur que vous nommez n'existe pas, ou si ce moteur a déjà le torrent. (Par MCP, un moteur inconnu est ignoré et la catégorie décide.) Les magnets qui n'ont qu'un hash v2 (`urn:btmh:`) sont refusés avec *add the .torrent file instead*.
2. **Enregistré**, avec sa catégorie, son chemin de sauvegarde, ses tags et ses options : un redémarrage ne le perd pas.
3. **Détails récupérés** auprès d'autres pairs, trouvés par les trackers du magnet et le DHT. Si le moteur est hors du réseau et que le magnet a plus de 10 minutes, il échoue.
4. **Réessayé** au besoin : 4 tentatives en tout, avec des attentes de 1, 5 puis 15 minutes. Ensuite, le magnet est marqué `failed`, avec la raison.
5. **Ajouté** comme n'importe quel torrent, avec les options que vous avez choisies. Si l'ajout est refusé à ce moment-là, le magnet est aussitôt marqué `failed` ; si le moteur a reçu le même torrent entre-temps, le magnet disparaît simplement de la liste.

```mermaid
stateDiagram-v2
    state "Refusé immédiatement" as Refused
    state "resolving : récupération des métadonnées" as Fetching
    state "en attente de nouvelle tentative" as Waiting
    state "failed" as Failed
    state "Ajouté via le pipeline d'ajout" as Added
    state "Requête abandonnée, déjà dans le moteur" as Dropped
    [*] --> Refused: lien invalide, pas de chemin, déjà présent
    [*] --> Fetching: écrit dans le store, résolution lancée
    Fetching --> Added: métadonnées conformes à l'info hash, ajout accepté
    Fetching --> Dropped: l'ajout répond déjà ajouté
    Fetching --> Waiting: pas de métadonnées, ou non conformes
    Waiting --> Fetching: après 1, 5 puis 15 min
    Fetching --> Failed: 4e tentative échouée, NoSubfolder sur un torrent multi-fichiers, ou ajout refusé
    Fetching --> Failed: moteur hors réseau, requête de plus de 600 s
    Failed --> Fetching: Réessayer, tentatives remises à 0
    Failed --> [*]: Supprimer
    Waiting --> [*]: Supprimer
    Fetching --> [*]: Supprimer
    Added --> [*]
    Dropped --> [*]
    Refused --> [*]
```

Sur l'onglet d'ajout, la carte **Magnets** (masquée quand elle est vide) liste les requêtes en attente avec **Nom** (*Name*), **Engine** et **État** (*State*) (`fetching metadata...`, `waiting to retry (N min)`, `failed: …`), un bouton **Réessayer** (*Retry*) sur celles en échec et **Supprimer** (*Remove*). La même chose via l'API :

```bash
curl -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets
curl -X POST -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets/<hash>/retry
curl -X DELETE -H "X-Api-Key: YOUR_API_KEY" http://localhost:8199/api/magnets/<hash>
```

**Réessayer** (*Retry*) repart de la première tentative. La limite de 10 minutes de l'étape 3 compte toujours à partir de l'ajout du magnet.

## Dossiers surveillés

Onglet Config › **Dossiers surveillés** (*Watched folders*) : chaque ligne contient **Dossier** (*Folder*), **Catégorie** (*Category*), **Ajouter arrêté** (*Add stopped*), **Actif** (*On*) et **Statut** (*Status*) ; **+ Dossier** (*+ Folder*) ajoute une ligne et **Enregistrer** (*Save*) remplace toute la liste (`PUT /api/watch`).

- **La catégorie est obligatoire** et doit exister au moment de l'enregistrement ; elle décide du moteur et du chemin de sauvegarde. Le dossier doit être un chemin absolu vers un répertoire visible par le démon (Linux/macOS : commence par `/` ; Windows : `X:\…`, `C:/…` ou un partage UNC `\\server\share\watch`).
- **Analysé toutes les 10 secondes**, sans les sous-dossiers, à la recherche de fichiers se terminant par `.torrent` ou `.magnet`. Hydranos attend qu'un fichier ne change plus : comptez 10 à 20 s. Les fichiers de plus de 64 MiB sont refusés.
- Si un partage réseau ne répond plus, seule sa propre ligne affiche une erreur (`no answer from this folder for 60 s …`). Les autres dossiers continuent.
- Un fichier `.magnet` contient le lien sur sa première ligne non vide.
- **Résultat** : un fichier ajouté, ou déjà présent dans le moteur, est déplacé dans `<folder>/added/` (les conflits de nom reçoivent ` (2)`, ` (3)`…). Un fichier refusé est renommé `<name>.invalid`, avec à côté `<name>.invalid.txt` qui donne le motif. Rien n'est supprimé. Pour un `.magnet`, « ajouté » signifie que la requête a été acceptée ; la résolution suit comme dans *Magnets*.
- Jamais en mode seed : les données existantes sont toujours revérifiées. Pas de tags, pas d'option sous-dossier.
- **Statut** affiche `vus N · ajoutés N · refusés N` (*seen*, *added*, *refused*) et le dernier refus : *vus* est le nombre de fichiers `.torrent` et `.magnet` que la dernière analyse a trouvés dans le dossier. Un dossier pas encore analysé depuis le démarrage affiche `pas encore scanné` (*not scanned yet*). Ces compteurs sont gardés en mémoire et remis à zéro au redémarrage.
- L'API accepte aussi un `engine` par dossier. L'interface ne l'affiche pas, mais le conserve quand vous enregistrez la liste depuis l'onglet Config.

Sous Docker, le dossier est un chemin à l'intérieur du conteneur : montez-le. Sous Windows, tapez-le sous la forme `D:\Watch\movies` (ou `\\server\share\watch`) dans le champ **Dossier**.

**Un dossier sur un partage réseau, sous Docker.** Si l'hôte monte le partage après le démarrage du conteneur, le conteneur ne voit qu'un dossier vide : le statut affiche `vus 0` alors que vous y déposez des fichiers. Redémarrez le conteneur une fois le partage monté. Pour éviter le problème pour de bon, montez le dossier parent avec `rslave` (`- /mnt/remotes:/remotes:rslave`, puis utilisez le dossier `/remotes/share/watch`).

```mermaid
flowchart TD
    S["Toutes les 10 s : chaque dossier actif, premier niveau seulement"] --> F{"Nom se terminant par .torrent ou .magnet ?"}
    F -- non --> IGN["Ignoré"]
    F -- oui --> ST{"Même taille et même mtime<br/>qu'à l'analyse précédente ?"}
    ST -- non --> WAIT["Mémorisé, examiné à l'analyse suivante"]
    ST -- oui --> BIG{"Plus de 64 MiB ?"}
    BIG -- oui --> INV["Renommé NAME.invalid,<br/>motif dans NAME.invalid.txt"]
    BIG -- non --> K{"Un fichier .magnet ?"}
    K -- oui --> MAG["Requête magnet, première ligne non vide,<br/>catégorie du dossier"]
    K -- non --> ADD["Pipeline d'ajout, catégorie du dossier,<br/>jamais en mode seed"]
    MAG --> R{"Accepté, ou déjà ajouté ?"}
    ADD --> R
    R -- oui --> OK["Déplacé dans FOLDER/added/"]
    R -- non --> INV
```

## Données en double (dédup à l'ajout)

Si vous ajoutez un torrent dont vous **avez déjà** les fichiers sous un autre torrent (la même release sur un autre tracker, ou sous un autre nom), Hydranos crée un lien vers les fichiers existants au lieu de les retélécharger. Ce lien (un hardlink) ne prend pas de place en plus sur le disque.

- **Activé par défaut** : `[dedup] enabled = true` s'applique même quand la section est absente (le `default.toml` livré n'en a pas).
- Le contenu doit être exactement le même : mêmes hashs de pièces, mêmes tailles de fichiers. Hydranos ne lie pas une partie d'un torrent.
- Les deux dossiers doivent être sur **le même disque ou volume**. Hydranos n'écrase jamais un fichier de cette façon : si des fichiers sont déjà au chemin de sauvegarde, il les revérifie.
- Si un lien ne peut pas être créé, le torrent se télécharge normalement.

**Docker, Sonarr et Radarr.** Linux refuse un hardlink entre deux montages, même sur le même disque. Avec deux montages séparés (`/mnt/user/downloads:/data/downloads` et `/mnt/user/media:/data/media`), Hydranos retélécharge les fichiers au lieu de les lier. Montez le parent commun **une seule fois** (par exemple `/mnt/user/data:/data`) et placez dessous le chemin de sauvegarde de chaque catégorie. Donnez à Sonarr et Radarr le même montage au **même chemin dans le conteneur**, pour que leurs propres hardlinks fonctionnent et qu'ils puissent ouvrir les chemins qu'Hydranos leur donne (voir [[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]] et [[Docker|Docker-Install-FR]]).
- Hydranos lit quand même une fois les fichiers liés avant de seeder, bien que la carte dise qu'il « seed immédiatement ».

Onglet Config › **Duplicate data** › **On adding a torrent we already hold** : case **Link it instead of downloading**, bouton **Enregistrer et redémarrer** (*Save and restart*). Le réglage est écrit dans `default.toml` et appliqué immédiatement ; le bouton redémarre quand même Hydranos (voir [[Exploiter Hydranos|Operating-Hydranos-FR]] pour ce que fait un redémarrage depuis l'interface). La carte affiche aussi le nombre de groupes de contenu identique. API : `POST /api/dedup/config` `{"enabled": false}`, `GET /api/dedup/stats`. La clé est listée sur [[Config : démon, auth & global|Configuration-Global-FR]].

## Fichiers qu'un autre torrent détient déjà

Deux torrents différents peuvent vouloir le même nom de fichier : une release renvoyée sous le même nom, ou un REPACK qui a gardé l'ancien. Avant la 4.4, le second pouvait écraser le fichier du premier. Depuis la 4.4, Hydranos compare chaque nouveau torrent aux fichiers de tous les autres, dans tous les moteurs, avant d'écrire quoi que ce soit (le wiki appelle cela la **revendication de chemin**, *path claim*). Pour chaque fichier :

- personne d'autre ne nomme le chemin : rien à faire ;
- un autre torrent le nomme avec les mêmes pièces et la même liste de fichiers (cross-seed des mêmes octets) : partagé, comme toujours ;
- un autre torrent le nomme avec **une autre taille** : un conflit, le fichier ne peut pas être les deux ;
- un autre torrent le nomme avec **la même taille** : non prouvé, car même taille ne veut pas dire mêmes octets ; il est haché avant tout partage.

```mermaid
flowchart TD
    A["Ajout après l'admission race :<br/>les fichiers de ce torrent à son chemin de sauvegarde"] --> C{"Un autre torrent, dans un moteur quelconque, nomme un de ces chemins,<br/>pas avec les mêmes pièces et la même liste de fichiers ?"}
    C -- non --> F{"Fichiers présents sur disque, nommés par aucun torrent,<br/>avec un nombre de hardlinks supérieur à 1 ?"}
    F -- "non, ou mode seed" --> GO["Ajouté là où il l'a demandé"]
    F -- oui --> HP["Ajouté en pause là où il l'a demandé"]
    HP --> PV{"Chacun de ces fichiers est valide<br/>contre les pièces de ce torrent ?"}
    PV -- oui --> RS["Revérification ; démarré sauf si l'ajout le voulait arrêté ;<br/>ce qui manque se télécharge"]
    PV -- non --> ER["Reste en pause en erreur, rien d'écrit"]
    C -- oui --> SZ{"Mode seed, et chaque chemin partagé<br/>à la taille attendue par ce torrent ?"}
    SZ -- oui --> GO
    SZ -- non --> M{"[dedup] path_collision"}
    M -- legacy --> LG["Ajouté là où il l'a demandé : la revérification peut écraser,<br/>signalé comme partagé"]
    M -- refuse --> RF["Refusé : les écraserait"]
    M -- isolate --> IS["Ajouté en pause dans SAVE/TOP [hash8],<br/>mode seed abandonné"]
    IS --> PI["Fichiers de même taille hachés contre ses pièces,<br/>ceux qui sont valides liés en hardlink"]
    PI --> RS
```

`[dedup] path_collision` tranche le cas de conflit :

| Valeur | Ce qui se passe |
|---|---|
| `isolate` (par défaut) | Le torrent reçoit son propre dossier à côté de celui qu'il demandait : `<save path>/<first component of its name> [<first 8 hex digits of its info hash>]`, par exemple `/data/tv/Show.S01 [1a2b3c4d]`. Les fichiers de même taille dont le hash correspond à ses pièces y sont liés en hardlink, de sorte que seuls les fichiers réellement différents sont téléchargés. Le mode seed est abandonné (le nouveau dossier commence vide). Le torrent indique ce dossier comme son chemin de sauvegarde, aux clients du shim aussi. |
| `refuse` | L'ajout est refusé : `N file(s) of this torrent are already another torrent's with other bytes (path, path, path, ...); adding it there would overwrite them`. |
| `legacy` | Le comportement d'avant la 4.4 : chemin partagé, la revérification écrase ce qui diffère. Journalisé et signalé à chaque fois. |

La clé n'est pas dans le `default.toml` livré et la carte **Duplicate data** n'écrit que `enabled` : ajoutez `path_collision = "refuse"` (ou `"legacy"`) sous `[dedup]` à la main et redémarrez.

- Le **mode seed** sur les fichiers de même taille d'un autre torrent est cru sur parole, comme cross-seed en a besoin : le torrent est ajouté là où vous l'avez demandé. Si les tailles diffèrent, le réglage ci-dessus s'applique même en mode seed.
- **Votre bibliothèque est protégée aussi.** Si un fichier au chemin de sauvegarde a un hardlink ailleurs, en général parce que Sonarr ou Radarr l'a importé, Hydranos ajoute le torrent en pause et vérifie d'abord le fichier. S'il ne correspond pas, le torrent reste en pause avec `N file(s) on disk differ from this torrent and are hardlinked elsewhere; held paused rather than overwrite them`. Le mode seed saute cette vérification.
- Ces vérifications tournent en arrière-plan. Si Hydranos redémarre au milieu, le torrent reste en pause : lancez **Vérifier à nouveau** (*Recheck*), puis **Démarrer** (*Start*). Rien n'est écrasé.
- Si vous ajoutez deux torrents pour le même dossier au même moment, Hydranos les vérifie l'un après l'autre. Au bout de 30 s, il cesse d'attendre et note dans le journal `path claim: waited too long on another add, going ahead`.
- Sous Windows, les chemins sont comparés sans tenir compte de la casse.
- **Les revérifications sont protégées de la même façon**, quoi que dise `path_collision`. Si le fichier d'un autre torrent ne correspond pas, le torrent reste en pause avec le message ci-dessus.
- **Où le voir** : dans le journal, sur les lignes qui commencent par `path collision: …`, ou avec `GET /api/health/anomalies` (voir [[Supervision & journaux|Monitoring-and-Logs-FR]]). Hydranos ne vérifie que lorsque vous ajoutez, revérifiez ou démarrez (**Démarrer**, *Start*) un torrent.

## Quand un ajout est refusé

| Message (abrégé) | Cause | Solution |
|---|---|---|
| `no save path: category "x" is unknown and no savepath was given` | Pas de chemin de sauvegarde explicite, et la catégorie est inconnue, vide, ou a un chemin de sauvegarde vide (par exemple une catégorie créée via `createCategory` du shim sans `savePath`). | Créez la catégorie avec un chemin de sauvegarde ([Catégories & routage](Categories-and-Routing-FR)) ou envoyez un chemin de sauvegarde. |
| `no save path: give one, or a category that has one` | L'option sous-dossier sur un torrent mono-fichier, sans chemin de sauvegarde où placer le dossier. | Comme ci-dessus. |
| `no engine …` / `no engine named … on this node` | Le moteur cible n'existe pas. Les deux routes natives refusent un `engine` inconnu (400), magnets compris ; les magnets MCP se rabattent sur la catégorie ; un dossier surveillé refuse un `engine` inconnu à l'enregistrement (400), et ne se rabat que si ce moteur a été supprimé ensuite. | Vérifiez l'identifiant de moteur dans l'onglet Nodes. |
| `mode must be race or hoard, not "x"` / `no engine has the hoard role` | `mode` n'est ni `race` ni `hoard`, ou aucun moteur ne porte ce rôle. | Envoyez `race` ou `hoard`, ou nommez l'`engine`. |
| `give exactly one of torrent_path, torrent_url or magnet_uri` | `POST /api/torrents` n'en a reçu aucun ou plusieurs. | Envoyez-en un seul. |
| `<path>: no such file` (404) | `torrent_path` n'existe pas sur le disque du démon (une URL tapée comme chemin finit ici aussi). | Donnez un chemin que le démon voit, ou utilisez `torrent_url`. |
| `torrent_url must be an http(s) URL` / `<url> answered 404 …` | L'URL `.torrent` n'est pas en http(s), ou la récupération a échoué. | Vérifiez le lien et sa passkey. |
| `race disk full: … GB free of disk, … GB already promised …` | Admission race : uniquement pour un moteur de rôle race, uniquement quand `[race_drain] add_block_enabled = true` (par défaut `false`). L'espace libre (du quota race quand il y en a un : `of N.N TB quota`), moins ce que les téléchargements acceptés doivent encore écrire, moins `reserve_free_gb` (par défaut `0`), est inférieur à la taille du torrent. Un volume illisible laisse passer l'ajout. | Libérez de l'espace, ou voir [Drain race & graduation](Race-Drain-and-Graduation-FR). |
| `N file(s) of this torrent are already another torrent's with other bytes (…); adding it there would overwrite them` | `[dedup] path_collision = "refuse"` et un autre torrent nomme ces fichiers avec d'autres octets. | Choisissez la release, donnez un autre chemin de sauvegarde, ou utilisez `isolate`. |
| `torrent already added` / `already added` | Ce moteur détient déjà le hash. | Rien à faire. Le shim répond `Ok.`, un dossier surveillé déplace le fichier dans `added/`, un magnet résolu est abandonné sans bruit ; les routes natives (409) et MCP le signalent comme une erreur. |
| `torrent file did not parse` | Pas un `.torrent` valide. | — |
| `this magnet has only a v2 info hash (btmh)` | Magnet uniquement v2. | Ajoutez le fichier `.torrent`. |
| `contentLayout NoSubfolder on a multi-file torrent is not supported` | Ajout par le shim (ou son magnet, une fois résolu) demandant de supprimer le dossier d'un torrent multi-fichiers. | Utilisez `Original` ou `Subfolder`. |

## Importer toute une bibliothèque

Pour importer d'un coup une bibliothèque qBittorrent ou Transmission existante (catégories, états arrêtés, mode seed pour les torrents complets dont les données sont trouvées), utilisez l'assistant d'import : Config › **Paramètres avancés (default.toml)** (*Advanced settings (default.toml)*) › onglet **Import** › **Importer…** (*Import…*) (sous le titre *Importer depuis un autre client* (*Import from another client*)). Il est décrit pas à pas sur [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]].
