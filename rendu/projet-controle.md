# Controle personnalise

## Objectif

Detecter une interruption de la supervision
du cluster, meme si le service HTTP fonctionne.

Une absence de donnees peut masquer une panne.

## Configuration proposee

Hote : n1
Cle : cluster.nodes.online
Type : Agent Zabbix
Intervalle : 10 secondes
Severite : Haut

Expression :
nodata(/n1/cluster.nodes.online,60s)=1

## Justification

Une absence de donnees pendant 60 secondes
signale une perte de visibilite sur le cluster.

Le seuil limite les faux positifs lies
aux interruptions reseau tres courtes.

## Validation

Test a realiser : arreter uniquement
l'agent Zabbix, observer l'alerte,
puis redemarrer l'agent et verifier
la resolution.
