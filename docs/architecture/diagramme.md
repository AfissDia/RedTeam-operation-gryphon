# Architecture résumée

```mermaid
flowchart LR
  U[Ubuntu p5_client-01<br/>192.168.60.20] ---|P6-LAB| D[P6-DC01<br/>Windows Server 2025 Core<br/>192.168.60.10]
  D --> AD[AD DS / DNS<br/>meridian.test]
  D --> SMB[SMB : Commun / Finance / Direction]
  D --> LOG[Windows Security + Sysmon]
  U --> BH[BloodHound.py CE]
  BH --> VIZ[Graphique PyVis local]
  LOG --> OFF[EVTX hors ligne]
  OFF --> CH[Chainsaw]
  OFF --> HY[Hayabusa]
```

- `P6-LAB` : réseau interne VirtualBox utilisé pour les tests.
- `192.168.60.10` : contrôleur de domaine et DNS du laboratoire.
- `192.168.60.20` : interface Ubuntu destinée au Projet 6.
- LDAPS sur TCP 636 avec certificat de laboratoire approuvé côté client ; authentification Kerberos.
- L'interface Windows Server est *Server Core* : administration PowerShell/SSH.

Le schéma représente l'architecture réellement documentée, pas une chaîne d'intrusion complète.
