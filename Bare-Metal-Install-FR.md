🇬🇧 [[English|Bare-Metal-Install]] · 🇫🇷 [[Français|Bare-Metal-Install-FR]]

# Installer sous Linux (bare metal)

*S'applique à Hydranos 4.4.*

Cette page est pour vous si vous voulez Hydranos sur un serveur Linux ou une seedbox sans Docker, géré par systemd.
À la fin, vous aurez téléchargé et vérifié la version, vous l'aurez installée avec le script fourni ou à la main, et vous saurez la mettre à jour et la désinstaller.

## Télécharger et vérifier

Chaque version publie une archive statique (musl) par architecture, chacune accompagnée d'un fichier SHA-256 :

| Machine (`uname -m`) | Fichier |
|---|---|
| `x86_64` | `hydranos-<tag>-linux-amd64.tar.gz` + `.sha256` |
| `aarch64` | `hydranos-<tag>-linux-arm64.tar.gz` + `.sha256` |

`<tag>` garde son `v` (`v4.14.0`). Téléchargez, vérifiez, décompressez :

```sh
VER=v4.14.0
ARCH=amd64        # arm64 sur aarch64
curl -fLO https://github.com/Kheopsian/Hydranos/releases/download/$VER/hydranos-$VER-linux-$ARCH.tar.gz
curl -fLO https://github.com/Kheopsian/Hydranos/releases/download/$VER/hydranos-$VER-linux-$ARCH.tar.gz.sha256
sha256sum -c hydranos-$VER-linux-$ARCH.tar.gz.sha256
tar xzf hydranos-$VER-linux-$ARCH.tar.gz
cd hydranos-$VER-linux-$ARCH
```

Le dossier contient :

| Fichier | Ce que c'est |
|---|---|
| `hydranos` | le démon : interface web, API et tous les moteurs, dans un seul processus |
| `hydranos-update` | l'outil de mise à jour (voir *Mise à jour*) |
| `default.toml.example` | le modèle de configuration (le même que celui que `hydranos` écrit lui-même quand le fichier de configuration manque) |
| `hydranos.service` | l'unité systemd |
| `install.sh` | l'installeur décrit ci-dessous |

`./hydranos --version` affiche la version. La ligne de commande est :

```text
usage: hydranos [--config <path/to/default.toml>] [--console]
       hydranos --version
       hydranos reset-password [- [path/to/default.toml]]
       hydranos hash-password [-]
The two password commands ask for the password, or read it from standard input.
```

`--help` l'affiche. Une option mal tapée n'arrête pas Hydranos : il affiche `hydranos: ignoring unknown argument …; starting anyway (see hydranos --help)` et démarre. Détails : [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]].

## Installer avec le script fourni

Lancez-le en root **depuis le dossier décompressé** (il copie les fichiers par nom relatif) :

```sh
sudo ./install.sh
```

Ce qu'il fait, dans l'ordre :

1. Crée l'utilisateur système `hydranos` (sans shell de connexion, home `/var/lib/hydranos`) s'il n'existe pas.
2. Crée `/opt/hydranos`, `/etc/hydranos` et `/var/lib/hydranos`, appartenant à `hydranos`.
3. Copie `hydranos` et `hydranos-update` dans `/opt/hydranos`.
4. À la première installation seulement, copie `default.toml.example` vers `/etc/hydranos/default.toml` et y règle `data_dir = "/var/lib/hydranos"`. Une configuration existante n'est jamais écrasée.
5. Installe `hydranos.service` dans `/etc/systemd/system/` **seulement si aucune unité n'y est encore**. Si la vôtre diffère de celle fournie, la vôtre est conservée et celle fournie est placée à côté sous le nom `hydranos.service.new` (`hydranos: kept your /etc/systemd/system/hydranos.service; the shipped one is at /etc/systemd/system/hydranos.service.new`). Il lance ensuite `systemctl daemon-reload` et `systemctl enable --now hydranos`.

Le résultat :

