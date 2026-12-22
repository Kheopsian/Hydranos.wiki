🇬🇧 [[English|Docker-Install]] · 🇫🇷 [[Français|Docker-Install-FR]]

# Installer avec Docker

*S'applique à Hydranos 4.4.*

Cette page s'adresse à toute personne qui fait tourner Hydranos dans un conteneur : `docker run`, Docker Compose, Unraid, ou le gestionnaire de conteneurs d'un NAS comme celui de Synology.
À la fin, votre conteneur garde ses torrents et ses réglages d'une mise à jour à l'autre, s'arrête proprement, écrit les fichiers sous votre utilisateur, et est prêt pour l'écran de premier démarrage. Les mots employés ici sont expliqués dans [[Concepts & glossaire|Concepts-FR]].

**En bref :** choisissez un tag de version, montez `/config` et un dossier de données, et gardez `stop_grace_period: 150s` et `restart: unless-stopped`. Le premier laisse à Hydranos le temps d'enregistrer quand il s'arrête ; le second le relance après un clic sur un bouton de redémarrage de l'interface web.

## Image

| | |
|---|---|
| Nom | `ghcr.io/kheopsian/hydranos` |
| Tags | `vX.Y.Z` pour chaque version (avec le `v`, p. ex. `v4.14.0`) et `sha-<short commit>`. Une version publiée ne déplace pas `latest` : ce tag n'est écrit que par un lancement manuel du build sur la branche par défaut, ne comptez donc pas dessus |
| Architectures | `linux/amd64`, `linux/arm64` |
| Base | `debian:bookworm-slim` |
| Point d'entrée | `/usr/local/bin/entrypoint.sh`, qui se termine par un `exec` de `hydranos` : le démon est donc le PID 1 et reçoit directement le SIGTERM de Docker |

**Utilisez un tag de version** (`:v4.14.0`) plutôt que `:latest` : c'est alors vous qui décidez quand mettre à jour, et vous pouvez faire une sauvegarde avant.

L'ancien nom d'image `ghcr.io/kheopsian/hydra` est déprécié : ne l'utilisez pas, tirez `ghcr.io/kheopsian/hydranos`.

**N'oubliez pas de monter `/config`.** Sans cela, vos réglages, votre liste de torrents et votre compte disparaissent la prochaine fois que le conteneur est recréé. L'image n'a pas non plus de contrôle de santé intégré ; en voici un plus bas.

```mermaid
flowchart LR
  subgraph HOST["Hôte Docker"]
    P1["8199/tcp"]
    P2["16171/tcp + 16171/udp"]
    P3["16172/tcp + 16172/udp"]
    D1["./config"]
    D2["./data"]
  end
  subgraph CT["conteneur"]
    EP["entrypoint.sh"] --> HY["processus hydranos"]
    C1["/config"]
    C2["/data"]
    HY --- R["moteur race<br/>écoute 16171"]
    HY --- HO["moteur hoard<br/>écoute 16172"]
  end
  P1 -->|"interface web, API REST, shim qBittorrent, MCP"| HY
  P2 --> R
  P3 --> HO
  D1 --- C1
  D2 --- C2
  C1 -->|"configuration, store, état de reprise, journal"| HY
  C2 -->|"données des torrents, via les chemins de sauvegarde des catégories"| HY
```

## Fichier Compose

Partez de ce fichier. Il suit le `docker-compose.yml` du dépôt, avec un tag de version fixe au lieu de `:latest` et `PUID`/`PGID` renseignés.

