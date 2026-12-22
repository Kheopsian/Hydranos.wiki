🇬🇧 [[English|Home]] · 🇫🇷 [[Français|Home-FR]]

# Wiki Hydranos

*Écrit pour Hydranos 4.4, avec les principaux changements jusqu'à la 4.14.*

Hydranos est un client BitTorrent conçu pour garder en seed une très grande bibliothèque. Un seul programme (`hydranos`) fait tourner d'emblée deux moteurs : **race** pour les torrents qui ne font que passer (faire la course sur les nouvelles sorties, puis les laisser partir), et **hoard** pour les torrents que vous gardez (dans le doute, classez vos catégories en Hoard). Vous le pilotez depuis une interface web, une API REST native, une API compatible qBittorrent (Sonarr, Radarr, autobrr et cross-seed continuent donc de fonctionner) et un point d'accès MCP pour les clients IA. Les quatre répondent sur un seul port (8199 par défaut) et acceptent la même clé API. Hydranos peut aussi suivre le flux RSS d'un tracker, mettre en file et limiter les torrents par moteur, et placer chaque moteur derrière son propre tunnel VPN. Le vocabulaire est expliqué dans [[Concepts & glossaire|Concepts-FR]]. Cette page vous oriente vers la bonne page.

## Par où commencer