```mermaid
flowchart LR
    UNIT["hydranos.service"] -->|"ExecStart --config"| BIN
    subgraph OPT["/opt/hydranos"]
        BIN["hydranos"]
        UPD["hydranos-update"]
    end
    subgraph ETC["/etc/hydranos = dossier de configuration"]
        CFG["default.toml"]
        LOG["hydranos.log"]
        RACE["race/state.db<br/>race/resume/"]
        HOARD["hoard/state.db<br/>hoard/resume/"]
    end
    subgraph VAR["/var/lib/hydranos = data_dir"]
        STORE["hydra.db"]
        BENCH["bench.db"]
    end
    BIN --> CFG
    BIN --> LOG
    BIN --> RACE
    BIN --> HOARD
    BIN --> STORE
    BIN --> BENCH
    BIN -->|"données des torrents"| SP["vos chemins de sauvegarde"]
```

**Sauvegardez les deux dossiers.** `/etc/hydranos` contient les réglages, le journal et la progression de vos torrents ; `/var/lib/hydranos` contient la liste des torrents, avec chaque `.torrent`. Plus de détails sur les fichiers : [[Architecture|Architecture-FR]].

À la fin, le script affiche comment terminer :

- Créez le compte admin dans le navigateur. L'écran de premier démarrage ne répond qu'aux appelants de la même machine ou d'un réseau privé (voir [[Installation & premier démarrage|Installation-and-First-Run-FR]]).
- Sur un hôte distant, définissez plutôt le mot de passe depuis le shell, en root : `/opt/hydranos/hydranos reset-password - /etc/hydranos/default.toml` vous le demande (8 caractères au moins), puis `systemctl restart hydranos` (lu dans le code, non testé par le mainteneur).
- Son indication de mise à jour ne donne pas `--config`. Sans cette option, l'outil de mise à jour ne suit pas les réglages VPN ou proxy d'Hydranos : utilisez donc la commande complète de *Mise à jour*.

Le `install.sh` à la racine du dépôt est un **autre script** : il fait d'une nouvelle machine un nœud d'un Hydranos que vous avez déjà. Voir [[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]].

## Installer à la main

Même organisation que le script, étape par étape. Seul `hydranos` est indispensable ; ajoutez `hydranos-update` si vous voulez l'outil de mise à jour.

```sh
sudo useradd --system --home-dir /var/lib/hydranos --shell /usr/sbin/nologin hydranos
sudo install -d -o hydranos -g hydranos /opt/hydranos /etc/hydranos /var/lib/hydranos
sudo install -m 0755 hydranos hydranos-update /opt/hydranos/
sudo install -m 0644 -o hydranos -g hydranos default.toml.example /etc/hydranos/default.toml
sudo sed -i 's#^data_dir = .*#data_dir = "/var/lib/hydranos"#' /etc/hydranos/default.toml
```

À savoir :

- **L'utilisateur `hydranos` doit pouvoir écrire le fichier de configuration.** Hydranos y enregistre la clé API au premier démarrage, puis les réglages que vous changez dans l'interface web. S'il ne peut pas, il n'y a pas de clé et tout appel API est refusé.
- **Passez toujours `--config`.** Si le fichier n'existe pas, Hydranos l'y crée, avec un dossier `data` à côté. Sans `--config`, il cherche `/config/default.toml`, qui existe rarement sur un hôte Linux.
- **Chemins de sauvegarde.** Il n'y a pas de dossier de téléchargement par défaut. Chaque torrent a besoin d'un chemin de sauvegarde, généralement fourni par sa catégorie, et l'utilisateur `hydranos` doit pouvoir y écrire :
  ```sh
  sudo install -d -o hydranos -g hydranos /srv/torrents
  ```
- **Pare-feu.** Ouvrez les ports d'écoute des moteurs, en TCP **et** UDP (16171 pour race, 16172 pour hoard). Gardez le port 8199 sur votre réseau local ou derrière un tunnel. Le tableau complet des ports se trouve sur [[Installation & premier démarrage|Installation-and-First-Run-FR]].
- **Essayer d'abord sans root :** `./hydranos --config "$HOME/hydranos/default.toml"` tourne au premier plan avec tout sous `~/hydranos`. Arrêtez-le avec Ctrl+C (c'est un arrêt propre, voir plus bas).