```yaml
services:
  hydranos:
    image: ghcr.io/kheopsian/hydranos:v4.14.0
    container_name: hydranos
    # Les boutons de redémarrage de l'interface web sortent avec le code 75 et comptent sur ceci.
    restart: unless-stopped
    # Temps que Docker attend après SIGTERM avant d'envoyer SIGKILL.
    # Hydranos prévient les trackers qu'il s'en va (5 s au plus), puis écrit
    # l'état de reprise de chaque moteur dans HYDRANOS_STOP_TIMEOUT (120 s par
    # défaut). Gardez cette valeur au-dessus de ce budget. Voir plus bas.
    stop_grace_period: 150s
    # Un fichier ouvert par connexion de pair : l'entrypoint relève la limite
    # de fichiers ouverts à 1000000, ce qui ne marche que si la limite dure le permet.
    ulimits:
      nofile:
        soft: 1048576
        hard: 1048576
    # Mode réseau « WireGuard, managed by Hydranos » seulement (voir WireGuard géré) :
    # il demande NET_ADMIN ; le sysctl garde le côté IPv6 d'un .conf double pile.
    # Avec PUID/PGID, définissez aussi HYDRANOS_CAP_NET_ADMIN: "1" plus bas.
    # cap_add:
    #   - NET_ADMIN
    # sysctls:
    #   net.ipv6.conf.default.disable_ipv6: 0
    ports:
      - "8199:8199/tcp"      # interface web, API REST, shim qBittorrent, MCP
      - "16171:16171/tcp"    # moteur race, pairs (TCP)
      - "16171:16171/udp"    # moteur race, pairs (uTP)
      - "16172:16172/tcp"    # moteur hoard, pairs (TCP)
      - "16172:16172/udp"    # moteur hoard, pairs (uTP)
    environment:
      # Tourner sous votre utilisateur (voir « Utilisateur et permissions »). Retirez les deux lignes pour tourner en root.
      PUID: "1000"
      PGID: "1000"
      # Budget d'écriture à l'arrêt : 120, 90s, 2m ou 1m30s. Relevez stop_grace_period avec.
      # HYDRANOS_STOP_TIMEOUT: "120"
      # WireGuard géré avec PUID/PGID : garder NET_ADMIN après l'abandon de privilèges.
      # HYDRANOS_CAP_NET_ADMIN: "1"
    # Le pilote json-file de Docker garde tout, sauf indication contraire.
    logging:
      driver: json-file
      options:
        max-size: "128m"
        max-file: "5"
    volumes:
      - ./config:/config     # configuration, store, état de reprise, journal
      - ./data:/data         # vos données de torrents : UN SEUL dossier parent (voir Volumes)
      # Vous venez de qBittorrent ? Utilisez le chemin conteneur qu'avait qBittorrent
      # (p. ex. /downloads) au lieu de /data : voir Migrer depuis qBittorrent.
```

Démarrez-le :

```sh
mkdir -p config data      # créez-les vous-même, pour qu'ils appartiennent à votre utilisateur
docker compose up -d
docker compose logs -f hydranos
```

Créez les deux dossiers avant le premier démarrage. Sinon, Docker les crée en tant que root, et Hydranos, qui tourne sous votre utilisateur, ne peut pas écrire dans `/data`.

Le même conteneur avec `docker run` :

```sh
docker run -d --name hydranos --restart unless-stopped \
  --stop-timeout 150 \
  --ulimit nofile=1048576:1048576 \
  --log-opt max-size=128m --log-opt max-file=5 \
  -p 8199:8199/tcp \
  -p 16171:16171/tcp -p 16171:16171/udp \
  -p 16172:16172/tcp -p 16172:16172/udp \
  -e PUID=1000 -e PGID=1000 \
  -v "$PWD/config:/config" -v "$PWD/data:/data" \
  ghcr.io/kheopsian/hydranos:v4.14.0
```

Pour le mode WireGuard géré, ajoutez `--cap-add NET_ADMIN --sysctl net.ipv6.conf.default.disable_ipv6=0` (et `-e HYDRANOS_CAP_NET_ADMIN=1` avec `PUID`/`PGID`) ; les prérequis sont sur [[WireGuard géré|Managed-WireGuard-FR]].

### Ports

Publiez le port de chaque moteur en TCP **et** en UDP, et gardez le même numéro des deux côtés : Hydranos donne son propre port aux trackers, donc avec `26171:16171` personne ne pourrait le joindre. La liste complète des ports (moteurs supplémentaires compris) est sur [[Installation & premier démarrage|Installation-and-First-Run-FR]].

