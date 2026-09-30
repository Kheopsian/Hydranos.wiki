[🇬🇧 English](Home) · **🇫🇷 Français**

# Wiki Hydra

Hydra est un **client BitTorrent qui se pilote depuis ton navigateur**. Il
tourne en arrière-plan et son interface est une page web : la même installation
marche sur un NAS ou un serveur que tu ne regardes jamais, comme sur ton propre
PC, il y a une version Windows avec une icône dans la barre des tâches.

Il existe pour une situation précise : une bibliothèque devenue trop grosse pour
un client ordinaire, et que tu veux continuer à **seeder** plutôt que
télécharger une fois puis oublier.

Deux choses justifient le changement :

- **La taille.** Une seule instance tient quelques centaines de milliers de
  torrents et continue de les seeder, sur un processeur de bureau normal. La
  plupart des clients commencent à souffrir bien avant.
- **Rien d'autre n'a besoin de changer.** Hydra sait répondre comme s'il était
  qBittorrent : Sonarr, Radarr, autobrr ou cross-seed continuent de fonctionner
  sans être reconfigurés.

À l'intérieur, ce sont deux programmes : une partie en Go qui décide de ce qui
doit se passer, et un moteur Rust dédié (« Typhon ») qui parle réellement aux
autres pairs.

Ce wiki couvre **comment le faire tourner** et les **cas limites** qui ne sautent
pas aux yeux à la lecture du README.

**Nouveau ici ?** Lis d'abord **[[Concepts|Concepts-FR]]** : cinq minutes, et le
reste du wiki cesse d'être cryptique. Puis va à
**[[Installation & premier démarrage|Installation-and-First-Run-FR]]**.

## Comprendre
- **[[Concepts|Concepts-FR]]**, les trois idées derrière Hydra : front vs agent, hoard vs race, comment lui parler.
- **[[Architecture|Architecture-FR]]**, le câblage : processus, sockets, persistance.

## Installer & mettre en place
- **[[Installation & premier démarrage|Installation-and-First-Run-FR]]**, Docker Compose, premier boot, login, premier torrent.
- **[[Installation bare-metal|Bare-Metal-Install-FR]]**, tourner sans Docker.
- **[[Installation Windows|Windows-Install-FR]]**, la voie `.exe`.
- **[[Modes réseau|Networking-Modes-FR]]**, direct, sortie SOCKS5, relais PROXY-v2, gluetun avec rebind de port à chaud.
- **[[Gluetun (VPN)|Gluetun-VPN-FR]]**, la recette complète pour tourner derrière un VPN.
- **[[Topologies de déploiement|Deployment-Topologies-FR]]**, monolithe, agent, front-only ; sharding ; lequel choisir.

## Utiliser au quotidien
- **[[Catégories & routage|Categories-and-Routing-FR]]**, ce que décide une catégorie : le moteur (son mode) et le chemin de sauvegarde.
- **[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]]**, download vs seed, `skip_checking`, et **recheck** des données sur disque.
- **[[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]]**, autobrr, Sonarr/Radarr, cross-seed.

## Référence
- **[[Référence de configuration|Configuration-Reference-FR]]**, les sections de `default.toml` et l'onglet Config.
- **[[Dépannage|Troubleshooting-FR]]**, les pièges que les gens rencontrent vraiment.
