[🇬🇧 English](Operating-Hydra) · **🇫🇷 Français**

# Exploiter Hydra

Le quotidien : logs, sondes, arrêt, profilage.

## Logs

Hydra journalise dans l'onglet **Logs** de l'UI et recopie le flux dans un
fichier, `hydra.log`, à côté de votre configuration. La console reste
volontairement silencieuse — seules les erreurs y arrivent.

Le miroir fichier **tourne tout seul à 128 Mio × 5**. Ce plafond existe parce
que ce log est bavard : une ligne par connexion entrante de pair, ce qui avait
atteint 41 Go en production avant que le miroir soit plafonné.

Mettez `HYDRA_LOG_STDOUT=1` pour envoyer le flux sur stdout à la place —
`docker logs hydra`, ou le journal de votre superviseur. Toute valeur autre que
`0`/`false`/`no`/`off` l'active.

> **Sur stdout, rien ne tourne sans que vous le demandiez.** Le pilote
> `json-file` par défaut de Docker ne plafonne rien du tout. Le
> `docker-compose.yml` livré fixe `max-size: 128m` et `max-file: 5` pour coller
> au miroir fichier ; avec un `docker run` nu, passez la même chose ou les 41 Go
> reviennent.

## Sonde de santé

Un nœud `--agent-only` sert `GET /health`, pour qu'un orchestrateur puisse
sonder un nœud qui n'a pas d'API REST à lui. Tout le reste sur cet écouteur
renvoie 404 — c'est une sonde, pas une API.

Où il écoute :

- Non renseigné — `api_host:api_port` de `[daemon]`.
- `--health-addr <hôte:port>` ou `HYDRA_HEALTH_ADDR` — ailleurs.
- `--health-addr off` — aucun écouteur HTTP.

Un nœud complet expose `GET /api/status`, que l'UI elle-même interroge.

## Arrêter proprement

Sur SIGTERM, Hydra enregistre son store, puis demande à chaque moteur de vider
ses données de reprise, l'un après l'autre. **Chaque moteur a son propre
budget** — dix secondes par défaut, `HYDRA_STOP_TIMEOUT` pour le changer.

Docker tue un conteneur dix secondes après le SIGTERM, ce qui ne suffit pas pour
deux moteurs : le vidage est coupé et le démarrage suivant revérifie des pièces
déjà complètes. Gardez le délai de grâce du superviseur **au-dessus du double**
de `HYDRA_STOP_TIMEOUT` :

```yaml
stop_grace_period: 30s     # docker compose
```

```bash
docker run --stop-timeout 30 ...      # et : docker stop -t 30 hydra
```

À plusieurs centaines de milliers de torrents, le balayage est plus long —
augmentez les deux.

## Profilage

Les points d'entrée pprof de Go écoutent sur **127.0.0.1:6061** par défaut ;
`HYDRA_PPROF_ADDR` les déplace. Localhost uniquement.

> 6060 n'est délibérément pas la valeur par défaut : c'est un port très
> demandé — CrowdSec le détient sur la machine de production — et le bind a
> échoué silencieusement pendant deux semaines, ne laissant aucun profileur
> précisément quand il en fallait un. Un bind raté est désormais journalisé
> assez fort pour se voir.

## Alertes

Hydra cherche des anomalies toutes les cinq minutes et peut pousser des alertes
sur front montant vers [ntfy](https://ntfy.sh). Mettez votre sujet dans
`HYDRA_NTFY_TOPIC` ; vide désactive la poussée, et l'analyse continue de
tourner.

La première analyse a lieu un intervalle après le démarrage, pas au démarrage :
les annonces ont besoin d'un moment pour converger, et analyser avant, c'est
surtout du bruit.

## Vérification des mises à jour

Hydra demande à GitHub s'il existe une version plus récente toutes les six
heures et l'affiche dans l'UI. Au mieux — un échec est silencieux. Pour ne pas
y participer : `update_check_disabled = true` dans `[daemon]`.

## Où vit l'état

Tout ce qui est durable est dans `data_dir` :

| | |
|---|---|
| `hydra.db` | Le store : torrents, catégories, tags, compteurs, données de reprise, jobs |
| `bench.db` | L'historique de débit derrière l'onglet Benchmark |
| `default.toml` | Votre configuration |
| `hydra.log` | Le miroir de log, sauf s'il est parti sur stdout |

Sauvegardez `hydra.db` et votre TOML, et vous pouvez reconstruire un nœud.

## Voir aussi

- [[Référence de configuration|Configuration-Reference-FR]] — toutes les clés, drapeaux et variables
- [[Dépannage|Troubleshooting-FR]] — quand quelque chose ne va vraiment pas
- [[Topologies de déploiement|Deployment-Topologies-FR]] — nœuds front-only et agent-only
