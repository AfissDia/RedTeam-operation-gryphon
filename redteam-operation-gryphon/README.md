# OpÃ©ration Gryphon - Active Directory & investigation Windows

**Projet 6 - MastÃ¨re CybersÃ©curitÃ©, La Plateforme_**
**Environnement :** laboratoire fictif *Meridian Bank* - domaine `meridian.test`
**PÃ©riode de rÃ©alisation :** novembre 2026

## PrÃ©sentation

Le projet consiste Ã  construire un petit environnement Active Directory, tester les droits d'accÃ¨s, puis analyser les traces laissÃ©es sur le contrÃ´leur de domaine. Le laboratoire combine une approche Red Team encadrÃ©e (reconnaissance et simulations d'accÃ¨s) et une approche Blue Team (journalisation, rÃ¨gles et investigation).

L'objectif n'est pas d'affirmer une compromission qui n'a pas eu lieu, mais de montrer ce qu'on a rÃ©ellement configurÃ©, testÃ© et observÃ©.

## Architecture

```mermaid
flowchart LR
    A[Ubuntu - p5_client-01<br/>192.168.60.20] -->|DNS / Kerberos / LDAPS / SMB| B[Windows Server 2025 Core<br/>P6-DC01 - 192.168.60.10]
    B --> C[(Active Directory<br/>meridian.test)]
    B --> D[Partages SMB<br/>Commun / Finance / Direction]
    B --> E[Security + Sysmon<br/>journaux EVTX]
    A --> F[BloodHound.py CE<br/>collecte AD]
    F --> G[Cartographie HTML<br/>NetworkX / PyVis]
    E --> H[Chainsaw + Hayabusa<br/>analyse hors ligne]
```

Les deux machines sont isolÃ©es dans le rÃ©seau VirtualBox `P6-LAB`. L'interface Ubuntu de collecte est ajoutÃ©e au rÃ©seau de laboratoire sans remplacer la configuration du Projet 5.

## RÃ©sultats obtenus

| Partie | RÃ©sultat observÃ© |
| --- | --- |
| Active Directory | Domaine et DNS sur Windows Server 2025 Core ; OU, comptes et groupes mÃ©tier |
| AccÃ¨s aux fichiers | Partages `Commun`, `Finance` et `Direction` ; contrÃ´le d'accÃ¨s testÃ© |
| GPO | `GPO_Meridian_Securite` crÃ©Ã©e et liÃ©e Ã  l'OU IT ; configuration vÃ©rifiÃ©e cÃ´tÃ© AD |
| Cartographie | BloodHound.py CE : 9 utilisateurs, 59 groupes, 3 GPO, 7 OU, 19 conteneurs et 1 ordinateur |
| Sysmon | Version 15.22 ; Ã©vÃ©nements 1, 11 et 22 vÃ©rifiÃ©s |
| Chainsaw | 94 crÃ©ations de processus (ID 1) ; 9 Ã©vÃ©nements 4728, 1 Ã©vÃ©nement 4729, 0 Ã©vÃ©nement 5145 dans l'export analysÃ© |
| Hayabusa | 1 248 lignes dans la chronologie Security, dont 27 rÃ©sultats sur 4728 et 1 sur 4729 |

Ces chiffres proviennent de la session documentÃ©e. Une ligne Hayabusa reprÃ©sente une **correspondance de rÃ¨gle**, pas nÃ©cessairement un Ã©vÃ©nement unique ni une attaque.

## Cartographie Active Directory

![Cartographie des objets AD de Meridian Bank](captures/cartographie-ad.png)

*Visualisation interactive rÃ©alisÃ©e en Python/NetworkX/PyVis Ã  partir des donnÃ©es BloodHound.py CE. Il ne s'agit pas de l'interface officielle BloodHound CE, ni d'une preuve de chemin d'attaque exploitable.*

## DÃ©marche

- **1. Infrastructure** - installer Windows Server Core, AD DS et DNS.
- **2. Organisation** - prÃ©parer les OU, utilisateurs, groupes et partages SMB.
- **3. ContrÃ´les d'accÃ¨s** - tester les partages et les modifications de groupes avec des comptes fictifs.
- **4. Cartographie** - collecter les objets AD avec Kerberos + LDAPS et gÃ©nÃ©rer un graphe local.
- **5. DÃ©tection** - activer Sysmon, exporter les EVTX et rechercher des Ã©vÃ©nements avec Chainsaw et Hayabusa.
- **6. Restitution** - confronter les rÃ©sultats aux journaux, noter les limites et formuler des recommandations.

## Documents et scripts

- [ProcÃ©dure complÃ¨te de reproduction](docs/procedure/PROCEDURE.md) - commandes, explications, dÃ©finitions et dÃ©pannage.
- [Rapport technique final (Word)](docs/rapport/Rapport_final_Operation_Gryphon.docx) - rÃ©sultats et analyse.
- [Architecture dÃ©taillÃ©e](docs/architecture/infrastructure.md) - rÃ©seau et composants.
- [RÃ©sultats et limites](docs/resultats.md) - ce qui est validÃ©, ce qui ne l'est pas.
- [Note de cadrage](docs/cadrage/note-cadrage.md) - contexte et organisation initiale.
- [Scripts du laboratoire](lab/scripts/) - AD, partages, cartographie.
- [Configuration Sysmon](detection/config/sysmon-gryphon.xml) et [rÃ¨gles Sigma](detection/sigma/).
- [SynthÃ¨se des investigations](detection/README.md).

## Limites du laboratoire

- La collecte `DCOnly` ne fournit pas toutes les relations d'une collecte BloodHound complÃ¨te.
- Le graphe Python visualise des relations recensÃ©es mais n'est **pas** une analyse de chemins d'attaque du moteur officiel BloodHound CE.
- Aucun mouvement latÃ©ral effectif, accÃ¨s Domain Admin obtenu par exploitation, ni exfiltration n'a Ã©tÃ© dÃ©montrÃ©.
- L'Ã©vÃ©nement Security 5145 a Ã©tÃ© vu lors d'un test initial mais n'a pas Ã©tÃ© retrouvÃ© dans la copie EVTX utilisÃ©e pour la recherche Chainsaw/Hayabusa finale.
- Les paramÃ¨tres GPO ont Ã©tÃ© vÃ©rifiÃ©s dans AD ; leur application sur un poste Windows joint au domaine reste Ã  tester.

## Cadre d'utilisation

Projet acadÃ©mique rÃ©alisÃ© **uniquement dans un laboratoire autorisÃ©**. Les donnÃ©es et identitÃ©s sont fictives. Les fichiers EVTX bruts, ZIP de collecte AD, certificats, mots de passe et autres artefacts sensibles restent hors dÃ©pÃ´t.

Voir la [notice de droits](LICENSE.md) et les [consignes de gestion des preuves](preuves/README.md).

