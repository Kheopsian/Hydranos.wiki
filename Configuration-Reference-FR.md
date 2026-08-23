[🇬🇧 English](Configuration-Reference) · **🇫🇷 Français**

# Référence de configuration

Hydra garde sa configuration dans un seul `default.toml` sous `/config`
(modèle : [`configs/default.toml`](https://github.com/Kheopsian/Hydra/blob/main/configs/default.toml)).
La plupart des réglages sont aussi modifiables depuis l'onglet **Config** : les
réglages scalaires s'appliquent à chaud ; ceux qui touchent un moteur écrivent
le fichier et proposent un bouton **Appliquer & redémarrer**.

## Qui garde quoi

À savoir avant d'aller chercher quelque chose au mauvais endroit :

- **Le TOML est la configuration du démon** - ports, limites, identifiants,
  surcharges d'annonce. Ce que vous décidez.
- **La base (`hydra.db`) garde tout ce qui décrit les torrents** - catégories,
  tags, ceux que vous avez arrêtés, les compteurs d'upload hérités d'un torrent
  supprimé, l'origine de votre bibliothèque importée, la disposition du contenu
  de chaque torrent, et depuis la v3.100.0 les données de reprise et la file de
  travaux.

Depuis la v3.50.0, les fichiers JSON par torrent ont disparu : ceux que vous
aviez sont importés au premier démarrage et renommés `*.migrated` - conservés,
pas supprimés, donc rien n'est perdu en cas de retour arrière. Deux petits
documents subsistent tout de même à côté de la base, écrits par l'UI et non à la
main : `categories.json` et `agents.json` (l'équivalent à chaud des blocs
`[[agent]]`, modifiable depuis le menu Agents sans redémarrage).

## Sections

| Section | Rôle |
|---|---|
| `[daemon]` | Hôte/port de l'API, `data_dir`, `api_key`, jeton d'agent, plafond de débit des déplacements |
| `[race]` | Moteur race (agressif) : ports, plafonds de connexions, sortie réseau, choking |
| `[race.custom_choking]` | Politique de choking fine du moteur race |
| `[hoard]` | Moteur hoard (seed) : mêmes clés que `[race]`, valeurs par défaut différentes |
| `[hoard.disk_slots]` | Régulation des slots de seed par disque (mode silencieux HDD) |
| `[auth]` | `username` + `password_hash` bcrypt (la connexion renvoie l'api_key) |
| `[race_drain]` | Purge automatique du disque race, par seuil ou par âge/ratio |
| `[arr_cleanup]` | Nettoyage Radarr/Sonarr |
| `[vpn_speedtest]` | Test périodique de la capacité de sortie contre un serveur iperf3 |
| `[proxy]` | SOCKS5 utilisé par l'orchestrateur lui-même (sonde d'IP publique, speedtest) |
| `[notify]` | Notifications par webhook Discord |
| `[bench]` | Rétention et échantillonnage de la base de télémétrie |
| `[announce_passkeys]` | Surcharge de passkey par tracker |
| `[announce_clients."<host>"]` | Usurpation de client par tracker (préfixe peer_id + User-Agent) |
| `[announce_secondary_stats]` | Mode des stats de l'annonce secondaire double-pile, par tracker |
| `[announce_ip_modes]` | Famille d'adresses des annonces, par tracker |
| `[[agent]]` | Hôtes de moteurs distants, pour les installations multi-nœuds |
| `[[engine]]` | Liste explicite de moteurs, en remplacement du couple `[race]`/`[hoard]` |

Le modèle livré contient les sections courantes ; le reste est optionnel et n'a
besoin d'exister que si vous l'utilisez.

## `[daemon]`

| Clé | Défaut | Rôle |
|---|---|---|
| `api_host` | `0.0.0.0` | Adresse d'écoute de l'interface web et de l'API REST |
| `api_port` | `8199` | Port de l'UI, de l'API native et du shim qBittorrent |
| `api_key` | *(générée)* | `X-Api-Key` pour `/api/*`. Vide (ou l'ancien `change-me-in-production`) = régénérée au démarrage et réécrite |
| `agent_token` | *(vide)* | Jeton porteur exigé par le plan de données d'un agent. `--agent-token` et `$HYDRA_AGENT_TOKEN` le surchargent. Vide partout = le plan de données sert **sans authentification** |
| `data_dir` | `/config` | Emplacement du store, des données de reprise et des logs |
| `create_torrent_folder` | `false` | Encapsuler les torrents mono-fichier dans un dossier dédié |
| `update_check_disabled` | `false` | Ne plus interroger GitHub pour une nouvelle version |
| `move_max_mb_per_sec` | `200` | Plafond de débit d'une copie de données, en Mo/s. Un `0` explicite = sans plafond ; absent = 200. N'affecte que les déplacements qui changent de système de fichiers - sur le même FS c'est un renommage, qui ne copie rien |

## `[race]` et `[hoard]`

Les deux sections acceptent les mêmes clés ; seules les valeurs par défaut
diffèrent. `race` est réglé pour des téléchargements agressifs à faible latence,
`hoard` pour du seed de masse dans la durée.

### Écoute et famille d'adresses

| Clé | race | hoard | Rôle |
|---|---|---|---|
| `listen_port` | `16171` | `16172` | Port TCP/uTP auquel les pairs se connectent |
| `listen_interfaces` | *(vide)* | *(vide)* | Adresses d'écoute explicites |
| `bind_interface` | *(vide)* | *(vide)* | **Nom** d'interface (ex. `wg0`), résolu en son IP au démarrage du moteur |
| `enable_ipv6` | `false` | `false` | Ajoute un écouteur v6 à côté du v4 et accepte les pairs v6 offerts par les trackers et PEX. Les pairs v4 gardent leurs adresses v4 dans tous les cas |
| `listen_port_proxy_v2` | `0` | `0` | Second écouteur TCP parlant le PROXY protocol v2 de HAProxy (vraie IP du pair dans l'en-tête). `0` = désactivé |
| `listen_addr_proxy_v2` | *(vide)* | *(vide)* | Adresse de bind explicite pour cet écouteur. Vide = joker `[::]`, qui peut choisir la mauvaise source avec plusieurs adresses v6 |
| `proxy_v2_trusted_sources` | *(vide)* | *(vide)* | Adresses autorisées à lui parler en PROXY v2 |

### Sortie réseau : pairs, annonces, VPN

| Clé | Défaut | Rôle |
|---|---|---|
| `socks5_outbound_host` / `_port` / `_user` / `_pass` | *(vide)* | SOCKS5 pour les **connexions vers les pairs uniquement** |
| `announce_proxy` | *(vide)* | SOCKS5 pour les **annonces aux trackers** (`socks5h://user:pass@host:port`). Délibérément distinct de `socks5_outbound_*`, que les annonces ne consultent jamais - ne régler que ces clés-là laisse annoncer depuis l'adresse de la machine, et le tracker l'enregistre. **Les trackers UDP sont sautés tant que cette clé est active** : SOCKS5 ne porte que du TCP, et un datagramme direct divulguerait justement l'adresse que vous cachez |
| `announce_ip` | *(vide)* | Adresse annoncée dans le paramètre BEP-7 `ip=`. Vide laisse le tracker observer l'adresse source, ce qui est correct dès lors que les annonces sortent déjà par le chemin où les pairs vous joignent. À régler seulement si les deux diffèrent **et** que le tracker honore le paramètre - beaucoup l'ignorent |
| `announce_rate_limit` | `0` | Annonces par seconde, `0` = illimité. Un gros hoard annonce par vagues ; derrière un VPN cette vague est une rafale de nouveaux flux dans un seul tunnel, et certains fournisseurs en étranglent la queue. Valeurs fractionnaires acceptées (`0.5` = une toutes les deux secondes) |
| `max_dials_per_sec` | `0` | Nouvelles connexions sortantes vers des pairs par seconde, `0` = illimité. `announce_rate_limit` seul ne suffit pas : une annonce demande 200 pairs et le moteur les appelle tous, donc 20 annonces/s font encore des milliers de flux par seconde. C'est ce réglage qui borne ce que le tunnel voit réellement |
| `start_paused` | `false` | Retient le trafic sortant de la session au démarrage - aucune annonce, aucun appel - jusqu'à libération depuis l'UI ou l'API. Pour les grosses bibliothèques derrière un VPN, où c'est la vague de démarrage qui fait tomber le tunnel. Uniquement au niveau du processus : la libération ne relance jamais les torrents que vous avez mis en pause volontairement |
| `gluetun_port_forward` | `false` | Prend le port d'écoute depuis gluetun au lieu de `listen_port`. Tant que c'est actif, annonces et appels sont **retenus au démarrage** jusqu'à connaître le port - annoncer d'abord publierait un port mort à tous les trackers pour un cycle entier |
| `gluetun_url` | `http://127.0.0.1:8000` | Serveur de contrôle de gluetun |
| `gluetun_api_key` | *(vide)* | Clé de ce serveur ; les versions récentes de gluetun refusent toute requête sans elle. Le rôle a besoin de `GET /v1/portforward` |

### Limites et délais

| Clé | race | hoard | Rôle |
|---|---|---|---|
| `max_connections` | `4000` | `8000` | Connexions de pairs pour la session |
| `max_uploads_per_torrent` | `100` | `20` | Slots d'upload simultanés par torrent |
| `upload_rate_limit` | `0` | `0` | Plafond d'upload en octets/s, `0` = illimité |
| `peer_timeout` | `30` | `90` | Secondes avant d'abandonner un pair qui ne répond pas |
| `inactivity_timeout` | `20` | `90` | Secondes avant de fermer une connexion inactive |
| `active_seeds` | `50` | `-1` | Torrents en seed simultanés, `-1` = sans limite |
| `active_limit` | `100` | `-1` | Torrents actifs au total, `-1` = sans limite |
| `active_downloads` | `20` | `-1` | Torrents en téléchargement simultanés, `-1` = sans limite |
| `file_pool_size` | `500` | `5000` | Descripteurs de fichiers gardés en cache |

### `[race.custom_choking]`

Quels pairs le moteur race déchoke, et à quelle fréquence il reconsidère.

| Clé | Défaut | Rôle |
|---|---|---|
| `enabled` | `true` | Utiliser l'algorithme maison plutôt que celui d'origine |
| `tick_interval_seconds` | `2.0` | Fréquence de recalcul de l'ensemble déchoké |
| `strategy` | `rarity_captive` | Stratégie de sélection |
| `max_unchoked` | `30` | Pairs déchokés simultanément |
| `rarity_weight` | `0.7` | Poids de la rareté des pièces manquantes d'un pair |
| `speed_weight` | `0.3` | Poids de la vitesse mesurée du pair |

### `[hoard.disk_slots]`

Avancé, désactivé par défaut : limite le nombre de torrents qui seedent depuis
chaque disque physique, pour qu'une grappe mécanique reste calme au lieu de
faire battre toutes les têtes en même temps.

| Clé | Défaut | Rôle |
|---|---|---|
| `enabled` | `false` | Activer la régulation |
| `default_max_active` | - | Torrents actifs par disque, quand le disque n'a pas d'entrée à lui |
| `super_seed_threshold` | - | Au-dessus de cette demande, un torrent garde son slot |
| `cycle_seconds` | - | Fréquence de rotation des slots |
| `pause_cooldown_sec` | - | Durée minimale de pause d'un torrent qui vient de perdre son slot |
| `wake_cooldown_sec` | - | Durée minimale avant qu'un torrent réveillé puisse être remis en pause |
| `warmup_sec` | - | Délai de grâce accordé à un torrent fraîchement réveillé |
| `wake_aging_bonus_per_min` | - | Priorité gagnée par minute d'attente, pour que rien ne meure de faim |
| `[[hoard.disk_slots.disk]]` | - | Un bloc par disque : `key`, `type`, `max_active`, `wake_below` |

## `[race_drain]`

Empêche le disque de travail du race de se remplir. Deux déclencheurs
indépendants : la pression disque, et une politique d'âge/ratio.

| Clé | Défaut | Rôle |
|---|---|---|
| `enabled` | `true` | Activer la purge |
| `check_interval_seconds` | `60` | Fréquence de vérification de l'espace libre |
| `race_path` | `/race` | Le disque surveillé |
| `high_watermark_pct` | `95` | Commencer à évincer au-dessus de ce taux d'occupation |
| `low_watermark_pct` | `85` | Arrêter d'évincer une fois repassé en dessous |
| `min_age_minutes` | `10` | Ne jamais évincer un torrent plus jeune que ça |
| `age_ratio_enabled` | `false` | Activer le déclencheur âge/ratio, indépendamment des seuils ci-dessous |
| `max_age_hours` | `0` | Âge à partir duquel un torrent devient éligible |
| `min_ratio` | `0` | Ratio en dessous duquel un torrent devient éligible |
| `age_ratio_mode` | `and` | `and` = les deux conditions, `or` = l'une ou l'autre |
| `age_ratio_action` | `delete` | `delete`, ou `hoard` pour faire passer le torrent dans l'ensemble de seed |
| `add_block_enabled` | `true` | Refuser les nouveaux ajouts race quand le disque est (presque) plein |
| `reserve_free_gb` | `0` | Espace à garder libre pour ce garde-fou |

## `[arr_cleanup]`, `[vpn_speedtest]`, `[proxy]`, `[notify]`

| Section | Clé | Défaut | Rôle |
|---|---|---|---|
| `[arr_cleanup]` | `radarr_url`, `radarr_api_key`, `sonarr_url`, `sonarr_api_key` | *(vide)* | Où joindre vos instances `*arr` |
| | `min_score` | `0.6` | Confiance de correspondance en dessous de laquelle un candidat au nettoyage est laissé tranquille |
| `[vpn_speedtest]` | `enabled` | `false` | Lancer le test de sortie périodique |
| | `iperf3_server`, `iperf3_port` | *(vide)* | Serveur cible |
| | `interval_secs`, `duration_secs` | - | Fréquence, et durée de chaque passe |
| `[proxy]` | `socks5_host`, `socks5_port`, `socks5_user`, `socks5_pass` | *(vide)* | SOCKS5 utilisé par l'**orchestrateur** - sonde d'IP publique et speedtest - pour que l'IP rapportée et la bande passante mesurée correspondent au chemin réellement emprunté par les torrents |
| `[notify]` | `enabled` | `false` | Envoyer des notifications Discord |
| | `webhook_url` | *(vide)* | Le webhook |

## `[bench]`

Bornes de `bench.db`, la base de télémétrie derrière l'onglet Benchmark.

| Clé | Défaut | Rôle |
|---|---|---|
| `enabled` | `true` | `false` arrête toutes les écritures bench. Les lectures continuent sur ce qui est déjà stocké |
| `retention_days` | `365` | Rétention des tables à faible débit. Négatif = tout garder |
| `race_snapshot_retention_days` | `7` | Rétention de `race_snapshots`, qui écrit une ligne par torrent en race et par échantillon, et atteindrait plusieurs Go sous la fenêtre d'un an |
| `snapshot_interval_secs` | `5` | Cadence d'échantillonnage du race |
| `prune_interval_mins` | `60` | Fréquence d'exécution de la rétention |
| `vacuum` | `false` | Récupérer l'espace du fichier après une purge. Désactivé par défaut : `VACUUM` réécrit toute la base et demande autant d'espace libre |

## Surcharges d'annonce

Quatre tables par tracker, toutes indexées par un **hôte**. La correspondance
est exacte ou sur une frontière de point, la clé la plus longue d'abord - donc
`tr4ker.net` couvre aussi `tk.tr4ker.net`, et une clé plus précise l'emporte
toujours sur une plus courte :

```toml
[announce_passkeys]
"tracker.example.org" = "votre-passkey"

[announce_clients."t.myanonamouse.net"]
peer_id_prefix = "-qB5220-"      # exactement 8 caractères
user_agent = "qBittorrent/5.2.2"

[announce_secondary_stats]
"tracker.example.org" = "zero"   # zero | off | clone (défaut)

[announce_ip_modes]
"tracker.example.org" = "v4"     # v4 | v6 | auto (défaut)
```

Elles se règlent aussi par l'API (`POST /api/announce/passkeys`, `/clients`,
`/secondary-stats`, `/ip-modes`), qui les applique à l'annonce suivante et les
réécrit ici.

- `secondary_stats = "zero"` compte sur les trackers qui somment les
  statistiques par peer_id : sans ça, l'annonce double-pile compte vos
  téléchargements deux fois.
- `ip_modes` vaut `auto` par défaut : une annonce par famille disponible, même
  peer_id, comme le fait libtorrent, pour que le tracker garde **un** pair
  joignable aux deux adresses. Ne forcer `v4` ou `v6` que pour un tracker qui
  compte les deux adresses comme deux pairs, ou qui plafonne les pairs par
  compte.

## `[[agent]]` et `[[engine]]`

Les blocs `[[agent]]` décrivent les nœuds distants que le front appelle. Les
moteurs du nœud lui-même n'ont pas besoin d'entrée.

| Clé | Rôle |
|---|---|
| `name` | Nom affiché |
| `addr` | `hôte:port` du plan de données de l'agent |
| `token` | Jeton porteur, correspondant à l'`agent_token` de ce nœud |
| `tls_ca` | CA du transport. Vide = en clair |
| `[[agent.engine]]` | Exceptions éparses par moteur au profil de la flotte, indexées par l'`id` du moteur |

Les blocs `[[engine]]` remplacent le couple `[race]`/`[hoard]` quand un nœud
fait tourner un ensemble arbitraire de moteurs. Chacun prend un `id`, un `role`
(`race` ou `hoard`) et toutes les clés des tables de session ci-dessus. **Dès
qu'un bloc `[[engine]]` est présent il l'emporte**, et `[race]`/`[hoard]` sont
ignorées ; sans aucun bloc, les deux sections sont synthétisées en deux moteurs
nommés `race` et `hoard`. Les ids et les ports d'écoute doivent être uniques -
un port en double laisserait un moteur mort au démarrage, donc Hydra le refuse.

## Variables d'environnement

Le fichier de configuration couvre tout ce dont une installation ordinaire a
besoin ; celles-ci existent pour les cas qu'il ne peut pas atteindre - la
plupart pour un nœud agent à qui son identité est donnée par le moteur de
conteneurs plutôt que par un fichier monté. Précédence : **drapeau >
environnement > TOML > défaut**.

| Variable | Rôle |
|---|---|
| `HYDRA_CONFIG_DIR` | Où chercher la configuration, au lieu du chemin par défaut |
| `HYDRA_AGENT_TOKEN` | Surcharge `[daemon] agent_token` |
| `HYDRA_STOP_TIMEOUT` | Budget d'arrêt par moteur (défaut `10s`). À augmenter au-delà de quelques centaines de milliers de torrents - voir la section arrêt du README |
| `HYDRA_LOG_STDOUT` | Envoie le log sur stdout au lieu de `hydra.log`. Toute valeur autre que `0`/`false`/`no`/`off` l'active. Le miroir fichier se fait tourner tout seul à 128 Mio × 5 ; sur stdout **rien ne tourne sans que votre superviseur le demande**, et ce log est bavard |
| `HYDRA_DATA_DIR` | Surcharge `[daemon] data_dir` |
| `HYDRA_AGENT_ADDR` | Adresse d'écoute du plan de données de l'agent |
| `HYDRA_AGENT_TLS_CERT` / `HYDRA_AGENT_TLS_KEY` | Matériel TLS de ce plan de données |
| `HYDRA_HEALTH_ADDR` | Adresse d'écoute de la sonde `/health`, sur un nœud agent seul |
| `HYDRA_ENGINE_ID`, `HYDRA_ENGINE_ROLE`, `HYDRA_ENGINE_LISTEN_PORT`, `HYDRA_ENGINE_ENABLE_IPV6` | Définissent l'unique moteur du nœud sans fichier de configuration - le cas un moteur par conteneur |
| `HYDRA_ENGINES` | Définit plusieurs moteurs sur un même nœud, dans le même esprit |
| `HYDRA_LISTEN_PORT_HOOK` | Commande exécutée quand le port d'écoute change |
| `HYDRA_ENGINE_BIN` | Chemin du binaire du moteur |
| `HYDRA_ENGINE_TCP` | Parler au moteur en TCP plutôt que par une socket unix |
| `HYDRA_PPROF_ADDR` | Expose les points d'entrée pprof de Go à cette adresse, pour le profilage |
| `HYDRA_NTFY_TOPIC` | Sujet ntfy des alertes de santé |
| `TYPHON_ANNOUNCE_PROXY` | Repli historique d'`announce_proxy`, pour tout moteur qui n'en a pas |
| `TYPHON_ANNOUNCE_PASSKEY` | Passkey mono-tracker historique ; préférer `[announce_passkeys]` |
| `TYPHON_ANNOUNCE_V6_PROXY` | Déclenche une **seconde** annonce par ce proxy (nom historique ; c'est le chemin de l'annonce secondaire, voir `[announce_secondary_stats]`) |
| `TYPHON_SELF_IPS` | Adresses qui sont les nôtres, pour ne jamais s'appeler soi-même |
| `TYPHON_DISABLE_UTP` | Désactive uTP |

## Drapeaux de ligne de commande

| Drapeau | Rôle |
|---|---|
| `--config <chemin>` | Fichier de configuration à utiliser. Un fichier absent est initialisé depuis le modèle |
| `--addr <hôte:port>` | Surcharge l'adresse d'écoute de l'API |
| `--front-only` | Ne faire tourner que le contrôleur : UI, API, orchestration, aucun moteur local |
| `--agent-only` | Ne faire tourner que des moteurs, pilotés par un front distant. Sert `/health` pour qu'un orchestrateur puisse sonder le nœud |
| `--agent-addr <hôte:port>` | Adresse d'écoute du plan de données de l'agent |
| `--agent-token <jeton>` | Jeton du plan de données, surchargeant la configuration |
| `--agent-tls-cert` / `--agent-tls-key` | TLS du plan de données |
| `--boot-from-store` | Charger les torrents depuis le store SQLite plutôt que de relire les fichiers `.torrent`. **Actif par défaut** ; `--boot-from-store=false` revient à l'ancien chemin |
| `--health-addr <hôte:port>` | agent-only : où est servi `GET /health`. Vide = `api_host:api_port`, `off` = aucun écouteur HTTP |
| `--listen-port-hook <port>` | agent-only : sert un hook `POST /listen-port` accessible en loopback seulement, pour qu'un gluetun partageant l'espace de noms réseau y pousse le port redirigé |
| `--version` | Afficher la version et quitter |

Les drapeaux inconnus sont **refusés au démarrage** plutôt qu'ignorés : une
faute de frappe laissait auparavant un nœud tourner silencieusement dans le
mauvais rôle.

## Identifiants

- `api_key` (`[daemon]`) - l'en-tête `X-Api-Key` de l'API native `/api/*`. Vide
  (ou l'ancien `change-me-in-production`) : Hydra en génère une au démarrage et
  la réécrit.
- `[auth]` `username` / `password_hash` - la connexion à l'UI. Un **hash vide
  signifie premier démarrage** : rien n'est généré, et l'UI vous demande de
  créer le compte, en n'acceptant ce formulaire que depuis localhost ou un
  réseau privé. Posez un hash vous-même avec `hydra hash-password <mdp>`, ou
  récupérez l'accès avec `hydra reset-password <nouveau> <config>`.
- `agent_token` (`[daemon]`) - authentifie un front auprès du plan de données
  d'un agent. Vide des deux côtés = **aucune authentification**, ce qui n'est
  raisonnable que sur un lien de confiance.

## Modifier depuis l'UI sans casser

L'onglet Config écrit les clés **sur place** (vos commentaires survivent) et
valide tout le fichier avant d'enregistrer : une mauvaise valeur est rejetée au
lieu de mettre le démon à terre. Les tables et les tableaux sont en lecture
seule dans l'éditeur générique - ceux-là se modifient dans le fichier.

Les nouvelles clés apportées par une mise à jour d'Hydra sont ajoutées à votre
fichier au premier démarrage, avec leurs valeurs par défaut, pour qu'elles
apparaissent dans l'éditeur sans édition manuelle. Les lignes existantes ne sont
jamais touchées ni réordonnées.

## Voir aussi

- [[Modes réseau|Networking-Modes-FR]] - quelles clés de sortie vont ensemble
- [[Gluetun VPN|Gluetun-VPN-FR]] - les clés de redirection de port en contexte
- [[Topologies de déploiement|Deployment-Topologies-FR]] - `[[agent]]` et `[[engine]]` en pratique
