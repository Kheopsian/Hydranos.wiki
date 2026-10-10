🇬🇧 [[English|Configuration-Engines]] · 🇫🇷 [[Français|Configuration-Engines-FR]]

# Configuration : moteurs et drain race

*S'applique à Hydranos 4.4.*

Cette page liste chaque clé de `[race]`, `[hoard]`, des blocs `engine` (tableau de tables TOML) et de `[race_drain]` dans `default.toml`. Pour chaque clé, vous trouvez son type, la valeur du modèle livré, la valeur qu'utilise Hydranos quand la clé est absente, ce qu'elle fait réellement en 4.4, et quand une modification prend effet. C'est une page de référence. Pour comprendre ce que sont les moteurs et pourquoi en ajouter un, lisez d'abord [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]].

Comment le fichier est trouvé, modifié et rechargé est expliqué dans [[Configuration : vue d'ensemble|Configuration-Reference-FR]]. Les réglages qui ne concernent pas les moteurs sont dans [[Config : démon, auth & global|Configuration-Global-FR]].

## Comment les réglages des moteurs sont lus

- `race` et `hoard` tournent **toujours**. Ils prennent leurs réglages dans `[race]` et `[hoard]`. Si une section manque, son moteur démarre quand même, avec chaque clé à sa valeur « absente » (voir les tableaux ci-dessous).
- Chaque bloc `engine` ajoute un moteur. Ses réglages sont la section `[race]` ou `[hoard]` de son rôle, avec par-dessus les clés de sa propre table `[engine.session]`.
- Les réglages des moteurs sont lus **une seule fois, au démarrage des moteurs**, sauf les clés marquées *à chaud* dans les tableaux. Une clé à chaud modifiée depuis l'interface web ou l'API (`POST /api/settings`, les routes par moteur) s'applique aux moteurs en cours sans redémarrage : les plafonds de débit, `peer_timeout`, le choker, la file, la règle des torrents lents et les limites de partage. Le port d'écoute et les limites de connexions sortantes ont leurs propres routes à chaud. Une modification du fichier à la main est lue au démarrage suivant, ou dès qu'une modification faite par l'interface ou l'API réécrit le fichier (ce qui recharge le fichier entier).
- Si une clé de `[race]` ou `[hoard]` a le mauvais type (par exemple `listen_port = "16171"`), le fichier ne s'analyse pas et Hydranos s'arrête au démarrage. L'éditeur web refuse une modification qui n'est pas du TOML valide, mais pas un mauvais type (`max_connections = 4000.5`) : une telle modification est enregistrée, et Hydranos refuse ensuite de démarrer. La même erreur dans une table `[engine.session]` ne fait qu'écarter ce remplacement (voir plus bas).
- Une clé qu'Hydranos ne connaît pas est acceptée et ignorée, et une clé mal orthographiée ne fait simplement rien. Les clés connues pour être mortes (restes de la 3.x, voir *Clés qui ne font rien en 4.4*) sont nommées au démarrage, un avertissement par clé : `config: race.listen_interfaces is ignored: <why>. Instead: <what to use>.`

Comment la liste des moteurs est construite à partir du fichier au démarrage :

```mermaid
flowchart TD
    T["default.toml"] --> R["section [race]"]
    T --> H["section [hoard]"]
    T --> B["Chaque ancien bloc agent,<br/>puis chaque bloc engine"]
    R --> ER["Moteur race, rôle race, toujours"]
    H --> EH["Moteur hoard, rôle hoard, toujours"]
    B --> A{"addr renseigné, ou role vide ?"}
    A -- oui --> SK["Sauté : pas un moteur local"]
    A -- non --> RO{"role vaut race ou hoard ?"}
    RO -- non --> W["Avertissement rôle inconnu,<br/>aucun moteur"]
    RO -- oui --> ID{"engine_id, sinon name,<br/>non vide ?"}
    ID -- non --> W2["Avertissement, sauté"]
    ID -- oui --> M["Section de ce rôle,<br/>table session appliquée par-dessus"]
    M --> V{"Réglages fusionnés valides ?"}
    V -- non --> P["Avertissement remplacement refusé,<br/>section du rôle utilisée telle quelle"]
    V -- oui --> SAME{"Id déjà dans la liste ?"}
    P --> SAME
    SAME -- oui --> REP["Remplace ce moteur,<br/>race et hoard compris"]
    SAME -- non --> ADD["Un moteur de plus"]
    ER --> L["Liste des moteurs"]
    EH --> L
    REP --> L
    ADD --> L
    L --> WG["Mode WireGuard : chaque moteur tunnelé<br/>épinglé à son interface de tunnel"]
    WG --> PC{"Pour chaque moteur dans l'ordre :<br/>listen_port 0 ?"}
    PC -- oui --> DEF["16171 pour le rôle race,<br/>16172 pour le rôle hoard, avertissement"]
    PC -- non --> WR["Port tel qu'écrit"]
    DEF --> TK{"Pris par un moteur précédent ?"}
    WR --> TK
    TK -- non --> KEEP["Port conservé"]
    TK -- oui --> FREE["+1 jusqu'à un port libre, avertissement"]
```

Le port choisi à la dernière étape n'est pas écrit dans le fichier. L'avertissement dit `listen_port missing or taken: using a free one`.

### Quelles clés atteignent le moteur

En 4.4, chaque clé des tableaux ci-dessous est lue. Elles se répartissent en cinq groupes : pairs et réseau, file/partage/débit, annonces et démarrage, les clés qu'écrit l'onglet **Réseau** (Network) (proxy, relais, gluetun), et les clés WireGuard géré. Seules deux clés que vous pouvez encore rencontrer dans ces sections ne sont lues par rien et nommées nulle part : `inactivity_timeout` et `announce_rate_limit`. Les restes de la 3.x ne sont lus par rien non plus, mais Hydranos nomme chacun d'eux dans un avertissement au démarrage. Les deux listes sont dans *Clés qui ne font rien en 4.4* ci-dessous.

## [race] et [hoard]

*Modèle* = valeur dans le `configs/default.toml` livré (race / hoard). *Absente* = ce qu'utilise Hydranos quand la clé manque. *À chaud ?* = si une modification s'applique sans redémarrage (voir *Comment les réglages des moteurs sont lus*).

### Pairs et réseau

| Clé | Type | Modèle (race / hoard) | Absente | Effet | À chaud ? |
|---|---|---|---|---|---|
| `listen_port` | integer 1–65535 | `16171` / `16172` | `16171` (rôle race) / `16172` (rôle hoard) ; le port libre suivant si un moteur précédent l'a pris | Écouteur TCP des pairs et socket uTP (même numéro), port annoncé aux trackers, et port que redirige la redirection de port automatique | à chaud avec `POST /api/engines/:id/listen-port` (enregistré dans le fichier, voir [[Réseau : ports & redirection|Networking-Modes-FR]]) ; sinon redémarrage |
| `bind_interface` | string | `""` / `""` | `""` (route par défaut) | **Linux uniquement.** Épingle chaque socket du moteur à cette interface (`SO_BINDTODEVICE`) : écouteur, uTP, connexions sortantes vers les pairs, annonces HTTP et UDP, DHT, LSD, webseeds. Il ne se replie jamais sur la route par défaut : si l'interface manque au démarrage, le moteur n'a ni écouteur ni uTP jusqu'à ce qu'un redémarrage la trouve. Sous Windows et macOS, une valeur non vide garde le moteur hors du réseau (ni écouteur, ni connexion sortante, ni annonce), et l'onglet Réseau comme `POST /api/engines` la refusent (400). Détails : [[VPN & sortie réseau|VPN-and-Egress-FR]] | redémarrage |
| `enable_ipv6` | boolean | `false` / `false` | `false` | Ajoute un écouteur IPv6 sur le même port et accepte les pairs IPv6. `false` : chaque annonce du moteur passe uniquement en IPv4 | redémarrage |
| `enable_dht` | boolean | `true` / `true` | `true` | DHT (BEP 5) pour ce moteur, via son interface. Les torrents privés ne sont jamais mis dans le DHT. Désactivé derrière un proxy SOCKS5, quoi que dise cette clé | redémarrage |
| `enable_pex` | boolean | `true` / `true` | `true` | Échange de pairs (BEP 11) pour ce moteur | redémarrage |
| `enable_lsd` | boolean | `true` / `false` | activé pour le rôle race, désactivé pour tout autre | Local Service Discovery (BEP 14) : multicast sur le LAN, ou sur l'interface du moteur. Jamais pour un torrent privé ; désactivé derrière un proxy SOCKS5. Voir [[Réseau : ports & redirection|Networking-Modes-FR]] | redémarrage |
| `enable_webseed` | boolean | absente du modèle | `true` | Téléchargements par webseed (BEP 19, `url-list`), via l'interface ou le proxy du moteur, comme ses annonces. `false` : les URL sont analysées et jamais récupérées | redémarrage |
| `enable_udp_trackers` | boolean | absente du modèle | `true` | `false` : ce moteur ignore les trackers `udp://` et n'annonce qu'en HTTP. Les trackers UDP sont de toute façon ignorés tant qu'un proxy est utilisé | redémarrage |
| `max_connections` | integer | `4000` / `12000` | `0` (aucun plafond) | Plafond des connexions aux pairs actives de ce moteur. Au plafond, il cesse d'ouvrir des connexions ; les pairs entrants sont toujours acceptés (et comptent). Chaque moteur a son propre plafond. Une valeur négative compte comme 0 | à chaud avec `POST /api/engines/:id/dial-limits` (enregistré) ; sinon redémarrage |
| `max_dials_per_sec` | number | absente du modèle | `0` (aucune limite) | Nouvelles connexions sortantes vers les pairs par seconde pour ce moteur. Écrite par la route des limites de connexions sortantes, et lue dans le fichier depuis la 4.4 | à chaud avec la route dial-limits (enregistré) ; sinon redémarrage |
| `aio_threads` | integer ≥ 0 | absente du modèle | `256` | Taille du pool de fichiers ouverts du moteur (minimum 100). Malgré son nom, ce n'est pas un nombre de threads | redémarrage |
| `peer_timeout` | integer (secondes) | `300` / `300` | `0` = 300 | Secondes pendant lesquelles un pair peut ne rien envoyer d'utile avant d'être déconnecté. En dessous de 120, la valeur est relevée à 120 | à chaud |

### File, limites de partage, débit et choker

Comment ils fonctionnent, avec des exemples et les remplacements par torrent : [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]]. Chaque clé ici est **à chaud** : la file tourne toutes les 30 secondes et le traitement des limites de partage toutes les 2 minutes, et chaque passage lit les valeurs en cours.

| Clé | Type | Modèle (race / hoard) | Absente | Effet |
|---|---|---|---|---|
| `active_downloads` | integer | non définie / `10` | `0` (aucun plafond) | Téléchargements actifs en même temps. `0` ou négatif = aucun plafond. S'applique avec ou sans `queueing` |
| `queueing` | boolean | `false` / `false` | `false` | Active `active_seeds` et `active_limit` |
| `active_seeds` | integer | `-1` / `-1` | aucun plafond | Seeds actifs en même temps, seulement avec `queueing = true`. `0` ou négatif = aucun plafond |
| `active_limit` | integer | `-1` / `-1` | aucun plafond | Téléchargements + seeds actifs en même temps, seulement avec `queueing = true`. `0` ou négatif = aucun plafond |
| `dont_count_slow_torrents` | boolean | absente du modèle | `false` | Un torrent actif sous son seuil pendant `slow_torrent_inactive_timer` continue de tourner mais libère sa place dans les trois limites ci-dessus |
| `slow_torrent_dl_rate_threshold` | integer (KiB/s) | absente du modèle | `2` | En dessous, un téléchargement est lent |
| `slow_torrent_ul_rate_threshold` | integer (KiB/s) | absente du modèle | `2` | En dessous, un seed est lent |
| `slow_torrent_inactive_timer` | integer (secondes) | absente du modèle | `60` | Durée pendant laquelle un torrent doit rester sous son seuil |
| `max_ratio` | number | `-1.0` / `-1.0` | désactivé | Un seed qui atteint ce ratio reçoit `share_limit_action`. Négatif = désactivé |
| `max_seeding_time` | integer (minutes) | `-1` / `-1` | désactivé | Pareil, après ce temps de seed |
| `max_inactive_seeding_time` | integer (minutes) | `-1` / `-1` | désactivé | Pareil, après ce temps de seed sans rien envoyer |
| `share_limit_action` | string | `"stop"` / `"stop"` | `"stop"` | `stop`, `remove` ou `remove_with_files`. Toute autre valeur dans le fichier agit comme `stop`. Jamais appliquée tant que le tracker du torrent a encore un **Minimum seed** à honorer, ou n'en déclare aucun |
| `upload_rate_limit` | integer (octets/s) | `0` / `0` | `0` | Plafond d'envoi pour tout le moteur. `0` ou négatif = illimité |
| `download_rate_limit` | integer (octets/s) | `0` / `0` | `0` | Plafond de téléchargement pour tout le moteur. `0` ou négatif = illimité |
| `choking` | boolean | `false` / `false` | `false` | Fait tourner le choker : chaque torrent en seed ne sert que `max_uploads_per_torrent` pairs à la fois. Mieux vaut le laisser désactivé |
| `max_uploads_per_torrent` | integer | `100` / `-1` | `0` = 4 emplacements | Emplacements d'unchoke par torrent en seed, lue seulement avec `choking = true`. Négatif = illimité |

### Annonces et démarrage

| Clé | Type | Modèle (race / hoard) | Absente | Effet | À chaud ? |
|---|---|---|---|---|---|
| `registration_retry_minutes` | integer (minutes) | `6` / absente du modèle | `6` | Moteur de rôle race uniquement : tant qu'un tracker répond avec un `failure reason` et qu'aucun tracker n'a encore accepté le torrent, réannonce toutes les 5 s pendant cette durée, puis suit l'intervalle du tracker. `0` = la valeur par défaut. Au plus 255 refus sont comptés, donc environ 21 minutes est le plafond effectif. Voir [[Trackers & annonces|Trackers-and-Announces-FR]] | redémarrage |
| `start_paused` | boolean | absente du modèle | `false` | Le moteur démarre avec ses connexions sortantes et ses annonces retenues jusqu'à ce que vous le libériez (**Démarrer maintenant** (Start now) sur la bannière, ou `POST /api/startup-pause/release`). Voir [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] | redémarrage |
| `announce_ip` | string (une IP) | commentée | `""` (non envoyée) | L'adresse que les trackers sont priés de lister : BEP 7 `ip=` en HTTP, le champ `ip` en UDP (IPv4 uniquement). Vide : le tracker utilise l'adresse d'où vient l'annonce | redémarrage |
| `announce_proxy` | string (URL de proxy) | commentée | `""` | Proxy pour les annonces, les webseeds et les téléchargements de magnets de ce moteur, à la place du proxy SOCKS5 des pairs (`socks5h://user:pass@host:port`). Vide : le proxy SOCKS5 des pairs s'il est défini, sinon la variable d'environnement `TYPHON_ANNOUNCE_PROXY` si elle est définie, sinon en direct. Les trackers UDP ne reçoivent pas d'annonce tant qu'un proxy est utilisé | redémarrage |

### Clés écrites par l'onglet Réseau

**Config** › **Paramètres avancés (default.toml)** (Advanced settings (default.toml)) › **Réseau** › **Enregistrer ce mode** (Save this mode) écrit `[network] mode`, les clés du mode choisi dans `[race]`, `[hoard]` et les blocs des moteurs supplémentaires, et **supprime** les clés des autres modes. Les modes et leurs champs : [[Réseau : ports & redirection|Networking-Modes-FR]]. Toutes ces clés sont lues au démarrage du moteur (redémarrage).

| Clé | Type | Modèle | Absente | Effet |
|---|---|---|---|---|
| `socks5_outbound_host`, `socks5_outbound_port`, `socks5_outbound_user`, `socks5_outbound_pass` | string / integer / string / string | commentée | `""` / `1080` / `""` / `""` | Chaque connexion sortante vers un pair du moteur passe par ce proxy SOCKS5, en IPv4 et IPv6. Une connexion que le proxy refuse est abandonnée, jamais retentée en direct. uTP sortant, DHT et LSD sont désactivés, et les trackers UDP ne reçoivent pas d'annonce. Les annonces, les webseeds et les magnets passent aussi par lui (`socks5h://`) sauf si `announce_proxy` est définie. Un port à `0` vaut 1080 |
| `listen_port_proxy_v2` | integer | commentée | `0` (aucun écouteur) | Un second écouteur pour les pairs que votre relais transmet avec un en-tête PROXY-v2 portant leur vraie adresse |
| `listen_addr_proxy_v2` | string | commentée | `""` (toutes les adresses) | Adresse d'écoute de cet écouteur |
| `proxy_v2_trusted_sources` | array of strings | commentée | `[]` | Adresses de relais autorisées à envoyer l'en-tête. Les adresses de bouclage et privées sont toujours acceptées ; un relais public doit être listé |
| `gluetun_port_forward` | boolean | absente du modèle | `false` | Ce moteur prend le port redirigé de gluetun, écoute dessus et le suit à chaud. Ses annonces attendent qu'il détienne ce port |
| `gluetun_url`, `gluetun_api_key` | string | absente du modèle | `""` (`http://127.0.0.1:8000`) / `""` | Le serveur de contrôle de gluetun et la clé envoyée en `X-API-Key` |
| `allow_direct` | boolean | commentée | `false` | Ce moteur sort par la route par défaut de l'hôte **volontairement**. Avec le kill switch armé (tous les modes sauf **Direct**), un moteur sans tunnel, sans interface et sans proxy est tenu hors du réseau, sauf si cette clé vaut `true` |

Le kill switch lui-même (`[daemon] kill_switch`) et la route propre du démon (`[daemon] egress`, `[proxy]`) ne sont pas des clés de moteur : voir [[Config : démon, auth & global|Configuration-Global-FR]] et [[VPN & sortie réseau|VPN-and-Egress-FR]].

Les sous-onglets **Session Race** et **Session Hoard** masquent les clés que possède l'onglet Réseau (`listen_port`, `bind_interface`, `enable_ipv6`, les clés SOCKS5, PROXY-v2 et d'annonce, `allow_direct`) : changez-les dans l'onglet **Réseau**. Les clés `gluetun_*` et `wireguard_*` y restent affichées quand le fichier les contient.

