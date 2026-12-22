🇬🇧 [[English|Web-UI-Tour]] · 🇫🇷 [[Français|Web-UI-Tour-FR]]

# Visite de l'interface web

*S'applique à Hydranos 4.4.*

Cette page s'adresse à toute personne qui ouvre l'interface web sur le port 8199 pour la première fois. Elle parcourt l'en-tête, les onglets, les listes de torrents, le menu du clic droit et le panneau de détail, et renvoie vers la page qui couvre chaque partie en profondeur.

## En-tête

La barre du haut affiche **HYDRANOS**, le sous-titre **Démon torrent** (*Torrent Daemon*) et la version en cours d'exécution. Quand une version plus récente existe, un lien **màj {v}** (*update {v}*) apparaît à côté de la version ; la vérification lit les tags de `Kheopsian/Hydranos` sur GitHub (voir [[Exploiter Hydranos|Operating-Hydranos-FR]]).

Les chiffres à droite portent sur l'instance entière (moteurs race et hoard additionnés) :

| Libellé | Libellé FR | Ce qu'il affiche | Sur un téléphone |
|---|---|---|---|
| **Uptime** | Temps de fonctionnement | depuis combien de temps le démon tourne : `Xd Yh`, ou `Xh Ym` / `Xm` en dessous d'un jour | masqué |
| **Upload** | Envoi | débit d'envoi actuel | affiché |
| **Download** | Téléchargement | débit de téléchargement actuel | affiché |
| **UL Day** | UL du jour | octets envoyés aujourd'hui | masqué |
| **DL Day** | DL du jour | octets téléchargés aujourd'hui | masqué |
| **UL total** | UL total | total envoyé depuis toujours | masqué |
| **DL total** | DL total | total téléchargé depuis toujours | masqué |
| **Ratio** | Ratio | envoi total / téléchargement total | masqué |
| **Exit IP** | IP de sortie | l'adresse publique par laquelle sort le trafic ; `{n} exits` quand les moteurs sortent par des adresses différentes | masqué |

Les compteurs cumulés et leur origine sont expliqués sur [[Supervision & journaux|Monitoring-and-Logs-FR]].

