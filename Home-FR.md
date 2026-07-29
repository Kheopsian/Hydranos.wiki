[🇬🇧 English](Home) · **🇫🇷 Français**

# Wiki Hydra

Hydra est un daemon BitTorrent auto-hébergé conçu pour **l'échelle et le
seeding** : un plan de contrôle en Go pilotant un moteur Rust dédié
(« Typhon »). Il tient **100k+ torrents** sur une seule instance, avec une UI web
en direct (SSE), une API REST native, et un shim compatible qBittorrent pour que
ton setup `*arr` / autobrr / cross-seed existant marche tel quel.

Ce wiki couvre **comment l'exploiter** et les **cas particuliers** qui ne sautent
pas aux yeux depuis le README. Si tu veux juste démarrer, va voir
[[Installation & premier démarrage|Installation-and-First-Run-FR]].

## Guides

- **[[Installation & premier démarrage|Installation-and-First-Run-FR]]** — Docker Compose, premier boot, login, ajout d'un torrent.
- **[[Architecture|Architecture-FR]]** — split front/agent, les deux moteurs, Typhon, persistance.
- **[[Modes réseau|Networking-Modes-FR]]** — direct, egress SOCKS5, relais PROXY-v2, gluetun avec rebind à chaud.
- **[[Gluetun (VPN)|Gluetun-VPN-FR]]** — la recette complète derrière un VPN : port qui tourne, accès LAN, topologie.
- **[[Topologies de déploiement|Deployment-Topologies-FR]]** — monolithe, agent, front-only ; sharding ; lequel choisir.
- **[[Catégories & routage|Categories-and-Routing-FR]]** — placement, stratégie, save-path par moteur.
- **[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]]** — download vs seed, `skip_checking`, et le **recheck** des données sur disque.
- **[[Shim qBittorrent & automatisation|qBittorrent-Shim-and-Automation-FR]]** — autobrr, Sonarr/Radarr, cross-seed.
- **[[Référence de configuration|Configuration-Reference-FR]]** — sections `default.toml` et l'onglet Config.
- **[[Dépannage|Troubleshooting-FR]]** — les pièges qu'on rencontre vraiment.

## Les concepts en une minute

- **Deux rôles de moteur.** Une session **race** (agressive, faible latence, pour
  les téléchargements chauds) et une session **hoard** (optimisée upload, pour le
  seeding longue durée), chacune réglée indépendamment. Tu peux lancer autant de
  moteurs supplémentaires que tu veux.
- **Tout est un `default.toml`.** La plupart des clés sont aussi éditables en
  direct depuis l'onglet **Config**.
- **Le shim qBit est la surface d'intégration.** Pointe autobrr / `*arr` /
  cross-seed sur `/api/v2/*` et ils traitent Hydra comme qBittorrent.

> Le moteur est hoard-first : certaines opérations (recheck/verify, changement de
> catégorie par torrent) sont **hoard uniquement** par design. Le moteur race est
> un chemin de download court et léger qui les omet volontairement.
