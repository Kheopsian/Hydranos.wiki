[🇬🇧 English](Deployment-Topologies) · **🇫🇷 Français**

# Topologies de déploiement

Hydra tourne sous trois formes. Les trois parlent la même UI/API ; la différence
est où vivent les moteurs.

## Monolithe (par défaut)

Un process, race + hoard locaux. Le plus simple, un conteneur. À utiliser dès que
tu contrôles de vrais ports inbound (forward sur ta box maison, ou un VPS) : race
et hoard bindent et forwardent chacun leur port.

## Agent (`--agent-only`)

Un nœud headless hébergeant un ou plusieurs moteurs, exposé en gRPC (token + TLS)
pour qu'un front distant le pilote. Pas d'UI locale. Sert à placer des moteurs
sur d'autres machines.

## Front-only (`--front-only`)

Une UI/contrôleur sans moteur local. Il dial les agents distants et les agrège en
un seul dashboard, une seule liste de torrents, une seule surface d'ajout/routage.

## Sharder un monolithe

Un monolithe peut aussi enregistrer des agents distants *et* ajouter des moteurs
locaux supplémentaires pour répartir la charge — via l'UI (*Agents → Local
engines*) ou des blocs `[[engine]]` dans la config. Chaque moteur a un id et un
rôle (`race`/`hoard`) ; tu peux faire tourner, par exemple, un race + plusieurs
hoard sur une machine.

## Choisir un déploiement

- **Tu contrôles de vrais ports inbound** (box maison, ou VPS) → **monolithe**.
  race et hoard forwardent chacun leur port. Un conteneur, terminé.

- **Tu es derrière un VPN qui ne forwarde qu'un port** (gluetun + Proton / PIA /
  …) → ne **fourre pas** les deux moteurs dans un seul tunnel (un port ne peut
  servir deux moteurs). À la place :
  - un contrôleur **front-only**, plus
  - **un `--agent-only` par moteur, chacun dans son propre gluetun**, pour que
    chaque moteur ait son port forwardé.

  Le `UP_COMMAND` gluetun de chaque agent pousse son port qui tourne à son moteur
  local, et le nœud front-only les agrège et les pilote depuis une seule UI.
  Voir [[Gluetun (VPN)|Gluetun-VPN-FR]].

Voir [[Catégories & routage|Categories-and-Routing-FR]] pour comment les nouveaux
torrents sont placés sur les moteurs/agents.