Installez ensuite l'unité de la section suivante.

## L'unité systemd

L'unité livrée dans l'archive (et installée par le script) est celle à utiliser. Si vous installez à la main, copiez-la telle quelle :

```sh
sudo install -m 0644 hydranos.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now hydranos
```

```ini
# /etc/systemd/system/hydranos.service (as shipped)
[Unit]
Description=Hydranos BitTorrent client
Documentation=https://github.com/Kheopsian/Hydranos/wiki
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=hydranos
Group=hydranos
ExecStart=/opt/hydranos/hydranos --config /etc/hydranos/default.toml
# A restart asked from the UI exits with 75, which on-failure brings back.
Restart=on-failure
RestartSec=5
# On SIGTERM Hydranos tells the trackers it is leaving (5 s at most), then
# flushes every engine's resume data, in parallel, within
# HYDRANOS_STOP_TIMEOUT (120 s by default). Keep this above both, or systemd
# kills the flush and the next start re-checks what was already complete.
TimeoutStopSec=150
# Peer connections and files at scale -> raise the fd limit.
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

**Redémarrages.** Les boutons de redémarrage de l'interface web arrêtent Hydranos proprement, et `Restart=on-failure` fait que systemd le relance. `systemctl stop hydranos` l'arrête pour de bon.

**Durée d'arrêt.** Avant de quitter, Hydranos prévient les trackers et enregistre la progression de chaque torrent. Cela prend 130 s au pire (5 s pour finir les requêtes, 5 s pour les trackers, jusqu'à 120 s pour enregistrer), donc `TimeoutStopSec=150` laisse un peu de marge. Si systemd le tue avant, vous perdez jusqu'à cinq minutes de progression et les torrents concernés sont revérifiés. Pour voir combien de temps prennent vos enregistrements :

```sh
journalctl -u hydranos | grep "shutdown flush"
```

`shutdown flush complete took_s=…` donne la durée. `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved` signifie que le temps a manqué : augmentez `HYDRANOS_STOP_TIMEOUT` (`120`, `90s`, `2m`, `1m30s`, `1h`), et `TimeoutStopSec` avec, au moins 10 s au-dessus. La section suivante montre comment.

**Fichiers ouverts.** `LimitNOFILE=1048576` est élevé car chaque pair et chaque fichier ouvert compte.

**WireGuard.** Le mode **WireGuard, managed by Hydranos** demande une permission que ce service n'a pas par défaut (`CAP_NET_ADMIN`), et les paquets `iproute2` et `wireguard-tools`. D'ici là, l'onglet **Réseau** (*Network*) indique pourquoi il est refusé. Voir [[WireGuard géré|Managed-WireGuard-FR]].

### Vos modifications : utilisez un drop-in

`install.sh` conserve une unité existante (une unité fournie plus récente est déposée à côté sous le nom `hydranos.service.new`), mais les modifications se reportent plus facilement d'une mise à jour à l'autre dans un drop-in, auquel rien ne touche. Par exemple, un budget d'écriture plus long pour une grosse bibliothèque :

```sh
sudo mkdir -p /etc/systemd/system/hydranos.service.d
sudo tee /etc/systemd/system/hydranos.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment=HYDRANOS_STOP_TIMEOUT=5m
TimeoutStopSec=330
# WireGuard géré seulement (non testé par le mainteneur) :
# AmbientCapabilities=CAP_NET_ADMIN
EOF
sudo systemctl daemon-reload
sudo systemctl restart hydranos
```

### Journaux

`journalctl -u hydranos -f` suit le journal. Hydranos l'écrit aussi dans `/etc/hydranos/hydranos.log`, commence un nouveau fichier à 128 MiB et en garde quatre anciens. Pour ne garder que le journal systemd, ajoutez `Environment=HYDRANOS_LOG_STDOUT=1` à la section `[Service]` ; n'importe quelle valeur désactive le fichier, même `0`. Plus de détails : [[Supervision & journaux|Monitoring-and-Logs-FR]].

### Épingler un moteur à une interface

`bind_interface` fait passer tout le trafic d'un moteur par une interface réseau, par exemple un tunnel VPN `wg0`. Son fonctionnement et ce qu'il couvre sont sur [[VPN & sortie réseau|VPN-and-Egress-FR]]. Si le moteur n'écoute plus après ce réglage, votre noyau est peut-être antérieur à 5.7 : ajoutez `AmbientCapabilities=CAP_NET_RAW` au drop-in (non testé par le mainteneur). Hydranos peut aussi monter les tunnels lui-même : voir [[WireGuard géré|Managed-WireGuard-FR]].

## Premier démarrage

Ouvrez `http://<server>:8199/`. Sur un serveur sans écran, passez le port par un tunnel au lieu de l'ouvrir :

