# Guide d'astreinte OreadeTrack

## Alerte HTTP indisponible - Haut

Impact : service potentiellement inaccessible.

Depuis ADM :
1. curl http://192.168.56.200/health
   Attendu : ok.
2. Verifier pcs status sur n2.
3. Verifier Nginx sur le porteur de la VIP.

Corriger uniquement la cause identifiee.
Ne pas redemarrer les VM pour voir.
Escalader au responsable apres 5 minutes.

## Alerte Cluster degrade - Haut

Impact : perte de redondance.

1. Verifier pcs status : deux noeuds Online.
2. Verifier corosync-quorumtool -s.
3. Consulter journalctl -u corosync.

Identifier la cause avant de retablir le noeud.
Ne pas forcer le quorum.
Escalader apres 5 minutes.

## Alerte Split-brain suspecte - Catastrophe

Impact : risque de reponses incoherentes.

1. Verifier ip -4 addr show sur n1 et n2.
2. Verifier pcs status sur les deux noeuds.
3. Verifier le quorum et le reseau Corosync.

Une seule machine doit porter la VIP.
Ne pas forcer le demarrage des ressources.
Escalader immediatement au responsable.

## Alerte Absence de donnees - Haut

Impact : perte de visibilite sur le cluster.

1. Tester la connexion vers n1 depuis ADM.
2. Verifier systemctl status zabbix-agent2.
3. Consulter journalctl -u zabbix-agent2.

Retablir l'agent apres identification
de la cause. Verifier zabbix_get.
Ne pas redemarrer le cluster inutilement.
Escalader apres 5 minutes.
