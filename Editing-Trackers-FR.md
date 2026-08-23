[🇬🇧 English](Editing-Trackers) · **🇫🇷 Français**

# Modifier les trackers d'un torrent

La liste de trackers d'un torrent n'est pas figée. Un tracker privé change son
hôte d'annonce, une URL pourrit, vous cross-seedez les mêmes données vers un
second tracker - tout cela demande de modifier la liste d'un torrent déjà en
cours.

Ouvrez le panneau de détail d'un torrent et utilisez la section **Trackers** :
ajout, suppression ou renommage, tier par tier.

## Ce qu'affiche le panneau

À côté de chaque tracker :

- **Sa dernière réponse** - seule une annonce *réussie* met cette date à jour,
  donc un tracker en échec depuis un jour affiche un horodatage d'un jour au
  lieu d'avoir l'air en bonne santé.
- **La date de la prochaine annonce.**

Ces deux informations sont ce qui rend la liste exploitable : sans elles, une
URL qui a l'air correcte mais ne répond jamais est indiscernable d'une qui
fonctionne.

Les tiers sont affichés comme des tiers. Les versions antérieures ne listaient
que la première URL de chaque tier, ce qui masquait tous les replis que vous
aviez configurés.

## Ce qui se passe à l'enregistrement

Une modification touche deux endroits qui ne doivent pas diverger : le **moteur
en cours d'exécution**, qui décide de ce qui sera annoncé au prochain cycle, et
le **`.torrent` stocké**, qui décide de ce qui revient après un redémarrage.
Écrire l'un sans l'autre donne une modification qui marche jusqu'au prochain
redémarrage, ou une qui n'apparaît qu'après - les deux ressemblent à une panne
aléatoire.

Chaque modification est donc : lire la liste vivante, la transformer, donner la
**liste entière** au moteur, et ne réécrire le fichier stocké que si cela a
réussi. C'est le moteur qui peut refuser ; le store, non - il passe donc en
second.

Appliquer deux fois la même liste ne fait rien, par construction.

### Votre infohash ne change pas

La réécriture du `.torrent` stocké recopie chaque valeur telle quelle, octet
pour octet, et ne reconstruit que les clés d'annonce. Le dictionnaire `info`
n'est jamais ré-encodé : **modifier les trackers ne peut pas changer l'infohash
d'un torrent**. Cet invariant a un test - et ce test a lui-même une preuve
qu'il sait échouer.

### Cela survit à un redémarrage

La liste de trackers vit dans l'enregistrement de reprise et l'emporte sur ce
que donne l'analyse du fichier `.torrent`. Sans ça, une modification
s'appliquait, s'enregistrait correctement, et était silencieusement défaite au
redémarrage suivant.

## Les URL sont prises au pied de la lettre

Hydra retire les espaces et valide l'URL, et rien de plus. Les trackers sont
comparés comme des chaînes exactes partout ailleurs - compteurs d'annonce,
passkeys par tracker, usurpation de client, onglet Trackers - donc réécrire
silencieusement une URL ferait diverger l'entrée que vous voyez de celle à
laquelle nous annonçons, et de la clé sous laquelle votre passkey est rangée.

Autrement dit, une barre oblique finale ou une casse différente font un
**tracker différent** pour les compteurs d'annonce et l'onglet Trackers. Les
tables de surcharge par tracker, elles, sont indexées par hôte, avec une
correspondance exacte ou sur une frontière de point - un changement de chemin ne
perd donc pas votre passkey, un changement d'hôte si.

## API

| Point d'entrée | Rôle |
|---|---|
| `GET /api/torrents/:info_hash/trackers` | La liste vivante, en tiers |
| `POST /api/torrents/:info_hash/trackers` | La remplacer |
| `GET /api/trackers` | Tous les trackers connus d'Hydra, sur tout le catalogue |

Ajout, suppression et renommage sont des lire-modifier-écrire au-dessus du
remplacement : un seul chemin peut changer ce qui est annoncé.

## Voir aussi

- [[Référence de configuration|Configuration-Reference-FR]] - passkeys par tracker, usurpation de client, modes d'IP d'annonce
- [[Modes réseau|Networking-Modes-FR]] - d'où partent les annonces
