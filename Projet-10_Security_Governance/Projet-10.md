# Sécurisation et gouvernance d'une infrastructure Cloud VMware VCF

| Information | Détail |
|---|---|
| **Titre** | Sécurisation et gouvernance d'une infrastructure Cloud VMware VCF 9.1 |
| **Auteur** | Arouna BA |
| **Date de publication** | 16 décembre 2026 |
| **Dernière mise à jour** | 22 décembre 2026 |
| **Version** | 1.1.0 |
| **Statut** | deuxième publication |
| **Type de document** | Laboratoire technique |
| **Environnement** | VMware Cloud Foundation (VCF) |
| **Licence** | MIT |

![VMware VCF](https://img.shields.io/badge/VMware-VCF%209.1-607078)
![NSX](https://img.shields.io/badge/NSX-vDefend%20DFW-607078)
![VCF Automation](https://img.shields.io/badge/VCF%20Automation-9.1-607078)
![Docs](https://img.shields.io/badge/docs-fran%C3%A7ais-blue)

---

## Sommaire

- [Présentation du projet](#présentation-du-projet)
- [Objectifs du projet](#objectifs-du-projet)
- [Environnements](#environnements)
- [Identités et accès](#identités-et-accès)
- [Permissions](#permissions)
- [Isolation](#isolation)
- [Politiques de sécurité](#politiques-de-sécurité)
- [Audit et traçabilité](#audit-et-traçabilité)
- [Recommandations](#recommandations)
- [Structure du dépôt](#structure-du-dépôt)
- [Auteur](#auteur)

---

## Présentation du projet

Projet académique (sujet n° 10) du cours **Virtual Data Center Automation (VCF Automation)**, ESTIAM Paris, MSc CCSN E5.

**Projet 10 : Sécurisation et gouvernance d'une infrastructure Cloud automatisée.** Il consiste à concevoir une infrastructure Cloud intégrant les mécanismes de sécurité et de contrôle, sur **VMware Cloud Foundation 9.1** : identités, permissions, isolation, politiques de sécurité et audit.

**Rapport complet :** [docs/Projet10_Securisation_Gouvernance_Cloud_Arouna_BA.pdf](docs/Projet10_Securisation_Gouvernance_Cloud_Arouna_BA.pdf)

**Compte rendu du lab VCF Automation :** [docs/TP_HOL-2711-21_VCF_Automation_Arouna_BA.pdf](docs/TP_HOL-2711-21_VCF_Automation_Arouna_BA.pdf)

**Configurations :** [règles du pare-feu NSX](configuration/regles-pare-feu-nsx.md) · [identités et gouvernance VCF Automation](configuration/gouvernance-vcf-automation.md)

---

## Objectifs du projet

| Objectif | Réalisation | Section |
|---|---|---|
| Gestion des identités et des accès | Annuaire LDAP, comptes NSX, accès SSH restreint | [Identités et accès](#identités-et-accès) |
| Contrôle des permissions | Rôles par organisation, projet, NSX et ESXi | [Permissions](#permissions) |
| Isolation des environnements | Organisation avec quotas, filtrage et segmentation | [Isolation](#isolation) |
| Politiques de sécurité | Pare-feu distribué en trois niveaux, Lease Policy, politique Day 2 | [Politiques de sécurité](#politiques-de-sécurité) |
| Audit et traçabilité | Journalisation, statistiques, alarmes et Syslog | [Audit et traçabilité](#audit-et-traçabilité) |

## Environnements

| Environnement | Outil | Utilisation |
|---|---|---|
| Lab HOL-2711-21-VCF-L | VCF Automation 9.1 | Organisation MedTech, LDAP, rôles, projet, gouvernance |
| Lab HOL-2770-03-ANS-L | NSX / vDefend Distributed Firewall | Pare-feu distribué en 3 niveaux, rôles NSX, alarmes |
| Lab ESXi 8 local | ESXi 8.0 U3e | Compte en lecture seule, pare-feu SSH, durcissement, Syslog (voir [lab-esxi8-vsphere](https://github.com/aaronba2/lab-esxi8-vsphere)) |

## Identités et accès

- Annuaire **LDAP** (OpenLDAP) connecté à l'organisation MedTech : 6 groupes, 12 utilisateurs.
- Comptes **NSX** avec rôle défini : admin (Enterprise Admin), audit et invités (Auditor).
- **ESXi** : SSH limité au réseau d'administration 10.10.10.0/24.

## Permissions

| Niveau | Exemple |
|---|---|
| Organisation | MedTech-admins = Organization Administrator, autres groupes = Organization User |
| Projet | Project Administrator / Advanced User / User |
| NSX | Rôles prédéfinis par métier (Auditor, Network Admin, Network Operator…) |
| ESXi | Compte lecteur en ReadOnly |

## Isolation

- Organisation **MedTech** séparée avec quotas : 30 GHz CPU, 50 Go RAM, 250 Go de stockage.
- Les **8 VM de gestion** retirées de la liste d'exclusion du pare-feu : elles sont désormais filtrées.
- **Segmentation** par environnement : flotte VCF, gestion, domaine de gestion, WLD W01.

## Politiques de sécurité

| Niveau | Rôle | Règles |
|---|---|---|
| Infrastructure | DNS, NTP, DHCP, AD, journaux, puis blocage (Lockdown) | 7 |
| Environment | Flux entre zones, accès par bastion | 37 |
| Application | VCF Operations, vCenter, ESXi | 35 |

Gouvernance : **Lease Policy** (bail d'1 jour, mode Hard) et **politique Day 2** (Power On / Off uniquement).

<p align="center">
  <img src="captures/lab-hol-2770-03-nsx-dfw/17_synthese_dfw_82_regles.jpg" width="700" alt="Synthèse du pare-feu distribué">
</p>

## Audit et traçabilité

- Journalisation activée sur toutes les règles Environment et Application.
- Statistiques par règle (correspondances, octets, paquets, sessions).
- Alarmes NSX horodatées.
- Syslog centralisé et connexions SSH horodatées sur l'hôte ESXi.

## Recommandations

1. Connecter NSX et vCenter à un annuaire central (LDAP ou VCF SSO)
2. Attribuer les rôles par groupe et au plus juste
3. Garder les VM de gestion hors de la liste d'exclusion
4. Appliquer les trois niveaux de règles avec une règle de blocage finale
5. Imposer une Lease Policy et une politique Day 2 sur chaque projet
6. Activer la journalisation et centraliser les journaux
7. Suivre et traiter les alarmes critiques NSX

## Structure du dépôt

```
vcf-cloud-security-governance/
├── README.md
├── docs/
│   ├── Projet10_Securisation_Gouvernance_Cloud_Arouna_BA.pdf   # rapport complet
│   └── TP_HOL-2711-21_VCF_Automation_Arouna_BA.pdf             # compte rendu VCF Automation
├── configuration/
│   ├── regles-pare-feu-nsx.md                                  # règles DFW par niveau
│   └── gouvernance-vcf-automation.md                           # organisation, rôles, politiques
└── captures/
    ├── lab-hol-2770-03-nsx-dfw/                                # pare-feu distribué NSX
    └── lab-hol-2711-21-vcf-automation/                         # VCF Automation
```

## Auteur

**Arouna BA**, ESTIAM Paris, MSc Cybersécurité, Cloud, Systèmes & Réseaux (CCSN E5)