### Clés WireGuard géré

En `[network] mode = "wireguard"`, l'onglet Réseau écrit par moteur `wireguard_enabled`, `wireguard_config` (un nom de fichier dans `<data_dir>/wireguard`, jamais la clé elle-même), `wireguard_provider`, `wireguard_port` et `wireguard_port_forward`, ou `allow_direct = true` pour un moteur laissé sur la route par défaut. Aucune ne figure dans le modèle. Ce que chacune signifie et ce qui est écrit : [[WireGuard géré|Managed-WireGuard-FR]].

`[network] mode` vaut `direct`, `wireguard`, `gluetun`, `socks5` ou `proxy_v2`. Absent (un fichier d'avant la 4.4) ou inconnu, le mode est déduit des clés ci-dessus, et jamais comme `wireguard`.

### Clés qui ne font rien en 4.4

| Clé | Modèle (race / hoard) | Ce qui se passe | À utiliser à la place |
|---|---|---|---|
| `inactivity_timeout` | `20` / `20` | Rien, et aucun avertissement au démarrage. L'éditeur **Paramètres avancés** (Advanced settings) la décrit comme « Secondes avant qu'un pair au repos soit considéré comme inactif. » (*Seconds before an idle peer is considered inactive.*) | `peer_timeout` |
| `announce_rate_limit` | absente du modèle | Rien, et aucun avertissement au démarrage. L'éditeur en a encore une description (« Cap on outbound tracker announces… ») quand un fichier la contient | `max_dials_per_sec` (rythme des connexions sortantes, pas des annonces) |
| `listen_interfaces` | absente du modèle | Rien. Nommée au démarrage | `bind_interface` |
| `file_pool_size` | absente du modèle | Rien. Nommée au démarrage | `aio_threads` |
| `[race.custom_choking]`, `[hoard.custom_choking]` | absente du modèle | Rien. Nommée au démarrage (voir plus bas) | `choking`, `max_uploads_per_torrent` |
| `[hoard.disk_slots]` | absente du modèle | Rien. Nommée au démarrage (voir plus bas) | — |

> **Accepté mais ignoré en 4.4 :** `inactivity_timeout` et `announce_rate_limit` ressemblent à des réglages de pairs et d'annonces et ne sont lues par rien — aucun avertissement au démarrage ne les nomme — utilisez `peer_timeout` pour les pairs inactifs ; les annonces ne peuvent pas être limitées en débit.

Les quatre clés nommées au démarrage sont masquées dans l'éditeur **Paramètres avancés**. `inactivity_timeout` est affichée, avec l'indication *default: 20* pour race et *default: 90* pour hoard.

### Pièges des valeurs par défaut quand une clé manque

Depuis la 4.4, la plupart des valeurs *Absente* correspondent au modèle : DHT, PEX et webseeds sont activés, LSD suit le rôle, et chaque moteur reçoit un vrai port d'écoute. Deux différences demeurent. Une section `[race]` ou `[hoard]` écrite par vous, une section que vous avez allégée, ou la configuration écrite par le script d'enrôlement de nœud (`install.sh`, qui n'écrit que `listen_port` 16371/16372 et `enable_ipv6 = true`) a :

- **aucun plafond** sur les connexions aux pairs (`max_connections` absente = 0), là où le modèle a 4000 / 12000 ;
- pour hoard, **aucun plafond de téléchargement** (`active_downloads` absente = 0), là où le modèle a 10.

Un moteur sans `listen_port` reçoit la valeur par défaut de son rôle (16171 race, 16172 hoard) ; si ce port, ou celui qu'il a écrit, est déjà pris par un moteur précédent, il reçoit le port libre suivant au-dessus. Dans les deux cas, avec un avertissement. Ce port n'est pas enregistré, il peut donc changer quand des moteurs sont ajoutés : écrivez `listen_port` pour chaque moteur.

L'éditeur **Paramètres avancés (default.toml)** change les clés qui **existent déjà** dans le fichier. Les exceptions sont les clés à chaud des tableaux file, limites de partage, débit et choker, ainsi que `enable_lsd` : l'éditeur les liste pour `[race]` et `[hoard]` à leur valeur par défaut même quand le fichier ne les contient pas, et en enregistrer une la crée — sauf `active_downloads`, `max_uploads_per_torrent` et `peer_timeout`, que l'éditeur ne liste que quand le fichier les contient (**Bug connu en 4.4** : le serveur les créerait ; le modèle de race n'a pas d'`active_downloads` : ajoutez-la à la main). Toute autre clé absente du modèle (`enable_webseed`, `enable_udp_trackers`, `aio_threads`, `start_paused`) doit être ajoutée avec un éditeur de texte ; `max_dials_per_sec` aussi via `POST /api/engines/:id/dial-limits`. Une section avec les clés écrites en entier :

```toml
[race]
listen_port = 16171
bind_interface = ""
enable_ipv6 = false
enable_dht = true
enable_pex = true
enable_lsd = true
enable_webseed = true
enable_udp_trackers = true
max_connections = 4000
aio_threads = 256
peer_timeout = 300
registration_retry_minutes = 6
# active_downloads non définie : aucun plafond de téléchargement pour race

[hoard]
listen_port = 16172
bind_interface = ""
enable_ipv6 = false
enable_dht = true
enable_pex = true
enable_lsd = false
enable_webseed = true
enable_udp_trackers = true
max_connections = 12000
aio_threads = 256
peer_timeout = 300
active_downloads = 10
```

Les clés de file, de limites de partage, de débit et de choker figurent dans le modèle livré comme indiqué dans les tableaux ci-dessus.

## Ajouter des moteurs : blocs `engine`

Un moteur supplémentaire se déclare avec un bloc `engine` (tableau de tables TOML) et une sous-table `[engine.session]` facultative. **Nodes** › **This node** › **+ Add an engine** écrit exactement ce bloc pour vous. Ensuite, l'onglet Réseau et les routes par moteur changent certaines clés (voir *Modifier un moteur supplémentaire par la suite*) ; toute autre clé se modifie à la main.

### Clés du bloc de moteur

| Clé | Type | Absente | Effet | Statut |
|---|---|---|---|---|
| `engine_id` | string | `""` | L'identifiant du moteur : utilisé dans `/api/engines/:id`, `?engine=`, et comme nom du dossier `<config dir>/<id>/` qui contient son état de reprise. Lettres, chiffres, `-` et `_` (l'interface l'impose ; respectez-le aussi à la main, puisque l'identifiant devient un nom de dossier) | Fonctionne |
| `name` | string | `""` | Utilisé comme identifiant quand `engine_id` est vide. Aucun des deux défini : le bloc est sauté avec un avertissement | Fonctionne |
| `role` | `"race"` or `"hoard"` | `""` | De quelle section le moteur hérite (`[race]` ou `[hoard]`) et comment il se comporte (mode d'annonce ; un moteur de rôle race reçoit aussi le drain race et le blocage d'ajout race). Absente : bloc sauté. Toute autre valeur : bloc sauté avec un avertissement | Fonctionne |
| `addr` | string | `""` | Doit rester vide. Un `addr` non vide signifie un agent distant de la 3.x : le bloc est entièrement sauté, ne démarre rien ici, et est nommé dans un avertissement au démarrage. Les autres machines rejoignent l'instance comme nœuds dans l'onglet **Nodes** ([[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]]) | Fonctionne (comme saut) |
| `token`, `tls_ca` | string | `""` | Rien. Nommées dans un avertissement au démarrage | Ignorée (restes de la 3.x) |
| `[engine.session]` | table | vide | Remplacement partiel : n'importe quelle clé des tables `[race]`/`[hoard]` ci-dessus, appliquée par-dessus la section du rôle. Chaque clé des tableaux ci-dessus y fonctionne, clés de l'onglet Réseau et de WireGuard comprises | Fonctionne |

Règles à connaître :

- **Additif.** `race` et `hoard` existent toujours ; chaque bloc valide ajoute un moteur. Ajouter un bloc ne désactive jamais `[race]` ni `[hoard]`.
- **Même identifiant = remplacement.** Un bloc dont l'identifiant est déjà pris remplace ce moteur. Cela inclut `race` et `hoard` : un bloc avec `engine_id = "race"` redéfinit le moteur race (rôle et réglages compris). Donnez leurs propres identifiants aux moteurs supplémentaires.
- **Le remplacement est tout ou rien.** Si une seule clé de `[engine.session]` a le mauvais type (par exemple `listen_port = "16473"`), tout le remplacement est écarté avec l'avertissement `agent session override refused, using the role profile`, et le moteur tourne avec la section de son rôle inchangée : les réglages et l'interface de son rôle, et le port libre suivant après celui de son rôle (avertissement `listen_port missing or taken: using a free one`).
- **Les clés inconnues du remplacement sont écartées** sans un mot (une clé mal orthographiée, par exemple). Les clés mortes de *Clés qui ne font rien en 4.4* y sont aussi nommées au démarrage, avec le nom du bloc et `session.<key>`.
- **Ce dont hérite un moteur supplémentaire.** Tout ce que contient la section de son rôle, y compris le proxy SOCKS5 et `announce_proxy`, sauf quatre clés qu'il n'obtient qu'en les écrivant dans sa propre session : `listen_port_proxy_v2` (un port de relais par hôte), `gluetun_port_forward` (un seul port redirigé), `wireguard_enabled` (un tunnel par moteur) et `allow_direct` (un moteur ajouté plus tard n'est pas attribué, et le kill switch armé le bloque jusqu'à ce que vous choisissiez).
- **Définissez toujours `listen_port`** dans le remplacement, unique parmi les moteurs. Au démarrage, un moteur dont le port manque ou est déjà pris par un moteur précédent est déplacé vers le port libre suivant (avec un avertissement, non enregistré) : il écoute donc, mais pas sur un port que vous avez publié ou redirigé. **+ Add an engine** refuse un port qu'un moteur en cours utilise déjà (409) ; l'onglet Réseau ne compare pas les ports des moteurs supplémentaires à ceux de race et hoard.
- **Où placer le bloc dans le fichier.** Un bloc TOML possède toutes les lignes situées en dessous jusqu'au prochain `[header]`. Ajoutez les blocs de moteur à la **fin** du fichier (l'interface le fait), sinon vous déplacerez dans le bloc les clés qui suivent. La sous-table doit utiliser le nom du bloc : `[engine.session]` sous un bloc `engine`. Mélanger les écritures peut rendre le fichier impossible à analyser, et Hydranos refuse alors de démarrer.
- **Les anciens blocs `agent`** (l'écriture 3.x, mêmes champs) sont toujours lus, avant les blocs `engine`. Quand les deux déclarent le même identifiant, le bloc `engine` l'emporte. Les nouveaux blocs sont toujours écrits en `engine`. Historique : [[Mettre à jour depuis la 3.x|Upgrading-from-3x-FR]].
- Un sous-tableau `engine` à l'intérieur d'un bloc (le remplacement de moteur par agent de la 3.x, avec une clé `id`) ne correspond à aucun champ et ne fait rien ; Hydranos le nomme au démarrage. Mettez les clés remplacées dans la sous-table `session` du bloc.

### Exemple : un moteur hoard supplémentaire épinglé à sa propre interface

```toml
# À la FIN de default.toml
[[engine]]
name = "vpn1"
role = "hoard"
engine_id = "vpn1"
  [engine.session]
  listen_port = 16473
  bind_interface = "wg1"
```

C'est ce qu'écrit **+ Add an engine** pour *Id* `vpn1`, *Rôle* (Role) `hoard`, *Listen port* `16473`, *Interface* `wg1`. Le moteur hérite de tout le reste de `[hoard]` (DHT, PEX, `max_connections`, `active_downloads = 10`, …). Ensuite :

1. Redémarrez Hydranos (ajouter ou supprimer un moteur demande toujours un redémarrage ; l'interface affiche **Redémarrer maintenant** (Restart now)).
2. Avec Docker, publiez le port vous-même : `16473:16473/tcp` et `16473:16473/udp`. Le compose livré ne publie que 16171 et 16172.
3. Vérifiez **Nodes** › **This node** : la ligne doit indiquer **listening**. **n'écoute pas** (not listening) signifie généralement que `wg1` n'était pas montée au démarrage du moteur. **+ Add an engine** refuse une interface qui n'est pas montée (400 `no interface named wg1 is up`), et refuse toute interface hors de Linux (400).

`bind_interface` épingle chaque socket de ce moteur à `wg1` : écouteur, uTP, ses propres connexions sortantes vers les pairs, annonces, DHT, LSD et webseeds. Si `wg1` manque, il ne se replie sur rien (ni écouteur, ni uTP), jamais sur la route par défaut. Un moteur supplémentaire sans interface, sans tunnel et sans proxy hérité de son rôle est tenu hors du réseau tant que le kill switch est armé (tous les modes sauf **Direct**), jusqu'à ce que vous lui donniez une sortie ou `allow_direct = true`. Lisez [[VPN & sortie réseau|VPN-and-Egress-FR]] pour ce qui reste en dehors de l'épinglage.

### Exemple : un moteur supplémentaire avec ses propres réglages pairs

Toute clé peut être remplacée par moteur. Ici, un second moteur hoard reste hors du DHT et du PEX, ignore les trackers UDP, plafonne son envoi et arrête ses seeds au ratio 2, tandis que `[hoard]` garde ses propres valeurs :

```toml
[[engine]]
name = "quiet"
role = "hoard"
engine_id = "quiet"
  [engine.session]
  listen_port = 16474
  enable_dht = false
  enable_pex = false
  enable_udp_trackers = false
  active_downloads = 2
  upload_rate_limit = 1048576   # octets/s = 1 MiB/s
  max_ratio = 2.0
```

### Modifier un moteur supplémentaire par la suite

- **Port d'écoute et interface :** l'onglet **Réseau** affiche *Port d'écoute de {id}* (*{id} listen port*) et *Interface de l'moteur {id} ({role})* (*{id} engine interface ({role})*) pour chaque moteur supplémentaire. **Enregistrer ce mode** les écrit dans le `[engine.session]` du bloc (en le créant si besoin). Redémarrez.
- **Limites de partage, plafonds de débit, limites de connexions sortantes, port d'écoute :** les routes par moteur écrivent dans le `[engine.session]` du bloc : `POST /api/engines/:id/share-limits`, `/rate-limits`, `/dial-limits`, `/listen-port` (à chaud, sans redémarrage).
- **Toute autre clé :** modifiez le bloc à la main. L'éditeur **Paramètres avancés (default.toml)** ne peut pas changer les blocs de moteur : ils n'y sont pas affichés du tout.
- **Suppression :** **Supprimer** (Remove) sur la ligne du moteur supprime le bloc (non proposé pour `race` et `hoard`). Un moteur qui détient encore des torrents est refusé (409 `<id> still holds <n> torrent(s): move them to another engine or remove them first`). Un moteur vide garde son écouteur jusqu'à votre redémarrage. Son dossier `<config dir>/<id>/` reste sur le disque (voir [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]]).

Équivalents API : `POST /api/engines` avec `{"id","role","listen_port","bind_interface"}` et `DELETE /api/engines/:id`. Les deux répondent `restart_required: true` ([[API REST|REST-API-FR]]).

## [race_drain]

Réglages de la libération automatique des volumes race. Un drain tourne par moteur de rôle race, un passage par volume. Ce qu'il supprime, ce qu'il fait graduer et comment les obligations de seed protègent les torrents est expliqué dans [[Drain race & graduation|Race-Drain-and-Graduation-FR]].

| Clé | Type | Modèle | Absente | Effet | À chaud ? | Statut |
|---|---|---|---|---|---|---|
| `enabled` | boolean | `true` | **`false`** | Politique de drain par défaut de chaque volume. La politique propre d'un volume (carte du volume dans l'onglet Race, enregistrée dans le store `hydra.db`) la remplace | prochain passage | Fonctionne |
| `high_watermark_pct` | integer | `95` | `0` | Un passage démarre quand l'**allocation** du volume (espace promis aux torrents, pas l'espace utilisé) atteint ce % | prochain passage | Fonctionne |
| `low_watermark_pct` | integer | `85` | `0` | Un passage libère jusqu'à ce que l'allocation redescende à ce % | prochain passage | Fonctionne |
| `check_interval_seconds` | integer | `60` | `0` = 300 s | Délai entre deux passages. Le premier passage a lieu 10 s après le démarrage plus un intervalle | redémarrage | Fonctionne |
| `add_block_enabled` | boolean | absente du modèle | `false` | Refuse un nouveau torrent race quand l'espace libre projeté du volume (libre − reste à télécharger sur ce volume − réserve) est plus petit que le torrent | prochain ajout | Fonctionne |
| `reserve_free_gb` | integer | absente du modèle | `0` | Espace que le blocage d'ajout garde libre, en Go (10⁹ octets) | prochain ajout | Fonctionne |

