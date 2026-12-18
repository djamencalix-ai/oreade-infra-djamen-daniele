# TP3 - Automatisation avec Ansible
Auteur : DJAMEN Daniele Andrea Calix
Formation : BTC2 - IPSSI Lille
## Objectif
Automatiser le deploiement du service OreadeTrack en haute disponibilite.
## Architecture
- ADM : 192.168.56.10
- N1 : 192.168.56.11
- N2 : 192.168.56.12
- VIP : 192.168.56.200
## Technologies
- Debian 12, Ansible, SSH, Nginx
- Pacemaker, Corosync, Git, Ansible Vault
## Resultats
- Communication Ansible validee.
- Idempotence : changed=0 et failed=0.
- Rolling update vers la version 1.1.
- 10 requetes 000 pendant les bascules.
- N1 et N2 operationnels en fin de test.
- Bonus Vault et correction de derive realises.
## Conclusion
Ansible automatise la configuration et Pacemaker gere la haute disponibilite.
