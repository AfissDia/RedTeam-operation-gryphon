# Note de cadrage - J1

## Contexte et mission

Meridian Bank est l'organisation fictive retenue pour ce laboratoire. Le projet consiste à déployer un domaine Active Directory isolé, vérifier des contrôles d'accès, cartographier l'annuaire et analyser les événements de sécurité produits lors de tests autorisés.

## Périmètre et objectifs

**Inclus :** un domaine `meridian.test`, un contrôleur `P6-DC01`, DNS, des utilisateurs et groupes fictifs, des partages SMB, des tests de permissions autorisés, une collecte AD et une analyse différée des journaux.

**Exclus :** tout système tiers, toute donnée réelle, toute action destructive, tout cloud ou serveur extérieur.

**Critères d'évaluation :** domaine fonctionnel, permissions contrôlées, inventaire AD, collecte des événements et analyse des résultats. Une chaîne d'attaque complète n'a pas été démontrée.

## Palier technique et limites

Socle minimal du sujet : Windows Server 2025 Datacenter Evaluation en mode Core, AD DS, DNS et partages cibles sur une seule VM. Hôte Windows avec 16 Go de RAM ; stockage hôte limité. La VM dispose de deux cartes : NAT pour SSH et réseau interne isolé pour AD. La couche client de domaine, Kali ou EDR n'est pas déployée à ce stade.

## Organisation du travail

Le dépôt présente les éléments techniques du laboratoire. La répartition nominative des tâches n'est pas renseignée dans les preuves disponibles et n'est donc pas attribuée ici.

## Planning (5 jours / 35 h)

| Jour | Objectif / jalon |
|---|---|
| J1 | Cadrage, VM, AD DS, DNS et note de cadrage |
| J2 | OU, groupes, comptes, partages, contrôle d'accès et cartographie |
| J3 | Simulation de chaîne d'attaque, collecte horodatée |
| J4 | Forensic, ATT&CK, Sigma et recommandations SOC |
| J5 | Rapport 30–50 pages et restitution |

## Risques et mesures

- **Manque de stockage :** limiter le nombre de VM, vérifier l'espace avant captures/snapshots.
- **Démarrage VM :** documenter versions et réglages ; sauvegarder la configuration.
- **DNS multi-cartes :** publier la seule IP interne pour la découverte AD et vérifier après redémarrage.
- **ACL incohérentes :** préserver Administrateurs/SYSTEM, vérifier les ACL et tester avec des identités distinctes.
- **Traçabilité incomplète :** journaliser date/heure, compte, outil, commande, résultat, événements et ATT&CK.

## Livrables disponibles

- Documentation du laboratoire, de l'architecture et des contrôles d'accès.
- Procédure de reproduction et scripts de configuration.
- Résultats de collecte et d'analyse Windows Security / Sysmon.
- Rapport Word et synthèse des limites.

Les heures exactes de chaque opération et une chaîne d'intrusion complète ne sont pas établies par ces documents.
