[🇬🇧 English](Home) · **🇫🇷 Français**

# Wiki Hydra

Hydra est un démon BitTorrent auto-hébergé conçu pour **l'échelle et le seeding** :
un plan de contrôle en Go pilotant un moteur Rust dédié (« Typhon »). Il tient
**196k+ torrents** sur une seule instance, avec une UI web live en SSE, une API
REST native, et un shim compatible qBittorrent pour que ton montage
`*arr` / autobrr / cross-seed existant fonctionne tel quel.

Ce wiki couvre **comment le faire tourner** et les **cas limites** qui ne sautent
pas aux yeux à la lecture du README.

**Nouveau ici ?** Lis d'abord **[[Concepts|Concepts-FR]]** (5 minutes — le modèle
mental), puis va à
**[[Installation & premier démarrage|Installation-and-First-Run-FR]]** et
façonne-la à ton montage.

## Comprendre
- **[[Concepts|Concepts-FR]]** — les trois idées derrière Hydra : front vs agent, hoard vs race, comment lui parler.
- **[[Architecture|Architecture-FR]]** — le câblage : processus, sockets, persistance.

## Installer & mettre en place
- **[[Installation & premier démarrage|Installation-and-First-Run-FR]]** — Docker Compose, premier boot, login, premier torrent.
- **[[Installation bare-metal|Bare-Metal-Install-FR]]** — tourner sans Docker.
- **[[Installation Windows|Windows-Install-FR]]** — la voie `.exe`.
- **[[Modes réseau|Networking-Modes-FR]]** — direct, sortie SOCKS5, relais PROXY-v2, gluetun avec rebind de port à chaud.
- **[[Gluetun (VPN)|Gluetun-VPN-FR]]** — la recette complète pour tourner derrière un VPN.
- **[[Topologies de déploiement|Deployment-Topologies-FR]]** — monolithe, agent, front-only ; sharding ; lequel choisir.

## Utiliser au quotidien
- **[[Catégories & routage|Categories-and-Routing-FR]]** — placement, stratégie, et save-path par moteur.
- **[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]]** — download vs seed, `skip_checking`, et **recheck** des données sur disque.
- **[[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]]** — autobrr, Sonarr/Radarr, cross-seed.

## Référence
- **[[Référence de configuration|Configuration-Reference-FR]]** — les sections de `default.toml` et l'onglet Config.
- **[[Dépannage|Troubleshooting-FR]]** — les pièges que les gens rencontrent vraiment.
