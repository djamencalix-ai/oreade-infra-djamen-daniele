# TP4 - Supervision OreadeTrack

## Installation

Le serveur Zabbix est installe sur ADM.
Les agents Zabbix supervisent n1 et n2.
La base de donnees contient 203 tables.

## Supervision HTTP

Le scenario OreadeTrack-HTTP controle
la disponibilite de la VIP 192.168.56.200
avec une requete sur /health.

## Supervision du cluster

cluster.nodes.online indique le nombre
de noeuds membres du cluster.

cluster.vip.local indique si la VIP
est presente sur le noeud supervise.

En fonctionnement normal, deux noeuds
sont actifs et un seul porte la VIP.

## Notifications

Le script alert-log.sh enregistre les
notifications dans alerts.log.

PROBLEM : 18/12/2026 a 11:28:32.
RESOLVED : 18/12/2026 a 12:29:41.

Le delai de notification observe est
de 1 seconde apres detection.

## Automatisation

Le role monitoring configure les agents,
les indicateurs et les droits sudo.

Premier deploiement : changed=2.
Deuxieme deploiement : changed=0.
Aucune erreur sur les deux noeuds.

L'idempotence est validee.
La mise a jour du cache APT a ete
desactivee pour contourner un blocage.
