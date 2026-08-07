[🇬🇧 English](Installation-and-First-Run) · **🇫🇷 Français**

# Installation & premier démarrage

## Docker Compose (recommandé)

Une image prête est publiée sur GHCR : `ghcr.io/kheopsian/hydra`. Épingle une
version (`:v3.4.0`) en production ; `:latest` suit `main`.

```yaml
services:
  hydra:
    image: ghcr.io/kheopsian/hydra:latest
    container_name: hydra
    restart: unless-stopped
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
> ailleurs = le conteneur régénère le mot de passe admin et la clé API à
> **chaque** redémarrage. Voir [[Dépannage|Troubleshooting-FR]].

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
2. génère un **mot de passe admin** aléatoire, le hache en bcrypt dans `[auth]`
   et **affiche le clair une fois** dans les logs (niveau WARN, `username=admin
   password=…`).

Récupère ce mot de passe dans `docker logs hydra`, puis connecte-toi sur
`http://<host>:8199` en `admin`. Tu peux le changer ensuite depuis l'UI
(*Config → Account*). Les deux sont idempotents : un reboot avec le hash déjà en
place ne régénère rien.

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