Si vous changez `api_port` dans `default.toml`, changez aussi le mappage. Le mode de secours (store impossible à ouvrir) répond sur les mêmes `api_host`/`api_port` que le mode normal.

Dans le réseau par défaut de Docker, Hydranos peut rarement ouvrir lui-même les ports de votre routeur. Si le journal répète `no automatic port forward; if you are not reachable, forward <port> (TCP and UDP) by hand`, redirigez vous-même 16171 et 16172 (TCP et UDP) sur le routeur. Détails : [[Réseau : ports & redirection|Networking-Modes-FR]].

### Délai de grâce à l'arrêt : pourquoi 150 s

Quand vous arrêtez Hydranos, il fait trois choses avant de quitter :

1. il termine les requêtes en cours (5 s au plus) ;
2. il prévient les trackers qu'il s'en va (5 s au plus) ;
3. il enregistre la progression de chaque torrent, pendant `HYDRANOS_STOP_TIMEOUT` au plus (120 s par défaut ; `120`, `90s`, `2m`, `1m30s` et `1h` sont acceptés). Le journal indique ensuite `shutdown flush complete`, avec la durée (`took_s`), ou `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved` si le temps a manqué.

Cela fait 130 s au pire, donc 150 s laisse un peu de marge. La valeur par défaut de Docker est de **10 s**, après quoi il tue le conteneur. Hydranos repart alors de sa dernière sauvegarde régulière, vieille de cinq minutes au plus, et revérifie ce qui était en cours.

Avec une grosse bibliothèque, regardez `took_s` après un arrêt. Si vous relevez `HYDRANOS_STOP_TIMEOUT`, relevez aussi `stop_grace_period` et gardez-le au moins 10 s au-dessus. Plus de détails sur [[Exploiter Hydranos|Operating-Hydranos-FR]].

Un simple `docker stop hydranos` utilise aussi les 150 s. Pas `docker stop -t 10` : c'est le nombre que vous tapez qui l'emporte.

Les boutons de redémarrage de l'interface web (par exemple **Redémarrer maintenant** (*Restart now*) après une modification de moteur) arrêtent Hydranos de la même façon, puis comptent sur `restart: unless-stopped` pour le relancer. Sans politique de redémarrage, le conteneur reste arrêté. Voir [[Exploiter Hydranos|Operating-Hydranos-FR]].

### Optionnel : un health check

Vous pouvez ajouter celui-ci. Il ne demande pas de clé API, et utilise `bash` car l'image n'a ni `curl` ni `wget`. Si vous écrivez le vôtre, ne cherchez pas `healthy` seul : il correspond aussi à `unhealthy`.

```yaml
    healthcheck:
      test:
        - CMD
        - bash
        - -c
        - exec 3<>/dev/tcp/127.0.0.1/8199 && printf 'GET /health HTTP/1.0\r\n\r\n' >&3 && grep -qE '"status":"(healthy|degraded|starting)"' <&3
      interval: 60s
      timeout: 10s
      retries: 3
```

Le contrôle réussit pendant le chargement (`starting`), quand tout va bien (`healthy`) et quand un moteur a un problème (`degraded`). Il échoue quand la base de données ne répond pas, quand aucun moteur ne peut recevoir de pairs, en mode de secours, et quand rien ne répond. Retirez `degraded` du motif si vous voulez aussi être averti pour un seul moteur. Docker marque seulement le conteneur unhealthy ; il ne le redémarre pas. Les états sont expliqués sur [[Supervision & journaux|Monitoring-and-Logs-FR]].

Ce contrôle parle HTTP simple : si vous activez le HTTPS d'Hydranos, il échoue : retirez-le, ou écrivez-en un qui utilise `https://`.

## Volumes

| Chemin dans le conteneur | Contenu |
|---|---|
| `/config` | `default.toml` (fichier de configuration), `hydra.db` (le store, avec `-wal`/`-shm` à côté), `bench.db`, un dossier par moteur (`race/`, `hoard/`, et tout moteur supplémentaire) contenant `state.db` (état de reprise) et `resume/`, `hydranos.log`. Des profils de tas `jeprof.*` n'apparaissent que si vous envoyez SIGUSR1 au processus. |
| `/data` | Rien par défaut. Ce n'est qu'un point de montage pour vos données de torrents. |

