[🇬🇧 English](Installation-and-First-Run) · **🇫🇷 Français**

# Installation & premier démarrage

## Docker Compose (recommandé)

Une image prête est publiée sur GHCR : `ghcr.io/kheopsian/hydra`. Épingle une
version (`:v3.127.1`) en production ; `:latest` suit `main`.

```yaml
services:
  hydra:
    image: ghcr.io/kheopsian/hydra:latest
    container_name: hydra
    restart: unless-stopped
    stop_grace_period: 30s # laisse les moteurs flusher avant le kill -- voir plus bas
    ports:
      - "8199:8199"        # UI web / API
      - "16171:16171"      # port d'écoute race (à forwarder sur ta box)
      - "16172:16172"      # port d'écoute hoard
    volumes:
      - ./config:/config   # config, resume, store durable
      - /path/to/data:/data
```

> **La convention de volume est `/config` (au singulier).** L'image lit et écrit
> sa config, ses resume et son store durable sous `/config`. Monter ton dossier
> ailleurs = le conteneur repart de zéro à **chaque** redémarrage : nouvelle
> clé API, et le formulaire de premier démarrage qui redemande un compte admin. Voir [[Dépannage|Troubleshooting-FR]].

## Arrêter Hydra proprement

Hydra a besoin d'un moment pour s'arrêter. À la réception de SIGTERM il
sauvegarde son store durable, puis demande à chaque moteur, l'un après l'autre,
de flusher ses resume — la trace de quelles pièces sont déjà sur le disque.

Par défaut, Docker tue le conteneur **dix secondes** après le SIGTERM, pour le
conteneur entier. C'est trop court pour les deux moteurs : le flush est coupé,
et le démarrage suivant re-vérifie des pièces déjà complètes. Sur une grosse
instance c'est une longue passe de hash pour rien ; sur un torrent qui vient de
finir, il peut retomber à 0 %.

Donne-lui un vrai budget :

```yaml
services:
  hydra:
    stop_grace_period: 30s
```

Avec `docker run`, l'équivalent est `--stop-timeout 30`, et un arrêt ponctuel
s'écrit `docker stop -t 30 hydra`. Sous systemd (voir
[[Installation bare-metal|Bare-Metal-Install-FR]]), `TimeoutStopSec=30`.

Chaque moteur reçoit **10 secondes** de ce budget par défaut, et les deux sont
arrêtés l'un après l'autre — d'où un conteneur qui a besoin de plus du double de
la part d'un seul moteur. Le défaut convient à une instance ordinaire : une
passe de resume complète tourne à environ 36 000 torrents par seconde sur SSD.
Si tu tiens plusieurs centaines de milliers de torrents, augmente-le, et
augmente la grace period avec :

```yaml
services:
  hydra:
    stop_grace_period: 120s
    environment:
      HYDRA_STOP_TIMEOUT: 45s   # par moteur ; accepte "45s", "2m", ou juste 45
```

Si un moteur dépasse sa part, un avertissement apparaît dans le log — `engine
did not exit in time, killing it` — c'est le signal pour monter les deux
valeurs.

## Tourner en utilisateur non-root (PUID/PGID)

Par défaut le conteneur tourne en **root** : tout ce qu'il écrit — la config,
les resume, les données — appartient à `0:0`. En posant `PUID` et `PGID`, Hydra
abandonne ses privilèges au démarrage, ce dont Sonarr, Radarr et compagnie ont
besoin pour hardlinker ou déplacer ce qu'Hydra a téléchargé.

```yaml
services:
  hydra:
    environment:
      PUID: 1000      # id -u
      PGID: 1000      # id -g
```

Sur Unraid, le couple habituel est `PUID: 99` / `PGID: 100` (`nobody:users`).

Ce qui se passe au démarrage : le dossier de config est chowné vers cet
utilisateur (il est petit — config, resume, store), la limite de descripteurs de
fichiers est levée *avant* l'abandon des privilèges pour rester héritée, et le
démon comme les deux moteurs tournent sous ton utilisateur. Laisser les deux
variables vides conserve exactement le comportement précédent.

> ⚠️ **Basculer une installation existante de root vers PUID/PGID.** Tout ce
> qu'Hydra a déjà écrit appartient à `root`, et ton nouvel utilisateur ne peut
> pas y écrire. Hydra ne pourra plus terminer ses téléchargements, écrire ses
> resume ni recheck ces torrents — et ça échoue torrent par torrent, pas
> bruyamment au boot. **Chowne d'abord ton dossier de données**, puis pose les
> variables :
>
> ```bash
> chown -R 1000:1000 /chemin/vers/data
> ```
>
> Hydra ne le fait délibérément **pas** à ta place : un dossier de données peut
> contenir des millions de fichiers répartis sur plusieurs points de montage, et
> y toucher est ta décision, pas celle du conteneur. Le dossier de config, lui,
> est chowné automatiquement ; `HYDRA_SKIP_CHOWN=1` désactive même ça si tu as
> déjà réglé les permissions.

Si un ajout échoue avec `save path "…" is not writable (running as uid …)`,
c'est exactement ce qui s'est produit : la destination appartient à quelqu'un
d'autre.

**VPN avec un fwmark.** Abandonner les privilèges fait aussi perdre
`CAP_NET_ADMIN`, dont le routage par fwmark a besoin pour poser `SO_MARK` sur
les sockets sortantes. Si tu l'utilises, garde la capability :

```yaml
    environment:
      PUID: 1000
      PGID: 1000
      HYDRA_CAP_NET_ADMIN: 1
    cap_add:
      - NET_ADMIN
```

Sans les deux, Hydra démarre quand même et log que la capability manque — mais
le routage VPN par fwmark ne fonctionnera pas. Voir [[Gluetun VPN|Gluetun-VPN-FR]].

## Premier démarrage

Au premier lancement, sans identifiants configurés, Hydra :

1. génère une **clé API** aléatoire et l'écrit dans `default.toml`,
2. laisse `[auth] password_hash` vide, ce qui signifie *premier démarrage* :
   **aucun mot de passe n'est généré**, donc aucun ne peut être perdu ni fuiter
   par un log.

Ouvre `http://<host>:8199` et l'UI te demande de créer le compte admin. Ce
formulaire de premier démarrage n'est accepté que **depuis localhost ou un
réseau privé** — un nœud joignable depuis Internet ne peut pas se faire prendre
son compte par le premier arrivé.

Une fois le hash posé, il est posé : un redémarrage ne régénère rien.

> Un nœud `--agent-only` ne sert aucune UI web : il n'y a rien à configurer là.
> Son contrôle d'accès, c'est le jeton d'agent.

Si tu préfères poser le mot de passe toi-même :

```bash
docker run --rm --entrypoint hydra ghcr.io/kheopsian/hydra:latest hash-password 'tonmotdepasse'
# colle le hash bcrypt affiché dans [auth] password_hash de ./config/default.toml
```

## Ajouter ton premier torrent

Utilise le bouton **Add Torrent** de l'UI, ou pointe un outil d'automatisation
sur le [[shim qBittorrent|qBittorrent-Shim-and-Automation-FR]]. Si les données
existent déjà sur disque, lis d'abord
[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]]
— ça décide si Hydra fait confiance aux données ou les vérifie.

## Build depuis les sources

Nécessite Rust (2021+) et Go 1.25. Le `Dockerfile` multi-stage build les deux et
c'est le chemin recommandé ; voir le README pour les commandes `cargo`/`go build`
manuelles.
