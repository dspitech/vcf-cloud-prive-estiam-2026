# Supervision et optimisation des ressources d'un Cloud privé VMware VCF
 
| Information | Détail |
|---|---|
| **Titre** | Supervision et optimisation des ressources d'un Cloud privé VMware VCF 9.1 |
| **Auteur** | Arouna BA |
| **Date de publication** | 16 décembre 2026 |
| **Dernière mise à jour** | 22 décembre 2026 |
| **Version** | 1.1.0 |
| **Statut** | deuxième publication |
| **Type de document** | Laboratoire technique |
| **Environnement** | VMware Cloud Foundation (VCF) |
| **Licence** | MIT |
 
![VMware VCF](https://img.shields.io/badge/VMware-VCF%209.1-607078)
![VCF Operations](https://img.shields.io/badge/VCF%20Operations-9.1-607078)
![esxtop](https://img.shields.io/badge/outil-esxtop-555555)
![VMmark](https://img.shields.io/badge/benchmark-VMmark%204.1-555555)
![Docs](https://img.shields.io/badge/docs-fran%C3%A7ais-blue)
 
---
 
## Sommaire
 
- [Présentation du projet](#présentation-du-projet)
- [Objectifs](#objectifs)
- [Environnement](#environnement)
- [Mesures principales](#mesures-principales)
- [Tests de charge](#tests-de-charge)
- [Santé de la plateforme](#santé-de-la-plateforme)
- [Optimisation](#optimisation)
- [Recommandations](#recommandations)
- [Structure du dépôt](#structure-du-dépôt)
- [Auteur](#auteur)
 
---
 
## Présentation du projet
 
Projet académique (sujet n° 9) du cours **Virtual Data Center Automation (VCF Automation)**, ESTIAM Paris, MSc CCSN E5.
 
Il porte sur la supervision et l'optimisation d'un Cloud privé **VMware Cloud Foundation 9.1**, réalisées sur les environnements **VMware Hands-on Labs**.
 
**Rapport complet :** [docs/Projet9_Supervision_Cloud_prive_Arouna_BA.pdf](docs/Projet9_Supervision_Cloud_prive_Arouna_BA.pdf)
 
**Valeurs relevées :** [mesures/valeurs-relevees.md](mesures/valeurs-relevees.md) · **Fiche esxtop :** [mesures/commandes-esxtop.md](mesures/commandes-esxtop.md)
 
---
 
## Objectifs
 
- Suivre l'utilisation CPU et RAM des hôtes et des VM
- Surveiller le stockage (capacité, latence, santé vSAN)
- Analyser la consommation des ressources, au repos et sous charge
- Contrôler la santé de la plateforme et les alertes
- Proposer des actions d'optimisation des ressources et des coûts
 
## Environnement
 
| Élément | Détail |
|---|---|
| Lab 1 | HOL-2704-04 : VCF Operations, esxtop et VMmark 4.1 |
| Lab 2 | HOL-2711-03 : VCF Health et Diagnostics |
| Plateforme | VCF 9.1 : vCenter 9.1, hôtes ESX, vSAN ESA, NSX |
| Cluster étudié | cluster-wld01-01a : 3 hôtes, DRS et HA activés |
| Outils | VCF Operations 9.1, esxtop, stress-ng, fio, VMmark 4.1 |
 
## Mesures principales
 
| Indicateur | Valeur mesurée | Seuil de référence | État |
|---|---|---|---|
| Utilisation CPU du cluster | 14,38 % | Alerte si 90 à 100 % en continu | Normal |
| CPU Ready (pire VM) | 2,03 % | < 10 % | Normal |
| Utilisation mémoire | 57,87 % | Non défini | Normal |
| Contention mémoire | 0 % | 0 | Normal |
| Latence disque du cluster | 2,27 ms | < 15 à 20 ms | Normal |
| Latence vSAN | ~3,3 ms | < 15 ms | Normal |
| Paquets perdus | 0 % | 0 % | Normal |
| Capacité restante | 32 %, 24 VM | Non défini | Limitée par la mémoire |
 
## Tests de charge
 
| Test | Avant | Pendant | Conclusion |
|---|---|---|---|
| CPU (stress-ng, 4 vCPU) | %USED 0,14 à 0,32 % | %USED 99 à 103 %, %RDY ≈ 0 | Aucune contention CPU |
| Disque (fio, lecture séquentielle) | 328 cmd/s, DAVG 0,59 ms | 14 083 cmd/s, DAVG 0,87 ms | Latence < 1 ms malgré ×43 |
| VMmark 4.1 (1 tile, 120 s) | Non mesuré | 6 phases PASS | Banc de test validé |
 
<p align="center">
  <img src="captures/lab1-vcf-operations-esxtop-vmmark/24_esxtop_perf01a_pendant_stress.jpg" width="700" alt="esxtop pendant le test CPU">
</p>
 
## Santé de la plateforme
 
| Élément | Résultat |
|---|---|
| Findings actifs | 1 : ESX_AdmissionControl_KB_318075 (Best Practice) |
| Catalogue de règles | 890 règles |
| Instance VCF | Good |
| Certificats / NTP / DNS | 28 certificats actifs, aucun problème |
| vCenter, ESX, vSAN, NSX | 0 problème critique, 7 hôtes Connected |
| Log Management | 0 alerte |
 
## Optimisation
 
| VM | Mémoire configurée | Mémoire consommée | Utilisation |
|---|---|---|---|
| Client0 | 16 464 Mo | 1 352 Mo | 8 % |
| harbor-trivy | 4 408 Mo | 321 Mo | 7 % |
| web-01a | 2 097 Mo | 234 Mo | 11 % |
| argocd | 2 358 Mo | 330 Mo | 14 % |
 
Ces VM sont candidates au redimensionnement (rightsizing). Réduire Client0 de 16 Go à 4 Go libère environ 12 Go de RAM, sur la ressource qui limite le cluster. Les outils Capacity et Cost de VCF Operations (Optimize, Rightsizing, Showback) complètent cette analyse.
 
## Recommandations
 
1. Redimensionner les VM surdimensionnées
2. Activer le contrôle d'admission HA en pourcentage (1 panne d'hôte)
3. Suivre en priorité la mémoire, ressource qui limite la capacité
4. Garder les seuils : CPU Ready < 10 %, latence disque < 15 ms, paquets perdus 0 %
5. Renseigner le modèle de coût dans VCF Operations et utiliser Showback
6. Passer VCF Operations en cluster avec HA en production
7. esxtop pour le dépannage ponctuel, VCF Operations pour le suivi quotidien
 
## Structure du dépôt
 
```
vcf-private-cloud-monitoring/
├── README.md
├── docs/
│   └── Projet9_Supervision_Cloud_prive_Arouna_BA.pdf   # rapport complet
├── mesures/
│   ├── valeurs-relevees.md                             # toutes les valeurs mesurées
│   └── commandes-esxtop.md                             # fiche des commandes esxtop
└── captures/
    ├── lab1-vcf-operations-esxtop-vmmark/              # VCF Operations, esxtop, VMmark
    └── lab2-vcf-health-diagnostics/                    # Findings, VCF Health, coûts
```
 
## Auteur
 
**Arouna BA**, ESTIAM Paris, MSc Cybersécurité, Cloud, Systèmes & Réseaux (CCSN E5)
 