Ce que sont le store et l'état de reprise, et en quoi ils diffèrent : [[Architecture|Architecture-FR]].

Au premier démarrage, Hydranos place ses réglages et sa base de données dans `/config`. C'est tout ce dossier que vous sauvegardez, conteneur arrêté : [[Exploiter Hydranos|Operating-Hydranos-FR]]. Le réglage `data_dir` pointe aussi vers `/config` ; il n'a rien à voir avec le montage `/data`.

**Il n'y a pas de chemin de sauvegarde par défaut.** Rien dans Hydranos n'écrit de lui-même dans `/data` : un torrent est refusé s'il n'a pas de chemin de sauvegarde ou une catégorie qui en a un. Créez des catégories dont les chemins de sauvegarde sont des **chemins du conteneur** situés dans un volume monté, par exemple `/data/race` et `/data/library`. Un chemin de sauvegarde hors de tout montage écrit dans la couche du conteneur et disparaît quand celui-ci est recréé. Voir [[Catégories & routage|Categories-and-Routing-FR]].

Si Sonarr, Radarr ou un autre outil lit les mêmes fichiers, montez le même dossier hôte au même chemin dans les deux conteneurs, pour que les chemins indiqués par Hydranos existent aussi de leur côté : [[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]]. Si vous venez de qBittorrent, gardez le chemin conteneur qu'il utilisait : [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]].

### Un seul montage parent, pour les hardlinks

Les hardlinks et les déplacements instantanés ne fonctionnent qu'à l'intérieur d'**un seul** montage. Linux les refuse entre deux montages, même quand les deux sont sur le même disque. Cela compte pour l'option **Duplicate data** et les déplacements d'Hydranos, et pour les hardlinks que Sonarr et Radarr créent à l'import.

Montez donc un seul dossier parent qui contient à la fois les téléchargements et les médias, au même chemin dans chaque conteneur :

```text
host:  /srv/data/torrents/...   /srv/data/media/...
mount: /srv/data:/data          in Hydranos AND in Sonarr/Radarr
```

Faites ensuite pointer les catégories Hydranos en dessous (par exemple `/data/torrents/tv`) et la bibliothèque des *arr sous `/data/media`. Deux montages séparés comme `/srv/downloads:/data/downloads` et `/srv/media:/data/media` font échouer tout lien et tout renommage entre eux.

## Utilisateur et permissions

Par défaut, le conteneur tourne en **root**, et tout ce qu'écrit Hydranos appartient à root.

Réglez `PUID` et `PGID` pour tourner sous votre propre utilisateur. À chaque démarrage, le conteneur :

