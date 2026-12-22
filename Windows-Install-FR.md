🇬🇧 [[English|Windows-Install]] · 🇫🇷 [[Français|Windows-Install-FR]]

# Installer sous Windows

*S'applique à Hydranos 4.4.*

Cette page s'adresse à toute personne qui fait tourner Hydranos sur un PC Windows. Elle explique comment l'installer dans un dossier de votre choix, où vont ses fichiers, comment l'arrêter et le mettre à jour sans perdre de progression, comment taper les commandes du wiki dans PowerShell, et ce qui fonctionne autrement sous Windows. Les mots employés ici sont expliqués sur [[Concepts & glossaire|Concepts-FR]].

## Téléchargement

Les versions publiées sont sur [github.com/Kheopsian/Hydranos/releases](https://github.com/Kheopsian/Hydranos/releases). Windows a une seule build, x86 64 bits (amd64) :

- `hydranos-v4.14.0-windows-amd64.zip`
- `hydranos-v4.14.0-windows-amd64.zip.sha256`

Vérifier le téléchargement est facultatif mais recommandé. Ouvrez PowerShell dans votre dossier Téléchargements (dans l'Explorateur de fichiers : clic droit sur un endroit vide du dossier › **Ouvrir dans le Terminal**, ou tapez `cd $HOME\Downloads` dans PowerShell), puis comparez l'empreinte avec le premier mot du fichier `.sha256` (la casse n'a pas d'importance) :

```powershell
(Get-FileHash .\hydranos-v4.14.0-windows-amd64.zip -Algorithm SHA256).Hash
Get-Content .\hydranos-v4.14.0-windows-amd64.zip.sha256
```

Le zip contient un seul dossier, `hydranos-v4.14.0-windows-amd64\`, avec :

| Fichier | Ce que c'est |
|---|---|
| `hydranos.exe` | Tout le programme : interface web, API REST, shim qBittorrent, serveur MCP et tous les moteurs, dans un seul processus. **C'est celui que vous lancez.** |
| `hydranos-update.exe` | Le programme de mise à jour. Gardez-le à côté de `hydranos.exe` : l'entrée **Check for updates** de l'icône de notification le cherche là. |
| `default.toml.example` | Le modèle de configuration. Hydranos écrit lui-même ce même modèle au premier démarrage, vous pouvez donc ignorer ce fichier (copié à la main, il garde `data_dir = "/config"`, que Windows lit comme `\config` sur le lecteur courant). |
| `README.md` | Une copie des notes Windows du paquet. |

Depuis la 4.4, le zip ne contient plus `hydranos-engine.exe`. Une installation mise à jour depuis la 4.3 a encore ce fichier : rien ne l'utilise et vous pouvez le supprimer. Il n'existe pas de mode `--agent-only` ; plusieurs machines se gèrent avec des nœuds ([[Nœuds & plusieurs machines|Nodes-and-Multiple-Machines-FR]]).

Copiez le contenu de ce dossier dans un dossier où vous pouvez écrire sans droits d'administrateur, par exemple `C:\Hydranos` ou `C:\Users\<you>\Hydranos`. **Pas** sous `C:\Program Files` : Hydranos écrit sa config, son journal et son état à côté du fichier de configuration, et Program Files est en lecture seule pour les programmes normaux.

**SmartScreen.** Les exécutables publiés ne sont pas signés (la build de release ne fait aucune signature). Au premier lancement de `hydranos.exe`, Windows peut afficher « Windows a protégé votre ordinateur » : cliquez sur **Informations complémentaires** › **Exécuter quand même**. Cela peut se reproduire après qu'une mise à jour a remplacé les fichiers. Votre antivirus peut aussi demander confirmation ; c'est attendu pour un programme non signé téléchargé depuis GitHub.

## Où va la config

La plupart des gens n'ont jamais besoin d'une option en ligne de commande. `hydranos.exe` accepte `--config <path>`, `--console`, `--version` et `--help`, plus deux commandes, `reset-password` et `hash-password` (voir [[Sécurité & accès|Security-and-Access-FR]]). Une option mal tapée n'arrête pas Hydranos : il l'ignore et démarre.

**Sans `--config`, la config est `default.toml` à côté de `hydranos.exe`.** Dézippé dans `C:\Hydranos` et lancé par un double-clic, chaque fichier atterrit dans ce dossier :

| Quoi | Où (`hydranos.exe` dans `C:\Hydranos`, sans `--config` ; ou `--config C:\Hydranos\default.toml`) |
|---|---|
| Fichier de configuration | `C:\Hydranos\default.toml` (écrit au premier démarrage, avec une nouvelle clé API) |
| Fichier journal | `C:\Hydranos\hydranos.log` (rotation à 128 Mio ; les quatre fichiers précédents sont gardés sous `hydranos.log.1` à `hydranos.log.4`) |
| Dossier de données (`data_dir`) | `C:\Hydranos\data`, enregistré dans le fichier sous la forme `C:/Hydranos/data` |
| Store et télémétrie | `C:\Hydranos\data\hydra.db`, `C:\Hydranos\data\bench.db` |
| État de reprise par moteur | `C:\Hydranos\race\`, `C:\Hydranos\hoard\` (chacun avec `resume\` et `state.db`) |
| Vos données de torrents | là où pointent les chemins de sauvegarde de vos catégories, par ex. `D:\Torrents\tv` |

Le contenu de chaque fichier est décrit sur [[Architecture|Architecture-FR]].

**Si vous venez d'une 4.3 lancée sans `--config`.** La 4.3 gardait ses fichiers dans `C:\config\` (ou `\config\` sur le lecteur d'où vous la lanciez). S'il n'y a pas de `default.toml` à côté de `hydranos.exe` et que cet ancien dossier existe, Hydranos continue de l'utiliser, si bien que rien ne semble disparaître. Pour passer au nouvel emplacement : quittez Hydranos, déplacez le contenu de `C:\config\` dans `C:\Hydranos\`, changez `data_dir` dans `default.toml` de `"/config/data"` en `"C:/Hydranos/data"`, et relancez. Ou laissez-le où il est et lancez avec `--config "C:\config\default.toml"`.

**Pour garder la config ailleurs**, passez `--config`. Créez un raccourci : clic droit sur `hydranos.exe` › **Créer un raccourci** (sous Windows 11 : **Afficher d'autres options** d'abord), ouvrez ses **Propriétés**, et mettez dans **Cible**, par exemple :

```
"C:\Hydranos\hydranos.exe" --config "D:\HydranosData\default.toml"
```

Gardez les guillemets : ils sont obligatoires dès qu'un nom de dossier contient une espace (`"C:\Users\Jean Dupont\Hydranos\hydranos.exe" --config "C:\Users\Jean Dupont\Hydranos\default.toml"`). Utilisez ce raccourci à partir de maintenant. Le journal, `data` et les dossiers des moteurs suivent alors le fichier de configuration, pas le `.exe`.

Deux règles pour ce dossier :

- **Gardez-le sur un disque local.** La base de données d'Hydranos est moins en sécurité sur un lecteur réseau (`\\server\share` ou un lecteur mappé). Si vous y déplacez une installation existante, Hydranos peut démarrer en mode de secours (voir [[Exploiter Hydranos|Operating-Hydranos-FR]]).
- **Les chemins dans `default.toml` demandent des barres obliques ou des apostrophes simples.** TOML traite `\` entre guillemets doubles comme un échappement, donc `data_dir = "C:\Hydranos\data"` ne se lit pas et Hydranos s'arrête. Écrivez `"C:/Hydranos/data"` ou `'C:\Hydranos\data'`. Cette règle ne vaut que pour le fichier TOML : dans les champs de l'interface web (**Chemin d'enregistrement** (*Save Path*) de la catégorie, **Déplacer vers un dossier…** (*Set location…*), dossiers surveillés), tapez des chemins Windows normaux comme `D:\Media\Movies`. L'action de workflow **move files to a folder** accepte la même chose : un chemin de lecteur (`D:\archive`) ou un chemin UNC ; `\archive`, sans le lecteur, est refusé (voir [[Workflows|Workflows-FR]]).

### Modifier default.toml

Deux façons, choisissez-en une :

- **Depuis l'interface web (le plus simple) :** Config › **Paramètres avancés (default.toml)** (*Advanced settings (default.toml)*), changez la valeur, cliquez sur **Enregistrer les réglages** (*Save settings*). Les réglages qui demandent un redémarrage sont signalés à l'enregistrement.
- **À la main :** quittez Hydranos depuis l'icône de notification, ouvrez `C:\Hydranos\default.toml` dans le Bloc-notes, modifiez, enregistrez, relancez Hydranos. Hydranos ne lit le fichier qu'au démarrage.

Pour redémarrer, utilisez un bouton de redémarrage de l'interface web, ou quittez depuis l'icône de notification, attendez que `hydranos.exe` ait disparu du Gestionnaire des tâches, et relancez-le. Les deux enregistrent votre progression. Si vous faites tourner Hydranos en service, voyez d'abord *Démarrer avec Windows*.

## Premier démarrage

Double-cliquez sur `hydranos.exe` (ou sur votre raccourci). Aucune fenêtre ne s'ouvre. Une icône Hydranos apparaît à côté de l'horloge (elle peut se trouver sous la flèche des icônes cachées `^`), et l'interface web répond sur `http://127.0.0.1:8199`.

Pour voir le journal en direct :

- Lancez-le depuis PowerShell ou `cmd` : il s'attache à cette fenêtre et y affiche son journal.
- Ou ajoutez `--console` à la Cible du raccourci, et Hydranos ouvre sa propre fenêtre. **Quittez depuis l'icône de notification, pas avec la croix de cette fenêtre** : Windows ne laisse à Hydranos que quelques secondes après la fermeture, donc l'enregistrement peut être interrompu (voir *Arrêter proprement*).

`--version`, `--help` et `hash-password` n'affichent rien dans la fenêtre PowerShell ou `cmd` (lu dans le code, non testé sous Windows). Envoyez leur sortie ailleurs pour la lire : `.\hydranos.exe --version | Out-String`, ou `> out.txt`. `reset-password` ne peut pas non plus demander le mot de passe sous Windows : envoyez-le-lui avec `'YOUR_NEW_PASSWORD' | .\hydranos.exe reset-password`. Vérifiez ensuite dans le Bloc-notes que `[auth]` a un nouveau `password_hash`, et lancez Hydranos.

Si Hydranos ne semble pas démarrer, lisez `hydranos.log`, à côté du fichier de configuration. (Il n'est pas écrit si vous définissez la variable d'environnement `HYDRANOS_LOG_STDOUT`, à n'importe quelle valeur, même `0`.)

**Faites-le dans cet ordre :**

1. **Créez d'abord le compte admin.** Ouvrez `http://127.0.0.1:8199` sur ce PC et suivez *Premier démarrage* sur [[Installation & premier démarrage|Installation-and-First-Run-FR]]. Tant que le compte n'existe pas, toute personne de votre réseau local qui a le code de configuration de `hydranos.log` peut le créer (voir [[Sécurité & accès|Security-and-Access-FR]]). Vous n'avez pas besoin de répondre à l'invite du pare-feu pour cette étape : le Pare-feu Windows ne filtre pas les connexions de ce PC vers lui-même (comportement de Windows, non testé par le mainteneur).
2. **Répondez ensuite à l'invite du Pare-feu Windows**, qui apparaît dans les premières secondes. Cochez uniquement **Réseaux privés** et cliquez sur **Autoriser l'accès**. Ne cliquez pas sur **Annuler** : Windows peut alors bloquer `hydranos.exe`, et ce blocage l'emporte sur toute règle ajoutée plus tard (comportement de Windows, non testé par le mainteneur ; supprimez-le dans *Pare-feu Windows Defender avec fonctions avancées de sécurité* › **Règles de trafic entrant**).

Hydranos écoute sur le port 8199 (TCP) pour l'interface web et les API, et sur 16171 (race) et 16172 (hoard), en TCP et UDP, pour les pairs ; la liste complète est sur [[Installation & premier démarrage|Installation-and-First-Run-FR]]. Pour créer les règles vous-même, ouvrez un PowerShell élevé (menu Démarrer, tapez `PowerShell`, clic droit › **Exécuter en tant qu'administrateur**) et lancez, pour les ports des pairs uniquement :

```powershell
New-NetFirewallRule -DisplayName "Hydranos peers TCP" -Direction Inbound -Program "C:\Hydranos\hydranos.exe" -Protocol TCP -LocalPort 16171,16172 -Action Allow -Profile Private
New-NetFirewallRule -DisplayName "Hydranos peers UDP" -Direction Inbound -Program "C:\Hydranos\hydranos.exe" -Protocol UDP -LocalPort 16171,16172 -Action Allow -Profile Private
```

N'ajoutez une règle pour TCP 8199 que si vous voulez accéder à l'interface web depuis d'autres machines de votre réseau. Si vous ne l'utilisez que depuis ce PC, mettez aussi `api_host = "127.0.0.1"` dans `[daemon]` et redémarrez ; par défaut, il écoute sur toutes les interfaces (`api_host = "0.0.0.0"`). L'icône de notification ouvre `127.0.0.1` dans les deux cas.

**Votre box ou routeur.** Pour que les pairs extérieurs à votre domicile puissent vous joindre, les ports d'écoute doivent être redirigés sur votre routeur. Hydranos essaie UPnP, qui redirige **TCP et UDP** ; NAT-PMP vers le routeur n'est pas disponible sous Windows (voir *Ce qui ne marche pas sous Windows*). Si votre routeur n'a pas d'UPnP, redirigez 16171 et 16172, TCP et UDP, vers ce PC depuis la page d'administration du routeur. Voir [[Réseau : ports & redirection|Networking-Modes-FR]].

## L'icône de notification

| Action | Résultat |
|---|---|
| Survol | `Hydranos 4.x.y` (la version en cours), le nombre de torrents, et `up … MB  down … MB`, actualisés toutes les 2 s. Les deux chiffres sont la somme des compteurs cumulés d'envoi/réception des torrents actuellement chargés, pas le trafic de cette session. |
| Double-clic | Ouvre `http://127.0.0.1:<api_port>` dans votre navigateur. |
| Clic droit › **Open Hydranos** | Pareil. |
| Clic droit › **Check for updates** | Ouvre une fenêtre `cmd` qui exécute `hydranos-update.exe --dir <folder of hydranos.exe>` (voir *Mise à jour*). |
| Clic droit › **Quit Hydranos** | Arrête Hydranos proprement. |

## Arrêter proprement

Un arrêt propre prévient les trackers et enregistre la progression de chaque torrent. Voici les façons d'arrêter Hydranos, et si vous pouvez compter dessus :

| Déclencheur | `<what>` dans le journal | Fiable ? |
|---|---|---|
| icône de notification › **Quit Hydranos** | `tray quit` (après `tray: quit chosen, stopping cleanly`) | Oui : la façon recommandée. |
| La demande d'arrêt du programme de mise à jour (voir *Mise à jour*) | `tray quit` (après `stop requested by the updater`) | Oui. |
| Le redémarrage de l'interface web, `POST /api/restart`, `POST /api/settings/restart` | `restart request` | Oui ; Hydranos redémarre ensuite tout seul. |
| Ctrl+C dans la console où tourne Hydranos | `Ctrl+C` | Oui. |
| Ctrl+Pause dans cette console | `Ctrl+Break` | Oui. |
| Fermer cette fenêtre de console (sa croix) | `console closed` | Windows termine le processus quelques secondes après cet événement, l'enregistrement est donc une course : au mieux un enregistrement partiel. |
| Fermer votre session Windows | `sign-out` | Non testé sous Windows. Ces deux événements n'atteignent un programme que par une console, et Microsoft documente qu'un programme qui a une fenêtre (l'icône de notification en est une) ne les reçoit pas. N'y comptez pas. |
| Arrêter ou redémarrer Windows | `system shutdown` | Comme la fermeture de session. |

L'icône disparaît avant la fin de l'enregistrement. Il est terminé quand `hydranos.exe` disparaît du Gestionnaire des tâches (ou quand `hydranos.log` indique `shutdown flush complete`).

**Fin de tâche** dans le Gestionnaire des tâches, `taskkill /F` et un plantage mettent fin à Hydranos **sans** l'enregistrement.

Sans l'enregistrement, vous perdez jusqu'aux cinq dernières minutes de progression, de compteurs d'envoi et de réception et de temps de seed. Seuls les torrents touchés sont revérifiés au démarrage suivant, pas toute votre bibliothèque. Détails sur [[Exploiter Hydranos|Operating-Hydranos-FR]].

**Si vous éteignez le PC tous les soirs**, cliquez d'abord sur icône de notification › **Quit Hydranos** et attendez que `hydranos.exe` ait disparu du Gestionnaire des tâches. Hydranos essaie d'enregistrer quand Windows s'éteint, mais ne comptez pas dessus.

Un arrêt prend environ 130 s au plus. L'enregistrement lui-même s'arrête au bout de 120 s, ce que vous pouvez changer avec la variable d'environnement `HYDRANOS_STOP_TIMEOUT` (`120`, `60s`, `2m` ou `1m30s`). Si le temps manque, le journal indique `shutdown flush hit HYDRANOS_STOP_TIMEOUT; leaving with what is saved`.

## Démarrer avec Windows

**À l'ouverture de session (recommandé pour un PC de bureau).** Appuyez sur Win+R, tapez `shell:startup`, et placez un raccourci vers `hydranos.exe` (avec votre `--config`, si vous en utilisez un) dans le dossier qui s'ouvre. Vous avez l'icône de notification et son **Quit Hydranos** propre.

**En tant que service (avancé, non testé par le mainteneur).** Un wrapper de service comme NSSM (à télécharger séparément sur son propre site) peut lancer `hydranos.exe` :

```
nssm install Hydranos "C:\Hydranos\hydranos.exe" "--config C:\Hydranos\default.toml"
nssm start Hydranos
```

Passez toujours `--config` avec un chemin complet. Un service n'a pas d'icône de notification : utilisez l'interface web. Arrêter le service n'enregistre votre progression que si le wrapper envoie Ctrl+C ou Ctrl+Pause à Hydranos, et seulement si Hydranos a une console (`--console`) ; aucun wrapper n'a été vérifié. Si perdre jusqu'à cinq minutes de progression à chaque arrêt vous gêne, utilisez plutôt le dossier de démarrage.

Sous un service :

- **Redémarrez par le service** (`nssm restart Hydranos`), pas avec les boutons de l'interface web. Ceux-ci font lancer à Hydranos une nouvelle copie de lui-même, et le service peut en lancer une autre : deux copies sur les mêmes fichiers (lu dans le code, non testé).
- **Arrêtez le service avant une mise à jour** (`nssm stop Hydranos`, lancez le programme de mise à jour, `nssm start Hydranos`). Il ne peut arrêter qu'un Hydranos qui tourne dans votre propre session Windows, pas un service (d'après les règles de Windows, non testé).

## Variables d'environnement sous Windows

Un raccourci ne peut pas définir de variable d'environnement. Hydranos ne les lit qu'au démarrage (exemples : `RUST_LOG`, `HYDRANOS_LOG_STDOUT`, `TYPHON_ANNOUNCE_PROXY` ; la liste complète est sur [[Config : environnement, CLI & signaux|Configuration-Environment-and-CLI-FR]]).

- **Pour un seul démarrage, depuis PowerShell :**
  ```powershell
  $env:RUST_LOG = "info"; & "C:\Hydranos\hydranos.exe" --config "C:\Hydranos\default.toml"
  ```
- **De façon permanente, pour votre compte :** lancez `setx RUST_LOG info` dans PowerShell, ou passez par Démarrer › tapez `environnement` › **Modifier les variables d'environnement pour votre compte**. Les programmes déjà lancés gardent les anciennes valeurs : quittez Hydranos depuis l'icône de notification et relancez-le. Si un lancement depuis le dossier de démarrage ne voit toujours pas la valeur, fermez votre session et rouvrez-la.
- **Pour la supprimer :** effacez-la dans la même fenêtre **Modifier les variables d'environnement pour votre compte** (`setx` ne sait pas supprimer).

## Utiliser les exemples d'API du wiki dans PowerShell

La plupart des pages du wiki montrent des commandes `curl` écrites pour Linux, coupées sur plusieurs lignes avec `\`. Sous Windows :

- Tapez **`curl.exe`**, pas `curl` : dans Windows PowerShell 5.1, `curl` est un alias de `Invoke-WebRequest`, qui prend d'autres options. `curl.exe` est inclus dans Windows 10 et 11.
- Mettez toute la commande **sur une seule ligne** (retirez les `\` de fin de ligne), ou terminez plutôt chaque ligne par un accent grave `` ` ``.
- Utilisez `http://127.0.0.1:8199` et des chemins Windows.

Votre clé API se trouve dans Config › **Paramètres avancés (default.toml)** › **Général** (*General*) › `api_key`, ou :

```powershell
Select-String -Path "C:\Hydranos\default.toml" -Pattern '^api_key'
```

Un appel en lecture seule, avec la commande propre à PowerShell :

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8199/api/categories -Headers @{ "X-Api-Key" = "YOUR_API_KEY" }
```

Les envois de fichiers (formulaires multipart `-F`) sont plus simples avec `curl.exe` : le `Invoke-RestMethod` de Windows PowerShell 5.1 n'a pas d'option `-Form`.

### Exemple : seeder une bibliothèque déjà présente sur D:\ sans revérification complète

Les règles (téléchargement, revérification ou mode seed, et la disposition exacte des dossiers) sont sur [[Ajouter des torrents & données existantes|Adding-Torrents-and-Existing-Data-FR]] ; lisez d'abord *Téléchargement, revérification ou mode seed* là-bas. En bref : sans mode seed, un ajout sur des données existantes les revérifie (il lit chaque octet une fois). Le mode seed, qui commence à seeder sans lire les données, se demande avec la case **Skip the hash check, the data is already on disk** de l'onglet d'ajout, ou avec `seed_mode=true` sur l'API REST, plus pratique pour tout un dossier.

Version Windows, pour des films sous `D:\Media\Movies` :

1. Créez une catégorie, par ex. `movies`, avec **Mode** `hoard` et **Chemin d'enregistrement** `D:\Media\Movies` (onglet **Catégories** (*Categories*)).
2. Vérifiez la disposition. Un torrent multi-fichiers nommé `Film (2020)` doit trouver ses fichiers dans `D:\Media\Movies\Film (2020)\`, sous exactement ce nom. Si votre dossier porte un autre nom, les données ne sont pas trouvées : renommez le dossier, sinon le torrent se télécharge à nouveau (en mode seed : il annonce des données qu'il n'a pas).
3. Ajoutez un `.torrent` :
   ```powershell
   curl.exe -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@C:\Torrents\Film (2020).torrent" -F "category=movies" -F "seed_mode=true" http://127.0.0.1:8199/api/torrents/upload
   ```
4. Ou tous les `.torrent` d'un dossier :
   ```powershell
   Get-ChildItem "C:\Torrents\*.torrent" | ForEach-Object { curl.exe -s -H "X-Api-Key: YOUR_API_KEY" -F "torrent=@$($_.FullName)" -F "category=movies" -F "seed_mode=true" http://127.0.0.1:8199/api/torrents/upload }
   ```

N'utilisez `seed_mode=true` que si vous savez que les données sont complètes et en place ; sinon, retirez-le et laissez Hydranos revérifier. Si vous venez de qBittorrent, l'assistant d'import le fait pour vous : [[Migrer depuis qBittorrent|Migrating-from-qBittorrent-FR]].

## Mise à jour

**Depuis l'icône de notification.** Cliquez sur **Check for updates**. Vous pouvez aussi lancer vous-même le programme de mise à jour ; donnez-lui toujours le dossier d'Hydranos avec `--dir`, sinon il cherche au mauvais endroit et affiche `installed: unknown` :

```
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos" --check
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos"
"C:\Hydranos\hydranos-update.exe" --dir "C:\Hydranos" --tag v4.14.0
```

`--check` ne fait que regarder, `--tag <vX.Y.Z>` installe une version donnée, même plus ancienne, et `--yes` saute la question. Le programme lit `default.toml` pour que ses téléchargements empruntent la même route réseau qu'Hydranos, réglages VPN compris (voir [[VPN & sortie réseau|VPN-and-Egress-FR]]). Si votre config n'est pas à côté de `hydranos.exe`, lancez-le à la main avec `--config <file>` : l'icône de notification ne le passe pas.

Le programme affiche les versions installée et disponible, télécharge la nouvelle et la vérifie. Si la vérification échoue, il n'installe rien. Il demande ensuite `replace the binaries with <tag>? [y/N]` et ne remplace que les fichiers du programme. Vos réglages, vos données et votre journal ne sont jamais touchés.

Avant de remplacer les fichiers, le programme demande à Hydranos de s'arrêter, avec le même arrêt propre qu'icône de notification › **Quit**, et attend jusqu'à 60 secondes. Donc :

1. Cliquez sur **Check for updates** (ou lancez le programme de mise à jour) et répondez `y`.
2. Attendez. Hydranos s'arrête tout seul, le programme de mise à jour remplace les binaires et affiche `updated to <tag>. Start hydranos again.`
3. Relancez Hydranos vous-même : le programme de mise à jour ne le fait pas (SmartScreen peut redemander : **Informations complémentaires** › **Exécuter quand même**).

> **Bug connu en 4.4 :** le programme de mise à jour ne peut pas arrêter un Hydranos encore sur son écran de démarrage. Il se termine par `still running after 60s` et ne remplace rien. Trouvé en lisant le code, non reproduit. Attendez que l'écran de démarrage disparaisse avant de mettre à jour.

S'il se termine par `hydranos is still running after 60s -- stop it yourself, nothing was replaced`, rien n'a changé. Avec une grosse bibliothèque, Hydranos peut avoir besoin de plus de 60 s pour enregistrer, et il est encore en train de s'arrêter. Attendez que `hydranos.exe` ait disparu du Gestionnaire des tâches et relancez le programme de mise à jour.

**Mettre à jour depuis une 4.3.x.** L'ancien programme de mise à jour ne peut pas arrêter Hydranos à votre place. Lancez la mise à jour, attendez la question `[y/N]`, cliquez sur icône de notification › **Quit Hydranos**, attendez que `hydranos.exe` ait disparu du Gestionnaire des tâches, puis répondez `y`.

**Sous un service**, arrêtez le service avant la mise à jour (voir *Démarrer avec Windows*).

```mermaid
flowchart TD
    A["hydranos-update.exe<br/>Check for updates (icône) ou à la main"] --> R["Lit la route dans --config<br/>(par défaut : default.toml dans --dir)"]
    R -- "fichier TOML invalide" --> X0["Erreur, rien n'est remplacé"]
    R -- "lu, ou pas de fichier" --> B["Affiche le tag installé et le tag disponible"]
    B --> C{"--check passé ?"}
    C -- oui --> Z["Sortie, rien n'a changé"]
    C -- non --> D{"Même tag installé<br/>et pas de --tag ?"}
    D -- oui --> Z
    D -- non --> E["Télécharge le zip de la release"]
    E --> F{"Correspond à son .sha256 publié ?"}
    F -- "non, ou pas de .sha256" --> X["Erreur, rien n'est remplacé"]
    F -- oui --> G{"--yes passé, ou vous répondez y ?"}
    G -- non --> Z2["Annulé, rien n'est remplacé"]
    G -- oui --> H{"hydranos.exe toujours lancé ?"}
    H -- non --> J["Remplace seulement les binaires<br/>déjà présents dans le dossier"]
    H -- oui --> K{"Événement d'arrêt Local HydranosStop<br/>présent ? (4.4 ou plus, torrents chargés)"}
    K -- oui --> S["Le signale : Hydranos fait<br/>l'arrêt propre, comme Quit (icône)"]
    K -- "non : Hydranos plus ancien, ou 4.4 encore en chargement" --> T["taskkill sans /F,<br/>ignoré (pas de fenêtre)"]
    S --> L{"Disparu en 60 s ?"}
    T --> L
    L -- non --> X2["still running after 60s,<br/>rien n'est remplacé"]
    L -- oui --> J
    J --> M["Relancez Hydranos vous-même"]
```

**À la main.** Quittez depuis l'icône de notification, téléchargez et vérifiez le nouveau zip, copiez les fichiers de son dossier par-dessus les anciens dans `C:\Hydranos`, relancez. Votre config et vos données restent où elles sont.

Le badge **màj** (*update*) dans l'en-tête de l'interface web indique seulement qu'une version plus récente existe ; voir [[Exploiter Hydranos|Operating-Hydranos-FR]].

## VPN sous Windows

La configuration à utiliser sous Windows est un **client VPN à l'échelle du système** (l'application de votre fournisseur, ou le client officiel WireGuard/OpenVPN) qui fait du tunnel la route par défaut de tout le PC. Hydranos le suit alors comme n'importe quel autre programme. Activez le kill switch du client s'il en a un : le kill switch d'Hydranos ne peut pas voir un VPN à l'échelle du système (voir plus bas).

Sur l'onglet Réseau (Config › **Paramètres avancés (default.toml)** › **Réseau** (*Network*)), les cinq modes se comportent ainsi sous Windows :

| Carte | Sous Windows |
|---|---|
| **Direct** | Celui à utiliser avec un VPN à l'échelle du système. Il n'y a pas de champs d'interface : **Interface per engine** affiche « Épingler un engine à une interface n'est possible que sous Linux : sur cette plateforme, ses connexions aux pairs partiraient par la route par défaut. Lancez plutôt votre client VPN pour tout le système. » (Pinning an engine to an interface is Linux-only: on this platform its peer connections would leave by the default route. Run your VPN client system-wide instead.) |
| **WireGuard, managed by Hydranos** | Grisé et non sélectionnable, avec « Le WireGuard géré nécessite Linux. Sur ce système, montez le tunnel vous-même et choisissez son interface en mode Direct. » (Managed WireGuard needs Linux. On this system, bring the tunnel up yourself and pick its interface in Direct mode.) L'API le refuse avec un 409. La seconde moitié du message ne s'applique pas sous Windows (il n'y a pas d'interface à choisir) : lancez plutôt le client WireGuard à l'échelle du système. Voir [WireGuard géré](Managed-WireGuard-FR). |
| **Gluetun** | Pas refusé, mais ne le choisissez pas. Il est prévu pour un Hydranos qui tourne dans le réseau de gluetun (Docker sous Linux). Un `hydranos.exe` natif sort toujours par la route par défaut, alors que le kill switch signale chaque moteur comme couvert (`inside gluetun's network: gluetun's firewall is the kill switch`). |
| **Proxy SOCKS5** (SOCKS5 proxy), **Proxy SOCKS5 + relais PROXY-v2** (SOCKS5 + PROXY-v2 relay) | Rien en eux ne dépend de la plateforme (non testé par le mainteneur sous Windows). |

- **Vous ne pouvez pas lier un moteur à une interface sous Windows** (`bind_interface`) : c'est réservé à Linux, et l'interface web le refuse. Si votre `default.toml` contient encore cette clé dans la section d'un moteur, ce moteur reste **hors du réseau** et le journal indique `… -- this engine will not announce, accept or dial any peer until the key is removed`. Retirez la clé et redémarrez.
- **Laissez Interface du démon (Daemon interface) vide.** L'onglet Réseau accepte une valeur, mais sous Windows Hydranos refuse alors ses propres requêtes qui sortent en direct ou par `[proxy]` (listes des trackers et du filtre IP, vérification de mise à jour, webhooks, URL `.torrent`) avec `[daemon] bind_interface "…" cannot be applied on this platform; set a proxy instead (the request is refused rather than sent by the default route)`. Malgré ce que dit le message, régler un proxy ne suffit pas : videz aussi le champ. Voir [[VPN & sortie réseau|VPN-and-Egress-FR]].
- **Le kill switch et un VPN à l'échelle du système.** Hydranos ne voit pas votre application VPN : comptez donc sur le kill switch de cette application. Laissez celui d'Hydranos désactivé, comme le fait le mode **Direct**. Si vous l'activez, ou si vous utilisez un mode SOCKS5, il bloque tout moteur sans proxy à lui, sauf si vous ajoutez `allow_direct = true` à la section de ce moteur.
- **Port redirigé.** Si votre fournisseur vous donne un port redirigé, mettez-le dans `listen_port` sous `[hoard]` (ou `[race]`), et ajoutez `auto_port_forward = false` en haut de `default.toml` (avant `[daemon]`) ; puis redémarrez.
- **Vérification.** VPN activé, l'**IP de sortie** (*Exit IP*) de l'en-tête doit afficher l'adresse du VPN. La page de profil de votre tracker, qui liste l'adresse depuis laquelle vous avez annoncé, est la vérification qui fait foi.

Ce que chaque partie de Hydranos envoie et où, et pourquoi un tunnel à l'échelle du système est la configuration sûre, est expliqué sur [[VPN & sortie réseau|VPN-and-Egress-FR]].

## Ce qui ne marche pas sous Windows

- **Épinglage d'interface** (`bind_interface`) : refusé, et un moteur qui l'a encore dans son fichier reste hors du réseau. Voir *VPN sous Windows* ci-dessus.
- **WireGuard géré** : Linux seulement ; la carte est grisée. Voir *VPN sous Windows* ci-dessus.
- **`[daemon] bind_interface`** : accepté par l'onglet Réseau, puis chaque requête du démon qui n'emprunte pas la route d'un moteur est refusée. Laissez **Interface du démon** vide.
- **NAT-PMP.** La redirection de port automatique (`auto_port_forward`, activée par défaut) ne trouve pas la passerelle sous Windows (`NAT-PMP: no default gateway`), donc seul UPnP (TCP et UDP) est tenté. Derrière un VPN qui propose la redirection de port via NAT-PMP, réglez le port à la main.
- **TRIM après le drain.** Refusé avec `TRIM is not available on this system`, et l'option est désactivée pour ce volume jusqu'à ce que vous la réactiviez ou redémarriez. Windows fait déjà lui-même le TRIM des SSD à mesure que les fichiers sont supprimés (comportement de Windows, pas quelque chose que fait Hydranos). Voir [[Drain race & graduation|Race-Drain-and-Graduation-FR]].
- **Fichiers de listes du filtre IP.** Une source de liste de blocage doit être une URL `http(s)://` ou un chemin commençant par `/` ; `C:\…` est refusé. Utilisez une URL.
- **Diagnostics mémoire.** L'allocateur jemalloc et ses dumps de tas n'existent que sous Linux ; Windows utilise l'allocateur du système. Aucune différence en usage normal. Les chiffres système lus dans `/proc` sous Linux (iowait, ARC ZFS, nombre de fichiers ouverts) ne sont pas mesurés sous Windows.

Tout le reste (catégories, race et hoard, le shim qBittorrent, les workflows, les nœuds) se comporte comme sous Linux. Les problèmes propres à une plateforme sont listés sur [[Dépannage|Troubleshooting-FR]].

## Étape suivante

Faites maintenant *Premier démarrage* sur [[Installation & premier démarrage|Installation-and-First-Run-FR]] : créez le compte admin, trouvez votre clé API, créez une catégorie et ajoutez votre premier torrent.
