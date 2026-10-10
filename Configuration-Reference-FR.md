🇬🇧 [[English|Configuration-Reference]] · 🇫🇷 [[Français|Configuration-Reference-FR]]

# Référence de configuration

*S'applique à Hydranos 4.4.*

Cette page s'adresse à vous si vous ouvrez `default.toml` ou l'onglet **Config** et voulez savoir ce que fait vraiment un réglage avant de le modifier. À la fin, vous saurez où se trouve le fichier, comment il est organisé, quand une modification prend effet, ce que l'éditeur web peut changer, quelles clés absentes changent le comportement, et quelles clés ne font rien en 4.4 (Hydranos les nomme au démarrage). La référence clé par clé se trouve sur trois sous-pages : [[Config : démon, auth & global|Configuration-Global-FR]], [[Config : moteurs & drain race|Configuration-Engines-FR]] et [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Le fichier de configuration

Hydranos lit **un seul fichier TOML**, `default.toml`, indiqué par `--config <path>`. Sans `--config`, le chemin est `/config/default.toml`, sauf sous Windows, où c'est le `default.toml` à côté de `hydranos.exe`.

| Installation | Fichier de configuration | `data_dir` écrit au premier démarrage |
|---|---|---|
| Docker (image officielle) | `/config/default.toml` (l'entrypoint passe `--config $HYDRANOS_CONFIG_DIR/default.toml`, par défaut `/config`) | `/config` |
| Linux, `packaging/install.sh` + systemd | `/etc/hydranos/default.toml` | `/var/lib/hydranos` |
| Tout binaire lancé avec `--config /some/dir/default.toml` | ce chemin | `/some/dir/data` |
| Binaire Linux ou macOS lancé sans `--config` | `/config/default.toml` | `/config/data` |
| Zip Windows, lancé sans `--config` | `default.toml` à côté de `hydranos.exe` ; s'il n'y en a pas là mais qu'une installation 4.3 a laissé `\config\default.toml` sur le lecteur courant, c'est encore celui-là qui est utilisé | `<dossier de hydranos.exe>\data` |
| Zip Windows, lancé avec `--config C:\Hydranos\default.toml` (recommandé) | `C:\Hydranos\default.toml` | `C:\Hydranos\data` |

Détails par plateforme : [[Docker|Docker-Install-FR]], [[Linux (bare metal)|Bare-Metal-Install-FR]], [[Windows|Windows-Install-FR]]. **Sous Windows**, modifiez soit depuis **Config** › **Paramètres avancés (default.toml)** (Advanced settings (default.toml)), soit quittez Hydranos depuis la zone de notification, modifiez le fichier dans le Bloc-notes, puis relancez Hydranos. Quels fichiers Hydranos conserve à côté de la configuration (store, état de reprise, journal) : [[Architecture|Architecture-FR]].

**Quand le fichier est absent**, Hydranos l'écrit à partir du modèle compilé dans le binaire (le même texte que `configs/default.toml` dans le dépôt) et remplace `data_dir = "/config"` par le dossier `data` voisin du fichier de configuration. L'entrypoint Docker fait la même chose avant le démarrage du binaire, mais règle `data_dir` sur le dossier de configuration lui-même. Une installation Docker garde donc tout dans `/config`, et une installation binaire a un sous-dossier `data/`.

**Quand le fichier ne peut pas être analysé**, Hydranos s'arrête au démarrage avec l'erreur d'analyse. Une valeur du mauvais type (`api_port = "8199"` au lieu de `api_port = 8199`) est aussi une erreur d'analyse.

Règles du fichier :

- **Les clés de premier niveau viennent avant le premier en-tête `[table]`.** En 4.4, il n'y en a qu'une, `auto_port_forward`. Ajoutée en fin de fichier, elle atterrit dans la dernière table et est ignorée sans message.
- **Les clés que Hydranos sait mortes sont nommées au démarrage**, une ligne `WARN` chacune (voir [Clés qui ne font rien en 4.4](#clés-qui-ne-font-rien-en-44)). Toute autre clé inconnue est encore acceptée **sans avertissement** : une faute de frappe (`enable_dth = true`) n'est pas une erreur, la clé n'est simplement jamais lue. Vérifiez l'orthographe sur les sous-pages.
- **Chemins Windows** : TOML traite `\` entre guillemets doubles comme un échappement. Écrivez `"C:/Hydranos/data"` ou `'C:\Hydranos\data'`.
- **Les blocs de moteur** utilisent la syntaxe TOML de tableau de tables (un bloc `engine`, voir l'exemple plus bas). C'est le seul moyen d'ajouter un moteur en plus de `race` et `hoard` ; leurs clés sont sur [[Config : moteurs & drain race|Configuration-Engines-FR]].

## Où vivent les réglages

Tous les réglages ne sont pas dans `default.toml`. Beaucoup de choses que vous configurez dans l'interface web sont enregistrées dans le store, `<data_dir>/hydra.db`, et certaines uniquement dans votre navigateur.

```mermaid
flowchart LR
    subgraph FILE["default.toml (dossier de configuration)"]
        F1["daemon : adresse, port, clé API, data_dir,<br/>sortie réseau, kill switch"]
        F2["auth : compte admin"]
        F3["race, hoard, blocs engine : réglages des moteurs,<br/>file, limites de partage et de débit"]
        F4["race_drain"]
        F5["tables par hôte de tracker : passkeys, famille IP,<br/>seed minimum, muet, masqué"]
        F6["mode réseau, proxy"]
        F7["dedup, mcp, rss, vpn_speedtest, auto_port_forward"]
    end
    subgraph STORE["hydra.db (data_dir)"]
        S1["catégories"]
        S2["nœuds et jetons d'enrôlement"]
        S3["workflows"]
        S4["dossiers surveillés"]
        S5["listes et bannissements du filtre IP"]
        S6["politique de drain par volume"]
        S7["jobs"]
        S8["flux RSS, règles et leur historique"]
        S9["limites de partage par torrent"]
        S10["plafond de débit global du client"]
    end
    subgraph BROWSER["localStorage du navigateur"]
        B1["langue, thème, onglets masqués"]
        B2["unités d'affichage"]
        B3["copie de la clé API"]
    end
    UI["Interface web et API REST"] --> FILE
    UI --> STORE
    UI --> BROWSER
```

Conséquences :

- **Sauvegarder `default.toml` seul ne suffit pas.** Catégories, nœuds, workflows, dossiers surveillés, filtre IP, flux et règles RSS sont dans `hydra.db`, et les fichiers de fournisseur WireGuard gérés dans `<data_dir>/wireguard` ([[WireGuard géré|Managed-WireGuard-FR]]). Sauvegardez ensemble le dossier de configuration et le dossier de données : [[Exploiter Hydranos|Operating-Hydranos-FR]].
- **Chaque navigateur a sa propre langue, son thème et ses unités.** Les changer dans un navigateur ne change rien ailleurs.
- **Les variables d'environnement et les options de ligne de commande** sont une quatrième source, hors du fichier : [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Quand une modification prend effet

Hydranos lit `default.toml` **une seule fois, au démarrage**. Ensuite, le fichier n'est relu que lorsque Hydranos l'écrit lui-même (l'éditeur web, l'onglet Réseau, l'onglet Trackers, la carte **Duplicate data**, l'ajout ou la suppression d'un moteur, les routes de débit et de limites de partage, un changement de port à chaud, **Changer le mot de passe** (Change password), une rotation de clé API de nœud, **Revenir aux valeurs par défaut** (Reset to defaults), la configuration du premier lancement). Chacune de ces écritures recharge tout le fichier en mémoire, et les réglages utilisés par la couche web et API s'appliquent aussitôt. La plupart des réglages des moteurs attendent un redémarrage, car les moteurs sont construits au démarrage ; les plafonds de débit, le choker, `peer_timeout`, la file et les limites de partage font exception et sont appliqués aux moteurs en marche à l'enregistrement.

| Ce que vous changez | Prise d'effet |
|---|---|
| N'importe quoi, en modifiant le fichier à la main | **Au prochain redémarrage**, ou dès que Hydranos écrit lui-même le fichier (chacune des écritures listées ci-dessus recharge tout le fichier, votre modification comprise, sauf **Revenir aux valeurs par défaut**, qui remplace le fichier par le modèle et ne garde votre version que dans sa sauvegarde `.bak-reset-`). Modifiez, enregistrez, puis redémarrez Hydranos. |
| `[race]`/`[hoard]` `upload_rate_limit`, `download_rate_limit`, `choking`, `max_uploads_per_torrent`, `peer_timeout`, `active_downloads`, `queueing`, `active_seeds`, `active_limit`, les clés des torrents lents et les limites de partage (éditeur web) | **Immédiatement**, sur les moteurs en marche. L'interface affiche « Appliqué à chaud, pas de redémarrage nécessaire » (Applied live, no restart needed) : [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]]. |
| Autres clés de `[race]` et `[hoard]` (éditeur web) | Au prochain redémarrage. L'interface affiche « Réglages moteur modifiés, redémarrer les moteurs torrent pour appliquer. » (« Settings changed, restart the engines to apply. ») ; redémarrer les moteurs signifie redémarrer Hydranos. |
| Mode réseau et clés réseau des moteurs (sous-onglet **Réseau**) | Seulement quand la réponse indique qu'un redémarrage est nécessaire (un moteur en marche a été démarré avec d'autres clés réseau, ou le kill switch bloque désormais d'autres moteurs) : [[Réseau : ports & redirection|Networking-Modes-FR]]. |
| `[daemon] egress`, `bind_interface`, `kill_switch`, `[proxy]`, `allow_direct` (sous-onglet Réseau, carte du démon) | Pour les requêtes propres du démon, à la prochaine requête qu'il envoie. Pour les moteurs (`kill_switch`, `allow_direct`), seulement après un redémarrage quand la réponse en demande un : [[VPN & sortie réseau|VPN-and-Egress-FR]]. |
| Ajout ou suppression d'un moteur (**Nodes** › **This node**) | Au prochain redémarrage. Une suppression est refusée tant que le moteur détient des torrents ; un moteur vide supprimé garde son écouteur jusque-là : [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]]. |
| `[daemon] api_host`, `api_port`, `data_dir` | Au prochain redémarrage. |
| `[daemon] api_key` | **Immédiatement** à l'enregistrement depuis l'interface web, même si l'interface demande un redémarrage complet. Tout client qui utilise encore l'ancienne clé perd l'accès aussitôt : [[Sécurité & accès|Security-and-Access-FR]]. |
| `[daemon] update_check_disabled`, `[auth]`, `[mcp] allow_destructive`, `[dedup] enabled` | Immédiatement quand l'écriture passe par l'interface web ou l'API. La carte **Duplicate data** redémarre Hydranos de toute façon. |
| `[race_drain]` `enabled`, `high_watermark_pct`, `low_watermark_pct` | Au prochain passage du drain (pas de redémarrage nécessaire, même si l'interface en demande un). |
| `[race_drain]` `add_block_enabled`, `reserve_free_gb` | Au prochain torrent ajouté. |
| `[race_drain] check_interval_seconds` | Au prochain redémarrage. |
| `[vpn_speedtest]` | Au prochain réveil du test périodique (lue à chaud, bien que l'interface demande un redémarrage). |
| Tables par hôte de tracker, depuis l'onglet **Trackers** | Immédiatement. Les passkeys et la famille IP d'annonce sont poussées aux annonceurs en cours ; les heures de seed minimum s'appliquent au prochain passage du drain. |
| Changement de port d'écoute à chaud (`POST /api/race/listen-port`, `/api/hoard/listen-port`, `/api/engines/:id/listen-port`) | Déplace à la fois l'écouteur TCP et le socket uTP, et **est enregistré** dans la section du moteur : [[Réseau : ports & redirection|Networking-Modes-FR]]. |

**Appliquer et redémarrer** (Apply & restart) (ainsi que le redémarrage après **Revenir aux valeurs par défaut** (Reset to defaults) ou la carte **Duplicate data**) arrête Hydranos de la même façon propre qu'un `SIGTERM` (départs envoyés aux trackers, état de reprise enregistré), puis quitte avec le code **75** pour que le superviseur le relance : un conteneur Docker avec `restart: unless-stopped`, le `hydranos.service` livré (`Restart=on-failure`) et l'unité d'enrôlement de nœud (`Restart=always`) le font tous. Sous Windows, Hydranos lance lui-même son successeur avant de partir. Un binaire lancé à la main dans un shell reste arrêté. Détails : [[Exploiter Hydranos|Operating-Hydranos-FR]] et [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Modifier depuis l'interface web

**Config** › **Paramètres avancés (default.toml)** affiche le fichier. Il est construit à partir de `GET /api/settings`, qui renvoie tout le fichier en JSON, secrets compris (`api_key`, `password_hash`, passkeys).

| Sous-onglet | Sections affichées |
|---|---|
| **Réseau** (Network) | Pas une liste de clés : un formulaire qui écrit `[network] mode` et les clés de ce mode (`listen_port`, `bind_interface`, `enable_ipv6`, les clés SOCKS5, PROXY-v2 et gluetun) dans `[race]` et `[hoard]`, seulement `listen_port` et `bind_interface` dans chaque moteur supplémentaire (qui hérite du reste), et retire partout les clés des autres modes ; sa partie WireGuard écrit les clés `wireguard_*` de chaque moteur, moteurs supplémentaires compris ; sa carte du démon écrit `[daemon] egress`, `bind_interface`, `kill_switch`, `[proxy]` et `allow_direct` : [[Réseau : ports & redirection|Networking-Modes-FR]], [[VPN & sortie réseau|VPN-and-Egress-FR]]. |
| **Général** (General) | `[daemon]` |
| **Session Race** | `[race]`, `[race_drain]` |
| **Session Hoard** | `[hoard]` |
| **Trackers et réseau** (Trackers & Network) | `[announce_passkeys]`, `[announce_ip_modes]` |
| **Maintenance** | `[vpn_speedtest]` (`enabled`, `iperf3_server` seulement, voir ci-dessous) |
| **Other** | toute autre section présente dans le fichier : `[auth]`, et `[dedup]`, `[mcp]`, `[network]`, `[proxy]`, `[rss]`, `[announce_min_seed_hours]`, `[announce_muted]`, `[announce_hidden]` quand elles existent |
| **Import** | l'assistant **Importer depuis un autre client** (Import from another client) : [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]] |

À part **Réseau** et **Import**, un sous-onglet n'apparaît que si l'une de ses sections existe dans le fichier. `listen_port`, `bind_interface`, `enable_ipv6`, `allow_direct` et les clés de proxy et d'annonce de `[race]`/`[hoard]` sont masquées dans **Session Race** et **Session Hoard** : c'est le sous-onglet **Réseau** qui les gère. Les clés `gluetun_*` et `wireguard_*` ne sont pas masquées : le sous-onglet Réseau les écrit, mais elles restent affichées (et modifiables) dans les deux sous-onglets. Ce masquage ne vaut que pour `[race]`/`[hoard]` : `[daemon] egress`, `bind_interface`, `kill_switch` apparaissent sous **Général**, et `[proxy]` sous **Other** (avec une description héritée de la 3.x, « utilisé par l'orchestrateur (IP publique et test de débit) » (used by the orchestrator (public IP + speedtest)) ; la section est le proxy propre du démon). Chaque clé et section de la liste d'avertissements de démarrage ci-dessous est masquée. Les clés de premier niveau (`auto_port_forward`) et les blocs de moteur ne sont jamais affichés ; les blocs de moteur se gèrent depuis **Nodes** › **This node** › **+ Add an engine**.

> **Bug connu en 4.4 :** l'éditeur masque aussi `[vpn_speedtest] iperf3_port`, `interval_secs` et `duration_secs`, que la 4.4 lit. Modifiez-les à la main dans `default.toml` : [[Config : démon, auth & global|Configuration-Global-FR]].

Comment **Enregistrer les réglages** (Save settings) écrit le fichier :

```mermaid
flowchart TD
    A["Enregistrer les réglages"] --> B["POST /api/settings<br/>clés modifiées uniquement"]
    B --> C{"clé déjà présente dans<br/>cette section du fichier ?"}
    C -- non --> L{"clé race ou hoard<br/>de la liste à chaud, ou enable_lsd ?"}
    L -- non --> X["erreur : key not found<br/>fichier inchangé"]
    L -- oui --> K["clé ajoutée à cette section"]
    C -- oui --> D["valeur remplacée sur place<br/>commentaires et ordre conservés"]
    K --> E
    D --> E{"fichier toujours en TOML valide ?"}
    E -- non --> Y["erreur<br/>fichier inchangé"]
    E -- oui --> F["fichier écrit<br/>tout le fichier rechargé en mémoire"]
    F --> G["réglages web et API : à chaud<br/>si le fichier se charge toujours comme configuration"]
    F --> H["clés moteur à chaud : appliquées<br/>aux moteurs en marche tout de suite"]
    F --> I["autres réglages des moteurs : au prochain redémarrage"]
```

Ce qui en découle :

- **L'éditeur ne change que les clés déjà présentes dans le fichier, à une exception près, et n'ajoute jamais de section.** L'exception : dans `[race]` et `[hoard]`, les clés à chaud (`upload_rate_limit`, `download_rate_limit`, `peer_timeout`, `choking`, `max_uploads_per_torrent`, `active_downloads`, `queueing`, `active_seeds`, `active_limit`, `dont_count_slow_torrents`, `slow_torrent_dl_rate_threshold`, `slow_torrent_ul_rate_threshold`, `slow_torrent_inactive_timer`, `max_ratio`, `max_seeding_time`, `max_inactive_seeding_time`, `share_limit_action`) et `enable_lsd` peuvent être ajoutées par un enregistrement. L'éditeur affiche la plupart d'entre elles à leur valeur par défaut quand le fichier ne les contient pas (toutes sauf `peer_timeout`, `max_uploads_per_torrent` et `active_downloads`), donc en enregistrer une l'ajoute. Pour régler toute autre clé que le fichier ne contient pas (`enable_webseed`, `enable_udp_trackers`, `aio_threads`, `add_block_enabled`, `reserve_free_gb`, `update_check_disabled`, `auto_port_forward`, la section `[mcp]` ou `[rss]`…), modifiez `default.toml` à la main et redémarrez. Mettre à jour Hydranos n'ajoute jamais de nouvelles clés à un fichier existant non plus. Les exceptions sont les formulaires dédiés, qui créent ce dont ils ont besoin : le sous-onglet **Réseau**, l'onglet **Trackers**, la carte **Duplicate data** et **+ Add an engine**.
- **Seule la syntaxe TOML est vérifiée, pas les types ni les plages.** `api_port = 70000` ou `max_connections = 4000.5` est écrit sur le disque ; le rechargement en mémoire est alors sauté sans message, et Hydranos refuse de démarrer au prochain lancement. Vérifiez une valeur sur sa sous-page avant d'enregistrer.
- **Les tableaux sont en lecture seule** (infobulle « Array — edit in default.toml »). Modifiez-les dans le fichier.
- **Les tables par hôte de tracker** (`[announce_passkeys]`, `[announce_ip_modes]` sous **Trackers et réseau** (Trackers & Network), les trois autres sous **Other**) sont modifiables ici : leurs noms d'hôte entre guillemets sont reconnus. L'ajout d'un tracker se fait depuis l'onglet **Trackers** : [[Trackers & annonces|Trackers-and-Announces-FR]].
- **`api_key`** a deux boutons : **↻** génère une nouvelle clé aléatoire dans le navigateur (rien ne change avant **Enregistrer les réglages**) et **⧉** la copie. Enregistrer une nouvelle clé met aussi à jour la copie stockée dans ce navigateur ; les autres navigateurs, Sonarr/Radarr et les nœuds qui utilisent l'ancienne clé doivent être mis à jour à la main.
- **Descriptions et indications « défaut : » (default:) sous chaque ligne :** deux décrivent encore des clés qui ne font rien (`inactivity_timeout`, `announce_rate_limit`, tableau ci-dessous). Certaines indications « défaut : » sont fausses aussi : `[hoard] max_connections` affiche 8000 (modèle : 12000), `[hoard] max_uploads_per_torrent` 20 (modèle : -1), `[daemon] create_torrent_folder` true (modèle et code : false). Les sous-pages donnent les vraies valeurs par défaut.
- **Revenir aux valeurs par défaut** (en haut à droite de l'éditeur, pas celui de **Personnalisation** (Personalisation)) réécrit le modèle, ne garde que `[auth] username`, `[auth] password_hash`, `[daemon] api_key` et `[daemon] data_dir`, enregistre l'ancien fichier sous `default.toml.bak-reset-<unix seconds>` à côté, et redémarre. Tout le reste est perdu, y compris les blocs de moteur, les tables par hôte de tracker (vos passkeys et heures de seed minimum), `[network] mode`, `[proxy]`, `[daemon] egress` et `kill_switch`, `allow_direct`, les clés `wireguard_*`, `[rss]`, `[dedup]` et `[mcp]`. Une installation qui tournait en mode WireGuard, SOCKS5 ou gluetun revient en mode **Direct**, kill switch désactivé. Recopiez depuis la sauvegarde ce dont vous avez besoin.

## Sections

Statut : **lue** = chaque clé fait quelque chose (exceptions nommées) ; **ignorée** = rien ne lit la section en 4.4 ; **nommée au démarrage** = présente dans le fichier, elle reçoit une ligne `WARN` à chaque démarrage.

| Section | Rôle | Statut | Page de référence |
|---|---|---|---|
| `auto_port_forward` de premier niveau | redirection NAT-PMP/UPnP des ports d'écoute | lue | [[Config : démon, auth & global|Configuration-Global-FR]] |
| `[daemon]` | adresse et port web/API, clé API, dossier de données, la sortie propre du démon (`egress`, `bind_interface`, `kill_switch`) | lue (`agent_token` nommée au démarrage) | [[Global|Configuration-Global-FR]], [[VPN & sortie réseau|VPN-and-Egress-FR]] |
| `[auth]` | compte admin | lue | [[Config : démon, auth & global|Configuration-Global-FR]] |
| `[network]` | `mode` : le mode enregistré par le sous-onglet **Réseau** (`direct`, `wireguard`, `gluetun`, `socks5`, `proxy_v2`) | lue | [[Réseau : ports & redirection|Networking-Modes-FR]] |
| `[proxy]` | proxy SOCKS5 pour les requêtes propres du démon (`egress = "proxy"`) | lue | [[VPN & sortie réseau|VPN-and-Egress-FR]] |
| `[mcp]` | permissions du serveur MCP | lue | [[Config : démon, auth & global|Configuration-Global-FR]] |
| `[dedup]` | lier une charge utile en double à l'ajout ; `path_collision` | lue | [[Global|Configuration-Global-FR]] |
| `[rss]` | interrupteur du worker RSS et valeurs par défaut des flux ; absente du modèle | lue | [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]] |
| `[announce_passkeys]`, `[announce_ip_modes]`, `[announce_min_seed_hours]`, `[announce_muted]`, `[announce_hidden]` | tables par hôte de tracker | lue | [[Config : démon, auth & global|Configuration-Global-FR]] |
| `[vpn_speedtest]` | test de débit iperf3, à la demande ou périodique | lue | [[Global|Configuration-Global-FR]] |
| `[bench]` | enregistrement des mesures | ignorée, nommée au démarrage | [[Global|Configuration-Global-FR]] |
| `[metrics]`, `[peer_intel]`, `[arr_cleanup]`, `[notify]` | sections 3.x, absentes du modèle | ignorées, nommées au démarrage, masquées dans l'éditeur | [[Global|Configuration-Global-FR]] |
| `[race]`, `[hoard]` | les deux moteurs intégrés, leur file, leurs limites de partage, plafonds de débit et clés réseau | lue, sauf `inactivity_timeout` et `announce_rate_limit` | [[Moteurs|Configuration-Engines-FR]], [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] |
| blocs de moteur (et les anciens blocs `agent`) | moteurs supplémentaires | lue (`token`, `tls_ca`, un sous-bloc `engine` et un `addr` non vide sont nommés au démarrage ; un bloc avec `addr` est sauté) | [[Moteurs|Configuration-Engines-FR]] |
| `[race_drain]` | libération automatique des volumes race | lue (`min_age_minutes` nommée au démarrage) | [[Moteurs|Configuration-Engines-FR]] |
| `[race.custom_choking]`, `[hoard.disk_slots]` | stratégie de choking 3.x, emplacements de seed par disque ; plus dans le modèle | ignorées, nommées au démarrage | [[Moteurs|Configuration-Engines-FR]] |

## Valeurs par défaut qui changent quand une clé est absente

Plusieurs clés ont une valeur dans le modèle livré et une autre dans le code quand la clé est absente. Une installation standard reçoit la valeur du modèle. Une configuration écrite à la main, par une ancienne version ou par le script d'enrôlement de nœud reçoit la valeur du code, sans aucun avertissement (seul `listen_port` avertit). Détail complet : [[Config : moteurs & drain race|Configuration-Engines-FR]].

| Clé | Dans le modèle | Si la clé est absente |
|---|---|---|
| `[daemon] api_key` | `""` (une clé est générée et réécrite au premier démarrage) | **Tous les appels API sont refusés, interface web comprise** : Hydranos ne sait que remplacer une ligne `api_key` existante, il ne peut donc pas enregistrer la clé générée. Gardez toujours `api_key = ""` dans `[daemon]`. |
| `[daemon] api_host`, `api_port` | `"0.0.0.0"`, `8199` | `0.0.0.0`, `8199` (identique) |
| `enable_dht`, `enable_pex` (`[race]`, `[hoard]`) | `true` | `true` (identique) ; de même si la section `[race]` ou `[hoard]` manque |
| `enable_webseed` | absente du modèle | `true` : les webseeds sont utilisés |
| `enable_lsd` | `true` (race), `false` (hoard) | activé pour un moteur de rôle race, désactivé pour tout autre |
| `enable_udp_trackers` | absente du modèle | `true` : les trackers `udp://` sont utilisés |
| `max_connections` | `4000` (race), `12000` (hoard) | **`0`** : aucun plafond sur les connexions sortantes |
| `listen_port` | `16171` (race), `16172` (hoard) | `16171` pour un moteur de rôle race, `16172` sinon ; si un autre moteur a déjà ce port, le suivant libre, avec l'avertissement `listen_port missing or taken: using a free one` |
| `peer_timeout` | `300` | `300` secondes (`0` aussi ; moins de 120 est relevé à 120) |
| `choking`, `max_uploads_per_torrent` | `false` ; `100` (race), `-1` (hoard) | `false` ; `0` = 4 emplacements, lue seulement quand `choking = true` |
| `upload_rate_limit`, `download_rate_limit` | `0` | `0` : aucun plafond |
| `active_downloads` | `10` (hoard), absente (race) | `0` : aucune limite de téléchargements simultanés |
| `queueing`, `active_seeds`, `active_limit` | `false`, `-1`, `-1` | désactivée ; les deux limites ne sont lues que sous `queueing = true` |
| `max_ratio`, `max_seeding_time`, `max_inactive_seeding_time`, `share_limit_action` | `-1.0`, `-1`, `-1`, `"stop"` | désactivée, désactivée, désactivée, `stop` |
| `registration_retry_minutes` (`[race]`) | `6` | `6` |
| `aio_threads` | absente du modèle | `256` (taille du pool de fichiers ouverts, pas un nombre de threads) |
| `[race_drain] enabled` | `true` | **`false`** : désactivé, sauf sur un volume dont la politique propre (onglet Race) l'active |
| `[race_drain] check_interval_seconds` | `60` | 300 secondes |
| `[race_drain] high_watermark_pct`, `low_watermark_pct` | `95`, `85` | `0`, `0` (ne les omettez jamais avec le drain activé) |
| `[race_drain] add_block_enabled` | absente du modèle | `false` |
| `[dedup] enabled` | absente du modèle | **`true`** : un torrent entrant est lié aux données identiques déjà présentes |
| `[dedup] path_collision` | absente du modèle | `isolate` ([[Ajouter des torrents|Adding-Torrents-and-Existing-Data-FR#fichiers-quun-autre-torrent-détient-déjà]]) |
| `[daemon] egress`, `kill_switch` | commentées | `auto` ; kill switch armé dans tous les modes réseau sauf Direct ([[VPN & sortie réseau|VPN-and-Egress-FR]]) |
| `[network] mode` | absente du modèle | déduit des clés des moteurs, comme avant la 4.4 |
| `[rss] enabled`, `refresh_minutes`, `max_articles` | absentes du modèle | `true`, `30`, `200` |
| `[vpn_speedtest] enabled` | `true` | **`false`** |
| `[vpn_speedtest] iperf3_port`, `duration_secs`, `interval_secs` | commentées | `5201`, `10`, `0` (pas de test périodique) |
| `[mcp] allow_destructive` | absente du modèle | `false` : les outils MCP de suppression sont masqués |
| `auto_port_forward` | absente du modèle | **`true`** : Hydranos demande au routeur de rediriger les ports d'écoute |

Un bloc de moteur hérite de `[race]` ou de `[hoard]` (selon son `role`) chaque clé qu'il ne règle pas, sauf `allow_direct`, `wireguard_enabled`, `gluetun_port_forward` et `listen_port_proxy_v2`, qu'un moteur supplémentaire n'obtient qu'en les réglant dans sa propre `session` ; les autres valeurs par défaut se reportent sur les moteurs supplémentaires.

Un fichier écrit par le script d'enrôlement de nœud n'a ni `max_connections` ni `[race_drain]` : un tel nœud tourne donc sans plafond de connexions et sans drain race tant que vous n'y recopiez pas les lignes ([[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]]). DHT, PEX et webseeds y sont activés, comme partout.

## Clés qui ne font rien en 4.4

Hydranos 4.4 lit le fichier brut à chaque démarrage et journalise une ligne `WARN` pour chaque clé qu'il sait morte, avec la raison et le remplacement :

```text
config: race.custom_choking is ignored: a 3.x choking strategy; the engine has one built-in choker and no strategy to pick. Instead: choking = true and max_uploads_per_torrent = <slots> (off by default; read their help first).
config: [[agent]] "de-1" addr is ignored: a 3.x remote agent: 4.x has no agent channel, so this block starts nothing here and reaches nothing there. Instead: enrol that machine as a node: install.sh --register-to <url> --token <token> (the Nodes page gives the full command).
```

L'avertissement n'est jamais fatal et la clé reste dans le fichier (un retour à la 3.x la retrouve). Un fichier qui ne se lit pas ne reçoit aucun avertissement : c'est l'erreur de lecture que vous voyez. Le modèle livré ne contient aucune de ces clés, et **Paramètres avancés** les masque toutes.

> **Accepté mais ignoré en 4.4 :** chaque clé ci-dessous est acceptée sans erreur et n'a aucun des effets que son nom suggère — le premier tableau est nommé dans le journal de démarrage, le second non — utilisez le remplacement de la dernière colonne, ou supprimez la clé.

| Clé (emplacement tel que l'avertissement l'écrit) | À utiliser à la place |
|---|---|
| `daemon.agent_token` | rien ; les nœuds utilisent des clés API, enrôlez avec `install.sh --register-to <url> --token <token>` : [[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]] |
| `addr` non vide d'un bloc `agent` ou `engine` (le bloc est sauté), `token`, `tls_ca` (l'avertissement nomme le bloc par son en-tête TOML, puis son nom ou sa position, puis la clé : second exemple ci-dessus) | le même enrôlement ; historique : [[Mettre à jour depuis la 3.x|Upgrading-from-3x-FR]] |
| un sous-bloc `agent.engine` (surcharge par agent de la 3.x) | la sous-table `session` du bloc : [[Config : moteurs & drain race|Configuration-Engines-FR]] |
| `race.listen_interfaces`, `hoard.listen_interfaces` (et dans la `session` d'un bloc) | `bind_interface = "<interface name>"` : [[VPN & sortie réseau|VPN-and-Egress-FR]] |
| `file_pool_size` (mêmes emplacements) | `aio_threads` |
| `race.custom_choking` / `hoard.custom_choking` | `choking = true` et `max_uploads_per_torrent` : [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] |
| `hoard.disk_slots` / `race.disk_slots` | rien ; arrêtez vous-même les torrents si un disque doit se reposer |
| `[bench]` | rien ; l'enregistrement et sa rétention sont intégrés : [[Supervision & journaux|Monitoring-and-Logs-FR]] |
| `[metrics]` | rien ; `/metrics` est toujours servi : [[Métriques Prometheus|Prometheus-Metrics-FR]] |
| `[peer_intel]` | rien |
| `[arr_cleanup]` | la gestion des téléchargements terminés propre aux *arr |
| `[notify]` | un workflow avec une action webhook : [[Workflows|Workflows-FR]] |
| `race_drain.min_age_minutes` | le **Minimum seed** du tracker dans l'onglet **Trackers** : [[Drain race & graduation|Race-Drain-and-Graduation-FR]] |
| champs de catégorie `placement`, `agents`, `strategy`, `min_free_bytes` (dans le store, pas dans le fichier ; une ligne par champ, qui nomme les catégories, ex. ``config: category field `strategy` (in films, series) is ignored: …``) | `engine=` à l'ajout, ou **Move to engine** ensuite : [[Catégories & routage|Categories-and-Routing-FR]] |

Deux clés ne reçoivent **aucun** avertissement, car une version ultérieure pourrait les lire :

| Clé | Statut |
|---|---|
| `inactivity_timeout` (`[race]`, `[hoard]`, encore dans le modèle) | lue par rien ; l'éditeur la décrit comme « Secondes avant qu'un pair au repos soit considéré comme inactif. » (Seconds before an idle peer is considered inactive.). Le réglage d'inactivité qui fonctionne est `peer_timeout`. |
| `announce_rate_limit` | absente du modèle ; l'éditeur la décrit comme un plafond d'annonces par seconde, mais rien ne la lit |

Toutes les autres lacunes de la 4.4 sont listées sur [[Limites connues|Known-Limitations-FR]].

## Une configuration minimale

Le départ sûr le plus simple est de laisser Hydranos écrire le modèle, puis de le modifier. Si vous écrivez un fichier vous-même, gardez au moins les lignes ci-dessous. Chaque ligne porte la valeur d'une installation standard, pour qu'aucune ne retombe sur une valeur par défaut de « clé absente ».

```toml
# Les clés de premier niveau d'abord, avant toute [table].
auto_port_forward = true          # NAT-PMP / UPnP pour les ports d'écoute (par défaut si absente : true)

[daemon]
api_host = "0.0.0.0"              # interface web et API sur toutes les interfaces
api_port = 8199
api_key = ""                      # gardez cette ligne : Hydranos y écrit une clé générée au premier démarrage
data_dir = "/config"              # contient hydra.db (le store) et bench.db

[auth]
username = "admin"
password_hash = ""                # vide = l'interface web vous demande de créer le compte

[race]
listen_port = 16171
bind_interface = ""               # Linux uniquement : épingle tout le trafic de ce moteur à une interface, ex. "wg0"
enable_ipv6 = false
enable_dht = true                 # absente = true aussi
enable_pex = true
enable_lsd = true                 # absente = true pour race, false sinon
max_connections = 4000            # absente = 0 = aucun plafond

[hoard]
listen_port = 16172
bind_interface = ""
enable_ipv6 = false
enable_dht = true
enable_pex = true
enable_lsd = false
max_connections = 12000
active_downloads = 10             # torrents en téléchargement simultané dans hoard ; 0 = aucune limite ; appliqué à chaud

[race_drain]
enabled = true                    # absente = false
check_interval_seconds = 60
high_watermark_pct = 95
low_watermark_pct = 85

# Facultatif : un troisième moteur, ici un moteur de rôle hoard épinglé à sa propre interface.
# Toute clé absente de [engine.session] est reprise de [hoard].
# [[engine]]
# name = "vpn1"
# role = "hoard"
# engine_id = "vpn1"
# [engine.session]
# listen_port = 16473
# bind_interface = "wg1"
```

Les webseeds (BEP 19) sont activés sans aucune ligne ; ajoutez `enable_webseed = false` pour les désactiver. Les clés de file, de limites de partage, de plafonds de débit et du choker sont omises : leurs valeurs par défaut sont « désactivé » ([[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]]). Le bloc de moteur commenté est le format qu'écrit **+ Add an engine**. Sous Linux, `bind_interface` épingle tout le trafic de ce moteur (écouteur, uTP, pairs sortants, annonces, DHT, webseeds) à `wg1` ; un socket qui ne peut pas être épinglé n'est pas ouvert, donc une interface absente au démarrage signifie ni écouteur ni uTP, jamais la route par défaut. L'épinglage d'interface est refusé sous Windows et macOS. Lisez [[VPN & sortie réseau|VPN-and-Egress-FR]] avant de vous y fier.

## Pour aller plus loin

- Chaque clé de `[daemon]`, `[auth]`, `[mcp]`, `[dedup]`, `[vpn_speedtest]`, des tables par hôte de tracker et des sections ignorées : [[Config : démon, auth & global|Configuration-Global-FR]].
- Chaque clé de `[race]`, `[hoard]`, des blocs de moteur et de `[race_drain]` : [[Config : moteurs & drain race|Configuration-Engines-FR]].
- La file, les limites de partage, les plafonds de débit et le choker de chaque moteur : [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].
- `[network]`, les clés réseau des moteurs et `[daemon] egress`/`kill_switch`/`[proxy]` : [[Réseau : ports & redirection|Networking-Modes-FR]], [[VPN & sortie réseau|VPN-and-Egress-FR]], [[WireGuard géré|Managed-WireGuard-FR]].
- `[rss]` : [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]].
- Options de ligne de commande, variables d'environnement et signaux : [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].
