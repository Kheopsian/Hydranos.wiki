[🇬🇧 English](Jobs-and-Moving-Data) · **🇫🇷 Français**

# Travaux & déplacement de données

Certains travaux n'entrent pas dans une requête HTTP. Déplacer les données d'un
torrent d'un système de fichiers à un autre prend des minutes, voire des heures :
l'appelant ne peut pas garder une connexion ouverte aussi longtemps, un
redémarrage perdrait la trace de ce qui était à moitié fait, et rien d'autre
dans Hydra ne pourrait demander ce qui tourne en ce moment.

Ce travail devient donc un **job** : une ligne en base, avec un état, un
compteur de progression et un bouton d'annulation. L'onglet **Jobs** de l'UI en
est la liste.

## Ce que vous voyez

| Colonne | Signification |
|---|---|
| Type | La nature du travail. `move` aujourd'hui |
| Torrent | Le nom du torrent concerné, et son hash complet |
| État | `pending`, `running`, `verifying`, `done`, `failed`, `cancelled` |
| Progression | Octets copiés sur le total |
| Erreur | La raison de l'échec, le cas échéant |

Un job survit au torrent sur lequel il a agi : c'est pourquoi le nom est copié
dans le job à sa création - un hash seul n'est ni lisible ni cherchable.

## Déplacer des données

Un déplacement se déclenche depuis l'UI : **changez la catégorie d'un torrent**,
et si cette catégorie pointe vers un autre chemin, Hydra propose de déplacer les
données avec. Le torrent continue de seeder depuis là où les octets se trouvent
réellement.

### Sur le même système de fichiers

C'est un renommage. Atomique, instantané, aucun octet copié, et **tous les liens
physiques survivent** - ce qui compte si votre installation `*arr` fait des
hardlinks des données vers une bibliothèque média.

### D'un système de fichiers à un autre

Les octets doivent être copiés, et l'ordre des opérations est toute la
conception :

1. Copier dans un **répertoire de transit** sur la cible.
2. **Vérifier** ce qui est arrivé.
3. Basculer en place, en n'arrêtant le torrent que le temps de la bascule.
4. Pointer le moteur vers le nouveau chemin et relancer le torrent.
5. **Alors seulement**, supprimer la source.

La source n'est jamais supprimée avant que la destination soit vérifiée. Une
interruption à n'importe quel moment laisse les données intactes là où le
torrent seede encore, plus un répertoire de transit que la tentative suivante
réutilise - ou que vous pouvez simplement supprimer.

### Liens physiques

Un déplacement entre systèmes de fichiers **casse les liens physiques**, par
définition : la copie est un nouvel inode, et ce qui pointait vers l'ancien
continue de pointer vers l'ancien. Hydra compte d'abord les fichiers liés et
**demande avant de continuer**. Votre réponse est stockée dans le job, pour
qu'un job repris après un redémarrage ne réponde pas silencieusement à votre
place.

### Débit

Un déplacement lit et écrit sur les disques mêmes depuis lesquels les torrents
sont servis, avidement et séquentiellement. Sans plafond, le seed s'en ressent.
La copie est donc plafonnée à **200 Mo/s** par défaut - `move_max_mb_per_sec`
dans `[daemon]`, où un `0` explicite signifie sans plafond. À ce rythme, un
déplacement de 100 Go prend environ huit minutes.

La façon honnête de le régler, c'est de regarder votre premier vrai
déplacement.

## Déplacer entre nœuds

Avec plusieurs nœuds, des données peuvent passer de l'un à l'autre. Celui-ci ne
copie pas de fichiers : il transfère le torrent **pièce par pièce** entre les
deux moteurs, vérifie le résultat sur la destination, et l'y démarre.

Deux formes, issues de la même mécanique :

- **Dupliquer** - la destination adopte le torrent et se met à le seeder. La
  source le garde aussi.
- **Déplacer** - pareil, puis la source le relâche. Ce relâchement est la seule
  différence entre les deux.

Si le transfert échoue après que la destination a déjà adopté le torrent,
l'adoption est défaite plutôt que laissée en place.

## Reprise après un redémarrage

Les jobs sont en SQLite : un redémarrage ne les perd pas. La suite dépend du
type de job, parce que lui seul sait si la moitié de son travail sur disque est
récupérable : un déplacement reprend dans son répertoire de transit, en
réutilisant ce qui est déjà arrivé.

## API

| Point d'entrée | Rôle |
|---|---|
| `GET /api/jobs` | Lister les jobs |
| `GET /api/jobs/:id` | Un job |
| `DELETE /api/jobs/:id` | Annuler un job en cours |
| `POST /api/jobs/move-remote` | Lancer un déplacement ou une duplication entre nœuds |

## D'autres types de jobs plus tard

La forme est volontairement générale. Un déplacement est le premier type de job,
pas le seul : les mêmes enregistrements et le même exécuteur portent tout ce qui
doit survivre à un redémarrage, rapporter sa progression et pouvoir être annulé.

## Voir aussi

- [[Catégories & routage|Categories-and-Routing-FR]] - à quoi correspond une catégorie
- [[Topologies de déploiement|Deployment-Topologies-FR]] - faire tourner les nœuds entre lesquels les données circulent
- [[Référence de configuration|Configuration-Reference-FR]] - `move_max_mb_per_sec`
