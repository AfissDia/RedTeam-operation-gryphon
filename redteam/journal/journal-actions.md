# Journal technique - Opération Gryphon

Ce journal décrit des opérations autorisées réalisées dans le laboratoire. Les horaires précis ne sont pas disponibles dans les pièces publiées : aucune chronologie à la minute n'est reconstituée.

| Date | Phase | Action | Résultat / observation |
|---|---|---|---|
| 04/11/2026 | Préparation | Mise à jour VirtualBox 7.0.0 -> 7.2.22 | Démarrage Server 2025 débloqué |
| 04/11/2026 | Infrastructure | Installation Windows Server 2025 Core | VM opérationnelle |
| 04/11/2026 | Infrastructure | Installation AD DS, promotion forêt et DNS | `meridian.test` opérationnel |
| 05/11/2026 | Réseau | IP interne statique 192.168.60.10 et correction DNS | A et SRV LDAP validés |
| 05/11/2026 | AD | Création de six OU, comptes et groupes | Inventaire réalisé |
| 05–06/11/2026 | Accès | Dossiers, SMB et correction ACL NTFS | Contrôles appliqués |
| 06/11/2026 | Test | Compte `a.dia` -> fichier Finance | Lecture refusée |
| 06/11/2026 | Test | Compte `a.dupont` -> fichier Finance | Lecture réussie |

## Collecte et investigation (novembre 2026)

| Phase | Opération constatée | Résultat et limite |
|---|---|---|
| Reconnaissance AD | Collecte BloodHound.py CE (`DCOnly`) via Kerberos/LDAPS | Sept JSON ; graphe HTML construit avec Python, pas l'interface BloodHound CE |
| Test de groupe | Ajout puis retrait contrôlé de `a.dia` dans `GG_Finance` par un administrateur | Événements Security 4728 et 4729 ; pas une élévation de privilèges exploitée |
| Journalisation | Installation Sysmon 15.22 et export EVTX | Événements Sysmon 1, 11 et 22 observés |
| Analyse hors ligne | Recherches Chainsaw puis chronologies Hayabusa | 9 occurrences 4728 et 1 occurrence 4729 via Chainsaw ; 5145 absent de l'export final |

Les commandes détaillées sont documentées dans [`../../docs/procedure/PROCEDURE.md`](../../docs/procedure/PROCEDURE.md). Les résultats sont synthétisés dans [`../../docs/resultats.md`](../../docs/resultats.md).
