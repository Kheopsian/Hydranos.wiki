**🇬🇧 English**(Bare-Metal-Install) · **🇫🇷 Français**

# Installation bare-metal (sans Docker)

Pas envie de Docker ? Les releases tagguées fournissent un tarball Linux
autonome. L'UI web est embarquée dans le binaire : rien à traîner à côté -
juste deux binaires, une config et une unité systemd.

## Téléchargement

Récupère le tarball de ton architecture sur la page
[Releases](https://github.com/Kheopsian/Hydra/releases) :

- `hydra-vX.Y.Z-linux-amd64.tar.gz` (Intel/AMD)
- `hydra-vX.Y.Z-linux-arm64.tar.gz` (ARM, ex. Pi 4/5 ou VPS ARM)

Chacun a un `.sha256` pour vérifier : `sha256sum -c hydra-*.tar.gz.sha256`.

## Installer en service (recommandé)

```bash
tar xzf hydra-vX.Y.Z-linux-amd64.tar.gz
cd hydra-vX.Y.Z-linux-amd64
sudo ./install.sh
```

`install.sh` pose les binaires dans `/opt/hydra`, la config dans `/etc/hydra`,
les données dans `/var/lib/hydra`, crée un utilisateur système dédié `hydra`,
et fait `systemctl enable --now hydra`. Hydra démarre alors au boot et se
relance en cas de crash.

L'UI est sur `http://<host>:8199`. Ouvre-la : l'écran de premier lancement te
demande de créer le compte admin.

Cet écran ne répond qu'aux appels venant de la machine elle-même ou d'un réseau
privé. Il délivre la clé API en même temps que le compte : sans cette garde,
une instance exposée sur Internet avant que son propriétaire ait fini sa config
appartiendrait au premier qui la trouve.

**Sur une machine distante - seedbox, VPS - tu n'es pas en réseau privé : pose
le mot de passe sur l'hôte à la place.**

```bash
/opt/hydra/hydra reset-password '<nouveaumdp>' /etc/hydra/default.toml
systemctl restart hydra
```

> Le chemin de la config est **positionnel**, et `--config <chemin>` marche
> aussi. Ce qui ne marche pas, c'est de mettre le chemin avant la
> sous-commande : `hydra --config … reset-password …` est lu comme un
> démarrage du démon. Depuis la v3.61.5 il le dit, au lieu de démarrer en
> silence.

Connecte-toi ensuite avec l'identifiant de `[auth]` dans ta config, `admin` par
défaut.

Gère-le avec les commandes systemd habituelles :

```bash
systemctl status hydra
systemctl restart hydra
journalctl -u hydra -f          # logs en direct
```

## Le lancer à la main (sans systemd)

Pour un test rapide, un NAS sans systemd, ou ton propre superviseur :

```bash
./hydra --config ./default.toml.example
```

Hydra trouve son moteur (`hydra-engine`) placé à côté du binaire `hydra`
automatiquement. Pour le mettre ailleurs : `HYDRA_ENGINE_BIN=/chemin/hydra-engine`.

## Sans root (seedbox partagée)

`install.sh` exige root, ce qu'une seedbox partagée ne donne pas. Rien dans
Hydra n'en a besoin : pose les binaires et la config là où tu peux écrire.

```bash
mkdir -p ~/.local/bin ~/.config/hydra ~/hydra-data
cp hydra hydra-engine ~/.local/bin/
cp default.toml.example ~/.config/hydra/default.toml
# pointe data_dir vers un dossier qui t'appartient
sed -i 's#^data_dir = .*#data_dir = "'"$HOME"'/hydra-data"#' ~/.config/hydra/default.toml
~/.local/bin/hydra --config ~/.config/hydra/default.toml
```

Le mot de passe admin se pose pareil, en donnant ton propre chemin de config :

```bash
~/.local/bin/hydra reset-password '<nouveaumdp>' ~/.config/hydra/default.toml
```

Deux choses à savoir :

- **Rien ne pointe vers tes chemins par défaut.** Sans argument de chemin ni
  `HYDRA_CONFIG_DIR`, `reset-password` cherche `/config/default.toml`, qui
  n'existe pas ici. Exporte `HYDRA_CONFIG_DIR=~/.config/hydra` si tu préfères
  ne pas répéter le chemin.
- **Choisis des ports que tu as le droit d'ouvrir.** En dessous de 1024 il faut
  root ; les hébergeurs de seedbox allouent en général une plage. Règle
  `api_port` et les `listen_port` des moteurs en conséquence.

## Contenu du tarball

```
hydra                  # le binaire Go (UI + API, assets embarqués)
hydra-engine           # le moteur BitTorrent Typhon (Rust)
default.toml.example   # config d'exemple commentée
hydra.service          # l'unité systemd utilisée par install.sh
install.sh             # l'installeur ci-dessus
```

## Mise à jour

Télécharge le nouveau tarball, décompresse, et relance `sudo ./install.sh`. Il
met les binaires à jour en place et **ne touche jamais** à `/etc/hydra` ni
`/var/lib/hydra` : ta config, tes resume data et ton store de torrents sont
conservés.

## Notes

- **Les données vivent dans `/var/lib/hydra`** (le `data_dir` de la config),
  séparées des binaires - c'est cette séparation qui rend les MAJ sûres.
- Le même binaire fait toutes les topologies : ajoute `--front-only` ou
  `--agent-only ...` dans la ligne `ExecStart=` de `hydra.service` (ou la commande
  manuelle) pour un contrôleur ou un nœud agent au lieu d'un monolithe. Voir
  [[Topologies de déploiement|Deployment-Topologies-FR]].
- Derrière un VPN, pas besoin des acrobaties réseau de Docker - le process voit
  directement les interfaces de l'hôte. Voir [[Gluetun (VPN)|Gluetun-VPN-FR]]
  pour l'histoire des ports.

## Build depuis les sources

Nécessite Rust et Go 1.25 :

```bash
cargo build --release --manifest-path typhon-engine/Cargo.toml --bin typhon-engine
go build -ldflags="-s -w" -o hydra ./cmd/hydra
```

Puis place `typhon-engine/target/release/typhon-engine` à côté de `hydra` sous
le nom `hydra-engine` (ou pointe `HYDRA_ENGINE_BIN` dessus).
