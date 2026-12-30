# Opération Gryphon

![Windows](https://img.shields.io/badge/Windows-Server-0078D4)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-blue)
![GPO](https://img.shields.io/badge/GPO-Group_Policy-0067B8)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE)
![Sysmon](https://img.shields.io/badge/Sysmon-Monitoring-orange)
![Chainsaw](https://img.shields.io/badge/Chainsaw-Investigation-red)
![Hayabusa](https://img.shields.io/badge/Hayabusa-DFIR-purple)

**Mastère Cybersécurité, La Plateforme_**

**Environnement :** laboratoire fictif Meridian Bank (`meridian.test`)

**Période :** novembre 2026

## Présentation

J'ai construit et testé un laboratoire Active Directory sous Windows Server 2025 Core. Le travail porte sur l'organisation du domaine, les droits d'accès aux partages, la cartographie AD et l'analyse des journaux Windows.

La démarche combine des tests d'accès autorisés et leur analyse côté défense. Les résultats décrits ci-dessous correspondent aux manipulations et aux traces réellement obtenues.

## Architecture

```mermaid
flowchart LR
    U[Ubuntu - 192.168.60.20] -->|DNS, Kerberos, LDAPS, SMB| DC[P6-DC01 - 192.168.60.10]
    DC --> AD[(Active Directory - meridian.test)]
    DC --> SMB[Partages - Commun, Finance, Direction]
    DC --> LOG[Windows Security et Sysmon]
    U --> BH[BloodHound.py CE - collecte]
    BH --> GRAPH[NetworkX / PyVis - graphe HTML]
    LOG --> DFIR[Chainsaw / Hayabusa - analyse EVTX]
```

Les deux VM communiquent sur le réseau interne VirtualBox `P6-LAB`. L'interface Ubuntu dédiée au projet ne remplace pas le réseau utilisé pour le Projet 5.

## Réalisations

| Partie | Résultat observé |
| --- | --- |
| Active Directory | Domaine `meridian.test`, DNS, six OU métier et comptes fictifs |
| Partages SMB | `Commun`, `Finance` et `Direction` ; lecture autorisée et accès refusé vérifiés |
| Groupes | Ajout puis retrait contrôlé de `a.dia` du groupe `GG_Finance` par un administrateur |
| GPO | `GPO_Meridian_Securite` créée et liée à l'OU IT ; valeurs vérifiées côté AD |
| Cartographie | BloodHound.py CE : 9 utilisateurs, 59 groupes, 3 GPO, 7 OU, 19 conteneurs, 1 ordinateur |
| Sysmon | Version 15.22 ; événements ID 1, 11 et 22 collectés |
| Chainsaw | 94 créations de processus ID 1 ; 9 événements 4728 et 1 événement 4729 dans l'export Security |
| Hayabusa | 1 248 lignes dans la chronologie Security, dont 27 résultats sur 4728 et 1 sur 4729 |

Une ligne Hayabusa représente une correspondance de règle, pas forcément un événement unique. Les tests de groupe étaient des actions d'administration volontaires dans le laboratoire.

## Cartographie Active Directory

![Cartographie des objets Active Directory du laboratoire](captures/cartographie-ad.png)

*Graphe produit avec Python, NetworkX et PyVis à partir de la collecte BloodHound.py CE. Ce n'est pas l'interface officielle BloodHound CE et il ne démontre pas à lui seul un chemin d'attaque exploitable.*

## Journalisation et investigation

- **Sysmon** enregistre les activités système dans le journal Windows.
- **Chainsaw** recherche des événements précis dans les fichiers EVTX exportés.
- **Hayabusa** applique ses règles et produit une chronologie d'investigation.
- **Sigma** décrit des règles de détection ; trois règles de laboratoire ont passé la validation syntaxique.

Exemple contrôlé : création de `C:\Gryphon\Sysmon\test.txt`, événement Sysmon 11, puis résultat Hayabusa « File Created (Sysmon Alert) ». Ce test valide la chaîne de collecte et d'analyse, pas la détection d'une attaque réelle.

## Documentation

- [Procédure de reproduction](docs/procedure/PROCEDURE.md)
- [Rapport technique final](docs/rapport/Rapport_final_Operation_Gryphon.docx)
- [Architecture détaillée](docs/architecture/infrastructure.md)
- [Résultats et limites](docs/resultats.md)
- [Note de cadrage](docs/cadrage/note-cadrage.md)
- [Scripts du laboratoire](lab/scripts/)
- [Configuration Sysmon et règles Sigma](detection/)
- [Organisation des preuves](preuves/README.md)

## Limites

- La collecte BloodHound `DCOnly` est partielle ; le moteur de chemins d'attaque de BloodHound CE n'a pas été utilisé.
- Aucun mouvement latéral effectif, accès Domain Admin obtenu par exploitation, ni exfiltration n'a été démontré.
- L'application effective de la GPO sur un poste Windows membre du domaine n'a pas été testée.
- Un événement 5145 a été observé lors d'un test initial, mais il n'a pas été retrouvé dans la copie EVTX analysée à la fin du projet.

## Cadre

Travail académique réalisé uniquement sur des machines et comptes fictifs du laboratoire. Les journaux EVTX bruts, archives de collecte AD, mots de passe et certificats privés ne sont pas publiés dans ce dépôt.
