# Cloud privé VMware Cloud Foundation : projets ESTIAM 2026

| Information | Détail |
|---|---|
| **Titre** | Conception, automatisation, sécurisation et supervision d'un Cloud privé VMware Cloud Foundation (VCF) 9 |
| **Établissement** | ESTIAM Paris |
| **Cours** | Virtual Data Center Automation (VCF Automation) |
| **Encadreur** | Professeur Menerique MEZUI |
| **Équipe** | Elodie IPARRAGUIRRE, LO Pape, Fatou Faty, Arouna BA, Jihane FATHI, Nina-Merveille TCHAMBA-NGUETGNIA |
| **Date de publication** | 24 décembre 2026 |
| **Version** | 1.0.0 |
| **Type de document** | Portefeuille de projets techniques |
| **Environnement** | VMware Cloud Foundation 9, VMware Hands-on Labs |
| **Licence** | MIT |

---

## Sommaire

1. [Introduction](#introduction)
2. [Les membres du groupe](#les-membres-du-groupe)
3. [Feuille de route en entreprise](#feuille-de-route-en-entreprise)
4. [Présentation des projets](#présentation-des-projets)
5. [Bilan global](#bilan-global)
6. [Avantages de nos réalisations](#avantages-de-nos-réalisations)
7. [Compétences mobilisées](#compétences-mobilisées)
8. [Difficultés et limites](#difficultés-et-limites)
9. [Sécurité](#sécurité)
10. [Perspectives](#perspectives)
11. [Organisation du dépôt](#organisation-du-dépôt)
12. [Conclusion générale](#conclusion-générale)
13. [Remerciements](#remerciements)

---

## Introduction

Une entreprise qui gère son infrastructure à la main rencontre souvent les mêmes difficultés : des délais longs, des configurations différentes d'un serveur à l'autre, des droits mal maîtrisés et peu de visibilité sur la consommation.

Un Cloud privé répond à ces difficultés en proposant des ressources en libre-service dans un cadre contrôlé. Notre équipe a étudié ce sujet avec **VMware Cloud Foundation 9** à travers des projets complémentaires : la mise en place de la plateforme, le réseau, la sécurité, l'automatisation, le catalogue de services et la supervision.

Les travaux pratiques ont été réalisés dans des **VMware Hands-on Labs**, où la plateforme est déjà installée. Chaque projet distingue ce qui a été réalisé, ce qui est décrit à titre de procédure et ce qui n'a pas pu être validé.

---

## Les membres du groupe

| Membre | Projet(s) | Domaine principal |
|---|---|---|
| **Elodie IPARRAGUIRRE** | Projet 1 | Mise en place du Cloud privé |
| **LO Pape** | Projet 4 (avec Fatou Faty) | Réseau NSX |
| **Fatou Faty** | Projet 4 (avec LO Pape), Projets 2 et 7 (avec Nina-Merveille) | Réseau, organisation, identités et gouvernance |
| **Arouna BA** | Projets 9 et 10 | Supervision, sécurité et gouvernance |
| **Jihane FATHI** | Projet 3 | Automatisation des machines virtuelles |
| **Nina-Merveille TCHAMBA-NGUETGNIA** | Projets 2 et 7 (avec Fatou Faty) | Infrastructure as Code et catalogue de services |

**Encadreur de tous les projets : Professeur Menerique MEZUI.**

---

## Feuille de route en entreprise

Si une entreprise devait mettre en oeuvre nos travaux, elle pourrait suivre l'ordre ci-dessous. Les numéros des projets sont ceux des sujets : l'ordre de mise en oeuvre est différent.

```mermaid
flowchart LR
    A[1. Socle Cloud privé<br>Projet 1] --> B[2. Réseau<br>Projet 4]
    B --> C[3. Sécurité et gouvernance<br>Projet 10]
    C --> D[4. Automatisation des VM<br>Projet 3]
    D --> E[5. Infrastructure as Code<br>Projet 7]
    E --> F[6. Catalogue libre-service<br>Projet 2]
    F --> G[7. Supervision et optimisation<br>Projet 9]
    G -. amélioration continue .-> A
```

| Étape | Projet | Question à laquelle il répond | Pourquoi à ce moment |
|---|---|---|---|
| 1 | [Projet 1](#projet-1--mise-en-place-dun-cloud-privé) | Sur quelle plateforme travailler ? | Sans socle, aucune autre étape n'est possible |
| 2 | [Projet 4](#projet-4--infrastructure-réseau-avec-nsx) | Comment les machines communiquent-elles ? | Le réseau précède l'hébergement des applications |
| 3 | [Projet 10](#projet-10--sécurisation-et-gouvernance) | Qui a le droit de faire quoi ? | Les règles se posent avant d'ouvrir le libre-service |
| 4 | [Projet 3](#projet-3--automatisation-du-déploiement-des-vm) | Comment créer les VM automatiquement ? | Supprimer les tâches répétitives |
| 5 | [Projet 7](#projets-2-et-7--infrastructure-as-code-et-catalogue-libre-service) | Comment décrire l'infrastructure ? | Rendre les déploiements reproductibles |
| 6 | [Projet 2](#projets-2-et-7--infrastructure-as-code-et-catalogue-libre-service) | Comment les utilisateurs commandent-ils ? | Proposer les modèles dans un catalogue |
| 7 | [Projet 9](#projet-9--supervision-et-optimisation) | La plateforme fonctionne-t-elle bien ? | Surveiller, corriger et optimiser en continu |

> Cet ordre est une proposition logique. Les projets ont été réalisés dans des laboratoires distincts et ne forment pas une plateforme unique intégrée.

---

## Présentation des projets

### Projet 1 : Mise en place d'un Cloud privé

**Réalisé par :** Elodie IPARRAGUIRRE. **Lab :** HOL-2711-21-VCF-L.

**Présentation.** Mettre en place un Cloud privé sur VCF 9 et livrer une première machine virtuelle en libre-service avec VCF Automation, pour une entreprise fictive nommée ESTIAM Cloud Services.

**Sa partie.**

- Conception de l'architecture : domaine de gestion et domaine de charge de travail.
- Description de la procédure d'installation de la plateforme (procédure de référence, non exécutée dans le lab).
- Configuration de l'organisation MedTech, du projet `projet-estiam` et du namespace avec ses limites.
- Création de la VM `vm-estiam-01` (Ubuntu 24.04, 2 vCPU, 4 Go) et export de son manifeste YAML.

**Réussites.** La VM est allumée, a reçu l'adresse `172.30.0.2` et apparaît dans vCenter. Les neuf contrôles présentés sont conformes. Une erreur 404 à la création du namespace a été résolue par un nouvel essai.

**Documents :** [Configuration](Projet-1/Configuration_Projet-1.pdf) · [Présentation](Projet-1/Presentation_Projet-1.pdf)

---

### Projet 4 : Infrastructure réseau avec NSX

**Réalisé par :** LO Pape et Fatou Faty. **Référentiel :** HOL-2704-02-VCF-L.

**Présentation.** Concevoir un réseau virtuel sécurisé pour plusieurs applications avec NSX VPC, en ligne de commande (API REST, PowerCLI, SSH).

**Leur partie commune.**

- Cours sur le réseau dans VCF 9, architecture et plan d'adressage.
- Connectivité Nord-Sud : nœuds NSX Edge, passerelle Tier-0, BGP et Transit Gateway.
- Deux VPC et trois sous-réseaux (Public, Private Transit Gateway, Private VPC) pour les couches Web, Application et Base de données.
- Raccordement des VM, External IP, tests de connectivité et déploiement de deux applications statiques.

**Réussites.** Une démarche reproductible et illustrée par des captures, avec une isolation fondée sur les modes d'accès des sous-réseaux.

**Limites.** La licence du lab refuse les politiques de sécurité VPC (HTTP 403). La fiche de recette du document reste à compléter.

<p align="center">
  <img width="700" alt="Architecture réseau du Projet 4" src="https://github.com/user-attachments/assets/beeca7b5-b53a-490f-a074-6a788264aa30" />
</p>

**Document :** [Dossier du Projet 4](Projet-4/Projet-4.md)

---

### Projet 10 : Sécurisation et gouvernance

**Réalisé par :** Arouna BA. **Labs :** HOL-2711-21, HOL-2770-03 et lab ESXi 8 local.

**Présentation.** Concevoir une infrastructure Cloud automatisée intégrant les mécanismes de sécurité et de contrôle.

**Sa partie.**

- Gestion des identités avec un annuaire LDAP (6 groupes, 12 utilisateurs).
- Contrôle des permissions dans VCF Automation, NSX et ESXi.
- Isolation par organisation, quotas et segmentation.
- Pare-feu distribué NSX en trois niveaux : Infrastructure, Environment et Application.
- Gouvernance avec Lease Policy et politique Day 2, audit et traçabilité.

**Réussites.** La synthèse indique 82 règles distribuées et 11 politiques. Les 8 VM de gestion ont été retirées de la liste d'exclusion et sont désormais filtrées. La journalisation est activée sur les règles Environment et Application.

<p align="center">
  <img width="700" alt="Synthèse du pare-feu distribué" src="Projet-10_Security_Governance/captures/lab-hol-2770-03-nsx-dfw/17_synthese_dfw_82_regles.jpg" />
</p>

**Documents :** [Résumé](Projet-10_Security_Governance/Projet-10.md) · [Rapport complet](Projet-10_Security_Governance/docs/Projet10_Securisation_Gouvernance_Cloud_Arouna_BA.pdf) · [Compte rendu VCF Automation](Projet-10_Security_Governance/docs/TP_HOL-2711-21_VCF_Automation_Arouna_BA.pdf) · [Règles NSX](Projet-10_Security_Governance/configuration/regles-pare-feu-nsx.md) · [Gouvernance](Projet-10_Security_Governance/configuration/gouvernance-vcf-automation.md)

---

### Projet 3 : Automatisation du déploiement des VM

**Réalisé par :** Jihane FATHI (Équipe 3). **Lab :** HOL-2711-24-VCF-L.

**Présentation.** Mettre en place la création automatique de VM Linux et Windows à l'aide de blueprints.

**Sa partie.**

- Création et gestion de VM, puis publication de l'accès SSH avec un Load Balancer.
- Étude des manifestes YAML.
- Création des blueprints `hol-simple-vm` et `projet3-linux-cloudinit`.
- Paramétrage CPU, RAM et stockage, puis diagnostic approfondi de cloud-init.

**Réussites.** Les déploiements Ubuntu par blueprint et la connexion SSH sont réussis. Les erreurs de Load Balancer et de Storage Class ont été corrigées.

**Limites.** La personnalisation cloud-init n'est pas validée. La partie Windows et Sysprep n'a pas été réalisée, faute d'image Windows. La taille du disque n'est pas démontrée.

**Documents :** [Configuration](Projet-3/Configuration.md) · [Rapport](Projet-3/Rapport_Projet3_Jihane-FATHI.pdf) · [Présentation](Projet-3/Presentation_Projet3_VMware.pptx)

---

### Projets 2 et 7 : Infrastructure as Code et catalogue libre-service

**Réalisé par :** Fatou Faty et Nina-Merveille TCHAMBA-NGUETGNIA.

**Présentation.** Le Projet 7 décrit l'infrastructure dans des fichiers YAML. Le Projet 2 met ce modèle à la disposition des utilisateurs dans un catalogue, pour l'organisation ESTIAM-Paris.

| Membre | Sa partie |
|---|---|
| **Fatou Faty** | Prérequis et comptes, préparation du lab, organisation, LDAP et rôles, bibliothèque d'images, projet et namespace, messagerie, politiques d'approbation et Day 2 |
| **Nina-Merveille TCHAMBA-NGUETGNIA** | Présentation et conception, blueprint YAML, paramétrage, cloud-init, catalogue et demandes, versions et plan de tests, dépannage, sécurité et conclusion |

**Réussites de Fatou Faty.** Un socle configuré et gouverné : organisation avec quotas, droits attribués par groupes et actions sensibles soumises à approbation.

**Réussites de Nina-Merveille.** Un blueprint paramétrable (trois tailles de VM, accès SSH par Load Balancer), publié au catalogue et commandé par un utilisateur.

**Reste à faire.** La colonne des résultats obtenus du plan de tests et la description de la version 1.1 du blueprint sont à compléter.

<p align="center">
  <img width="700" alt="Architecture des Projets 2 et 7" src="https://github.com/user-attachments/assets/6e984203-e923-49c0-b611-cba1c776db57" />
</p>

**Document :** [Dossier des Projets 2 et 7](Projet-2-7/Projet-2-7.md)

---

### Projet 9 : Supervision et optimisation

**Réalisé par :** Arouna BA. **Labs :** HOL-2704-04 et HOL-2711-03.

**Présentation.** Superviser les ressources d'un Cloud privé VCF 9.1 et proposer des actions d'optimisation.

**Sa partie.**

- Suivi CPU, mémoire, stockage et réseau avec VCF Operations et esxtop.
- Tests de charge avec stress-ng, fio et VMmark 4.1.
- Contrôle de la santé de la plateforme et analyse des VM surdimensionnées.
- Recommandations d'optimisation des ressources et des coûts.

**Réussites.**

| Indicateur | Résultat |
|---|---|
| Utilisation CPU du cluster | 14,38 % |
| Utilisation mémoire | 57,87 %, sans contention |
| Latence disque du cluster | 2,27 ms |
| Paquets perdus | 0 % |
| VMmark 4.1 (1 tile) | 6 phases PASS |
| Capacité restante | 32 %, limitée par la mémoire |

<p align="center">
  <img width="700" alt="esxtop pendant le test CPU" src="Projet-9_Supervision_Optimisation/captures/lab1-vcf-operations-esxtop-vmmark/24_esxtop_perf01a_pendant_stress.jpg" />
</p>

**Documents :** [Résumé](Projet-9_Supervision_Optimisation/Projet-9.md) · [Rapport complet](Projet-9_Supervision_Optimisation/docs/Projet9_Supervision_Cloud_prive_Arouna_BA.pdf) · [Valeurs relevées](Projet-9_Supervision_Optimisation/mesures/valeurs-relevees.md) · [Commandes esxtop](Projet-9_Supervision_Optimisation/mesures/commandes-esxtop.md)

---

## Bilan global

| Projet | Sujet | Auteur(s) | État |
|---|---|---|---|
| 1 | Cloud privé | Elodie IPARRAGUIRRE | Réalisé dans le lab, installation décrite uniquement |
| 2 | Catalogue libre-service | Fatou Faty, Nina-Merveille | Réalisé, résultats de tests à renseigner |
| 3 | Automatisation des VM | Jihane FATHI | Partiel : Linux réussi, cloud-init et Sysprep non validés |
| 4 | Réseau NSX | LO Pape, Fatou Faty | Documenté, recette à compléter, micro-segmentation limitée |
| 7 | Infrastructure as Code | Fatou Faty, Nina-Merveille | Réalisé, résultats de tests à renseigner |
| 9 | Supervision | Arouna BA | Réalisé avec mesures relevées |
| 10 | Sécurité et gouvernance | Arouna BA | Réalisé |

---

## Avantages de nos réalisations

| Avantage | Apport pour une entreprise | Projets |
|---|---|---|
| Rapidité | Des ressources obtenues en libre-service plutôt que par demandes manuelles | 1, 2, 3 |
| Standardisation | Des images, des classes de VM et des modèles communs | 1, 3, 7 |
| Reproductibilité | Une infrastructure décrite par des fichiers et des commandes | 4, 7 |
| Maîtrise des ressources | Des quotas et des limites par organisation et par namespace | 1, 2, 10 |
| Sécurité | Des rôles, une isolation et un filtrage des flux | 4, 10 |
| Gouvernance | Des approbations, des baux et des actions encadrées | 2, 10 |
| Visibilité | Des mesures pour anticiper la capacité et corriger les excès | 9 |
| Transmission | Des procédures documentées que d'autres équipes peuvent reprendre | Tous |

---

## Compétences mobilisées

| Domaine | Outils et technologies |
|---|---|
| Plateforme | VCF 9, vCenter, ESXi, vSAN, Supervisor |
| Automatisation | VCF Automation, blueprints, YAML, cloud-init |
| Réseau | NSX, VPC, Transit Gateway, Tier-0, BGP |
| Sécurité | LDAP, RBAC, pare-feu distribué vDefend |
| Supervision | VCF Operations, esxtop, stress-ng, fio, VMmark |
| Ligne de commande | Bash, curl, jq, PowerCLI, SSH |

---

## Difficultés et limites

- **Sessions de laboratoire limitées dans le temps.** Il a fallu préparer l'environnement par scripts et relever les preuves au fil de l'eau.
- **Licences.** Les politiques de sécurité VPC n'ont pas pu être créées dans le lab du Projet 4.
- **Images disponibles.** L'absence d'image Windows a empêché les tests avec Sysprep.
- **Personnalisation.** cloud-init déclaré dans un blueprint n'a pas produit le résultat attendu dans le Projet 3.
- **Périmètre.** La haute disponibilité multi-site, la sauvegarde et la facturation n'ont pas été mises en oeuvre.

---

## Sécurité

Les mots de passe présents dans certains documents sont ceux des laboratoires de formation. Ils ne doivent jamais être réutilisés. En production, il faut utiliser un coffre de secrets, des connexions chiffrées, des comptes nominatifs et le principe du moindre privilège.

---

## Perspectives

- Intégrer les travaux dans une seule plateforme, du réseau jusqu'à la supervision.
- Finaliser cloud-init et ajouter une image Windows préparée avec Sysprep.
- Activer la micro-segmentation VPC avec une licence adaptée.
- Versionner les blueprints et les scripts avec Git et un pipeline de tests.
- Ajouter la sauvegarde, la reprise après sinistre et la refacturation.

---

## Organisation du dépôt

```
Projet_VCF_ESTIAM_2026/
├── README.md
├── Projet-1/                             # Cloud privé
├── Projet-2-7/                           # Catalogue et Infrastructure as Code
├── Projet-3/                             # Automatisation des VM
├── Projet-4/                             # Réseau NSX
├── Projet-9_Supervision_Optimisation/    # Supervision
└── Projet-10_Security_Governance/        # Sécurité et gouvernance
```

---

## Conclusion générale

Nos projets couvrent les grandes étapes de la vie d'un Cloud privé : le construire, le relier au réseau, le protéger, l'automatiser, l'ouvrir aux utilisateurs et le surveiller.

Plusieurs résultats sont démontrés : une VM livrée en libre-service, des déploiements décrits en YAML, un catalogue de services, un pare-feu distribué et des mesures de performance. D'autres points restent ouverts, comme cloud-init, Sysprep et la micro-segmentation VPC. Les identifier clairement fait partie du travail d'un ingénieur.

Ce projet nous a permis de développer des compétences techniques, mais aussi une méthode : concevoir, mettre en oeuvre, vérifier, documenter et partager.

---

## Remerciements

Nous remercions le **Professeur Menerique MEZUI**, encadreur de l'ensemble de nos projets, ainsi qu'ESTIAM Paris.