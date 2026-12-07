# Captures et preuves

Le dépôt conserve uniquement des illustrations sélectionnées et vérifiées. Les journaux EVTX, exports AD, ZIP BloodHound, certificats et résultats bruts sont conservés hors Git.

## Capture publiée

- [`../captures/cartographie-ad.png`](../captures/cartographie-ad.png) - visualisation Python/NetworkX/PyVis des relations extraites de BloodHound.py CE ; ce n'est pas une analyse native BloodHound CE.

## Captures complémentaires recommandées

- Installation AD DS et DNS ; OU et groupes fictifs.
- Partages SMB : lecture autorisée de Commun et refus observé sur Finance.
- Règles GPO vérifiées dans Active Directory.
- Résumé BloodHound.py (9 utilisateurs, 59 groupes, etc.).
- Événements Sysmon 1/11/22 et résultats Chainsaw/Hayabusa.

Pour chaque capture supplémentaire : supprimer toute donnée personnelle ou secrète, nommer clairement le fichier et ajouter une légende qui distingue **action**, **preuve** et **interprétation**.
