🇬🇧 [[English|Installation-and-First-Run]] · 🇫🇷 [[Français|Installation-and-First-Run-FR]]

# Installation et premier démarrage

*Écrit pour Hydranos 4.4, avec les principaux changements jusqu'à la 4.14.*

Cette page s'adresse à toute personne qui installe Hydranos pour la première fois. Elle liste ce qu'il vous faut et les ports à ouvrir, vous aide à choisir entre Docker, Linux et Windows, puis détaille le premier démarrage, identique partout.

## Ce qu'il vous faut

- **Un dossier pour Hydranos lui-même.** Il contient les réglages (`default.toml`), le journal (`hydranos.log`) et la progression de chaque torrent. La liste de vos torrents est une base de données, le *store* (`hydra.db`), dans le dossier de données (`[daemon] data_dir`) : le même dossier sous Docker, `/var/lib/hydranos` avec le script Linux fourni, `data` à côté du fichier de configuration sous Windows. Gardez les deux sur un disque local.
- **Un dossier pour vos téléchargements.** Hydranos n'a **aucun chemin de sauvegarde par défaut** : chaque torrent va là où sa catégorie l'indique, ou dans un chemin que vous donnez. Le dossier doit seulement exister et être accessible en écriture par Hydranos.
- **Des ports ouverts**, listés ci-dessous.

Les pages par plateforme indiquent où se trouvent ces dossiers sur chaque plateforme. [[Architecture|Architecture-FR]] explique le rôle de chaque fichier.

## Ports

| Port | Protocole | Utilisé par | Qui doit pouvoir l'atteindre |
|---|---|---|---|
| 8199 | TCP | Interface web, API REST (`/api`), shim qBittorrent (`/api/v2`), serveur MCP (`/mcp`), `/health`, `/metrics` | Vous, votre navigateur, Sonarr/Radarr/autobrr/cross-seed, vos scripts. Gardez-le sur votre réseau local ou derrière un VPN/reverse proxy. |
| 16171 | TCP + UDP | moteur `race` : connexions aux pairs (TCP) et uTP (UDP, même numéro de port) | Les pairs BitTorrent. Redirigez-le depuis Internet pour les connexions entrantes. |
| 16172 | TCP + UDP | moteur `hoard` : connexions aux pairs (TCP) et uTP (UDP) | Les pairs BitTorrent. Redirigez-le depuis Internet. |
| au choix | TCP + UDP | chaque moteur supplémentaire, sur son propre `listen_port` | Les pairs BitTorrent. |
| 16371 / 16372 | TCP + UDP | `race` / `hoard` sur une machine enrôlée avec le script d'enrôlement de nœud (il écrit ces ports au lieu de 16171/16172) | Les pairs BitTorrent. Voir [Nœuds & plusieurs machines](Nodes-and-Multiple-Machines-FR). |

Les valeurs viennent du fichier de configuration : `[daemon] api_port`, `[race] listen_port`, `[hoard] listen_port`. Par défaut (`auto_port_forward = true`), Hydranos demande aussi à votre routeur de rediriger chaque port de moteur, **TCP et UDP** (NAT-PMP, puis UPnP ; NAT-PMP sous Linux uniquement). Quand le routeur ne répond pas, redirigez les deux à la main. Détails sur [[Réseau : ports & redirection|Networking-Modes-FR]].

## Choisir votre plateforme

Les trois font tourner le même binaire `hydranos`, avec la même interface web, les mêmes API et les mêmes moteurs. Choisissez celle qui correspond à la machine que vous avez déjà.

