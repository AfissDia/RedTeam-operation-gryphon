# Détection et investigation

## Objectif

Observer le comportement du contrôleur de domaine, rechercher des événements précis et comprendre les traces générées par des actions contrôlées dans le laboratoire.

## Outils utilisés

| Outil | Rôle | Preuve |
| --- | --- | --- |
| Sysmon 15.22 | Journalisation locale des processus, fichiers et DNS | ID 1, 11 et 22 |
| Windows Security | Événements de sécurité AD et accès réseau | ID 4728, 4729 ; 5145 vu initialement |
| Chainsaw | Recherche dans les EVTX exportés | 94 processus ID 1 ; 9 × 4728 ; 1 × 4729 |
| Hayabusa 4.4.0 | Règles de détection et chronologies CSV | 1 248 lignes Security |
| Sigma | Règles de détection portables | Trois règles de laboratoire validées syntaxiquement |

Les **94 processus** ne sont pas 94 attaques. De même, plusieurs règles Hayabusa peuvent produire plusieurs lignes pour un seul événement.

## Fichiers utiles

- [`config/sysmon-gryphon.xml`](config/sysmon-gryphon.xml) - filtres de collecte Sysmon.
- [`sigma/`](sigma/) - règles 4728, 4729 et 5145.
- [`scripts/summarize_hayabusa.py`](scripts/summarize_hayabusa.py) - synthèse d'un CSV Hayabusa.
- [`../docs/resultats.md`](../docs/resultats.md) - résultats et limites.
- [`../docs/procedure/PROCEDURE.md`](../docs/procedure/PROCEDURE.md) - reproduction étape par étape.

**Important :** le 5145 n'a pas été retrouvé dans la copie Security EVTX analysée en fin de projet. Il ne faut donc pas présenter une détection finale de cet événement comme validée.
