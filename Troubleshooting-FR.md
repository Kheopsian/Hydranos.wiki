[🇬🇧 English](Troubleshooting) · **🇫🇷 Français**

# Dépannage

Les pièges qu'on rencontre vraiment.

## Un ajout échoue avec `save path … is not writable`

Hydra vérifie la destination avant d'accepter un torrent, donc c'est refusé tout
de suite plutôt que de rester en *downloading* indéfiniment :

```
save path "/data/movies" is not writable (running as uid 99): ...permission denied
```

L'uid du message est celui sous lequel Hydra tourne réellement. Soit ce dossier
appartient à quelqu'un d'autre, soit tu as posé `PUID`/`PGID` sur une
installation dont les données ont été écrites quand le conteneur tournait en
root. Corrige les droits côté hôte :

```bash
chown -R 99:100 /chemin/vers/data
```

Voir [[Installation & premier démarrage|Installation-and-First-Run-FR]] pour tout
le détail PUID/PGID, avertissement de migration compris.

## Tout ce qu'Hydra écrit appartient à root

C'est le comportement par défaut : sans `PUID`/`PGID`, le conteneur tourne en
root. Pose-les si ta stack *arr doit hardlinker ou déplacer les fichiers d'Hydra
- et lis d'abord l'avertissement de migration, parce que les activer sur une
install existante rend les anciens fichiers inaccessibles.

## Les identifiants se régénèrent à chaque redémarrage

**Cause :** le volume de config n'est pas monté sur `/config` (au singulier).
L'image lit/écrit config, resume et store durable sous `/config` ; si tu montes
ton dossier ailleurs, chaque boot repart d'une config vide et régénère le mot de
passe admin et la clé API.
**Fix :** monte ton dossier hôte sur `/config` exactement. Récupère le mot de
passe admin dans `docker logs` après le premier boot (correct).

## L'import qBit / un qBittorrent LAN est injoignable (derrière un VPN)

**Cause :** quand Hydra tourne dans un conteneur VPN (gluetun), son egress sort
par le tunnel, donc il ne peut pas joindre un qBittorrent sur ton LAN (ex.
l'assistant d'import).
**Fix :** autorise le sous-réseau LAN en sortie de gluetun - sur le service
**gluetun** mets `FIREWALL_OUTBOUND_SUBNETS=192.168.x.0/24` (nom exact, pluriel,
avec le masque), puis `up -d`. Et rappelle-toi que `localhost` est le netns du
VPN, pas ton hôte - utilise l'IP LAN.

## Recheck / verify renvoie une erreur sur un torrent race

**Par design.** Verify/recheck est **hoard uniquement** - le moteur race n'a pas
de piece picker pour enregistrer la vérification par pièce. Recheck les torrents
que tu comptes seeder. Voir
[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].

## Le recheck rapporte `0/N` sur des données que je suis sûr d'avoir

Presque toujours un **décalage de save-path** - le fichier est un niveau de
dossier trop loin. Les single-file lisent `save_path/<nom>` ; les multi-file
lisent `save_path/<nom>/<fichiers…>`. Aligne le save-path sur l'emplacement réel.

## Le `recheck` qBit avec `hashes=all` ne fait rien

**Volontaire.** Un recheck de masse sur un hoard de 100k torrents serait une
tempête disque, donc `all` est ignoré. Passe des info-hashes explicites.

## Impossible de seeder sur les deux moteurs derrière un seul port VPN

**Un port forwardé sert un moteur** (deux moteurs = deux process, pas de partage
d'un port TCP inbound). Fais tourner un moteur par gluetun avec un contrôleur
front-only - voir [[Topologies de déploiement|Deployment-Topologies-FR]] et
[[Gluetun (VPN)|Gluetun-VPN-FR]].

## Les torrents se re-vérifient après un redémarrage, ou un torrent fini retombe à 0 %

Le moteur a été tué avant d'avoir pu flusher ses resume : Hydra est revenu sans
la trace des pièces qu'il avait déjà.

C'est presque toujours le timeout d'arrêt du superviseur, pas Hydra. Docker tue
un conteneur dix secondes après le SIGTERM par défaut, ce qui ne suffit pas pour
les deux moteurs. Pose `stop_grace_period: 30s` dans ton compose
(`--stop-timeout 30` avec `docker run`, `TimeoutStopSec=30` sous systemd) et
arrête-le avec `docker stop -t 30 hydra` plutôt qu'un `docker stop` nu.

Si le log montre `engine did not exit in time, killing it`, le moteur a aussi
dépassé son propre budget : augmente `HYDRA_STOP_TIMEOUT` (10 s par défaut, par
moteur) et garde la grace period au-dessus du double.
Voir [[Arrêter Hydra proprement|Installation-and-First-Run-FR]].

Une coupure de courant a le même effet et rien ne peut l'empêcher - les moteurs
flushent aussi toutes les cinq minutes, donc au pire tu perds cette fenêtre.

## L'UI est brièvement injoignable juste après un redémarrage

L'API monte **après** le chargement des moteurs. Sur un gros hoard ce rechargement
prend un peu (resume + import du store durable), donc laisse-lui une minute après
un restart avant que l'UI réponde. C'est normal et ça ne re-hash pas tes données.

## Le conteneur sort en `unexpected argument "hydra"` après une mise à jour

Ton `command:` compose répète le nom du binaire. L'entrypoint de l'image lance
déjà `hydra --config <config> "$@"`, donc `command:` ne porte que les **flags
supplémentaires** :

```yaml
command: ["--agent-only", "--agent-addr", ":9090"]   # et pas : hydra --config ... --agent-only
```

Avant la v3.99.0 ça n'échouait pas, ça échouait **en silence** : `flag.Parse`
s'arrête au premier argument positionnel et ignore tous les flags derrière lui,
donc `--agent-only` / `--front-only` ne prenaient jamais effet et le conteneur
démarrait en monolithe - l'agent n'ouvrait jamais son data-plane gRPC, le front
démarrait avec ses propres moteurs, et rien n'apparaissait dans les logs des
deux côtés. Hydra refuse maintenant de démarrer. Corrige le `command:` et il
démarre dans le rôle que tu voulais.

## Un nœud front-only n'affiche aucun agent, et ne dit rien

Vérifie que chaque bloc `[[agent]]` de la config du front a bien un **`name`**
en plus de son `addr`. Le nom est l'identité de l'agent pour le placement,
`agents.json` et l'UI : un bloc sans nom ne peut pas être dial. Jusqu'à la
v3.98.x il était ignoré en silence, ce qui ressemble exactement à un front sans
aucun agent configuré ; la v3.99.0 signale le bloc et le champ fautif.

## Le premier login web échoue / « auth not configured »

Le bloc `[auth]` n'a pas encore de `password_hash`. Sur une install neuve Hydra
en génère un et affiche le clair une fois dans les logs ; récupère-le là. Pour
poser le tien : `docker run --rm --entrypoint hydra <image> hash-password '<mdp>'`
et colle le hash dans `[auth] password_hash`.
