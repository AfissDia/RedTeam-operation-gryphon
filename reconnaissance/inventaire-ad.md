# Inventaire AD - Synthèse

Inventaire issu des commandes `Get-ADUser`, `Get-ADGroup` et `Get-ADComputer` exécutées dans le lab. Les CSV bruts restent **hors Git**.

## Comptes employés fictifs

| Compte | Service / groupe métier |
|---|---|
| s.martin | Direction - GG_Direction |
| a.dupont | Finance - GG_Finance |
| t.bernard | IT - GG_IT |
| j.petit | Utilisateurs - GG_Employes |
| a.dia | IT - GG_IT |

Autres comptes natifs observés : Administrateur, Invité, krbtgt.

## Ordinateur

`P6-DC01.meridian.test` - contrôleur de domaine unique actuellement présent.

## Exports générés dans la VM

- `C:\Gryphon\Recon\users.csv`
- `C:\Gryphon\Recon\groups.csv`
- `C:\Gryphon\Recon\computers.csv`

Ces exports ne sont pas copiés dans le dépôt. Reproduire au besoin avec `lab/configuration/verification-readonly.ps1`.

## Collecte BloodHound.py CE réalisée

La collecte `DCOnly` via Kerberos et LDAPS a produit sept fichiers JSON regroupés dans une archive ZIP. Le récapitulatif relevé comprend 9 utilisateurs, 59 groupes, 3 GPO, 7 OU, 19 conteneurs et 1 ordinateur.

Une visualisation HTML a été produite avec NetworkX/PyVis. Il ne s'agit pas d'une analyse de chemins d'attaque dans l'interface officielle BloodHound CE. Les exports bruts restent hors du dépôt.

