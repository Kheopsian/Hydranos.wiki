[🇬🇧 English](Networking-Modes) · **🇫🇷 Français**

# Modes réseau

Chaque moteur atteint le swarm de l'une de quatre façons. Choisis selon ton
setup ; c'est par moteur, donc le race et le hoard d'un monolithe peuvent
différer.

## Choisir un mode dans l'UI

L'onglet **Mode réseau** est l'endroit pour le faire, parce que ces quatre
montages sont **mutuellement exclusifs** et qu'une liste plate de réglages ne
sait pas le dire. Personne ne fait tourner un VPN et un relais SOCKS5 en même
temps, et pourtant le fichier de configuration accepte volontiers les clés des
deux - une tentative à moitié abandonnée la semaine dernière devient alors
indiscernable d'un montage volontaire.

Choisir un mode écrit ses clés **et efface celles des autres** : ce que dit le
fichier est ce que tu as choisi. Le mode lui-même n'est jamais stocké, il est
déduit des clés présentes.

L'onglet signale aussi quand une **variable d'environnement l'emporte
silencieusement** sur un champ de la page. Sans ça, il afficherait avec aplomb
un réglage que le démon n'utilise pas - le même genre de mensonge que la fuite
d'annonce ci-dessous.

## Direct (par défaut)

Règle `listen_port` et forwarde-le sur ta box. Rien d'autre. C'est ce que livre
le template.

## Egress SOCKS5

Règle `socks5_outbound_host` / `socks5_outbound_port`. L'inbound reste direct (tu forwardes donc
toujours `listen_port`). Pratique pour router l'egress via un VPS sans toucher à
l'inbound.

> ⚠️ **`socks5_outbound_*` ne couvre que les connexions aux peers - les annonces
> l'ignorent.** Les annonces sont émises côté Go et ne consultent jamais ces
> clés : un montage relais qui ne règle qu'elles continue d'annoncer depuis
> l'adresse de la machine, et le tracker l'enregistre. Aucune erreur, rien dans
> les logs : la fuite est silencieuse.
>
> Route les annonces avec **`announce_proxy`**
> (`socks5h://user:pass@hote:port`), par moteur. Note que les trackers UDP sont
> sautés tant qu'elle est active - SOCKS5 ne porte que du TCP, et retomber sur
> un datagramme direct divulguerait justement l'adresse que tu caches.

## Relais PROXY-v2 (change ton IP publique sans VPN)

Pose le compagnon
**[hydra-relay](https://github.com/Kheopsian/hydra-relay)** sur un VPS pas cher.
Les peers entrants tapent le VPS (haproxy + PROXY protocol v2) et atterrissent
sur Hydra avec leur **vraie IP préservée** ; `socks5_outbound_*` fait sortir
l'egress par le même VPS. Résultat : ta seedbox affiche l'IP du VPS, dans les
deux sens, **sans tunnel L3/VPN** - juste 12 octets d'en-tête PROXY-v2, aucun
coût MTU ou module kernel.

Clés : `listen_port_proxy_v2`, `listen_addr_proxy_v2`, `proxy_v2_trusted_sources`
(l'IP du relais, pour que l'en-tête soit accepté).

Pourquoi c'est mieux qu'un tunnel WireGuard pour ce job : pas de tunnel à
maintenir, pas de souci MTU, et les vraies IP des peers survivent (un simple
egress SOCKS/VPN les cache).

## gluetun / port forwardé dynamique

Fais tourner un moteur dans un conteneur VPN dont le port forwardé tourne. Hydra
**rebind son listener sans redémarrage** - torrents et connexions peers vivantes
restent up. Deux façons de pousser le nouveau port, sans composant supplémentaire :

- CLI (n'importe quel nœud, y compris un `--agent-only` sans API HTTP) :
  `hydra set-listen-port <socket-moteur> <port>`
- HTTP (monolithe / front) : `POST /api/{race,hoard}/listen-port {"port":N}`

Câble-le au hook natif de gluetun, exactement comme les gens le font pour
qBittorrent :

```yaml
# service gluetun
environment:
  - VPN_PORT_FORWARDING=on
  - VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh -c 'hydra set-listen-port /config/hoard.sock {{PORTS}}'
```

> ⚠️ **Un port forwardé sert un moteur.** Deux moteurs = deux process qui ne
> peuvent pas partager un port TCP inbound. Si ton VPN ne forwarde qu'un seul
> port, ne le pointe **pas** sur les deux - fais tourner un moteur par gluetun
> ([[Topologies de déploiement|Deployment-Topologies-FR]]). Détail complet sur la
> page [[Gluetun (VPN)|Gluetun-VPN-FR]].

## Avec quelle famille d'adresses tu annonces

`[announce_ip_modes]` le règle par tracker : `v4`, `v6`, ou `auto` (le défaut).
`auto` envoie une annonce par famille disponible sous le **même peer_id**, comme
le fait libtorrent, pour que le tracker garde **un** pair joignable aux deux
adresses.

Ne force `v4` ou `v6` que pour un tracker qui compte les deux adresses comme
deux pairs, ou qui plafonne les pairs par compte. Se tromper là-dessus, c'est
ainsi qu'un nœud finit par annoncer exclusivement en IPv6 et reste invisible de
tous les pairs v4-only - sans la moindre erreur nulle part.

Voisin : `announce_ip` annonce une adresse précise dans le paramètre BEP-7
`ip=`. Laisse-la vide, sauf si les annonces sortent par un autre chemin que
celui où les pairs te joignent **et** que le tracker honore le paramètre -
beaucoup l'ignorent.

Les clés avancées (`listen_port_proxy_v2`, `socks5_outbound_*`, …) sont opt-in et
désactivées par défaut.