| Je suis… / Je veux… | Aller à |
|---|---|
| Sur Docker ou un NAS (Synology et similaires) | [Docker](Docker-Install-FR), puis *Premier démarrage* dans [Installation & premier démarrage](Installation-and-First-Run-FR) |
| Sur Unraid, éventuellement derrière gluetun | [Docker](Docker-Install-FR) (sections *Unraid* et *Unraid derrière gluetun*), puis [VPN & sortie réseau](VPN-and-Egress-FR) |
| Sur Linux sans Docker (systemd) | [Linux (bare metal)](Bare-Metal-Install-FR) |
| Sur un PC Windows (zip, icône de la zone de notification) | [Windows](Windows-Install-FR) |
| En train de remplacer qBittorrent derrière Sonarr/Radarr | [Migrer depuis qBittorrent](Migrating-from-qBittorrent-FR), puis [Shim qBittorrent & automatisation](qBittorrent-Shim-and-Automation-FR) |
| Sur Hydranos 3.x aujourd'hui | [Mettre à jour depuis la 3.x](Upgrading-from-3x-FR) |
| Sur Hydranos 4.3 aujourd'hui | [Mettre à jour de la 4.3 vers la 4.4](Upgrading-from-3x-FR#passer-de-la-43-à-la-44) |
| En train de seeder des données déjà présentes sur le disque | [Ajouter des torrents & données existantes](Adding-Torrents-and-Existing-Data-FR) |
| En train de récupérer les nouveaux épisodes depuis le flux RSS d'un tracker | [RSS et téléchargements automatiques](RSS-and-Automatic-Downloads-FR) |
| En train de plafonner les torrents actifs, d'arrêter le seed après un ratio ou une durée, de limiter le débit | [File d'attente, limites de partage et de débit](Queue-Share-and-Speed-Limits-FR) |
| En train de mettre un VPN devant | [VPN & sortie réseau](VPN-and-Egress-FR) (lisez-la avant de compter sur un tunnel) |
| En train de vouloir un tunnel WireGuard par moteur, monté par Hydranos à partir du `.conf` d'un fournisseur | [WireGuard géré](Managed-WireGuard-FR) |
| En train d'ouvrir des ports, de faire de la redirection de port | [Réseau : ports & redirection](Networking-Modes-FR) |
| En train de prévoir une grande bibliothèque ou plusieurs machines | [Topologies de déploiement](Deployment-Topologies-FR), puis [Nœuds & plusieurs machines](Nodes-and-Multiple-Machines-FR) |
| En train de le surveiller (santé, journaux) | [Supervision & journaux](Monitoring-and-Logs-FR) |
| En train de le collecter avec Prometheus, règles d'alerte | [Métriques Prometheus](Prometheus-Metrics-FR) |
| En train d'automatiser des règles de seed | [Workflows](Workflows-FR) |
| En train de le scripter, ou d'y brancher un client IA | [API REST](REST-API-FR) · [Serveur MCP](MCP-Server-FR) |
| Passer de la 4.4 à 4.13 vers la 4.14 | [Passer de la 4.4 à la 4.14](Upgrading-from-3x-FR#passer-de-la-44-à-la-414) |
| Servir l'interface web en HTTPS | [Sécurité & accès](Security-and-Access-FR#https) |
| Seeder par I2P (expérimental) | [VPN & sortie réseau](VPN-and-Egress-FR#moteurs-i2p-expérimental) |
| Reprendre une bibliothèque qBittorrent ou Transmission | [Ajouter des torrents & données existantes](Adding-Torrents-and-Existing-Data-FR) |
| En train de régler un problème | [Dépannage](Troubleshooting-FR), puis [Limites connues](Known-Limitations-FR) |

Nouvelle installation, étape par étape :

```mermaid
flowchart TD
    A{"Hydranos 3.x aujourd'hui ?"} -- oui --> U["Mettre à jour depuis la 3.x"]
    A -- non --> P{"Quelle plateforme ?"}
    P -- "Docker, NAS, Unraid" --> D["Installer avec Docker"]
    P -- "Linux avec systemd" --> L["Installer sous Linux (bare metal)"]
    P -- Windows --> W["Installer sous Windows"]
    D --> F["Installation et premier démarrage<br/>compte admin, première catégorie"]
    L --> F
    W --> F
    F --> Q{"Remplacer qBittorrent<br/>derrière Sonarr ou Radarr ?"}
    Q -- oui --> M["Migrer depuis qBittorrent"]
    Q -- non --> C["Catégories et routage"]
    M --> V{"VPN devant ?"}
    C --> V
    V -- oui --> E["VPN et sortie réseau"]
    V -- non --> K["Limites connues"]
    E --> K
```

## Ce qui a changé depuis la 4.4

Les changements que vous remarquerez le plus, jusqu'à la 4.14. Ce qu'il faut faire avant la mise à jour est sur [[Passer de la 4.4 à la 4.14|Upgrading-from-3x-FR#passer-de-la-44-à-la-414]].

- **HTTPS** : Hydranos peut servir l'interface web et l'API en HTTPS avec votre propre certificat. Voir [[Sécurité & accès|Security-and-Access-FR#https]].
- **Plus sûr par défaut** : la création du premier compte demande un code affiché dans le journal, les échecs de connexion répétés sont bloqués, `/metrics` demande la clé API, et un nom d'hôte public doit être déclaré. Voir [[Sécurité & accès|Security-and-Access-FR]].
- **Nœuds en HTTPS** : une machine enrôlée avec le script reçoit son propre certificat, et Hydranos refuse d'envoyer une clé en HTTP simple sur un réseau non déclaré de confiance. Voir [[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]].
- **Un peer id par torrent** : chaque torrent garde sa propre identité après un redémarrage ou un changement de moteur. Voir [[Trackers & annonces|Trackers-and-Announces-FR]].
- **I2P** (expérimental) : un moteur peut passer uniquement par I2P. Voir [[VPN & sortie réseau|VPN-and-Egress-FR#moteurs-i2p-expérimental]].

## Ce qui était nouveau en 4.4

Pour qui vient de la 4.3. Ce qui change pour une installation existante (clés désormais lues, nouvelles valeurs par défaut, code de sortie au redémarrage) est sur [[Mettre à jour de la 4.3 vers la 4.4|Upgrading-from-3x-FR#passer-de-la-43-à-la-44]] ; l'historique complet est dans le journal des modifications (*Liens du projet*).

- **RSS** : flux, dossiers et règles de téléchargement dans un nouvel onglet **RSS**, aussi par l'API qBittorrent (`rss/*`). Voir [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]].
- **File d'attente, limites de partage et de débit** : plafonds de téléchargements et de seeds par moteur, limites de ratio et de temps de seed (arrêter ou supprimer), plafonds d'envoi et de réception par torrent, par moteur et pour tout le client, et un choker facultatif. Voir [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].
- **Ordre de téléchargement** : priorités de fichiers (normale, haute, maximale), téléchargement séquentiel et première et dernière pièces d'abord. Voir [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR#ordre-de-téléchargement]].
- **Les cinq modes réseau sont réels** : Direct, WireGuard géré, Gluetun, SOCKS5 et SOCKS5 + relais PROXY-v2, avec un kill switch, l'épinglage d'interface d'un moteur qui couvre chacune de ses sockets, et une sortie séparée pour les requêtes propres du démon. Voir [[VPN & sortie réseau|VPN-and-Egress-FR]] et [[WireGuard géré|Managed-WireGuard-FR]].
- **Le shim rapporte les vrais chiffres** : Sonarr, Radarr et autobrr voient les vrais `uploaded` et `ratio`, donc leurs objectifs de seed agissent désormais. Voir [[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]].
- **Commandes corrigées** : les boutons de redémarrage de l'interface web arrêtent proprement, **Changer le mot de passe** (*Change password*) enregistre le mot de passe, `hydranos reset-password` existe, l'en-tête a **Se déconnecter** (*Sign out*), et les options **Mode**, sous-dossier (pas pour un magnet) et saut de la vérification de l'onglet d'ajout sont appliquées. Voir [[Exploiter Hydranos|Operating-Hydranos-FR]], [[Sécurité & accès|Security-and-Access-FR]], [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].

## Organisation du wiki

La barre latérale suit l'ordre de lecture d'un nouvel utilisateur.

- **Démarrer** : cette page, [[Concepts & glossaire|Concepts-FR]], [[Visite de l'interface web|Web-UI-Tour-FR]].
- **Installer** : [[Installation & premier démarrage|Installation-and-First-Run-FR]] (ports, premier démarrage), [[Docker|Docker-Install-FR]], [[Linux (bare metal)|Bare-Metal-Install-FR]], [[Windows|Windows-Install-FR]], [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]], [[Mettre à jour depuis la 3.x|Upgrading-from-3x-FR]].
- **Utiliser** : [[Catégories & routage|Categories-and-Routing-FR]], [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]], [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]], [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]], [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]], [[Drain race & graduation|Race-Drain-and-Graduation-FR]], [[Trackers & annonces|Trackers-and-Announces-FR]], [[Jobs, actions groupées & déplacement|Jobs-and-Moving-Data-FR]], [[Workflows|Workflows-FR]].
- **Intégrer** : [[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]], [[API REST|REST-API-FR]], [[Serveur MCP|MCP-Server-FR]].
- **Réseau et machines** : [[Topologies de déploiement|Deployment-Topologies-FR]], [[Réseau : ports & redirection|Networking-Modes-FR]], [[VPN & sortie réseau|VPN-and-Egress-FR]], [[WireGuard géré|Managed-WireGuard-FR]], [[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]].
- **Exploiter** : [[Exploiter Hydranos|Operating-Hydranos-FR]] (arrêt, redémarrage, sauvegarde, mises à jour), [[Supervision & journaux|Monitoring-and-Logs-FR]], [[Métriques Prometheus|Prometheus-Metrics-FR]], [[Sécurité & accès|Security-and-Access-FR]], [[Dépannage|Troubleshooting-FR]], [[Limites connues|Known-Limitations-FR]].
- **Référence** : [[Architecture|Architecture-FR]], [[Configuration : vue d'ensemble|Configuration-Reference-FR]], [[Config : démon, auth & global|Configuration-Global-FR]], [[Config : moteurs & drain race|Configuration-Engines-FR]], [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Ce que la 4.4 ne fait pas encore

Les manques sur lesquels vous risquez le plus de tomber. Chacun est expliqué sur la page liée ; la liste complète est sur [[Limites connues|Known-Limitations-FR]].

- Pas de recherche, pas de téléchargement sélectif (chaque fichier est toujours téléchargé : la priorité 0 est refusée), pas de limites de débit alternatives ni planifiées, un seul utilisateur. Voir [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]] et [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].
- Pas de positions dans la file : les appels de priorité répondent 409. Pour faire passer un torrent devant la file, utilisez **Forcer le téléchargement** (*Force download*) (le **Force Start** de Sonarr ou de Radarr fait de même). Voir [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].
- Enregistrer une règle RSS depuis le formulaire web efface les tags qu'elle avait reçus par l'API ou par un client qBittorrent, et le formulaire n'a pas de champ de priorité ni de tags. Voir [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]].
- L'interface web n'indique jamais si les pairs peuvent joindre un moteur ; lisez `GET /api/port-forward`. Voir [[Réseau : ports & redirection|Networking-Modes-FR]].

## Liens du projet

- Dépôt : [github.com/Kheopsian/Hydranos](https://github.com/Kheopsian/Hydranos)
- Versions publiées : [github.com/Kheopsian/Hydranos/releases](https://github.com/Kheopsian/Hydranos/releases)
- Journal des modifications : [CHANGELOG.md](https://github.com/Kheopsian/Hydranos/blob/main/CHANGELOG.md)
- Conformité BitTorrent (ce que le client envoie aux trackers, avec les tests qui le vérifient) : [docs/BITTORRENT-CONFORMANCE.md](https://github.com/Kheopsian/Hydranos/blob/main/docs/BITTORRENT-CONFORMANCE.md)
- Licence : GNU Affero General Public License v3.0 (AGPL-3.0)
