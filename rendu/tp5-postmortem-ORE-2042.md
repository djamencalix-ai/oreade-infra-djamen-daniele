# Post-mortem ORE-2042

## 1. Resume

Analyse du risque de split-brain
sur le cluster OreadeTrack.
Incident non reproduit pendant les tests.

## 2. Impact

Risque de double attribution de la VIP
et de reponses incoherentes aux clients.
Aucun impact client mesure.

## 3. Chronologie

Voir les sorties datees conservees
dans tp5-ORE-2042.md.
Deux votes presents, quorum valide.
VIP presente uniquement sur n2.

## 4. Cause racine

Non etablie en absence d'incident reproduit.
Risque potentiel : partition reseau
et absence de fencing.

## 5. Detection

Supervision de la VIP et du quorum.

## 6. Retablissement

Aucune correction appliquee.

## 7. Actions correctives proposees

- Configurer un mecanisme de fencing.
- Etudier un Qdevice.
- Tester les partitions reseau en laboratoire.
- Organiser des exercices d'astreinte.

## 8. Enseignements

Verifier le quorum et l'unicite de la VIP
avant toute intervention sur le cluster.