- **IP de sortie** (*Exit IP*) : rafraîchie toutes les 2 minutes ; cliquez dessus pour la rafraîchir tout de suite (info-bulle *Refresh the IP now*). Le chiffre n'est pas affiché du tout quand l'instance ne fait tourner aucun moteur.
- **Incognito** (l'icône en forme d'œil) remplace les noms de torrents, catégories, IP, chemins et trackers par des codes dans tous les tableaux, pour que vous puissiez faire une capture d'écran sans risque. Il ne change que l'affichage de ce navigateur, et recharge la page.
- **Polygone réseau** (la petite forme à droite d'Incognito) : un point par moteur. Sa couleur indique si le moteur peut joindre Internet : vert veut dire oui, ambre que son interface réseau n'a pas encore répondu (par exemple pendant qu'un tunnel VPN s'établit), rouge veut dire non. Vert ne veut **pas** dire que les pairs peuvent se connecter à vous : la page ne le montre pas, lisez donc `GET /api/port-forward` (`engines[].reachable`, `inbound_peers`). Cliquez sur le polygone pour voir le rôle, l'interface, le port et l'adresse publique de chaque moteur ; Échap ferme le panneau. Que faire de ces valeurs : [[Réseau : ports & redirection|Networking-Modes-FR]] et [[VPN & sortie réseau|VPN-and-Egress-FR]].
- **Se déconnecter** (*Sign out* ; l'icône porte-et-flèche tout à droite) déconnecte ce navigateur. Vos autres navigateurs, Sonarr et Radarr continuent de fonctionner (voir **Connexion et déconnexion** plus bas).

Si vous avez activé `start_paused`, une bannière **Pause au démarrage : {engines} n'annonce rien** (*Startup pause: {engines} not announcing*) apparaît après chaque démarrage. Ces moteurs ne contactent aucun tracker ni aucun pair tant que vous n'avez pas cliqué sur **Démarrer maintenant** (*Start now*). Les torrents que vous avez arrêtés vous-même restent arrêtés (voir [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] et [[Moteurs : race & hoard|Engines-Race-and-Hoard-FR]]).

Si le dossier de données est sur un stockage réseau, une barre orange *Configuration détectée sur un stockage réseau ({kind})…* (*Config on network storage detected ({kind})…*) vous rappelle de garder des sauvegardes de `data_dir`. **Compris** (*Got it*) la masque dans ce navigateur.

## Onglets

La barre d'onglets apparaît toujours dans cet ordre. L'onglet actif est conservé dans la barre d'adresse (`http://hydranos.example.org:8199/#hoard`), si bien qu'un favori ou un rechargement rouvre le même onglet.

| Onglet (EN) | Libellé FR | À quoi il sert | Où il est expliqué |
|---|---|---|---|
| **Overview** | Vue d'ensemble | résumé de l'instance entière : envoi total depuis toujours, une carte **Moteur Race** (*Race engine*), une carte **Moteur Hoard** (*Hoard engine*), une carte **Engine {id}** par moteur supplémentaire (au-delà de race et hoard), **Stockage** (*Storage* : taille seedée, données sur disque, liens physiques), **Records** | [Supervision & journaux](Monitoring-and-Logs-FR) |
| **Race** | Race | les torrents de tous les moteurs de rôle race (titre **Torrents Race** (*Race Torrents*)), les cartes de drain par volume, la liste **Graduating** | [Moteurs : race & hoard](Engines-Race-and-Hoard-FR), [Drain race & graduation](Race-Drain-and-Graduation-FR) |
| **Hoard** | Hoard | les torrents du moteur hoard (titre **Torrents Hoard** (*Hoard Torrents*)), avec recherche, puces d'état et facettes ; fusionne aussi les lignes des nœuds déclarés | cette page, [Moteurs : race & hoard](Engines-Race-and-Hoard-FR) |
| **Categories** | Catégories | créer et modifier les catégories (nom, **Mode**, **Chemin d'enregistrement** (*Save Path*), **Transit area**, **Passer vers (catégorie Hoard)** (*Graduate to (hoard category)*)) | [Catégories & routage](Categories-and-Routing-FR) |
| **Nodes** | *(reste en anglais)* | **This node** (ses moteurs, **+ Add an engine**) et **Other nodes** (**+ Enrol a machine**, **+ Declare an existing one**, par nœud **Modifier** (*Edit*) et **Changer la clé** (*Rotate key*)) | [Nœuds & plusieurs machines](Nodes-and-Multiple-Machines-FR), [Moteurs : race & hoard](Engines-Race-and-Hoard-FR) |
| **Workflows** | *(reste en anglais)* | déclencheur + conditions + actions, avec **Aperçu** (*Preview*) et un journal **Activity** | [Workflows](Workflows-FR) |
| **RSS** | *(reste en anglais)* | **Flux RSS** (*RSS feeds* : **Tout rafraîchir** (*Refresh all*), **+ Flux** (*+ Feed*), par flux **Articles** / **Rafraîchir** (*Refresh*) / **Modifier** (*Edit*) / **Supprimer** (*Delete*), et un bouton **Téléchargement** (*Download*) par article) et **Règles de téléchargement automatique** (*Automatic download rules* : **+ Nouvelle règle** (*+ New rule*), syntaxe de règle de qBittorrent, **Aperçu** (*Preview*)) | [RSS et téléchargements automatiques](RSS-and-Automatic-Downloads-FR) |
| **Trackers** | Trackers | passkey par tracker, **Minimum seed**, famille IP d'annonce, **Mute** / **Masquer** (*Hide*), compteurs d'erreurs, statistiques par tracker | [Trackers & annonces](Trackers-and-Announces-FR) |
| **Config** | Config | cartes **Compte** (*Account*), **Filtre IP** (*IP filter*), **Dossiers surveillés** (*Watched folders*), **Personnalisation** (*Personalisation*), **Duplicate data**, **Paramètres avancés (default.toml)** (*Advanced settings (default.toml)* ; sous-onglets **Réseau** (*Network*), **Général** (*General*), **Session Race**, **Session Hoard**, **Trackers et réseau** (*Trackers & Network*), **Maintenance**, **Other**, **Import** ; les sous-onglets entre **Réseau** et **Import** n'apparaissent que si `default.toml` a une section pour eux) | [Configuration : vue d'ensemble](Configuration-Reference-FR), [Réseau : ports & redirection](Networking-Modes-FR) (sous-onglet Réseau), [Sécurité & accès](Security-and-Access-FR) (Compte) |
| **Benchmark** | Performances | cartes en direct (plus **Upload {id}** / **Download {id}** / **Pairs {id}** (*Peers {id}*) par moteur supplémentaire), chiffres d'annonce, graphiques d'historique, **Test de débit** (*Speedtest* ; **▶ Lancer maintenant** (*▶ Run now*)), **Comparaison A / B** (*A / B comparison* ; **Comparer** (*Compare*)) | [Supervision & journaux](Monitoring-and-Logs-FR) |
| **Changelog** | Journal des changements | les notes de version (`CHANGELOG.md`) affichées dans la page | `CHANGELOG.md` dans le [dépôt](https://github.com/Kheopsian/Hydranos) |
| **Logs** | Journaux | les lignes récentes du journal du démon, filtrées par module (**Tous les modules** (*All modules*)), niveau, période et texte ; **En direct** (*Live*) suit les nouvelles lignes ; **Copier** (*Copy*), **Exporter** (*Export*), **Signaler un problème** (*Report issue*) | [Supervision & journaux](Monitoring-and-Logs-FR) |
| **Jobs** | Jobs | déplacements de données persistants en arrière-plan (`move_data`, `graduate`, les déplacements vers un autre nœud affichés **En attente du node** (*Waiting for the node*)) | [Jobs, actions groupées & déplacement](Jobs-and-Moving-Data-FR) |
| **+ Add Torrent** | + Ajouter un torrent | ajout par envoi d'un `.torrent`, chemin côté serveur ou magnet ; **Magnets** en attente | [Ajouter des torrents & données existantes](Adding-Torrents-and-Existing-Data-FR) |

Deux onglets affichent un badge quand quelque chose demande votre attention. Sur **Race**, un badge rouge compte les torrents bloqués, qu'Hydranos ne peut ni supprimer ni déplacer pour faire de la place (voir [[Drain race & graduation|Race-Drain-and-Graduation-FR]]) ; cliquez dessus pour ouvrir l'historique du drain. Sur **Trackers**, le badge est rouge quand un tracker demande une action de votre part, et ambre quand des trackers vous ralentissent seulement ou sont injoignables.

L'assistant d'import pour qBittorrent et Transmission n'a pas d'onglet. Il s'ouvre de lui-même jusqu'à ce que vous cliquiez sur **Passer** (*Skip*) ou importiez quelque chose, et reste disponible sous **Config** › **Paramètres avancés (default.toml)** › **Import** › **Importer…** (*Import…*) (voir [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]]).

## Travailler avec les torrents

Les onglets **Race** et **Hoard** affichent un tableau de torrents. Il n'y a pas de boutons par ligne : un clic ouvre le panneau de détail, un clic droit ouvre le menu contextuel.

### Sélectionner des lignes

- Un clic sélectionne une ligne et ouvre son panneau de détail.
- Ctrl-clic (Cmd-clic sous macOS) ajoute ou retire une ligne ; Maj-clic sélectionne une plage parmi les lignes affichées.
- **Ctrl+A sur l'onglet Hoard sélectionne tous les torrents qui correspondent à votre recherche et à vos filtres**, même ceux qui ne sont pas affichés à l'écran. Si vous changez le filtre, la sélection est abandonnée. Si davantage de torrents correspondent au moment où vous agissez, Hydranos redemande confirmation. Ctrl+A ne fait rien sur l'onglet Race.
- Échap ou un clic à l'extérieur efface la sélection et ferme les panneaux.

### Le menu contextuel

Faites un clic droit sur une ligne sélectionnée. Le menu a pour titre `{n} torrent selected` (`{n} torrents selected` pour plusieurs) et comporte jusqu'à cinq groupes :

| Groupe | Éléments |
|---|---|
| **État** (*State*) | **Arrêter** (*Stop*), **Démarrer** (*Start*), **Forcer le téléchargement** (*Force download*), **Ne plus forcer** (*Stop forcing*) (les éléments de forçage seulement pour les torrents hoard incomplets ; forcer marque le torrent pour la puce **Forced**, et la file de téléchargement le fait tourner au-delà de son plafond) |
| **Torrent** | **Re-annoncer** (*Reannounce*), **Vérifier à nouveau** (*Recheck*) (lignes hoard seulement), **Changer de catégorie ›** (*Change category ›* ; avec *Aucune catégorie* (*No category*) en tête, qui efface l'étiquette), **Changer de catégorie + déplacer les fichiers ›** (*Change category + move files ›*), **Déplacer vers un dossier…** (*Set location…*), **Limiter le débit…** (*Limit rate…*), **Limites de partage…** (*Share limits…*), **Téléchargement séquentiel** (*Sequential download*) ✓, **Première/dernière pièce d'abord** (*First/last piece first*) ✓, **Modifier les tags ›** (*Edit tags ›*) (lignes hoard seulement) |
| **Node** | **Duplicate to engine ›**, **Move to engine ›**. Ce groupe apparaît dès que ce nœud fait tourner deux moteurs (race + hoard sur toute installation par défaut) ou qu'un autre nœud est déclaré sur l'onglet **Nodes** |
| **Exporter** (*Export*) | **Télécharger les .torrent (.zip)** (*Download .torrent files (.zip)*), **Télécharger la liste des hash (.txt)** (*Download hash list (.txt)*), **Télécharger en CSV** (*Download as CSV*) |
| **Supprimer** (*Remove*) | **Retirer le torrent** (*Remove torrent*), **Retirer + supprimer les fichiers** (*Remove + delete files*) |

- **Limiter le débit…** ouvre *Limit rate: {n} torrents* avec **Limite d'envoi (Kio/s)** (*Upload limit (KiB/s)*) et **Limite de réception (Kio/s)** (*Download limit (KiB/s)*) : le plafond propre au torrent, `0` = pas de plafond propre (celui du moteur s'applique toujours), un champ vide garde la valeur actuelle. Avec un seul torrent sélectionné, les champs sont préremplis depuis le démon.
- **Limites de partage…** ouvre *Share limits: {n} torrents* avec **Limite de ratio** (*Ratio limit*), **Limite de durée de seed (minutes)** (*Seeding time limit (minutes)*) et **Limite de seed inactif (minutes)** (*Inactive seeding time limit (minutes)*) : `-2` = celle du moteur, `-1` = pas de limite, vide = inchangé. Un seed qui doit encore à son tracker son temps de seed minimum n'est jamais arrêté ni retiré. Ce que font les limites : [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]].
- **Téléchargement séquentiel** et **Première/dernière pièce d'abord** basculent sur toute la sélection ; la coche n'apparaît que quand tous les torrents sélectionnés ont le réglage. Les coches sont lues depuis le démon pour 50 torrents sélectionnés au plus ; au-delà, ou après Ctrl+A sur un filtre, elles s'affichent décochées et un clic active le réglage. Voir la section *Ordre de téléchargement* de [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]].
- **Changer de catégorie + déplacer les fichiers ›** vers une catégorie qui tourne dans un autre moteur avertit que le torrent cesse de seeder pendant la copie de ses données, puis continue dans ce moteur (suivez-le sur **Jobs**).

Ce que chaque élément fait aux données, aux liens physiques et aux catégories est décrit sur [[Jobs, actions groupées & déplacement|Jobs-and-Moving-Data-FR]] ; sur les lignes qui viennent d'un autre nœud, plusieurs éléments échouent ou agissent sur la copie locale (voir [[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]]).

### Chaque action du menu est une tâche groupée

Chaque élément du menu, sauf le groupe **Exporter**, s'exécute comme une **tâche groupée** (*bulk task*), que vous ayez sélectionné un torrent ou des milliers. Si elle dure un peu, un panneau montre la progression et les résultats, par exemple `{n} done`, `{n} refused (cooldown)`, `{n} not on this node`, `{n} left in place (hardlinks)` ou `{n} failed`.

Les éléments **Exporter** téléchargent un fichier dans votre navigateur, sans panneau de progression. **Télécharger les .torrent (.zip)** demande d'abord s'il faut **Garder les trackers** (*Keep trackers*) ou **Retirer les trackers** (*Remove trackers*) : le `.torrent` d'un tracker privé contient votre passkey, retirez-les donc avant de partager le fichier.

```mermaid
flowchart LR
    A["Clic droit sur les lignes sélectionnées"] --> B["Élément du menu contextuel"]
    B -->|"tout groupe sauf Export"| C["POST /api/selection/:action<br/>sélection + paramètres"]
    C --> D["Le serveur lance une tâche groupée<br/>et renvoie son id"]
    D --> E["Panneau de progression<br/>affiché après 400 ms"]
    E -->|"interroge"| F["GET /api/selection/jobs/:id"]
    F --> E
    E -->|"Annuler"| G["POST /api/selection/jobs/:id/cancel<br/>s'arrête entre deux torrents"]
```

- **Réduire** (*Minimize*) ancre le panneau dans un coin ; **Annuler** (*Cancel*) arrête la tâche entre deux torrents ; **Fermer** (*Close*) fait disparaître une tâche terminée.
- Vous pouvez recharger la page : le panneau revient. Une tâche terminée reste consultable pendant une heure.
- Un redémarrage d'Hydranos met fin à la tâche et perd son résultat. Les tâches groupées n'apparaissent jamais dans l'onglet **Jobs**.
- Au-delà de 500 torrents, **Arrêter**, **Démarrer** et les deux éléments **Supprimer** demandent d'abord une confirmation.

Une tâche groupée n'est pas un job. Les **Jobs** sont uniquement les déplacements de données persistants listés sur l'onglet **Jobs** ; **Changer de catégorie + déplacer les fichiers ›** et **Déplacer vers un dossier…** lancent un tel job pour chaque torrent dont les données doivent bouger. Voir [[Jobs, actions groupées & déplacement|Jobs-and-Moving-Data-FR]].

### La liste Hoard

Le moteur hoard est conçu pour de très grosses bibliothèques, donc sa liste fonctionne différemment de la liste race :

- **Côté serveur.** La recherche, le tri, les puces d'état et les facettes sont appliqués par le serveur. Seules les **500** premières lignes correspondantes sont dessinées ; affinez le filtre ou le tri pour voir les autres. Ctrl+A agit malgré tout sur toutes les correspondances.
- **Recherche** (`Search…`) : les mots se combinent (tous doivent correspondre), `.`, `_` et `-` comptent comme des espaces, et 6 caractères hexadécimaux ou plus correspondent à un info hash.
- **Puces d'état** (une à la fois, avec les nombres) : **Tout** (*All*), **En partage** (*Seeding*), **En partage actif** (*Actively Seeding*), **En téléchargement** (*Downloading*), **Forced**, **Arrêté** (*Stopped*), **En file** (*Queued*), **Vérification** (*Checking*), **Erreur de tracker** (*Tracker Error*), **Erreur** (*Error*).
- **Facettes** (les listes de filtres à côté du tableau) : groupes **Erreurs de tracker** (*Tracker errors* ; seulement tant qu'un tracker est en erreur : **Mort chez le tracker** (*Dead on the tracker*), **Passkey invalide** (*Bad passkey*), **Quota atteint** (*Rate-limited*), **Tracker injoignable** (*Tracker unreachable*), **Autre erreur** (*Other error*)), **Trackers**, **Catégories** (*Categories*), **Tags**, plus les puces `No tracker`, `Uncategorized`, `Untagged`. **Cliquez sur une puce pour inclure, clic droit pour exclure.** Plusieurs puces se combinent.
- **Retirer les filtres** (*Reset filters*) apparaît dès que quelque chose filtre, et efface tout.
- Badges d'état des lignes : `stopped` (arrêté par vous, survit à un redémarrage), `queued` (en attente d'un emplacement de téléchargement, ou d'un emplacement de seed quand `queueing` est actif), `error` (ses données n'ont pas pu être lues).

La liste **Race** est plus simple : tout le moteur race est récupéré d'un coup, la recherche filtre dans le navigateur (mêmes règles de correspondance), et il n'y a ni puces ni facettes. Elle liste les torrents de tous les moteurs de rôle race de cette instance.

### Colonnes

Sur les deux listes et les deux tableaux de pairs : cliquez sur un en-tête pour trier, faites-le glisser pour réordonner, faites glisser son bord pour redimensionner, et faites un clic droit sur un en-tête pour ouvrir le menu **Colonnes** (*Columns*) afin d'afficher ou masquer des colonnes (par exemple **Chemin d'enregistrement**, **Liens physiques** (*Hardlinks*) ou **Vérifié** (*Checked*) sur le tableau Hoard). La disposition est enregistrée dans ce navigateur.

## Le panneau de détail

Cliquez sur une ligne pour ouvrir son panneau de détail sous le tableau. Il se rafraîchit toutes les 3 secondes tant qu'il est ouvert.

| Onglet du panneau | Race | Hoard | Ce qu'il affiche |
|---|---|---|---|
| **Info** | oui | oui | cartes, pairs, trackers (ci-dessous) |
| **Chronologie** (*Timeline*) | oui | non | le résultat de la course (**Gagné !** (*Winner!*) ou `Lost by {delta}`), des graphiques de progression et de téléchargement par pair, un journal **Événements** (*Events*). Il lit la base de benchmark (`bench.db`) ; sans données pour ce torrent, il reste vide. Voir [Supervision & journaux](Monitoring-and-Logs-FR) |
| **Contenu** (*Content*) | oui | oui | la liste **Fichiers** (*Files*) : **Chemin** (*Path*), **Taille** (*Size*), **Téléchargé** (*Downloaded*), **Progression** (*Progress*, avec une barre) et **Priorité** (*Priority*), fichiers inachevés d'abord. `–` quand le moteur n'a pas encore de carte des pièces pour le torrent. La ligne de résumé donne `{done} downloaded · {missing} missing`, plus `séquentiel` / `première/dernière pièce d'abord` quand ils sont réglés. **Priorité** vaut **Normale** (*Normal*), **Haute** (*High*) ou **Maximale** (*Maximum*) (1, 6, 7 chez qBittorrent) et change l'ordre dans lequel les fichiers sont téléchargés, jamais le fait qu'ils le soient : chaque fichier est toujours téléchargé, il n'y a pas de *ne pas télécharger*. En lecture seule sur une ligne venant d'un autre nœud |

Sur l'onglet **Info** :

- **Général** (*General*) : état, progression, taille, téléchargé, envoyé, ratio, **Chemin d'enregistrement**, **Info hash** (*Info Hash*).
- **Débit et connexions** (*Speed & Connections*) : débits, **Limites de débit** (*Speed limits* : `↑ … · ↓ …` : le plafond propre au torrent, `… (engine)` quand celui du moteur est le plus serré, ou `illimité` (*unlimited*)), **Limites de partage** (*Share limits* : `ratio … · seeding … min · inactive … min`, `aucune` (*none*) pour un champ sans limite, `(engine)` là où la valeur vient du moteur, puis `→` l'action, par exemple `arrêt` (*stop*), quand une limite est réglée), moyennes, pairs et seeds connectés, pièces et taille de pièce, date d'ajout, **Temps de partage** (*Seeding Time*) (le panneau race affiche aussi les seeds/leechers de l'essaim).
- **Pairs connectés** (*Connected Peers*) : une carte des **Pièces** (*Pieces*) et le tableau des pairs (**IP**, **Client**, **Progression** (*Progress*), **Descendant** (*Down*), **Montant** (*Up*), **Téléchargé** (*Downloaded*), **Envoyé** (*Uploaded*), **Drapeaux** (*Flags*)), qui défile à l'intérieur de sa carte. Chaque ligne a un bouton **Bannir** (*Ban*) : l'adresse est déconnectée tout de suite et refusée à partir de là. Les bannissements sont listés et retirés dans **Config** › **Filtre IP** (voir [[Réseau : ports & redirection|Networking-Modes-FR]]).
- **Trackers** : une ligne **Announced as** / **Next announce** avec le peer id annoncé par ce torrent, puis le tableau **Tracker** / **Statut** (*Status*) / **Last** / **Suivant** (*Next*) / **Scrape** et le bouton **Edit trackers**. L'éditeur prend une URL par ligne, une ligne vide commençant un nouveau palier (tier). Voir [[Trackers & annonces|Trackers-and-Announces-FR]].

Sur le panneau hoard, un torrent dont les données ne peuvent pas être lues affiche l'encadré *This torrent cannot read its data* avec le conseil de restaurer les fichiers puis de lancer une revérification.

## Personnalisation

Tout ce qui suit est stocké dans **ce navigateur** uniquement (`localStorage`) : un autre navigateur, ou une autre personne utilisant la même instance, garde ses propres réglages. Rien ne demande de redémarrage.

| Réglage | Où | Choix |
|---|---|---|
| **Langue** (*Language*) | écran de premier démarrage ; ensuite **Config** › **Paramètres avancés (default.toml)**, carte du haut **Langue** › **Langue de l'interface** (*Interface language*) | English, Francais, Deutsch, Espanol, Italiano, Portugues, Nederlands. La changer recharge la page. Par défaut : la langue préférée du navigateur si elle est proposée, sinon l'anglais |
| **Thème** (*Theme*) | **Config** › **Personnalisation** | Abyss (par défaut), Slate, Ember, Kelp, Daylight. S'applique immédiatement |
| **Onglets** (*Tabs*) | **Config** › **Personnalisation** | décochez un onglet pour le retirer de la barre. Cela masque seulement le lien : la fonction et son API continuent de marcher. **Vue d'ensemble** (*Overview*) et **Config** ne peuvent pas être masqués |
| **Unités d'affichage** (*Display units*) | **Config** › **Paramètres avancés (default.toml)**, carte du haut | **Tailles** (*Sizes*) : `Binary — KiB / MiB / GiB` ou `Decimal — KB / MB / GB` ; **Débits** (*Speeds*) : `Bytes/s — KiB/s, MiB/s` ou `Bits/s — Mbps, Gbps` |
| Disposition des colonnes, tri, Incognito | les tableaux, l'en-tête | comme décrit plus haut |

Le bouton **Revenir aux valeurs par défaut** (*Reset to defaults*) de la carte **Personnalisation** ne réinitialise que le thème et les onglets masqués. Celui des **Paramètres avancés** porte le même nom mais réécrit `default.toml` et redémarre Hydranos. Les boutons de redémarrage arrêtent Hydranos proprement, puis la politique de redémarrage de Docker ou systemd le relance ; sous Windows, il se relance lui-même. Si vous l'avez lancé à la main sous Linux, il reste arrêté (voir [[Exploiter Hydranos|Operating-Hydranos-FR]]).

Seul le français est traduit en grande partie, et même là, beaucoup de boutons et quelques noms d'onglets restent en anglais. Les cinq autres langues couvrent quelques écrans et utilisent l'anglais partout ailleurs.

## Connexion et déconnexion

- **Démarrage** : pendant qu'Hydranos charge vos torrents, la page montre un écran de démarrage avec un compteur (`{restored} / {total} torrents`). Il disparaît tout seul.
- **Premier démarrage** : l'écran **Bienvenue dans Hydranos** (*Welcome to Hydranos*) demande une langue, un nom d'utilisateur (`admin` si vous ne le changez pas), un mot de passe d'au moins 8 caractères et le code de configuration du journal. Cliquez ensuite sur **Créer le compte** (*Create account*). Détails : [[Installation & premier démarrage|Installation-and-First-Run-FR]] et [[Sécurité & accès|Security-and-Access-FR]].
- **Ensuite** : la boîte de dialogue **Hydranos login** (**Sign in**) demande ce nom d'utilisateur et ce mot de passe. Votre navigateur reste ensuite connecté en gardant la clé API.
- Si la clé API change, la boîte de connexion revient avec *Session invalide, se reconnecter.* (*Session invalid, please sign in again.*).
- **Open** sur l'onglet **Nodes** ouvre l'interface web d'un autre nœud, déjà connectée.
- **Se déconnecter** (*Sign out* ; l'icône tout à droite de l'en-tête) ne déconnecte que ce navigateur. Pour déconnecter tous les navigateurs et outils d'un coup, changez la clé API (`[daemon] api_key`). Voir [[Sécurité & accès|Security-and-Access-FR]].
- La clé API n'est affichée qu'à un seul endroit : **Config** › **Paramètres avancés (default.toml)** › **Général**, ligne `api_key` (avec des boutons pour la générer et la copier).

## Affichage mobile

En dessous de 768 pixels de large :

- l'en-tête ne garde que **Envoi** (*Upload*) et **Téléchargement** (*Download*) (plus l'œil incognito, le polygone réseau et **Se déconnecter**) ;
- les tableaux passent à un jeu réduit de colonnes, chaque cellule étiquetée : Race **Nom** (*Name*), **Progression**, **Descendant**, **Montant** ; Hoard **Nom**, **État** (*State*), **Progression**, **Montant** ; pairs **IP**, **Progression**, **Descendant**, **Montant** ;
- les facettes hoard se replient derrière un bouton **▸ Filtres** (*▸ Filters*), qui affiche le nombre de filtres actifs, par exemple `▸ Filtres (2)`.

Tout le reste (onglets, menu contextuel, panneau de détail) est identique à la version bureau.

## Limites de l'interface en 4.4

Ce qui manque encore ou reste partiel dans l'interface web :

> **Bug connu en 4.4 :** la page n'indique jamais si les pairs peuvent joindre un moteur. Le point du panneau Réseau dit seulement si le moteur peut joindre Internet, et son info-bulle mentionne un point de santé qui n'existe pas. Lisez plutôt `GET /api/port-forward` (`engines[].reachable`, `inbound_peers`).

- Les coches **Téléchargement séquentiel** / **Première/dernière pièce d'abord** ne sont pas lues pour plus de 50 torrents sélectionnés ni après Ctrl+A sur un filtre : elles s'affichent décochées et un clic active le réglage.
- Une **Priorité** de fichier ne peut pas valoir *ne pas télécharger* : chaque fichier d'un torrent est toujours téléchargé (volontairement).
- **Annuler** sur l'onglet **Jobs** abandonne un job en attente, arrête un déplacement vers un autre moteur après le fichier en cours (remis comme avant) et fait cesser l'attente d'un déplacement vers un nœud (les deux copies sont gardées) ; tout autre déplacement en cours ne peut pas être interrompu et se termine.
- L'onglet RSS, le **Dry-run** et le **Lancer maintenant** (*Run now*) de l'onglet Workflows (leur résultat affiché en JSON brut) et le bouton **Bannir** du tableau des pairs confirment et signalent encore leurs erreurs avec les boîtes de dialogue du navigateur, pas celles, stylées, de l'interface. Le **Supprimer** (*Delete*) de l'onglet Workflows et le **Supprimer** (*Remove*) d'un fichier de configuration WireGuard sur l'onglet Réseau confirment aussi avec la boîte du navigateur ; un **Supprimer** raté est signalé dans l'encadré de résultat stylé, un **Supprimer** de workflow raté n'est pas signalé du tout.

La liste complète est sur [[Limites connues de la 4.4|Known-Limitations-FR]].

## Fréquence de rafraîchissement

La page interroge le serveur **chaque seconde** et ne rafraîchit que l'**onglet actif**. Le coût dépend de l'onglet :

| Onglet actif | Ce qui est récupéré |
|---|---|
| **Race** | toute la liste race chaque seconde, plus l'état du drain et les graduations |
| **Hoard** | les lignes ne sont pas récupérées chaque seconde. Les chiffres en direct (débits, pairs, état) et les retraits arrivent par le flux `/api/events` environ une fois par seconde ; la page de 500 lignes elle-même est récupérée au plus toutes les 20 secondes, et immédiatement quand vous changez la recherche, le tri, les puces ou les facettes. Un torrent ajouté d'ailleurs (shim qBittorrent, dossier surveillé, workflow) apparaît au rafraîchissement suivant des 20 secondes ; un torrent ajouté depuis cette page apparaît tout de suite |
| **Catégories**, **Trackers**, **Performances** (*Benchmark*), **+ Ajouter un torrent** (*+ Add Torrent*) | les données de cet onglet chaque seconde |
| **Jobs** | son propre minuteur de 2 secondes, arrêté quand vous quittez l'onglet |
| **Vue d'ensemble**, **Nodes**, **Workflows**, **RSS**, **Config**, **Journal des changements** (*Changelog*), **Journaux** (*Logs*) | chargés à l'ouverture de l'onglet ; les chiffres de l'en-tête et de la Vue d'ensemble viennent du flux `/api/events`, les cartes des moteurs supplémentaires de la Vue d'ensemble sont récupérées au plus toutes les 3 secondes, et **Journaux** avec **En direct** coché suit les nouvelles lignes via `/api/logs/stream` |
| panneau de détail (quand il est ouvert) | ce torrent toutes les 3 secondes |

Quel que soit l'onglet, les chiffres de l'en-tête se mettent à jour environ une fois par seconde, le polygone réseau toutes les 30 secondes, les badges **Race**/**Trackers** toutes les 30 secondes et l'**IP de sortie** toutes les 2 minutes. Le flux en direct saute les mises à jour tant que l'onglet du navigateur est masqué.

Avec un très gros moteur race, quittez l'onglet **Race** quand vous n'en avez pas besoin : il télécharge sa liste complète chaque seconde. L'onglet Hoard ne charge que ce qu'il affiche. Les chiffres pour les grosses bibliothèques sont sur [[Topologies de déploiement|Deployment-Topologies-FR]].

## Pages liées

- [[Concepts & glossaire|Concepts-FR]] : les mots employés dans cette page.
- [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]], [[Catégories & routage|Categories-and-Routing-FR]], [[Jobs, actions groupées & déplacement|Jobs-and-Moving-Data-FR]].
- [[Sécurité & accès|Security-and-Access-FR]] : la clé API, la récupération du mot de passe, l'exposition de l'interface.
- [[RSS et téléchargements automatiques|RSS-and-Automatic-Downloads-FR]], [[File d'attente, limites de partage et de débit|Queue-Share-and-Speed-Limits-FR]] : l'onglet RSS et les boîtes de dialogue de limites en détail.
- [[Limites connues de la 4.4|Known-Limitations-FR]] : toutes les lacunes de la 4.4 au même endroit.
