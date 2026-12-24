# ESTIAM-Paris : catalogue de VM en libre-service avec VCF Automation 9.1

| Information | Détail |
|---|---|
| **Titre** | Laboratoire VMware Cloud Foundation (VCF) 9.1 |
| **Auteur** | Nina Merveille & Fatou Faty |
| **Date de publication** | 16 décembre 2026 |
| **Dernière mise à jour** | 22 décembre 2026 |
| **Version** | 1.1.0 |
| **Statut** | deuxième publication |
| **Type de document** | Laboratoire technique |
| **Environnement** | VMware Cloud Foundation (VCF) |
| **Licence** | MIT |

---

## Table des matières

- [Répartition des travaux](#répartition-des-travaux)
- [Présentation du projet](#présentation-du-projet)
- [Couverture des exigences](#couverture-des-exigences)
- [Conception](#conception)
- [Avantages de la solution](#avantages-de-la-solution)
- [Prérequis et comptes](#prérequis-et-comptes)
- [1. Préparation du laboratoire](#1-préparation-du-laboratoire)
- [2. Organisation (portail Provider)](#2-organisation-portail-provider)
- [3. LDAP, groupes et utilisateurs](#3-ldap-groupes-et-utilisateurs)
- [4. Bibliothèques, projet et namespace](#4-bibliothèques-projet-et-namespace)
- [5. Messagerie et gouvernance](#5-messagerie-et-gouvernance)
- [6. Blueprint YAML](#6-blueprint-yaml)
- [7. Catalogue et demandes](#7-catalogue-et-demandes)
- [8. Versions et tests](#8-versions-et-tests)
- [Dépannage](#dépannage)
- [Sécurité et limites](#sécurité-et-limites)
- [Nettoyage du laboratoire](#nettoyage-du-laboratoire)
- [Perspectives d'évolution](#perspectives-dévolution)
- [Glossaire](#glossaire)
- [Conclusion](#conclusion)

---

## Répartition des travaux

Le projet a été réalisé par **Fatou Faty** et **Nina-Merveille TCHAMBA-NGUETGNIA**.

### Parties réalisées par Fatou Faty

Fatou Faty a pris en charge la préparation et la configuration de l'environnement.

| Partie | Travail réalisé |
|---|---|
| Prérequis et comptes | Identification des accès, des fichiers nécessaires et des comptes utilisés |
| 1. Préparation du laboratoire | Initialisation de l'environnement avec le script `prepare-lab.py` |
| 2. Organisation (portail Provider) | Création de `estiam-paris`, quota de région, classes de VM, stockage, réseau et premier utilisateur |
| 3. LDAP, groupes et utilisateurs | Raccordement à l'annuaire, synchronisation, import des groupes et des utilisateurs, attribution des rôles |
| 4. Bibliothèques, projet et namespace | Bibliothèque `lib-par-org`, import de l'image, projet `par-catalogue`, Namespace Class `par-tiny` et namespace |
| 5. Messagerie et gouvernance | Serveur mail, politique d'approbation et politique Day-2 |

### Parties réalisées par Nina-Merveille TCHAMBA-NGUETGNIA

Nina-Merveille TCHAMBA-NGUETGNIA a pris en charge tous les autres sujets : le cadrage, le modèle YAML, le catalogue, les tests et la documentation complémentaire.

| Partie | Travail réalisé |
|---|---|
| Présentation du projet | Contexte, description des deux projets, objectifs et périmètre |
| Couverture des exigences | Correspondance entre les exigences des Projets 2 et 7 et les sections |
| Conception | Architecture, hiérarchie des objets, cycle d'une demande, choix, rôles et dimensionnement |
| Avantages de la solution | Présentation des bénéfices du catalogue et de l'Infrastructure as Code |
| 6. Blueprint YAML | Définition des ressources, paramétrage, reproductibilité et cloud-init |
| 7. Catalogue et demandes | Publication, commande, approbation et gestion des demandes |
| 8. Versions et tests | Gestion des versions, commandes de vérification et plan de tests |
| Dépannage, sécurité et nettoyage | Problèmes possibles, limites et libération des ressources |
| Perspectives, glossaire et conclusion | Évolutions, définitions et bilan |

### Lien entre les deux contributions

La configuration réalisée dans les sections 1 à 5 constitue le socle technique (organisation, accès, image, namespace et politiques). Le blueprint, le catalogue et les tests des sections 6 à 8 s'appuient sur ce socle.

---

## Présentation du projet

### Contexte

Dans une organisation, la création manuelle d'une machine virtuelle passe souvent par une demande à l'équipe d'infrastructure, puis par plusieurs opérations répétitives : choix de l'image, dimensionnement, stockage, réseau et droits d'accès. Ce fonctionnement prend du temps et produit des configurations différentes d'une demande à l'autre.

Ce laboratoire met en place, pour l'organisation **ESTIAM-Paris**, un catalogue en libre-service avec **VCF Automation 9.1**. Un utilisateur autorisé choisit une offre dans le catalogue, sélectionne une taille, puis obtient une machine Linux accessible en SSH. L'administrateur garde la maîtrise des ressources, des rôles et des actions sensibles.

### Les deux projets réalisés

Ce document réunit deux projets complémentaires dans un même laboratoire.

| Projet | Intitulé | But |
|---|---|---|
| Projet 2 | Création d'un catalogue de services Cloud en libre-service | Permettre aux utilisateurs de commander leurs propres ressources informatiques |
| Projet 7 | Infrastructure as Code et automatisation avec YAML | Développer une infrastructure reproductible à partir de fichiers déclaratifs |

Le Projet 7 fournit le modèle (le blueprint YAML) et le Projet 2 le met à la disposition des utilisateurs (le catalogue).

### Objectifs

- Créer une organisation avec un quota de ressources défini.
- Connecter un annuaire LDAP et attribuer les rôles à partir des groupes.
- Préparer une bibliothèque d'images, un projet et un namespace.
- Décrire le déploiement d'une VM Linux dans un blueprint YAML paramétrable.
- Publier ce blueprint dans un catalogue avec gestion des versions.
- Encadrer les actions sensibles par une politique d'approbation.
- Personnaliser une VM avec cloud-init.

### Périmètre

| Inclus | Non inclus |
|---|---|
| Une organisation : `estiam-paris` | Architecture multi-région |
| Une région : `us-east-a`, zone `z-wld-a` | Haute disponibilité entre plusieurs sites |
| VM Linux Ubuntu avec accès SSH | VM Windows |
| Approbation et actions Day-2 | Facturation et refacturation |
| Annuaire LDAP du laboratoire | Fédération OIDC ou SAML |

---

## Couverture des exigences

### Projet 2 : catalogue de services en libre-service

| Exigence | Réalisation | Section |
|---|---|---|
| Création d'un catalogue de VM | Offre `par-linux-vm` avec trois tailles | 6 et 7 |
| Publication des modèles | Import du blueprint, version `1.0` publiée au catalogue | 7.1 |
| Gestion des demandes | Demande, suivi, approbation ou refus | 5, 7.2, 7.3 et 7.4 |
| Déploiement automatisé | Création de la VM et du Load Balancer sans intervention manuelle | 6 et 7.2 |

### Projet 7 : Infrastructure as Code avec YAML

| Exigence | Réalisation | Section |
|---|---|---|
| Écriture de modèles YAML | Fichier `linux-vm.yaml` | 6.2 |
| Définition des ressources | Namespace, `VirtualMachine`, `VirtualMachineService` | 6.1 et 6.2 |
| Paramétrage des déploiements | Entrées `namespace` et `vmClass` | 6.2 et 6.3 |
| Gestion des versions et tests | Versions `1.0` et `1.1`, plan de tests | 8 |

La personnalisation avec cloud-init (section 6.4) est un complément.

---

## Conception

### Architecture

<img width="1344" height="756" alt="Architecture du laboratoire" src="https://github.com/user-attachments/assets/6e984203-e923-49c0-b611-cba1c776db57" />

### Hiérarchie des objets

```mermaid
flowchart TD
    P[Provider] --> O[Organisation estiam-paris]
    O --> Q[Quota de région us-east-a]
    O --> I[Annuaire LDAP]
    O --> L[Bibliothèque lib-par-org]
    O --> PR[Projet par-catalogue]
    PR --> NS[Namespace ns-par-catalogue]
    NC[Namespace Class par-tiny] --> NS
    L --> NS
    PR --> POL[Politiques : approbation et Day-2]
    PR --> BP[Blueprint par-linux-vm]
    BP --> CAT[Catalogue]
    CAT --> VM[VM Linux]
    NS --> VM
    VM --> LB[Load Balancer SSH]
```

### Cycle d'une demande

```mermaid
sequenceDiagram
    actor U as medtech.user01
    participant C as Catalogue
    participant A as VCF Automation
    participant S as Supervisor
    actor M as medtech.project
    U->>C: Demande par-linux-vm (namespace, taille)
    C->>A: Lance le blueprint
    A->>S: Crée la VM et le Load Balancer
    S-->>A: Adresse IP du Load Balancer
    A-->>U: Commande SSH
    U->>A: Demande VM Power Off
    A->>M: Demande d'approbation
    M-->>A: Rejet avec motif
    A-->>U: Action refusée, VM allumée
```

### Choix de conception

| Choix | Justification |
|---|---|
| Organisation dédiée `estiam-paris` | Isoler les utilisateurs, les ressources et les politiques |
| Rôles attribués à des groupes LDAP | Éviter la gestion individuelle des droits |
| Namespace Class `par-tiny` | Appliquer les mêmes limites et les mêmes classes à chaque namespace créé avec elle |
| Liste fermée (`enum`) pour le namespace et la taille | Empêcher la saisie de valeurs non prévues |
| Suffixe `${env.shortDeploymentId}` dans les noms | Éviter les conflits entre deux déploiements |
| Load Balancer sur le port 22 | Publier l'accès SSH sans dépendre de l'adresse interne de la VM |
| Approbation sur l'extinction et la suppression | Protéger les machines contre une interruption non voulue |

### Répartition des rôles

| Acteur | Rôle | Responsabilité |
|---|---|---|
| `provider.admin` | Administrateur Provider | Créer l'organisation et allouer les ressources |
| `estiam` | Organization Administrator | Configurer LDAP, projet, namespace, politiques et catalogue |
| `medtech.project` | Project Administrator | Approuver ou refuser les actions sensibles |
| `medtech.user01` | Utilisateur du projet | Commander et utiliser les VM |

### Dimensionnement

| Niveau | CPU | Mémoire | Stockage |
|---|---|---|---|
| Organisation (quota) | 30 GHz | 50 GB | 250 GB |
| Namespace (`par-tiny`) | 5 GHz | 10 GB | 200 GB |

Tailles proposées à l'utilisateur, selon les valeurs par défaut des classes vSphere (à confirmer dans le lab) :

| Classe | vCPU | Mémoire |
|---|---|---|
| `best-effort-xsmall` | 2 | 2 GB |
| `best-effort-small` | 2 | 4 GB |
| `best-effort-medium` | 2 | 8 GB |

---

## Avantages de la solution

| Avantage | Description |
|---|---|
| Rapidité | L'utilisateur obtient une VM depuis le catalogue, sans intervention manuelle pour chaque demande |
| Standardisation | Les VM du catalogue partent de la même image et du même modèle |
| Maîtrise des ressources | Les quotas et les limites empêchent une consommation sans contrôle |
| Gouvernance | Les actions sensibles exigent une approbation |
| Gestion des accès | Les droits suivent l'appartenance aux groupes LDAP |
| Traçabilité | Les demandes, les approbations et les déploiements sont visibles dans la plateforme |
| Évolutivité | Le versionnement permet de faire évoluer l'offre sans repartir de zéro |
| Reproductibilité | Le YAML décrit l'infrastructure et peut être relu, comparé et réutilisé |

---

## Prérequis et comptes

### Prérequis

- Accès à la console du laboratoire `hol-2711-21`.
- Navigateur Firefox du lab avec les favoris **Region A**.
- Fichiers de l'image présents dans `Desktop/ubuntu-24-02-base`.
- Notions de base sur la virtualisation, Linux, SSH et YAML.

### Comptes

| Compte | Type |
|---|---|
| `provider.admin` | Provider |
| `estiam` | Locale |
| `medtech.project` | LDAP |
| `medtech.user01` | LDAP |

Mot de passe du lab : `VMware123!VMware123!`

> Ce mot de passe est réservé à l'environnement de laboratoire. Il ne doit jamais être réutilisé sur un système réel.

---

## 1. Préparation du laboratoire

Cette étape initialise l'environnement avec le script fourni par le lab.

Ouvrir le **Terminal** de la console du lab :

```bash
cd ~/Documents/files/hol-2711-21
python3 prepare-lab.py hol-2711-21-m1.json
```

<img width="1595" height="332" alt="image" src="https://github.com/user-attachments/assets/810cf059-2984-4f19-9dbb-7fcfe20e98c1" />
<img width="1232" height="597" alt="image" src="https://github.com/user-attachments/assets/ffb81042-f635-411e-b45b-da0a4771020f" />

**Vérification :** le script se termine sans message d'erreur.

---

## 2. Organisation (portail Provider)

L'organisation est l'espace isolé qui contient les utilisateurs, les projets et les ressources d'ESTIAM-Paris. Le Provider définit la capacité qu'elle peut consommer.

1. **Firefox** > favoris **Region A** > **VCF Automation - Provider**, connexion `provider.admin`.

<img width="1447" height="606" alt="image" src="https://github.com/user-attachments/assets/8ba46f42-5ce5-4785-b7e9-bf936e1697cd" />

2. **Organizations > CREATE ORGANIZATION** : Name `estiam-paris`, Display Name `ESTIAM-Paris`, puis **CREATE AND CONTINUE**.
3. **Assign a Region Quota** : région `us-east-a`, activer *Share a portion of the capacity*, **ADD CAPACITY** :

| Paramètre | Valeur |
|---|---|
| Zone | `z-wld-a` |
| CPU Limit / Memory Limit | 30 GHz / 50 GB |
| CPU / Memory Reservation | 1 GHz / 1 GB |

**SAVE**, puis **ASSIGN AND CONTINUE**.

4. **VM Classes** : *Select all available VM Classes*.
5. **Storage Classes** : `vSAN Default Storage Policy`, limite `250` GB.
6. **Infrastructure Policies** : **Select All**, puis **ASSIGN AND CONTINUE**.
7. **Networking** : `distributed-vlan-connection-wld-a`, puis **ASSIGN AND CONTINUE**.
8. **First User** : `estiam`, rôle `Organization Administrator`, puis **ADD USER AND FINISH**.

<img width="1250" height="497" alt="image" src="https://github.com/user-attachments/assets/011b8dd2-0cc4-4bec-8046-7297242c748d" />

9. **SIGN OUT**.

**Vérification :** l'organisation `estiam-paris` apparaît dans la liste des organisations.

---

## 3. LDAP, groupes et utilisateurs

Le raccordement à l'annuaire permet de réutiliser les comptes existants et d'attribuer les droits par groupe.

1. Ouvrir le portail d'organisation, **Change Organization** > `estiam-paris`, connexion avec `estiam`.

<img width="1107" height="562" alt="image" src="https://github.com/user-attachments/assets/9b68b28a-a3c1-4532-9453-f8717bec2f9a" />
<img width="827" height="497" alt="image" src="https://github.com/user-attachments/assets/7d67a43d-b8f7-4117-8136-1572889216fb" />
<img width="1427" height="532" alt="image" src="https://github.com/user-attachments/assets/f39b52d9-2e49-49cd-83b5-59e5c79678e3" />

2. **Administer > Identity Providers > Custom LDAP service** :

| Paramètre | Valeur |
|---|---|
| Server / Port | `auth.vcf.lab` / `30389` |
| Base DN | `dc=vcf,dc=lab` |
| Connector Type / SSL | `Open LDAP` / désactivé |
| Authentication Method | `Simple` |
| User Name | `cn=ldap.service,ou=users,dc=vcf,dc=lab` |
| Password | `VMware123!VMware123!` |
| User Attributes | Object class `person`, Unique Identifier `uid`, User name `cn` |
| Group Attributes | Object class `groupOfNames`, Unique identifier `uid`, Name `cn`, Membership `member`, Group membership identifier `dn` |

<img width="1422" height="507" alt="image" src="https://github.com/user-attachments/assets/b4015820-a293-449c-acf4-3466dc52ba8c" />

**SAVE**, puis **SYNC** et attendre la fin.

<img width="1401" height="472" alt="image" src="https://github.com/user-attachments/assets/3b6d6f62-708e-49e2-8b6a-a948fdc46671" />

3. **Administer > Access Control > Groups > IMPORT GROUPS** :

| Groupe | Rôle |
|---|---|
| `MedTech-Admins` | Organization Administrator |
| `MedTech-catalog-users`, `MedTech-developers`, `MedTech-org-members`, `MedTech-support-users`, `MedTech-users` | Organization User |

<img width="1406" height="455" alt="image" src="https://github.com/user-attachments/assets/36cc7c43-e945-4925-b397-4dffb294c7d5" />

4. **Users > IMPORT USERS**, cocher **Inherit roles from group**, importer les utilisateurs.

<img width="1426" height="455" alt="image" src="https://github.com/user-attachments/assets/62a740c0-30a8-435b-bf95-b08dfa71a841" />

**Vérification :** les groupes et les utilisateurs importés sont listés avec leur rôle.

---

## 4. Bibliothèques, projet et namespace

Cette section prépare les éléments nécessaires au déploiement : l'image, le projet qui regroupe les membres et le namespace qui reçoit les VM.

Rester connecté avec `estiam`.

### 4.1 Bibliothèque d'organisation (images sources)

1. **Build & Deploy > Content Libraries > NEW** : Name `lib-par-org`, Type `Organization Content Library`, désactiver *Assign to all current and future namespaces*.
2. Region `us-east-a`, Storage Class `vSAN Default Storage Policy`, **CONFIRM**.

<img width="1422" height="490" alt="image" src="https://github.com/user-attachments/assets/f5123e74-49cb-45e9-82fa-c62ad0ad61de" />
<img width="1395" height="502" alt="image" src="https://github.com/user-attachments/assets/33432674-3ef0-4c57-a3f2-8418d79fde86" />

3. `lib-par-org` > **VM Images > UPLOAD**, ouvrir `Desktop/ubuntu-24-02-base`, sélectionner les **3 fichiers ensemble**, **SUBMIT**. Attendre l'état *Ready* sans quitter la page.

<img width="1107" height="392" alt="image" src="https://github.com/user-attachments/assets/bf9de541-3072-44b0-af06-a7321de08ea1" />
<img width="1555" height="411" alt="image" src="https://github.com/user-attachments/assets/8d48de78-03b5-489c-8dc0-b5c1da1554dd" />
<img width="1452" height="460" alt="image" src="https://github.com/user-attachments/assets/1a4b52c5-7195-445d-b3c5-5eda19ab256a" />
<img width="1297" height="440" alt="image" src="https://github.com/user-attachments/assets/768a4235-1c70-476c-ae7c-4edcba14d878" />
<img width="1592" height="322" alt="image" src="https://github.com/user-attachments/assets/99f460c7-163c-4b90-824e-23de8dde1e82" />
<img width="1411" height="497" alt="image" src="https://github.com/user-attachments/assets/93d098ba-539f-4eaa-84f0-fc35bd2cf3d2" />

> Relever le **nom exact de l'image**. Le YAML de la section 6 attend `ubuntu-24-04-gold-ovf` : adapter `imageName` si le nom diffère.

### 4.2 Projet et rôles

1. **Manage & Govern > Projects > NEW PROJECT** : `par-catalogue`.

<img width="1347" height="587" alt="image" src="https://github.com/user-attachments/assets/f30fb670-9811-4d52-893e-2318a2a752df" />

2. Onglet **Users** :

| Membre | Rôle |
|---|---|
| Groupe `MedTech-users` | Project User |
| Groupe `MedTech-developers` | Project Advanced User |
| Utilisateur `medtech.project` | Project Administrator |

<img width="1797" height="662" alt="image" src="https://github.com/user-attachments/assets/1934ba31-392a-44e4-9bd2-702af0b8ceea" />
<img width="1706" height="651" alt="image" src="https://github.com/user-attachments/assets/ac565780-f536-48b9-bd7c-7e111eb3e40e" />

### 4.3 Namespace Class et Namespace

La Namespace Class est un gabarit : elle fixe les limites, les classes de VM, le stockage et la bibliothèque du namespace.

1. **Build & Deploy > Namespaces > Namespace Classes > NEW** :

| Paramètre | Valeur |
|---|---|
| Name | `par-tiny` |
| Limits | CPU 5 GHz, Memory 10 GB |
| VM Classes | `best-effort-xsmall`, `best-effort-small`, `best-effort-medium` |
| Storage Class | `vsan-default-storage-policy`, limite 200 GB |
| Content Library | `lib-par-org` |

2. **Namespaces > NEW NAMESPACE** : Project `par-catalogue`, Class `par-tiny`, Name `ns-par-catalogue`, Region `us-east-a`, Zone `z-wld-a`, Network `default-us-east-a`.
3. **Noter le nom complet avec son suffixe** (`ns-par-catalogue-xxxxx`).

<img width="1740" height="652" alt="image" src="https://github.com/user-attachments/assets/dcdd9976-a4fe-489b-b3c9-c12d8f8f74cf" />

---

## 5. Messagerie et gouvernance

La messagerie permet d'envoyer les notifications. Les politiques définissent ce que les utilisateurs peuvent faire après le déploiement.

### 5.1 Serveur mail

**Overview > Configure Email Server > CONFIGURE** :

| Paramètre | Valeur |
|---|---|
| Name | `HOL Mail Server` |
| Server name | `mail.site-a.vcf.lab` |
| Sender name | `MedTech Admin` |
| Sender address | `medtech.admin@vcf.lab` |
| Authentication | **Required** |
| Username / Password | `medtech.admin` / `VMware123!VMware123!` |
| Connection security | `None` |

**TEST CONNECTION**, vérifier le message dans **Mailpit** (favoris Region A), puis **CREATE**.

<img width="1447" height="686" alt="image" src="https://github.com/user-attachments/assets/65624e0f-d82d-4a17-94c8-19d0f19f257b" />

### 5.2 Politique d'approbation

**Manage & Govern > Policies > NEW POLICY > Approval Policy** :

- Name `par-pol-approbation`, Scope projet `par-catalogue`
- Approver Type `Role based`, Approvers `Project Administrators`, Mode `Any`
- Actions : `Deployment.Delete`, `Deployment.PowerOff`, `CCI.Supervisor.Resource.VirtualMachine.PowerOff`

<img width="1612" height="661" alt="image" src="https://github.com/user-attachments/assets/226e9583-ac6a-4238-977f-ea48b8304fd9" />

### 5.3 Politique Day-2

Les actions Day-2 sont les opérations réalisées après le déploiement, par exemple allumer ou éteindre une VM.

**NEW POLICY > Day 2 Action Policy** :

- Name `par-pol-day2-projet`, Scope `par-catalogue`, Role `Member`
- Actions : `CCI.Supervisor.Resource.*`, `Deployment.PowerOff`, `Deployment.PowerOn`

<img width="1431" height="682" alt="image" src="https://github.com/user-attachments/assets/07a2e8c4-1a3b-484d-aa68-a14441750146" />
<img width="1912" height="527" alt="image" src="https://github.com/user-attachments/assets/3b89dca4-8dfe-4f4f-a340-534ff32e5fb2" />

**SIGN OUT**.

---

## 6. Blueprint YAML

Le blueprint décrit l'infrastructure sous forme de code : les choix proposés à l'utilisateur, les ressources à créer et les informations affichées à la fin.

Base : le blueprint **Simple VM Service VM** du rapport. Seule adaptation de structure : deux entrées (`namespace`, `vmClass`) avec `enum`, syntaxe également présente dans le rapport. Remplacer `SUFFIXE` par celui relevé en 4.3.

### 6.1 Ressources

<img width="1912" height="677" alt="image" src="https://github.com/user-attachments/assets/709976b7-77e5-42ea-b289-5c171aa313ef" />
<img width="1912" height="457" alt="image" src="https://github.com/user-attachments/assets/2313c711-048c-405a-aadd-845abd8e385c" />
<img width="1722" height="421" alt="image" src="https://github.com/user-attachments/assets/8792016e-1f3f-4f21-8e7a-cb375c943522" />

| Ressource | Rôle |
|---|---|
| `CCI.Supervisor.Namespace` | Namespace existant |
| `VirtualMachine` | VM : classe (CPU/RAM), image, classe de stockage |
| `VirtualMachineService` | Load Balancer SSH |

### 6.2 `blueprints/linux-vm.yaml`

```yaml
formatVersion: 2
name: Simple VM Service VM
description: Deploy a single Linux VM via VM Service, with SSH published on a load balancer
inputs:
  namespace:
    type: string
    enum:
      - ns-par-catalogue-SUFFIXE
  vmClass:
    type: string
    default: best-effort-small
    enum:
      - best-effort-xsmall
      - best-effort-small
      - best-effort-medium
outputs:
  sshCommand:
    value: ssh holuser@${resource.LoadBalancer.object.status.loadBalancer.ingress[0].ip}
  loadBalancerIp:
    value: ${resource.LoadBalancer.object.status.loadBalancer.ingress[0].ip}
  __deploymentOverview:
    value: |-
      ## Linux VM with SSH published on a load balancer
      A VM Service virtual machine was created in the supervisor namespace and
      published through a load balancer on port 22.
      **Connect:**
      ```
      ssh holuser@${resource.LoadBalancer.object.status.loadBalancer.ingress[0].ip}
      ```
      * VM: `virtual-machine-1-${env.shortDeploymentId}`
      * Load balancer: `vm-lb-hol-simple-vm-${env.shortDeploymentId}`
      * Image: `ubuntu-24-04-gold-ovf`
      * Login: `holuser` / the HOL standard password (baked into the image)
resources:
  CCI_Supervisor_Namespace_1:
    type: CCI.Supervisor.Namespace
    properties:
      name: ${input.namespace}
      existing: true
  Virtual_Machine_1:
    type: CCI.Supervisor.Resource
    properties:
      context: ${resource.CCI_Supervisor_Namespace_1.id}
      manifest:
        apiVersion: vmoperator.vmware.com/v1alpha3
        kind: VirtualMachine
        metadata:
          name: virtual-machine-1-${env.shortDeploymentId}
          labels:
            vm-selector: hol-simple-vm
            vm-lb: vm-lb-hol-simple-vm-${env.shortDeploymentId}
        spec:
          className: ${input.vmClass}
          imageName: ubuntu-24-04-gold-ovf
          powerState: PoweredOn
          storageClass: vsan-default-storage-policy
      wait:
        conditions:
          - type: VirtualMachineCreated
            status: 'True'
  LoadBalancer:
    type: CCI.Supervisor.Resource
    properties:
      context: ${resource.CCI_Supervisor_Namespace_1.id}
      manifest:
        apiVersion: vmoperator.vmware.com/v1alpha3
        kind: VirtualMachineService
        metadata:
          name: vm-lb-hol-simple-vm-${env.shortDeploymentId}
        spec:
          selector:
            vm-lb: vm-lb-hol-simple-vm-${env.shortDeploymentId}
          type: LoadBalancer
          ports:
            - name: ssh
              protocol: TCP
              port: 22
              targetPort: 22
```

#### Explication des principaux éléments

| Élément | Fonction |
|---|---|
| `inputs` | Choix affichés dans le formulaire de demande |
| `outputs` | Commande SSH et adresse IP affichées après le déploiement |
| `existing: true` | Réutilise le namespace au lieu d'en créer un |
| `context` | Place la ressource dans le namespace choisi |
| `className` | Détermine le CPU et la mémoire |
| `wait` | Attend la création de la VM |
| `labels` et `selector` | Relient le Load Balancer à la bonne VM |

<img width="1765" height="662" alt="image" src="https://github.com/user-attachments/assets/59e32754-6453-40ab-8305-3ff763aec5d2" />
<img width="1891" height="615" alt="image" src="https://github.com/user-attachments/assets/ea79e280-fd75-4088-8d37-d470349ba399" />
<img width="1741" height="652" alt="image" src="https://github.com/user-attachments/assets/91b65ba8-6392-44ee-a6c9-8fdc0656684a" />
<img width="1912" height="651" alt="image" src="https://github.com/user-attachments/assets/f9289162-3a0e-48ee-b136-d8f09453f2e5" />

### 6.3 Paramétrage et reproductibilité

Un même fichier produit différents déploiements selon les valeurs choisies, sans être modifié.

| Paramètre | Type | Valeur par défaut | Valeurs autorisées |
|---|---|---|---|
| `namespace` | `string` | Aucune | `ns-par-catalogue-SUFFIXE` |
| `vmClass` | `string` | `best-effort-small` | `best-effort-xsmall`, `best-effort-small`, `best-effort-medium` |

Le fichier est déclaratif : il décrit le résultat attendu et la plateforme se charge de créer les ressources. La reproductibilité repose sur trois points :

- la même image et la même structure de ressources à chaque demande ;
- un suffixe propre à chaque déploiement pour éviter les conflits de noms ;
- une version identifiée du blueprint.

Certaines valeurs restent propres à l'environnement (suffixe du namespace, nom de l'image, classe de stockage) et doivent être adaptées pour réutiliser le fichier ailleurs.

### 6.4 cloud-init (par l'interface)

cloud-init configure la machine à son premier démarrage, par exemple en créant un utilisateur. Cette méthode crée une VM hors blueprint.

1. **Build & Deploy > Services > Virtual Machine > + CREATE VM**, **Deploy from OVF**.
2. Image `ubuntu-24-04-gold-ovf`, classe `best-effort-small`, stockage `vsan-default-storage-policy`.
3. Onglet **CLOUD-INIT**, mode **Standard Input**, **CREATE NEW USER** : nom, mot de passe, *Default Sudo*.
4. **SSH Password Authentication** : **Enable**, puis **NEXT**.
5. Vérifier le YAML généré (`VirtualMachine` et `Bootstrap-Secret`), puis **DEPLOY VM**.

<img width="1711" height="667" alt="image" src="https://github.com/user-attachments/assets/42962b3f-36b2-44ca-bf9c-f618d34d8d33" />

---

## 7. Catalogue et demandes

Le catalogue est le point d'entrée des utilisateurs : ils commandent une offre validée sans manipuler le YAML.

### 7.1 Publier (`estiam`)

1. **Build & Deploy > Content Hub > Blueprint Design > NEW FROM > Import**.
2. Nom `par-linux-vm`, projet `par-catalogue`, sélectionner `linux-vm.yaml`, **IMPORT**.
3. **VERSION** `1.0`, cocher **Publish this version to the catalog**, **CREATE**.

<img width="1492" height="592" alt="image" src="https://github.com/user-attachments/assets/51837518-ff8f-40bd-8064-e512abaf1de2" />

### 7.2 Commander (`medtech.user01`)

1. **Catalog** > `par-linux-vm` > **REQUEST**, choisir le namespace et la taille, **SUBMIT**.
2. Attendre la fin du déploiement, relever la commande SSH dans **Overview**.

<img width="1277" height="687" alt="image" src="https://github.com/user-attachments/assets/760bc8b7-b1cf-4f6d-baf0-2a654c4d6a87" />
<img width="1902" height="542" alt="image" src="https://github.com/user-attachments/assets/44bd23e3-e159-447b-b1b3-e74800220607" />

### 7.3 Approbation d'une action

1. `medtech.user01` : ressource `Virtual_Machine_1` > **ACTIONS > VM Power Off > SUBMIT**.
2. `medtech.project` : notifications > **Approvals** > **Reject** avec un motif.
3. Vérifier que la VM reste allumée.

---

### 7.4 Gestion des demandes

Une demande suit les étapes ci-dessous.

| Étape | Acteur | Résultat |
|---|---|---|
| Demande depuis le catalogue | `medtech.user01` | Un déploiement est créé |
| Déploiement | VCF Automation | Statut en cours, puis réussi ou en échec |
| Suivi | `medtech.user01` | Consultation de l'état et de la commande SSH |
| Action sensible | `medtech.user01` | Une demande d'approbation est envoyée |
| Décision | `medtech.project` | Action approuvée ou refusée avec un motif |

---

## 8. Versions et tests

### 8.1 Gestion des versions

Pour une nouvelle version, modifier le blueprint, cliquer sur **VERSION** (`1.1`) et publier. Noter dans la description de la version ce qui a changé.

> La version du blueprint (`1.0`, `1.1`) est distincte de la version de ce document (`1.1.0`).

| Version du blueprint | Contenu | État |
|---|---|---|
| `1.0` | Première version : VM Linux, Load Balancer SSH, choix de la taille | Publiée à la section 7.1 |
| `1.1` | À compléter avec la modification apportée | À publier |

Conserver aussi `linux-vm.yaml` dans un dépôt Git permet de comparer les versions et de revenir en arrière.

### 8.2 Commandes de vérification

Après la connexion SSH à la VM :

```bash
hostname      # nom de la machine
nproc         # nombre de vCPU
free -h       # mémoire disponible
df -h /       # espace disque du système
```

### 8.3 Plan de tests

| N° | Test | Résultat attendu | Obtenu |
|---|---|---|---|
| T1 | Déploiement `best-effort-small` | Successful | |
| T2 | SSH avec `holuser` | Connexion réussie | |
| T3 | `nproc` et `free -h` | Conformes à la classe | |
| T4 | VM avec cloud-init | Connexion avec le compte créé | |
| T5 | Power Off refusé | VM allumée | |
| T6 | Version 1.1 publiée | Visible au catalogue | |
| T7 | Déploiement `best-effort-xsmall` avec le même fichier | Successful, taille conforme | |
| T8 | Deux demandes successives | Deux VM avec des noms différents | |
| T9 | Power Off approuvé | VM éteinte | |

---

## Dépannage

| Problème | Cause possible | Action |
|---|---|---|
| La synchronisation LDAP échoue | Serveur, port, Base DN ou mot de passe incorrect | Revoir le tableau de la section 3 |
| L'image n'est pas trouvée | `imageName` différent du nom dans la bibliothèque | Corriger le nom dans le YAML |
| Le namespace est introuvable | `SUFFIXE` non remplacé ou incorrect | Reprendre le nom complet relevé en 4.3 |
| Le déploiement échoue par manque de ressources | Limites du namespace atteintes | Choisir une classe plus petite ou supprimer une VM inutile |
| Pas d'adresse IP pour le Load Balancer | Service encore en cours de création ou réseau mal configuré | Patienter, puis vérifier le réseau du namespace |
| SSH refusé | VM en cours de démarrage ou mauvais identifiants | Attendre, puis vérifier le compte utilisé |
| Aucun e-mail reçu | Paramètres du serveur mail incorrects | Relancer **TEST CONNECTION** et consulter Mailpit |

---

## Sécurité et limites

Ce projet est un laboratoire pédagogique. Certaines configurations ne conviennent pas à la production.

| Dans le laboratoire | Recommandation en production |
|---|---|
| Mot de passe commun et écrit dans la documentation | Mots de passe uniques, conservés dans un coffre-fort de secrets |
| LDAP sans SSL | Activer LDAPS |
| SMTP sans chiffrement | Activer TLS |
| Authentification SSH par mot de passe | Utiliser des clés SSH |
| Identifiants intégrés à l'image | Créer les comptes au démarrage avec des secrets protégés |
| SSH publié sur un Load Balancer | Limiter les adresses sources autorisées |

Autres limites : un seul namespace proposé dans le formulaire, une seule image et une seule région.

---

## Nettoyage du laboratoire

Pour libérer les ressources à la fin des tests :

1. Supprimer les déploiements créés depuis le catalogue. La politique `par-pol-approbation` exige une approbation pour `Deployment.Delete`.
2. Supprimer la VM créée avec cloud-init (section 6.4).
3. Vérifier qu'aucune VM ni aucun Load Balancer inutile ne reste dans le namespace.

---

## Perspectives d'évolution

- Intégrer cloud-init directement dans le blueprint.
- Ajouter d'autres images (autres distributions Linux ou Windows).
- Proposer une offre multi-VM, par exemple un serveur web et une base de données.
- Ajouter une durée de vie (lease) pour supprimer automatiquement les VM oubliées.
- Versionner les blueprints dans un dépôt Git.

---

## Glossaire

| Terme | Définition |
|---|---|
| **VCF** | VMware Cloud Foundation, plateforme de cloud privé |
| **VCF Automation** | Composant de libre-service et d'automatisation |
| **Provider** | Administrateur qui fournit les ressources aux organisations |
| **Organisation** | Espace isolé avec ses utilisateurs, ses quotas et ses projets |
| **Projet** | Regroupement de membres et de ressources |
| **Namespace** | Espace du Supervisor où les charges de travail sont créées |
| **VM Class** | Définition du CPU et de la mémoire d'une VM |
| **Blueprint** | Modèle YAML décrivant un déploiement |
| **Day-2** | Opérations réalisées après le déploiement |
| **cloud-init** | Outil de configuration au premier démarrage |
| **LDAP** | Protocole d'accès à un annuaire d'utilisateurs |

---

## Conclusion

Ce laboratoire met en place une chaîne complète de libre-service : création de l'organisation, gestion des identités, préparation des ressources, description du déploiement en YAML, publication au catalogue et contrôle des actions sensibles. Les utilisateurs gagnent en autonomie, tandis que les administrateurs conservent la maîtrise des ressources et des droits.