*À chaud ?* « prochain passage » / « prochain ajout » signifie : une modification faite depuis l'interface web ou l'API s'applique sans redémarrage, car ces chemins d'écriture mettent à jour la configuration en cours. L'interface des réglages affiche quand même *Réglages daemon/auth modifiés, un redémarrage complet est nécessaire.* (*Daemon/auth settings changed, a full restart is required.*) pour cette section ; pour ces clés, vous pouvez l'ignorer. Une modification faite à la main dans le fichier est lue au démarrage suivant.

Le **Quota** et le **TRIM après drain** (TRIM after drain) par volume ne sont pas des clés de cette section : réglez-les sur la carte du volume dans l'onglet Race ou avec `POST /api/drain/policy` (`quota_gb`, `trim_after_drain`) ; ils sont enregistrés dans `hydra.db`.

`min_age_minutes` ne figure plus dans le modèle. Elle n'a jamais rien fait (un torrent est protégé par la durée de seed minimale de son tracker, pas par son âge) ; une valeur restée dans un ancien fichier est ignorée, masquée dans l'éditeur et nommée au démarrage : `config: race_drain.min_age_minutes is ignored: …`. Voir [[Drain race & graduation|Race-Drain-and-Graduation-FR]].

**Piège :** sans `high_watermark_pct` ni `low_watermark_pct`, un drain activé démarre un passage à chaque intervalle et tente de libérer tout ce qu'il a le droit de libérer (seules les obligations de seed le retiennent). Si vous écrivez `[race_drain]` vous-même, définissez les quatre clés du modèle :

