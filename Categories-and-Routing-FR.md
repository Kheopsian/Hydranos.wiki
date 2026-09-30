[🇬🇧 English](Categories-and-Routing) · **🇫🇷 Français**

# Catégories & routage

Une **catégorie** dans Hydra est un label avec deux conséquences : elle décide
*quel moteur* héberge un nouveau torrent (par son **mode**) et *où sur le
disque* il est sauvegardé (par son **chemin de sauvegarde**).

## Ce que contient une catégorie

- **mode**, `race` ou `hoard` : le moteur auquel un nouveau torrent de cette
  catégorie est ajouté.
- **chemin de sauvegarde** : le dossier où ses torrents sont enregistrés.
  Obligatoire.
- **graduate to** (catégories race seulement) : la catégorie hoard vers
  laquelle part un torrent qui doit quitter le disque race mais doit encore du
  temps de seed à son tracker.
- **transit** (catégories hoard seulement) : un torrent qui arrive ici est
  supprimé une fois son obligation de seed payée. À laisser désactivé pour une
  bibliothèque.

Les catégories s'éditent depuis l'onglet **Categories** de l'UI, ou via l'API
(`/api/categories`).

> **Non appliqués en 4.x : placement, stratégie, chemin par agent, réserve
> d'espace libre.** Ces champs de routage multi-agents hérités de la 3.x
> (`placement`, `strategy` comme `all` ou `least_torrents`, `agents`,
> `min_free_bytes`) sont toujours acceptés par l'API et conservés dans la
> catégorie, mais **rien ne les lit** : une catégorie route sur son seul mode.
> Les premières versions 4.x les affichaient encore dans le formulaire ; les
> régler ne changeait rien.

## Comment marche le routage

Pour chaque ajout, natif, UI ou shim qBit :

- **Moteur** : un moteur donné explicitement à l'ajout l'emporte. Sinon, le
  mode de la catégorie choisit le moteur `race` ou `hoard`. Une **catégorie
  inconnue part en race**, comme en 3.x et comme l'attendent les setups
  `*arr` / autobrr.
- **Chemin** : un chemin donné explicitement à l'ajout l'emporte. Sinon, celui
  de la catégorie. Sans l'un ni l'autre, l'ajout est **refusé** : Hydra ne
  devine pas un dossier qu'il faudrait ensuite chercher.
- **Shim qBit** (`/api/v2/torrents/add`) : le champ `category` pilote le même
  routage, donc autobrr / `*arr` posent juste une catégorie et Hydra place.

Pour mettre un torrent sur un moteur précis, nommez le moteur à l'ajout, ou
utilisez **Move to engine** (clic droit) ensuite.

Changer le chemin d'une catégorie n'affecte que les **nouveaux** torrents ;
les existants ne sont pas déplacés automatiquement.

Voir [[Topologies de déploiement|Deployment-Topologies-FR]] pour le câblage des
moteurs/agents, et
[[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]]
pour l'interaction données-sur-disque ↔ chemin de sauvegarde.
