[🇬🇧 English](Configuration-Reference) · **🇫🇷 Français**

# Référence de configuration

Hydra garde sa configuration dans un seul `default.toml` sous `/config`
(modèle : [`configs/default.toml`](https://github.com/Kheopsian/Hydra/blob/main/configs/default.toml)).
La plupart des réglages sont aussi modifiables depuis l'onglet **Config** : les
valeurs simples s'appliquent à chaud, celles des moteurs écrivent le fichier et
proposent un bouton **Apply & restart**.

## Ce qui vit où

À savoir avant d'aller chercher quelque chose au mauvais endroit :

- **Le TOML, c'est la configuration du démon** — ports, limites, identifiants,
  overrides d'annonce. Ce que tu décides.
- **La base (`hydra.db`) porte tout ce qui décrit les torrents** — catégories,
  tags, ceux que tu as arrêtés, les compteurs d'upload repris d'un torrent
  supprimé, la provenance de ta bibliothèque, et la disposition du contenu de
  chaque torrent.

Depuis la v3.50.0 il n'y a plus aucun fichier JSON à côté de la base. En venant
d'une version antérieure, ceux que tu avais sont importés au premier démarrage
puis renommés `*.migrated` — conservés, pas supprimés, donc rien n'est perdu si
tu reviens en arrière.

## Sections

| Section | Rôle |
|---|---|
| `[daemon]` | hôte/port de l'API, `data_dir`, `api_key` auto-générée, disposition du contenu par défaut |
| `[race]` | moteur race (agressif) : ports, plafonds de connexions, choking |
| `[race.custom_choking]` | politique de choking fine du moteur race |
| `[hoard]` | moteur hoard (seeding) : ports, slots d'upload, limites de file |
| `[auth]` | `username` + `password_hash` bcrypt (le login renvoie l'api_key) |
| `[race_drain]` | purge automatique du disque race par seuils |
| `[vpn_speedtest]` | test périodique de capacité sortante vers un iperf3 public |
| `[proxy]` | SOCKS5 pour le trafic peer sortant |
| `[announce_passkeys]` | passkey d'annonce par tracker |
| `[announce_clients."<host>"]` | spoof du client par tracker (préfixe peer_id + User-Agent) |
| `[announce_secondary_stats]` | mode de l'annonce secondaire double-pile, par tracker |
| `[[agent]]` | hôtes de moteurs distants, pour les installations multi-nœuds |

Le modèle livré contient les sections courantes ; les autres sont optionnelles et
n'ont besoin d'exister que si tu t'en sers.

## Overrides d'annonce

Trois tables par tracker, toutes indexées par une **sous-chaîne de l'URL du
tracker** — donc `myanonamouse` suffit, et une clé trop courte peut attraper
plus de trackers que prévu :

```toml
[announce_passkeys]
"tracker.example.org" = "ta-passkey"

[announce_clients."t.myanonamouse.net"]
peer_id_prefix = "-qB5220-"      # exactement 8 caractères
user_agent = "qBittorrent/5.2.2"

[announce_secondary_stats]
"tracker.example.org" = "zero"   # zero | off | clone (défaut)
```

Elles se posent aussi par l'API (`POST /api/announce/passkeys`, `/clients`,
`/secondary-stats`) : l'effet est immédiat à la prochaine annonce, et la valeur
est réécrite ici. Le mode `zero` compte sur les trackers qui somment les
statistiques par peer_id : sans lui, l'annonce double-pile compte tes
téléchargements deux fois.

## Identifiants

- `api_key` (`[daemon]`) — l'en-tête `X-Api-Key` de l'API native `/api/*`. Vide
  (ou l'ancien `change-me-in-production`), Hydra en génère une au démarrage et
  l'écrit dans le fichier.
- `[auth]` `username` / `password_hash` — le login de l'UI. Un hash vide au
  premier démarrage génère un mot de passe admin aléatoire, affiché une fois
  dans les logs. Pose le tien avec `hydra hash-password <mdp>`, ou récupère
  l'accès avec `hydra reset-password <nouveau> <config>`.

## Éditer depuis l'UI sans risque

L'onglet Config écrit les clés **en place** (tes commentaires survivent) et
valide tout le fichier avant d'enregistrer : une mauvaise valeur est refusée au
lieu de casser le démon. Les tables et listes sont en lecture seule dans
l'éditeur générique — celles-là s'éditent dans le fichier.

## Clés avancées / réseau

`listen_port_proxy_v2`, `listen_addr_proxy_v2`, `proxy_v2_trusted_sources`,
`socks5_outbound_host` / `_port` — toutes optionnelles, désactivées par défaut.
Voir [[Modes réseau|Networking-Modes-FR]].