```sh
ssh -L 8199:127.0.0.1:8199 you@hydranos.example.org
```

puis allez sur `http://localhost:8199/`. Les étapes du premier démarrage (compte admin, clé API, première catégorie) sont les mêmes sur toutes les plateformes : voir *Premier démarrage* sur [[Installation & premier démarrage|Installation-and-First-Run-FR]].

## Mise à jour

Lisez d'abord les notes de version sur la [page des versions](https://github.com/Kheopsian/Hydranos/releases). Deux méthodes, qui conservent toutes deux votre configuration et vos données :

**Avec `hydranos-update`** (installé dans `/opt/hydranos` par le script) :

```sh
sudo /opt/hydranos/hydranos-update --dir /opt/hydranos --config /etc/hydranos/default.toml --check   # ce qui est installé, ce qui est disponible
sudo /opt/hydranos/hydranos-update --dir /opt/hydranos --config /etc/hydranos/default.toml           # télécharger, vérifier, remplacer
sudo systemctl restart hydranos
```

Donnez toujours `--dir` et `--config`. L'outil télécharge la dernière version (`--tag v4.14.0` pour une version précise, `--yes` pour sauter la question), la vérifie, et refuse de l'installer si la vérification échoue. Avec `--config`, il emprunte aussi la même route réseau qu'Hydranos, donc il respecte vos réglages VPN. Il ne redémarre **pas** Hydranos : l'ancienne version continue de tourner jusqu'au `systemctl restart`.

**Avec un nouveau téléchargement :** téléchargez-le et vérifiez-le comme plus haut, lancez `sudo ./install.sh` depuis le nouveau dossier, puis `sudo systemctl restart hydranos`. Le script conserve votre fichier de service et place le nouveau à côté sous le nom `hydranos.service.new` s'ils diffèrent.

Vous venez de la 3.x : les chemins, les noms et l'unité ont changé ; suivez [[Mettre à jour depuis la 3.x|Upgrading-from-3x-FR]]. Sauvegardes et détails de l'arrêt propre : [[Exploiter Hydranos|Operating-Hydranos-FR]].

## Désinstaller

```sh
sudo systemctl disable --now hydranos
sudo rm -rf /etc/systemd/system/hydranos.service /etc/systemd/system/hydranos.service.d
sudo systemctl daemon-reload
sudo rm -rf /opt/hydranos
# Seulement si vous ne voulez garder ni la configuration, ni le catalogue, ni l'état de reprise :
sudo rm -rf /etc/hydranos /var/lib/hydranos
sudo userdel hydranos
```

Vos données de torrents dans les chemins de sauvegarde ne sont pas touchées. Supprimer `/var/lib/hydranos/hydra.db` fait perdre le catalogue (chaque `.torrent` y est stocké, et nulle part ailleurs).

## Étape suivante

Faites maintenant le *Premier démarrage* sur [[Installation & premier démarrage|Installation-and-First-Run-FR]].