1. utilise cet utilisateur et ce groupe pour Hydranos (si vous n'en réglez qu'un, l'autre vaut `1000`) ;
2. leur donne la propriété de `/config`. Réglez `HYDRANOS_SKIP_CHOWN=1` pour sauter cette étape si les permissions sont déjà bonnes ;
3. démarre Hydranos.

Il ne change **jamais** le propriétaire de `/data`, qui peut contenir des millions de fichiers. Assurez-vous que votre utilisateur peut écrire dans les dossiers vers lesquels pointent vos chemins de sauvegarde.

Si vous utilisez plutôt le `--user` de Docker, `PUID` et `PGID` sont ignorés (le journal indique `already running as uid <N>, ignoring PUID/PGID`) et vous devez régler vous-même le propriétaire de `/config`.

**Permissions des fichiers.** Les nouveaux fichiers ne peuvent normalement être modifiés que par l'utilisateur sous lequel tourne Hydranos (dossiers en `755`, fichiers en `644`). Si Sonarr ou Radarr doivent les renommer ou les supprimer, faites-les tourner avec les mêmes `PUID`/`PGID`. L'image n'a pas de réglage `UMASK`.

**Trouver vos ids.** Sur un hôte Linux, `id -u` et `id -g` (via SSH sur un NAS). Sur Unraid, utilisez `99`/`100` (voir plus bas). Sur Synology, le premier utilisateur créé a généralement l'uid `1026` et le groupe `users` est `100`, pas `1000` ; vérifiez avec `id` via SSH si vous le pouvez.

## Variables d'environnement

Lues uniquement par `entrypoint.sh` :

| Variable | Défaut | Effet |
|---|---|---|
| `PUID` | non définie | uid sous lequel tourner. Définir `PUID` ou `PGID` active l'abandon de privilèges. |
| `PGID` | non définie | gid sous lequel tourner. |
| `HYDRANOS_SKIP_CHOWN` | non définie | `1` saute le `chown -R` du dossier de configuration. Toute autre valeur, non. |
| `HYDRANOS_CONFIG_DIR` | `/config` | Dossier de configuration dans le conteneur. L'entrypoint passe toujours `--config <dir>/default.toml`, et une configuration fraîchement créée reçoit `data_dir = "<dir>"`. Montez votre volume là au lieu de `/config`. Les profils de tas vont toujours dans `/config/jeprof.*`. |
| `HYDRANOS_CAP_NET_ADMIN` | non définie | `1` conserve `CAP_NET_ADMIN` à travers l'abandon de privilèges `PUID`/`PGID`, comme capability ambiante héritée par `ip` et `wg`. Nécessaire au mode WireGuard géré quand `PUID`/`PGID` sont définis ; le conteneur doit aussi avoir `cap_add: NET_ADMIN`, sinon l'entrypoint affiche `CAP_NET_ADMIN not available, add --cap-add=NET_ADMIN for managed WireGuard and fwmark routing` et démarre sans. En root, `cap_add` seul suffit. Voir [WireGuard géré](Managed-WireGuard-FR). |
| `HYDRANOS_ENGINE_ID`, `HYDRANOS_ENGINES` | non définies | Interrupteurs du mode agent de la 3.x. L'entrypoint les refuse : il affiche `hydranos: ignoring <VAR>: the 3.x agent mode was removed in 4.x …` et démarre une instance normale sur `<dir>/default.toml`. Retirez-les pour faire taire le message ([Mettre à jour depuis la 3.x](Upgrading-from-3x-FR)). |

Le démon lui-même lit quelques variables de plus, dont `HYDRANOS_STOP_TIMEOUT` (le budget d'écriture à l'arrêt, 120 s par défaut, voir *Délai de grâce à l'arrêt* plus haut), `HYDRANOS_LOG_STDOUT` et `RUST_LOG`. Leur analyse exacte est décrite sur [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Unraid

Le dépôt ne fournit aucun template Unraid. Ajoutez le conteneur à la main : onglet **Docker** → **Add Container**, passez en vue avancée et remplissez (noms des champs Unraid tels qu'ils apparaissent habituellement ; non testé par le mainteneur) :

| Champ Unraid | Valeur |
|---|---|
| Name | `hydranos` |
| Repository | `ghcr.io/kheopsian/hydranos:v4.14.0` |
| Network Type | `Bridge` (derrière gluetun : voir *Unraid derrière gluetun* plus bas) |
| WebUI | `http://[IP]:[PORT:8199]/` |
| Extra Parameters | `--restart=unless-stopped --stop-timeout=150 --ulimit nofile=1048576:1048576` |
| Port (TCP) | Container `8199`, Host `8199` |
| Port (TCP) | Container `16171`, Host `16171` |
| Port (UDP) | Container `16171`, Host `16171` |
| Port (TCP) | Container `16172`, Host `16172` |
| Port (UDP) | Container `16172`, Host `16172` |
| Path | Container `/config`, Host `/mnt/<pool>/appdata/hydranos` (p. ex. `/mnt/cache/appdata/hydranos`) |
| Path | Container `/data`, Host un seul partage parent, p. ex. `/mnt/user/data` (le même mappage que dans Sonarr/Radarr, voir *Un seul montage parent, pour les hardlinks*) |
| Variable | `PUID` = `99` |
| Variable | `PGID` = `100` |

`99:100` correspond au `nobody:users` habituel d'Unraid, propriétaire normal des fichiers sur les partages utilisateur. Faites tourner Sonarr et Radarr avec les mêmes ids.

**Politique de redémarrage.** L'Autostart d'Unraid ne fait généralement que démarrer les conteneurs au démarrage du serveur. Les boutons de redémarrage de l'interface web d'Hydranos ont besoin que Docker relance le conteneur : sans `--restart=unless-stopped`, Hydranos reste arrêté après le premier clic.

**Délai d'arrêt.** `--stop-timeout=150` donne à Hydranos les 150 s dont il peut avoir besoin pour enregistrer. Pour limiter la taille du journal Docker comme dans le fichier compose, ajoutez `--log-opt max-size=128m --log-opt max-file=5`, sauf si vos réglages Docker le font déjà.

**Arrêt de l'array.** Quand vous arrêtez l'array ou le service Docker, Unraid arrête lui-même les conteneurs et peut appliquer son propre délai plutôt que les 150 s du conteneur (non testé par le mainteneur). Après un arrêt de l'array, vérifiez les dernières lignes du journal avec `docker logs hydranos 2>&1 | grep "shutdown flush"` : `shutdown flush complete` signifie que rien n'a été perdu. Si la ligne manque, arrêtez d'abord Hydranos à la main (onglet Docker → **Stop**, ou `docker stop -t 150 hydranos`), puis arrêtez l'array. Derrière gluetun, arrêtez Hydranos avant gluetun ; l'ordre n'affecte pas la sauvegarde elle-même, qui n'écrit que dans `/config`.

### Gardez /config hors de /mnt/user

**Placez `/config` sur un chemin de pool comme `/mnt/cache/appdata/hydranos`, pas sur `/mnt/user/...`** (déduit du code, non testé sur Unraid). `/mnt/user` se comporte comme un lecteur réseau, où les bases de données d'Hydranos sont plus lentes et moins en sécurité :

- la liste des torrents (`hydra.db`) est écrite plus lentement ;
- si vous y déplacez un `hydra.db` existant, il peut ne pas s'ouvrir, et Hydranos démarre en mode de secours ;
- **les fichiers de progression des moteurs (`<engine>/state.db`) n'y ont aucune protection.** C'est la raison principale de garder `/config` sur un chemin de pool.

Un partage « exclusive » (Unraid 6.12 et suivants) devrait se comporter comme un chemin de pool. `/data` peut être un partage utilisateur.

### Unraid derrière gluetun

Pour faire tourner Hydranos à l'intérieur d'un conteneur gluetun existant (le mode réseau **Gluetun** ; le mode WireGuard géré est l'autre voie, voir [[WireGuard géré|Managed-WireGuard-FR]]), modifiez le template ci-dessus comme suit. Les noms des champs Unraid varient selon les versions ; non testé par le mainteneur.

1. **Network Type** : `Container`, puis choisissez `gluetun` comme réseau de conteneur, si votre version d'Unraid le propose. Sinon, réglez Network Type sur `None` et ajoutez `--net=container:gluetun` dans **Extra Parameters**. Gardez-y `--restart=unless-stopped --stop-timeout=150` et l'ulimit.
2. **Supprimez toutes les lignes Port** du template hydranos. Un conteneur qui partage le réseau d'un autre n'a pas de ports à lui ; Docker refuse d'y publier des ports.
3. Dans le template **gluetun**, ajoutez à la place les lignes Port : `8199/tcp` pour l'interface web et les API, et les ports de pairs. Quel port de pairs ouvrir et comment le régler dans Hydranos (le port redirigé par le VPN) : [[VPN & sortie réseau|VPN-and-Egress-FR]].
4. **WebUI** : le lien `[IP]:[PORT:8199]` peut ne plus se résoudre une fois que le conteneur n'a plus de ports. Ouvrez directement `http://<your-unraid-ip>:8199/` ; il atteint Hydranos via le port publié par gluetun.
5. Sonarr, Radarr et autobrr joignent alors Hydranos à l'adresse d'Unraid sur le port 8199, pas via le nom `hydranos`.

## Synology et autres gestionnaires de conteneurs de NAS

Le **Container Manager** de Synology peut créer un **Project** à partir d'un fichier compose : collez le fichier compose ci-dessus, adaptez les chemins hôte (par exemple `/volume1/docker/hydranos` pour `/config` et `/volume1/data` pour `/data`) et les ids (voir *Trouver vos ids*). Passer par un projet conserve `stop_grace_period`, l'ulimit et le plafond des journaux, que l'assistant de conteneur unique n'expose peut-être pas (non testé par le mainteneur). Créez d'abord les dossiers hôte dans File Station.

## Derrière un conteneur VPN

Deux possibilités :

- **Dans gluetun.** Tout le conteneur Hydranos tourne dans l'espace de noms réseau du conteneur VPN (`network_mode: "service:gluetun"`), les ports étant publiés sur le conteneur VPN à la place. Avec le mode réseau **Gluetun**, Hydranos lit le port redirigé sur le serveur de contrôle de gluetun et le suit. La recette, et ce qu'elle protège ou non : [[VPN & sortie réseau|VPN-and-Egress-FR]].
- **WireGuard géré.** Hydranos monte lui-même un tunnel WireGuard par moteur, à partir d'un `.conf` de fournisseur ; le conteneur a besoin de `cap_add: NET_ADMIN` (voir les lignes commentées du fichier compose plus haut) : [[WireGuard géré|Managed-WireGuard-FR]].

Utilisateurs d'Unraid : voir *Unraid derrière gluetun* ci-dessus.

## Journaux

Hydranos écrit toujours son journal sur la console, ce qu'affiche `docker logs hydranos` (ou `docker compose logs -f hydranos`), plafonné par le bloc `logging:` ci-dessus.

Il ajoute **aussi** le même journal à `/config/hydranos.log`. Ce fichier tourne de lui-même à 128 MiB, en gardant quatre anciens fichiers (`hydranos.log.1` à `.4`), et occupe donc au plus environ 640 MiB. Définir `HYDRANOS_LOG_STDOUT` avec **n'importe quelle** valeur, `0` compris, désactive le fichier et ne laisse que la console. Voir [[Supervision & journaux|Monitoring-and-Logs-FR]].

## Mise à jour

1. Lisez les notes de version dans le [changelog](https://github.com/Kheopsian/Hydranos/blob/main/CHANGELOG.md).
2. Sauvegardez `/config`, conteneur arrêté ([[Exploiter Hydranos|Operating-Hydranos-FR]]).
3. Changez le tag dans votre fichier compose, p. ex. `:v4.14.0` → la nouvelle version.
4. `docker compose pull && docker compose up -d`

Compose arrête l'ancien conteneur avec votre `stop_grace_period`, l'état de reprise est donc écrit avant que le nouveau démarre. Sur Unraid, modifiez le tag dans Repository et cliquez sur **Apply**. Rien à l'intérieur du conteneur ne se met à jour tout seul.

Vous venez de la 3.x ? Le nom de l'image a changé : lisez d'abord [[Mettre à jour depuis la 3.x|Upgrading-from-3x-FR]].

## Le docker-compose.yml fourni

Le `docker-compose.yml` à la racine du dépôt fonctionne aussi, mais il utilise `:latest`, qu'une nouvelle version ne déplace pas : mettez plutôt un tag de version, comme plus haut.

Si quelque chose ne démarre pas, voir [[Dépannage|Troubleshooting-FR]].

## Étape suivante

Faites maintenant le *Premier démarrage* sur [[Installation & premier démarrage|Installation-and-First-Run-FR]] : ouvrez `http://<your-docker-host>:8199`, créez le compte admin et votre première catégorie. Faites-le avant que le port 8199 soit joignable depuis Internet ([[Sécurité & accès|Security-and-Access-FR]]).