| | Docker | Linux (bare metal) | Windows |
|---|---|---|---|
| Artefact | image `ghcr.io/kheopsian/hydranos` (tag `v4.14.0`), linux/amd64 et linux/arm64 | `hydranos-v4.14.0-linux-<amd64\|arm64>.tar.gz` + `.sha256` | `hydranos-v4.14.0-windows-amd64.zip` + `.sha256` |
| Fichier de configuration | `/config/default.toml` (dans le conteneur) | `/etc/hydranos/default.toml` (script d'installation fourni) | `default.toml` à côté de `hydranos.exe` (par ex. `C:\Hydranos\default.toml`), ou le chemin que vous passez avec `--config` |
| Store (`hydra.db`) | `/config` (l'image règle `data_dir` sur le dossier de configuration) | `/var/lib/hydranos` | `data` à côté du fichier de configuration (par ex. `C:\Hydranos\data`) |
| Données des torrents | un dossier de l'hôte que vous montez, par ex. `/data` | n'importe quel chemin local | n'importe quel chemin local |
| Mode d'exécution | conteneur, `restart: unless-stopped` | service systemd `hydranos.service` | `hydranos.exe`, sans fenêtre de console, icône dans la zone de notification |
| Arrêt propre | `docker stop` (SIGTERM), dans le délai `stop_grace_period` | `systemctl stop hydranos` (SIGTERM), dans le délai `TimeoutStopSec` | **Quit Hydranos** depuis la zone de notification, ou Ctrl+C dans une console |
| Épinglage d'interface (`bind_interface`) | oui | oui | non (refusé : un moteur qui l'a reste hors du réseau) |
| WireGuard géré | oui, avec `cap_add: NET_ADMIN` | oui, avec `CAP_NET_ADMIN` et `ip`/`wg` installés | non |
| Mise à jour | tirer la nouvelle image, recréer le conteneur | `/opt/hydranos/hydranos-update` (installé par le script fourni) | `hydranos-update.exe`, ou **Check for updates** depuis la zone de notification |

**Laissez Hydranos s'arrêter tout seul.** Quand vous l'arrêtez proprement, il prévient les trackers et enregistre la progression de chaque torrent, ce qui peut prendre jusqu'à deux minutes environ avec une très grosse bibliothèque. S'il est tué avant (délai de Docker ou de systemd, **Fin de tâche** dans le Gestionnaire des tâches), il perd les dernières minutes de progression et revérifie les torrents concernés. Les boutons de redémarrage de l'interface web l'arrêtent proprement aussi, mais il faut que quelque chose le relance : une politique de redémarrage Docker ou systemd. Sous Windows, Hydranos se relance lui-même. Détails : [[Exploiter Hydranos|Operating-Hydranos-FR]].

Guides d'installation, sans ordre de préférence :

- [[Docker|Docker-Install-FR]] : Compose, Unraid, `PUID`/`PGID`.
- [[Linux (bare metal)|Bare-Metal-Install-FR]] : archive de release et systemd.
- [[Windows|Windows-Install-FR]] : zip, icône dans la zone de notification, lancement avec Windows.

Revenez ici pour le *Premier démarrage* une fois le processus lancé.

## Premier démarrage

Au tout premier démarrage, Hydranos crée son fichier de configuration s'il n'existe pas, génère une clé API et ouvre le port 8199. **Aucun compte admin et aucun mot de passe n'existent encore :** vous créez le compte vous-même dans le navigateur, avec un code de configuration à usage unique qu'Hydranos affiche dans son journal.

Pendant le chargement, la page montre un écran de démarrage qui disparaît tout seul, en quelques secondes sur une installation neuve. D'ici là, vous ne pouvez ni vous connecter ni créer le compte. Si **Créer le compte** (*Create account*) échoue avec `Setup failed (<status>)` ou `Hydranos is starting …`, attendez que l'écran de démarrage disparaisse et réessayez.

Ouvrez `http://<host>:8199` (par exemple `http://192.0.2.10:8199`, ou `http://localhost:8199` sur la même machine).

```mermaid
sequenceDiagram
    participant B as Navigateur
    participant H as hydranos sur le port 8199
    B->>H: GET /
    H-->>B: page de l'interface web
    B->>H: GET /api/setup
    H-->>B: needs_setup = true (pas encore de password_hash)
    Note over B: écran Bienvenue dans Hydranos
    B->>H: POST /api/setup avec nom d'utilisateur, mot de passe et code de configuration
    alt torrents encore en chargement
        H-->>B: refusé, le routeur de démarrage ne route que GET /api/setup
    else appelant hors loopback et hors réseau privé
        Note over H: d'abord le pair de la socket, puis la première adresse X-Forwarded-For
        H-->>B: 403 first-run setup only answers a local caller, run hydranos reset-password on the host
    else code de configuration absent ou faux
        H-->>B: refusé, le code est dans le journal
    else mot de passe de moins de 8 caractères
        H-->>B: 400 password must be at least 8 characters
    else accepté
        H->>H: écrit [auth] username et password_hash dans default.toml
        H-->>B: 200 avec status ok, username, api_key
    end
    Note over B: clé API stockée dans ce navigateur, la page se recharge
    B->>H: les appels API suivants portent l'en-tête X-Api-Key
    B->>H: tout POST /api/setup ultérieur
    H-->>B: 409 admin account already configured
```

### Créer le compte admin

La page affiche **Bienvenue dans Hydranos** (*Welcome to Hydranos*) avec le texte **Créez votre compte administrateur pour commencer.** (*Create your admin account to get started.*)

1. Choisissez une **Langue** (*Language*) si vous le souhaitez (cela recharge la page).
2. **Nom d'utilisateur** (*Username*) est prérempli avec `admin` ; changez-le si vous voulez. Un nom vide devient aussi `admin`.
3. Tapez un mot de passe dans **Mot de passe (8 caractères min.)** (*Password (min 8 characters)*) puis à nouveau dans **Confirmer le mot de passe** (*Confirm password*). Moins de 8 caractères est refusé.
4. Tapez le **code de configuration** (*Setup code*). Hydranos l'affiche dans son journal à chaque démarrage : `docker logs hydranos | grep 'setup code'` avec Docker, `journalctl -u hydranos | grep 'setup code'` avec systemd, ou `hydranos.log` à côté de `default.toml` sous Windows.
5. Cliquez sur **Créer le compte** (*Create account*).

Si le dossier de données est sur un stockage réseau, le même écran affiche un avertissement (**Configuration détectée sur un stockage réseau …** (*Config on network storage detected …*)), car la base de données y est moins en sécurité. Déplacez `data_dir` sur un disque local, ou gardez-en des sauvegardes.

Hydranos enregistre le nom d'utilisateur et une forme brouillée du mot de passe (un hachage) dans `default.toml`, puis la page se recharge et vous êtes connecté. Il y a un seul compte admin et pas d'autres utilisateurs. Sur un autre navigateur, l'écran **Hydranos login** demande le même nom d'utilisateur et le même mot de passe.

Sur une instance neuve, une fenêtre **Import an existing library** (qBittorrent / Transmission) peut s'ouvrir d'elle-même après le rechargement. Cliquez sur **Passer** (*Skip*) dans les deux cas. Si vous migrez depuis qBittorrent, lisez *Votre clé API* et *N'exposez pas le port 8199* ci-dessous, puis suivez [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]] au lieu des sections *Créer votre première catégorie* et *Ajouter votre premier torrent* : cette page vous dit quelles catégories créer pour qu'elles correspondent à votre ancien client.

> Envie d'un autre mot de passe plus tard ? Utilisez la carte **Changer le mot de passe** (*Change password*) sous **Config** (8 caractères au moins ; vous restez connecté). Mot de passe perdu ? Lancez `hydranos reset-password` sur l'hôte (`hydranos reset-password - chemin/vers/default.toml` si la configuration est ailleurs), puis redémarrez Hydranos. Détails par plateforme sur [[Sécurité & accès|Security-and-Access-FR]].

### Votre clé API

La clé API est ce qu'utilisent vos scripts et vos outils pour parler à Hydranos : l'API REST, le serveur MCP, et Sonarr ou Radarr si vous la préférez au mot de passe admin. Hydranos la génère au premier démarrage et l'écrit dans `default.toml`. Traitez-la comme un mot de passe : elle ouvre tout.

Pour la voir : **Config** › **Paramètres avancés (default.toml)** (*Advanced settings (default.toml)*) › **Général** (*General*) › `api_key` (avec un bouton de copie). Vous pouvez aussi la lire dans le fichier de configuration. Envoyez-la dans l'en-tête `X-Api-Key` :

```sh
curl -H "X-Api-Key: YOUR_API_KEY" http://192.0.2.10:8199/api/categories
```

Les exemples `curl` de cette page sont écrits pour un shell Linux ou macOS. Sous Windows, tapez `curl.exe` (dans PowerShell, `curl` tout court est une autre commande) et mettez toute la commande sur une seule ligne, sans les `\` de fin de ligne.

Si Hydranos ne peut pas écrire son fichier de configuration, aucune clé n'est générée et tout appel qui en demande une est refusé avec 401. Pire, si le fichier contient encore l'ancienne valeur d'exemple `change-me-in-production`, cette valeur publique continue de servir de clé. Corrigez les permissions du fichier et redémarrez.

### N'exposez pas le port 8199 avant cette étape

Tant que le compte admin n'existe pas, toute personne de votre réseau qui a le code de configuration du journal peut le créer et recevoir la clé API. Hydranos refuse les appelants venus d'Internet (403), avec deux choses à savoir :

- derrière un reverse proxy qui n'envoie **pas** `X-Forwarded-For`, ou tout autre élément qui remplace l'adresse du visiteur par une adresse privée, chaque visiteur a l'air local ;
- certaines adresses de VPN, comme celles de Tailscale (`100.64.0.0/10`), sont refusées : créez le compte depuis le réseau local ou la machine elle-même, ou utilisez `hydranos reset-password` sur l'hôte.

Créez donc le compte depuis chez vous **avant** de rediriger le port 8199 ou de le mettre derrière un reverse proxy public. Détails sur [[Sécurité & accès|Security-and-Access-FR]].

## Créer votre première catégorie

*Vous migrez depuis qBittorrent ? Sautez cette section et la suivante ; suivez plutôt [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]].*

Un torrent sans chemin de sauvegarde est refusé (`no save path: category "…" is unknown and no savepath was given`), et il n'y a pas de dossier par défaut. Le moyen le plus simple de donner un chemin de sauvegarde à chaque torrent est une **catégorie** : un nom, un **Mode** (`race` ou `hoard`, qui choisit le moteur) et un **Chemin d'enregistrement** (*Save Path*).

Dans l'interface web :

1. Ouvrez l'onglet **Catégories** (*Categories*) et cliquez sur **+ Nouveau** (*+ New*).
2. **Nom** (*Name*) : par exemple `movies`.
3. **Mode** : dans le doute, choisissez **Hoard**. Hoard sert aux torrents que vous gardez, et le drain race n'y touche jamais. Race sert à faire la course sur les uploads frais, et son drain automatique peut supprimer des torrents avec leurs données quand un disque se remplit. Les torrents importés depuis qBittorrent atterrissent aussi dans hoard. La différence est expliquée sur [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]].
4. **Chemin d'enregistrement** : un dossier où le processus peut écrire, **tel que Hydranos le voit** :

   | Plateforme | Exemple de chemin de sauvegarde |
   |---|---|
   | Docker | `/data/movies` (dans le conteneur, sur votre montage `/data`) |
   | Linux | `/srv/torrents/movies` |
   | Windows | `D:\Torrents\movies` |

5. Laissez **Passer vers (catégorie Hoard)** (*Graduate to (hoard category)*) vide pour l'instant, et cliquez sur **Enregistrer** (*Save*).

La même chose avec l'API REST (répond 201 avec la catégorie) :

```sh
curl -X POST http://192.0.2.10:8199/api/categories \
  -H "X-Api-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"movies","mode":"hoard","save_path":"/srv/torrents/movies"}'
```

Remplacez `/srv/torrents/movies` par le chemin de sauvegarde de votre plateforme, d'après le tableau ci-dessus.

Le mode doit être `race` ou `hoard` (casse indifférente) ; toute autre valeur est refusée avec 400 (`mode must be race or hoard, not "…"`). Les catégories, les tags et la règle de placement complète sont sur [[Catégories & routage|Categories-and-Routing-FR]].

## Ajouter votre premier torrent

1. Ouvrez l'onglet **+ Ajouter un torrent** (*+ Add Torrent*).
2. Choisissez votre catégorie dans **Catégorie** (*Category*). Son chemin de sauvegarde et son mode s'appliquent automatiquement.
3. Sélectionnez un fichier sous **Ou envoyer un .torrent** (*Or Upload .torrent*) (plusieurs fichiers sont acceptés). Avec **Prévisualiser le contenu avant d'ajouter** (*Preview contents before adding*) coché, la colonne de droite affiche les fichiers et les trackers, lus dans votre navigateur.
4. Cliquez sur **Ajouter un torrent** (*Add Torrent*).

Une ligne verte le confirme (**Added …** pour un fichier, **N torrents ajoutés** (*N torrents added*) pour plusieurs). Le torrent apparaît ensuite sur l'onglet **Race** ou l'onglet **Hoard**, selon le mode de la catégorie. Si des fichiers de ce torrent existent déjà dans le chemin de sauvegarde, Hydranos les vérifie d'abord par hachage et ne télécharge que ce qui manque ; sinon il télécharge tout.

Ne touchez pas pour l'instant à la section **Avancé : forcer le mode et le chemin** (*Advanced, override mode & save path*) : ses champs (**Chemin d'enregistrement**, **Mode**, **Put the payload in its own subfolder**, **Skip the hash check, the data is already on disk**, **Add without starting**) remplacent ce que décide la catégorie. Les magnets, les dossiers surveillés, le seed de données existantes sans vérification par hachage, et ces champs sont traités sur [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].

Le même envoi avec l'API REST :

```sh
curl -H "X-Api-Key: YOUR_API_KEY" \
  -F "file=@example.torrent" \
  -F "category=movies" \
  http://192.0.2.10:8199/api/torrents/upload
```

Le champ de fichier peut s'appeler `file`, `torrent` ou `torrents` ; les trois sont acceptés. La réponse est `{"info_hash":"…","name":"…","engine":"hoard","mode":"hoard"}` en cas de succès (`engine` est le moteur où le torrent est allé, `mode` le rôle de ce moteur), 409 avec `{"error":"…"}` quand le torrent est déjà ajouté, ou 400 avec `{"error":"…"}`.

## Vérifier que tout fonctionne

- **Chiffres de l'en-tête** : l'en-tête affiche la version, les débits **Envoi** (*Upload*) et **Téléchargement** (*Download*), et, dans une fenêtre de largeur bureau, **IP de sortie** (*Exit IP*), l'adresse publique sous laquelle les moteurs sont vus (cliquez dessus pour la rafraîchir).
- **Point de terminaison de santé**, sans clé :

  ```sh
  curl http://192.0.2.10:8199/health
  ```

  `status` vaut `starting` pendant le chargement, `healthy` quand tout va bien, `degraded` quand un moteur a un problème, et `unhealthy` (HTTP 503) quand la base de données ne répond pas ou qu'aucun moteur ne peut recevoir de pairs. Envoyez aussi votre clé API pour obtenir la liste des `problems` ; voir [[Supervision & journaux|Monitoring-and-Logs-FR]].
- **Journaux** : l'onglet **Journaux** (*Logs*) affiche les lignes récentes, avec des filtres et un mode **En direct** (*Live*). Les mêmes lignes vont dans `hydranos.log` dans le dossier de configuration (`/config/hydranos.log` sous Docker, `/etc/hydranos/hydranos.log` avec le script Linux fourni, `C:\Hydranos\hydranos.log` sous Windows avec la configuration dans `C:\Hydranos\default.toml`) et dans `docker logs`. La ligne `hydra API ready` signifie que le démarrage est terminé.
- **Pairs** : au bout de quelques minutes, un torrent en téléchargement affiche des pairs et un débit de téléchargement. S'il reste à zéro, vérifiez les ports des moteurs ci-dessus et [[Dépannage|Troubleshooting-FR]].

## Étapes suivantes

- Remplacer qBittorrent derrière Sonarr/Radarr : [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]].
- Découvrir les écrans : [[Visite de l'interface web|Web-UI-Tour-FR]].
- Organiser où vont les torrents : [[Catégories & routage|Categories-and-Routing-FR]].
- Ajouter des magnets, des dossiers surveillés ou des données que vous avez déjà : [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].
- Avant d'exposer quoi que ce soit sur Internet : [[Sécurité & accès|Security-and-Access-FR]].
- Quelque chose ne marche pas : [[Dépannage|Troubleshooting-FR]].