```toml
[race_drain]
enabled = true
check_interval_seconds = 60
high_watermark_pct = 95
low_watermark_pct = 85
# facultatif : refuser les races qui ne tiendraient pas
add_block_enabled = true
reserve_free_gb = 50
```

Si `[race_drain]` est entièrement absente, le drain global par défaut et le blocage d'ajout sont désactivés ; un volume dont la politique propre est activée (onglet Race) est quand même drainé.

## [race.custom_choking] (ignorée)

La table de la 3.x (`enabled`, `tick_interval_seconds`, `strategy`, `max_unchoked`, `rarity_weight`, `speed_weight`) ne figure plus dans le modèle. Dans un fichier qui la contient encore, rien ne la lit ; elle est masquée dans l'éditeur, et Hydranos journalise au démarrage `config: race.custom_choking is ignored: a 3.x choking strategy; the engine has one built-in choker and no strategy to pick. Instead: choking = true and max_uploads_per_torrent = <slots> (off by default; read their help first).` Supprimez-la. Le choker intégré est décrit dans [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].

## [hoard.disk_slots] (absente)

Les anciens modèles se terminaient par un exemple commenté de `[hoard.disk_slots]` (une limite d'envois actifs par disque pour les disques rotatifs, avec des sous-entrées `disk` contenant `key`, `type`, `max_active`, `wake_below`). Il ne figure plus dans le modèle, et Hydranos 4.4 n'a pas cette fonction : un fichier qui contient la table est accepté, la table est masquée dans l'éditeur et nommée au démarrage (`config: hoard.disk_slots is ignored: …`).

> **Accepté mais ignoré en 4.4 :** `[hoard.disk_slots]` décrit des emplacements de seed par disque pour laisser les disques durs au repos — aucun code ne la lit et chaque torrent en seed reste actif — il n'existe pas d'équivalent ; arrêtez vous-même les torrents si un disque doit se reposer.

## Pages liées

- [[Configuration : vue d'ensemble|Configuration-Reference-FR]] : fonctionnement du fichier, niveaux de redémarrage, et tableau complet des clés qui ne font rien.
- [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]] : ce que change le rôle, moteurs supplémentaires, protocoles pairs.
- [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] : la file, les torrents lents, les limites de partage, les plafonds de débit, le choker et la pause au démarrage.
- [[Réseau : ports & redirection|Networking-Modes-FR]] : ports, changement de port à chaud, modes de l'onglet Réseau, LSD.
- [[WireGuard géré|Managed-WireGuard-FR]] : les clés `wireguard_*`.
- [[VPN & sortie réseau|VPN-and-Egress-FR]] : ce que `bind_interface` épingle, le kill switch, `allow_direct`.
- [[Drain race & graduation|Race-Drain-and-Graduation-FR]] : comportement du drain et cartes des volumes de l'onglet Race.
- [[Limites connues de la 4.4|Known-Limitations-FR]] : toutes les lacunes en une liste.
