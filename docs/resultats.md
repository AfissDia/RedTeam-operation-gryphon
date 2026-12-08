# Résultats et limites - Opération Gryphon

## Périmètre

Un seul domaine AD (`meridian.test`), un contrôleur Windows Server 2025 Core et un client Ubuntu utilisé pour les tests réseau et la collecte. Les activités ont été réalisées dans un laboratoire fictif.

## Réalisations vérifiées

| Domaine | Preuve / résultat | Portée réelle |
| --- | --- | --- |
| AD DS et DNS | Domaine créé, unités d'organisation et comptes administrés | Infrastructure de laboratoire, pas de production |
| SMB | Lecture du partage Commun ; accès Finance refusé à `a.dia` hors groupe | Contrôle d'accès observé sur les partages |
| Groupes | Ajout puis retrait contrôlé de `a.dia` de `GG_Finance` par l'administrateur | Administration volontaire, pas élévation par exploitation |
| Audit Security | Event IDs 4728, 4729 ; 5145 constaté dans le journal initial | 5145 absent de l'EVTX final utilisé pour Chainsaw |
| GPO | `GPO_Meridian_Securite` liée à l'OU IT ; verrouillage après 600 s configuré | Application sur un poste joint non contrôlée |
| BloodHound.py CE | 9 utilisateurs, 59 groupes, 3 GPO, 7 OU, 19 conteneurs, 1 ordinateur | Collecte `DCOnly` et graphe Python, pas moteur CE |
| Sysmon | Sysmon 15.22 et événements 1, 11, 22 produits | Tests bénins, pas attaques malveillantes |
| Chainsaw | 94 événements ID 1 ; 9 × 4728 ; 1 × 4729 ; 0 × 5145 | Recherche d'événements dans EVTX fournis |
| Hayabusa | 1 248 lignes CSV Security ; 27 lignes ID 4728 ; 1 ligne ID 4729 ; 0 ligne ID 5145 | Plusieurs règles peuvent correspondre au même événement |

## Interprétation utile

L'événement 4728 confirme qu'un compte a été ajouté à un groupe global de sécurité ; 4729 confirme le retrait. La simple présence de ces événements ne démontre ni compromission ni élévation de privilèges obtenue par un attaquant.

L'événement Sysmon 11 observé après création du fichier `C:\Gryphon\Sysmon\test.txt` a produit une entrée Hayabusa de niveau `med`. Dans ce scénario, le fichier était une **preuve de bon fonctionnement**, pas un indicateur d'attaque réelle.

La différence entre le 5145 initialement consulté et son absence dans l'EVTX final doit être signalée telle quelle ; elle n'est pas expliquée avec certitude.

## Non démontré

- Mouvement latéral entre deux postes Windows ou depuis un poste Windows membre.
- Compromission d'un compte à privilèges via exploitation.
- Exfiltration de données.
- Analyse officielle de chemins d'attaque dans l'interface BloodHound CE.
- Application effective de la GPO sur un client Windows joint au domaine.

## Améliorations possibles

- Ajouter un client Windows membre du domaine pour vérifier la GPO et documenter des scénarios de déplacement autorisés.
- Refaire un export Security immédiatement après le test 5145, puis vérifier sa présence avant analyse.
- Exécuter BloodHound CE sur un hôte disposant des ressources nécessaires.
- Corréler un jeu d'événements connu avec les règles Sigma correspondantes et noter précisément les faux positifs.

## Pièces conservées localement

Les fichiers `Security-J3-J4.evtx`, `Sysmon-Gryphon.evtx`, les JSON/ZIP BloodHound, les résultats CSV/JSON et le graphe HTML restent sur les machines de laboratoire. Ils ne sont pas inclus dans le dépôt Git.
