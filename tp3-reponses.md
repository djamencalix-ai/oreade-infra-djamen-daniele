# TP3 - Reponses aux questions
Auteur : DJAMEN Daniele Andrea Calix
## Mission 2.2 - Simulation et idempotence
Le mode --check --diff permet de detecter les ecarts de configuration sans appliquer les modifications.
Sur N2, la simulation annonce 6 changements.
Le second deploiement donne changed=0 sur les deux noeuds.
## Mission 3.3 - Rolling update
serial: 1 permet de mettre a jour un seul noeud a la fois.
max_fail_percentage: 0 arrete le deploiement au premier echec.
crm_resource --wait attend la fin des transitions du cluster.
Sans cette attente, Ansible pourrait intervenir avant la fin de la bascule.
La version 1.1 est deployee sur les deux noeuds avec 10 requetes 000 pendant la mise a jour.
## Bonus - Secrets et derive
Ansible Vault permet de chiffrer les secrets.
Le mode --check --diff detecte les ecarts sans modifier les machines.
Il ne detecte pas les elements non geres par le playbook.
Il ne garantit pas le fonctionnement reel du service.
La derive a ete detectee puis corrigee avec Ansible.
Creation du lien symbolique du site Oreade.
Suppression du lien symbolique du site Nginx par defaut.
Installation des paquets necessaires au front web.
Creation des repertoires web.
Deploiement de la configuration du site Nginx.
Deploiement de la page applicative OreadeTrack.
