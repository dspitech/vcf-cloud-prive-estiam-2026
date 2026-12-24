# Projet 4 : Conception et automatisation d'une infrastructure réseau avec NSX (version 100 % ligne de commande)

Conception d'un réseau virtuel sécurisé multi-applications basé sur VMware Cloud Foundation 9 et NSX VPC 

| Rubrique | Information |
|---|---|
| Établissement | ESTIAM-Paris |
| Intitulé du projet | Projet 4 : Infrastructure réseau NSX |
| Socle technique | VMware Cloud Foundation 9 (NSX VPC, vCenter, PowerCLI) |
| Référentiel | Manuel de laboratoire HOL-2704-02-VCF-L |
| Site | Site A (`site-a.vcf.lab`) |
| Mode de réalisation | Ligne de commande uniquement (API REST NSX, PowerCLI, SSH) |


## Informations sur le laboratoire

| Information | Détail |
|---|---|
| **Titre** | Laboratoire VMware Cloud Foundation (VCF) 9.1 |
| **Auteur** | LO Pape & Fatou Faty|
| **Date de publication** | 16 décembre 2026 |
| **Dernière mise à jour** | 22 décembre 2026 |
| **Version** | 1.1.0 |
| **Statut** | deuxième publication |
| **Type de document** | Laboratoire technique |
| **Environnement** | VMware Cloud Foundation (VCF) |
| **Licence** | MIT |

## Sommaire

- Partie 0 : Présentation du projet (contexte, objectifs, avantages, périmètre, livrables, prérequis, contraintes)
- Partie 1 : Cours complet sur le réseau dans VMware Cloud Foundation 9
- Partie 2 : Architecture de la solution
- Partie 3 : Mise en oeuvre pas à pas en ligne de commande
- Partie 4 : Recette, exploitation et qualité (critères d'acceptation, dépannage, sécurité, limites, évolutions)
- Annexes : glossaire, correspondance avec le manuel, fiche de recette

---

# Partie 0 : Présentation du projet

## 0.1 Contexte

Les entreprises hébergent aujourd'hui plusieurs applications sur une même infrastructure de virtualisation. Chaque application a ses propres besoins d'exposition (accessible depuis l'extérieur, accessible seulement par d'autres applications, ou strictement privée) et ses propres contraintes de sécurité. Les réseaux traditionnels, configurés équipement par équipement, répondent mal à ce besoin : ils sont longs à déployer, difficiles à reproduire et sources d'erreurs de configuration.

VMware Cloud Foundation 9 (VCF 9) répond à ce besoin avec des réseaux définis par logiciel (SDN) fournis par NSX, et avec une notion de **Virtual Private Cloud (VPC)** qui donne à chaque équipe un espace réseau isolé, consommable en libre-service. Le laboratoire HOL-2704-02-VCF-L de VMware illustre cette approche, essentiellement par l'interface graphique.

Ce projet, réalisé à ESTIAM-Paris, décrit les bases afin de comprendre ce qui se passe réellement derrière chaque écran et d'obtenir une procédure scriptable et reproductible.

## 0.2 Objectif général et objectifs spécifiques

**Objectif général.** Concevoir, déployer et valider un réseau virtuel sécurisé et multi-applications sur VMware Cloud Foundation 9 avec NSX VPC, en utilisant uniquement des commandes (API REST de NSX Manager, PowerCLI pour vCenter, SSH et `curl` pour les tests).

**Objectifs spécifiques.**

1. Mettre en place la connectivité Nord-Sud du domaine de gestion : cluster NSX Edge, passerelle Tier-0 en Actif/Passif, routage dynamique eBGP, blocs d'adresses IP et rattachement de la Transit Gateway (Module 1 du manuel).
2. Créer deux VPC isolés et les rattacher à un profil de connectivité : `Corp-VPC` pour la couche Web et `Shared SVC - VPC` pour les couches Application et Base de données (Module 2).
3. Créer trois sous-réseaux correspondant aux trois modes d'accès (Public, Private - Transit Gateway, Private - VPC) et y raccorder les machines virtuelles `web-01a`, `app-01a` et `db-01a`.
4. Valider par des tests de connectivité reproductibles que chaque mode d'accès produit l'exposition attendue.
5. Déployer deux applications statiques (HTML, CSS, JavaScript) sur le serveur Web du laboratoire, sans accès à Internet.
6. Documenter les limites rencontrées, en particulier celle de la licence sur les politiques de sécurité VPC, et fournir des preuves.

## 0.3 Périmètre

| Inclus | Exclus |
|---|---|
| 1 : domaine de gestion (Edge, Tier-0, BGP, blocs IP, Transit Gateway) | projets et locataires, RBAC, quotas |
| 2 : domaine de charge de travail (VPC, sous-réseaux, VM, External IP, tests) | Création de nouvelles machines virtuelles ou installation de systèmes d'exploitation |
| Deux applications statiques déployées sur `web-01a` | Application dynamique ou base de données réellement alimentée |
| Isolation démontrée par les modes d'accès des sous-réseaux | Politiques de sécurité VPC (bloquées par la licence, voir 0.7) |

## 0.4 Avantages de l'approche

| Avantage | Explication |
|---|---|
| Reproductibilité | Une suite de commandes donne toujours le même résultat, alors qu'une suite de clics dépend de l'opérateur. |
| Rapidité et échelle | Une même procédure peut être rejouée pour plusieurs VPC ou plusieurs sites sans ressaisie. |
| Traçabilité | Les commandes et leurs sorties constituent une preuve exploitable pour un audit ou une recette. |
| Contrôle des erreurs | Chaque étape se termine par une commande de lecture (`GET`) qui confirme l'état réel. |
| Compréhension technique | Utiliser l'API oblige à comprendre les objets NSX (VPC, profil de connectivité, attachement, sous-réseau) et leur ordre de création. |
| Isolation et sécurité | Chaque VPC possède sa table de routage et ses règles. Les modes d'accès limitent l'exposition de chaque couche. |
| Libre-service | Le modèle VPC permet à une équipe applicative de consommer le réseau sans intervention de l'équipe réseau. |
| Portabilité vers l'automatisation | Les mêmes appels peuvent être repris dans un outil d'infrastructure as code ou un pipeline. |

**Contrepartie à connaître.** L'approche en ligne de commande demande de maîtriser le modèle d'objets de NSX et de vérifier les noms de champs JSON de sa version. C'est pourquoi chaque étape de ce document est accompagnée d'une commande de contrôle et d'un statut de validation.

## 0.5 Livrables

| Livrable | Description |
|---|---|
| Ce dossier | Présentation, cours, architecture et procédure complète |
| Scripts et variables | Blocs de commandes prêts à l'emploi, regroupés par étape |
| Applications statiques | `app-estiam` et `app-vcf-bases` (HTML, CSS, JavaScript) |
| Preuves | Sorties de commandes, fichier de preuve de licence (`/tmp/preuve-licence-403.txt`) |
| Fiche de recette | Tableau de tests attendus et obtenus (annexe C) |

## 0.6 Prérequis et environnement

| Élément | Détail |
|---|---|
| Machine d'administration | Console du laboratoire, IP `10.1.10.130`, interface `ens33`, passerelle par défaut `10.1.10.129` |
| Outils sur la console | `curl`, `jq`, `pwsh` avec le module VMware PowerCLI, `ssh`, `scp`, `nc`, `ping` |
| Accès vCenter de gestion | `vc-mgmt-a.site-a.vcf.lab`, compte `administrator@vsphere.local` |
| Accès vCenter de charge de travail | `vc-wld01-a.site-a.vcf.lab`, compte `administrator@wld.sso` |
| Accès NSX Manager | Compte `admin` (même mot de passe que vCenter dans ce laboratoire) |
| Machines virtuelles du Module 2 | `web-01a`, `app-01a`, `db-01a`, déjà présentes dans `cluster-wld01-01a`, compte `root` |
| Réseau | Laboratoire hors connexion : aucun accès Internet, aucune installation de paquet possible |

Les mots de passe indiqués sont ceux du laboratoire de formation. Ils ne doivent jamais être réutilisés en production (voir 4.3).

## 0.7 Hypothèses et contraintes

- **Licence.** La licence active (`VMware Cloud Foundation (cores)`) refuse l'écriture des politiques de sécurité VPC (`HTTP 403`, `error_code 505`). Le projet démontre donc l'isolation par les modes d'accès des sous-réseaux, et documente la limite.
- **Noms à confirmer.** Le nom du NSX Manager du domaine de charge de travail (`nsx-wld01-a.site-a.vcf.lab`) est une hypothèse à confirmer dans les favoris du navigateur du laboratoire.
- **Chemins d'API.** Les chemins et champs JSON suivent le modèle Policy de NSX. Ils sont notés « validé » seulement s'ils ont été constatés fonctionnels sur le laboratoire. Les autres sont notés « à valider ».
- **Deux domaines.** Le Module 1 concerne le domaine de gestion et le Module 2 le domaine de charge de travail. Chaque domaine possède son vCenter et son NSX. Les confondre est la première cause d'échec.

---

# Partie 1 : Cours complet sur le réseau dans VMware Cloud Foundation 9

## 1.1 Notions de base utilisées dans ce projet

Les tableaux ci-dessous définissent chaque notion et indiquent où elle intervient dans le projet.

### Virtualisation du réseau et NSX

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| Réseau défini par logiciel (SDN) | Approche où le réseau (commutation, routage, pare-feu) est décrit et piloté par logiciel plutôt que configuré équipement par équipement. | Tout le projet repose sur des objets réseau créés par API. |
| NSX | Plateforme de virtualisation réseau de VMware. | Fournit segments, routeurs, VPC, pare-feu et NAT. |
| NSX Manager | Point d'administration de NSX, qui expose l'API REST. Il porte le plan de gestion et le plan de contrôle. | Cible de toutes les commandes `curl` du projet. |
| Plan de données | Partie qui transporte réellement les paquets (hôtes ESXi et nœuds Edge). | Les VM de test échangent leur trafic par ce plan. |
| Compute manager | Le vCenter enregistré dans NSX. | Permet à NSX de voir les VM et de créer les portgroups des sous-réseaux. |

### Transport et overlay

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| Overlay et Geneve | Réseau logique encapsulé dans le réseau physique, avec le protocole Geneve. | Les sous-réseaux VPC sont des réseaux overlay. |
| TEP (Tunnel Endpoint) | Adresse IP qui sert d'extrémité aux tunnels Geneve sur chaque hôte ou nœud Edge. | Les Edge reçoivent des TEP sur le VLAN 18 (`10.1.5.138` à `10.1.5.141`). |
| Transport zone | Domaine qui définit quels hôtes et segments peuvent communiquer (type Overlay ou VLAN). | Les Edge sont attachés à une zone Overlay et à une zone VLAN. |
| Segment | Réseau de niveau 2 logique. | Un sous-réseau VPC est un segment géré dans le VPC. |
| VLAN et trunk | VLAN : séparation logique de niveau 2 sur le réseau physique. Trunk : lien qui transporte plusieurs VLAN. | Les uplinks Edge utilisent les VLAN 19 et 20 ; les portgroups trunk des Edge portent `0-4094`. |

### Routage Nord-Sud

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| Tier-0 (T0) | Routeur logique qui relie l'overlay au réseau physique. | `t0-mgmt-a` assure la sortie Nord-Sud du domaine de gestion. |
| NSX Edge | Machine virtuelle ou physique qui héberge les services centralisés (routage, NAT). | Deux nœuds Edge Medium : `edge-mgmt-01a` et `edge-mgmt-02a`. |
| Cluster Edge | Groupe de nœuds Edge en haute disponibilité. | `edgecl-mgmt-a`. |
| Active/Standby | Mode où un seul nœud traite le trafic et l'autre prend le relais en cas de panne. | Mode choisi pour `t0-mgmt-a`. |
| BGP, eBGP, ASN | Protocole de routage dynamique entre systèmes autonomes. ASN : numéro du système autonome. eBGP : BGP entre deux ASN différents. | Le T0 (ASN 65003) annonce ses préfixes aux routeurs physiques (ASN 65000). |
| ECMP | Répartition du trafic sur plusieurs chemins de même coût. | Activé sur la session BGP du T0. |

### VPC, Transit Gateway et adressage

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| VPC (Virtual Private Cloud) | Espace réseau isolé et libre-service, avec sa propre table de routage, ses sous-réseaux et ses règles. | `Corp-VPC` et `Shared SVC - VPC`. |
| Transit Gateway (TGW) | Passerelle centrale qui relie les VPC entre eux et au réseau externe. | Rattachée au T0 au Module 1 ; mode distribué dans le domaine de charge de travail. |
| Profil de connectivité VPC | Objet qui indique à un VPC quelle TGW et quels blocs IP utiliser. | Doit être attaché à chaque VPC avant de créer des sous-réseaux Public ou Private - TGW. |
| Attachement VPC | Lien entre un VPC et son profil de connectivité. | Créé par `PUT .../vpcs/<vpc>/attachments/default`. |
| IP Block | Réserve d'adresses dans laquelle NSX alloue les CIDR des sous-réseaux. | Externe (`VPC-EXT-IP-Block`, `dtgw-03a`) et privé TGW (`VPC-PTGW-IP-Block`, `Day0 Private Tgw Ip Block`). |
| Sous-réseau VPC | Plage d'adresses d'un VPC, avec un mode d'accès et un DHCP. | `Web-Subnet-Public`, `App-Subnet-TGW`, `DB-Subnet-Private`. |
| Mode d'accès | Public, Private - Transit Gateway ou Private - VPC : décide jusqu'où le sous-réseau est joignable. | Base de la démonstration d'isolation. |
| DHCP distribué | Service qui attribue les adresses IP aux VM d'un sous-réseau. | Activé en mode `DHCP_SERVER` sur les trois sous-réseaux. |
| NAT, SNAT, External IP | NAT : traduction d'adresses. SNAT : traduction de l'adresse source en sortie. External IP : adresse externe associée 1 pour 1 à une VM. | `app-01a` reçoit une External IP pour être joignable depuis la console. |

### Sécurité

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| Micro-segmentation | Filtrage du trafic au niveau de chaque carte réseau virtuelle, par le pare-feu distribué. | Décrite dans le cours ; son usage sur les politiques VPC est limité par la licence. |
| Groupe NSX | Ensemble d'objets (ici des adresses IP) utilisable dans des règles. | `grp-web`, `grp-app`, `grp-db`, `grp-console`. |
| Service NSX | Définition d'un protocole et d'un port. | `TCP-8080`. |

### Outils et API

| Notion | Définition | Utilité dans le projet |
|---|---|---|
| API REST et Policy API | Interface HTTP de NSX : chaque objet a une URL et se manipule avec des méthodes HTTP. La Policy API (`/policy/api/v1`) décrit l'état souhaité. | Toutes les créations NSX. |
| Méthodes HTTP | `GET` lit, `PUT` crée ou remplace, `PATCH` crée ou modifie partiellement, `POST` crée (API Manager), `DELETE` supprime. | `PATCH` pour la plupart des objets (rejouable sans erreur). |
| `curl` et `jq` | `curl` envoie les requêtes HTTP ; `jq` extrait et met en forme le JSON. | Fonction `nsx` et contrôles. |
| PowerCLI | Module PowerShell pour piloter vCenter. | Lecture des VM, des portgroups et raccordement des cartes réseau. |
| Idempotence | Propriété d'une commande qui peut être rejouée sans effet de bord. | Permet de relancer une étape après une erreur. |

### Codes de retour HTTP rencontrés

| Code | Signification | Exemple dans le projet |
|---|---|---|
| 200, 201 | Succès (lecture, modification, création). | Création d'un sous-réseau. |
| 400 | Requête invalide : le message NSX nomme le champ fautif. | `Required request body is missing`, erreur `612924`. |
| 403 | Refus (droits ou licence). | `error_code 505` sur les politiques de sécurité VPC. |
| 404 | Objet introuvable. | Mauvais identifiant de VPC ou de profil. |

## 1.2 Fondamentaux du SDN dans VCF 9 et rôle des VPC

Dans VMware Cloud Foundation 9, l'architecture réseau combine le plan de contrôle et le plan de données de VMware NSX avec une intégration directe des VPC dans vSphere Client. L'objectif est de fournir aux équipes d'infrastructure et aux équipes applicatives un modèle réseau en libre-service, cloisonné, reproductible et gouverné de manière centralisée.

Quatre idées structurent le réseau VCF 9 pour les besoins multi-applications du Projet 4 :

- **Séparation des rôles (Network Admin, Project Admin, VPC Admin).** L'administrateur réseau et la plateforme gèrent la connectivité physique, les passerelles et les réserves d'adresses IP. Les administrateurs de projet et de VPC consomment ces ressources en libre-service pour déployer leurs applications sans risque de conflit d'adressage.
- **Isolation multi-locataire par VPC.** Chaque VPC dispose de sa propre table de routage isolée (contexte VRF), de ses politiques de sécurité et de ses services DHCP distribués. Plusieurs applications cohabitent ainsi sur la même infrastructure sans collision d'adresses.
- **Blocs d'adresses IP.** Les réserves sont définies pour les flux externes (VPC External IP Blocks), pour l'interconnexion privée via la Transit Gateway (Private - Transit Gateway IP Blocks) et pour l'adressage strictement local au VPC (Private - VPC IPv4 Blocks).
- **Micro-segmentation distribuée.** Le pare-feu NSX s'exécute au niveau de chaque vNIC sur les hôtes ESXi et filtre le trafic Est-Ouest et Nord-Sud sans goulot d'étranglement. Son usage sur les politiques de sécurité VPC dépend de la licence active.

## 1.3 Architectures des passerelles : Transit Gateway, NSX Edge et Tier-0

La Default Transit Gateway constitue le point central de routage d'un domaine VCF. Elle relie les VPC entre eux et assure la connectivité Nord-Sud vers le réseau physique selon deux modèles :

- **Connectivité distribuée (Distributed VLAN Connection).** Le routage vers l'extérieur s'effectue directement depuis les hôtes ESXi vers un VLAN physique existant, sans machine virtuelle NSX Edge. Ce mode est rapide et léger, mais il n'intègre pas nativement le routage dynamique BGP ni tous les services avec état. C'est le mode du domaine de charge de travail utilisé au Module 2 (bloc externe `dtgw-03a`).
- **Connectivité centralisée (Centralized Connection).** Un cluster de nœuds NSX Edge (au minimum deux appliances en haute disponibilité) héberge une passerelle Tier-0. Le trafic overlay transite par des tunnels Geneve (réseau TEP) jusqu'aux Edge, qui établissent des sessions eBGP avec les routeurs physiques et fournissent NAT, routage dynamique et sécurité périmétrique. C'est le mode du domaine de gestion construit au Module 1.

| Critère | Distributed VLAN Connection (Module 2, charge de travail) | Centralized Connection (Module 1, gestion) |
|---|---|---|
| Composants déployés | Routage distribué sur les hôtes ESXi vers un VLAN physique, sans Edge. | Cluster NSX Edge (2 nœuds Medium) et Tier-0 `t0-mgmt-a` en Actif/Passif. |
| Routage Nord-Sud | Passerelle par défaut statique sur un VLAN physique unique. | eBGP sur des VLAN d'uplink dédiés (19 et 20). |
| Encapsulation | Sortie directe sur le VLAN physique pour le Nord-Sud. | Tunnels Geneve via le réseau TEP (VLAN 18) entre hôtes et Edge. |
| Cas d'usage | Déploiement rapide, environnements simples sans BGP natif. | Haute disponibilité, BGP, NAT avancé, environnements exigeants. |

## 1.4 Modes d'accès des sous-réseaux, NAT et dimensionnement

À l'intérieur d'un VPC, les sous-réseaux définissent la portée de communication de chaque couche applicative :

- **Public.** Le sous-réseau est routé vers l'extérieur et annonce ses adresses issues du VPC External IP Block, sans NAT. Il convient aux frontaux Web.
- **Private - Transit Gateway.** Le sous-réseau est routé via la Transit Gateway à partir d'un bloc privé TGW. Il permet la communication inter-VPC et peut sortir vers l'extérieur par le Default Outbound NAT (SNAT) ou par une External IP (NAT 1 pour 1).
- **Private - VPC.** Le sous-réseau utilise un préfixe interne au VPC et reste strictement confiné à ce VPC. Il convient à une base de données sensible.

**Dimensionnement.** Dans l'assistant, Subnet Size désigne le nombre d'adresses du sous-réseau (8 correspond à un /29, 16 à un /28), et non la longueur du masque. Sur ce laboratoire, `ipv4_subnet_size = 8` a produit un /29. Un sous-réseau `Private_TGW` n'est accepté que si son VPC est rattaché à un profil de connectivité (erreur `612924` dans le cas contraire).

## 1.5 Principe de la version en ligne de commande

Toute action de l'interface NSX passe en réalité par l'API REST de NSX Manager. Les actions de vCenter (réseaux de machine virtuelle, adresses IP des invités) passent par PowerCLI. Chaque clic est donc remplacé par une commande.

| Besoin | Outil | Remplace |
|---|---|---|
| Objets NSX (Edge, Tier-0, BGP, blocs IP, VPC, sous-réseaux) | `curl` et `jq` vers l'API Policy | Assistant de connectivité et écrans VPC |
| Objets vSphere (portgroups, raccordement des VM, IP des invités) | `pwsh` et PowerCLI | vSphere Client |
| Déploiement des applications | `ssh` et `scp` | Console des VM |
| Tests | `curl`, `ping`, `nc` | Navigateur |

Une seule opération reste en interface : l'attribution de l'External IP à `app-01a` (étape 3.4.F), faute de chemin d'API fiable.

**Convention de statut.** Chaque étape porte une ligne « Statut ». « Validé sur le laboratoire » signifie que l'étape a été constatée fonctionnelle lors de la mise au point. « À valider » signifie que la commande suit le modèle Policy de NSX mais n'a pas été exécutée sur ce laboratoire ; en cas de `HTTP 400`, le message de NSX nomme le champ fautif et il faut le confronter à la documentation d'API de la version installée.

---
# Partie 2 : Architecture de la solution

<img width="1344" height="756" alt="Gemini_Generated_Image_ocf93iocf93iocf9" src="https://github.com/user-attachments/assets/beeca7b5-b53a-490f-a074-6a788264aa30" />

## 2.1 Vue d'ensemble

La solution repose sur deux domaines VCF indépendants, chacun avec son vCenter et son NSX Manager. Le domaine de gestion fournit la sortie Nord-Sud centralisée (Module 1). Le domaine de charge de travail héberge les VPC et les machines virtuelles de l'application trois tiers (Module 2).

```
Console d'administration (10.1.10.130)
        |
Routeur du laboratoire (passerelle 10.1.10.129)
        |
Réseau physique : VLAN 19 (10.1.6.0/25) et VLAN 20 (10.1.6.128/25), eBGP ASN 65000
        |
+----------------------------------------------------------------------+
| DOMAINE DE GESTION (Module 1)        vc-mgmt-a / NSX de gestion       |
|  Cluster Edge edgecl-mgmt-a : edge-mgmt-01a, edge-mgmt-02a            |
|  Tier-0 t0-mgmt-a (Actif/Passif, ASN 65003)                           |
|  Blocs : VPC-EXT-IP-Block 10.11.0.0/24, VPC-PTGW-IP-Block 192.168.4.0/24 |
+----------------------------------------------------------------------+

+----------------------------------------------------------------------+
| DOMAINE DE CHARGE DE TRAVAIL (Module 2)   vc-wld01-a / NSX du WLD     |
|  Transit Gateway distribuée (bloc externe dtgw-03a)                   |
|        |                                        |                     |
|   Corp-VPC                           Shared SVC - VPC (192.168.2.0/24) |
|   Web-Subnet-Public 10.1.8.144/29    App-Subnet-TGW 172.31.0.176/29   |
|   VM web-01a                         VM app-01a (External IP)         |
|                                      DB-Subnet-Private 192.168.2.0/29 |
|                                      VM db-01a                        |
+----------------------------------------------------------------------+
```

## 2.2 Composants par domaine

| Domaine | vCenter | Composants NSX | Rôle |
|---|---|---|---|
| Gestion | `vc-mgmt-a.site-a.vcf.lab` | Edge `edge-mgmt-01a` et `edge-mgmt-02a`, cluster `edgecl-mgmt-a`, Tier-0 `t0-mgmt-a`, blocs IP | Sortie Nord-Sud centralisée avec BGP |
| Charge de travail | `vc-wld01-a.site-a.vcf.lab` | Transit Gateway distribuée, profil de connectivité, VPC `Corp-VPC` et `Shared SVC - VPC`, sous-réseaux | Hébergement de l'application trois tiers |

## 2.3 Plan d'adressage

| Élément | Valeur |
|---|---|
| Console | `10.1.10.130` (route par défaut `10.1.10.129`, interface `ens33`) |
| Edge 1 et Edge 2 (gestion) | `10.1.1.180/24` et `10.1.1.181/24`, passerelle `10.1.1.1` |
| TEP des Edge (VLAN 18) | `10.1.5.138` à `10.1.5.141`, passerelle `10.1.5.129`, masque `255.255.255.128` |
| Interfaces T0, VLAN 19 | `10.1.6.7/25` (Edge 1) et `10.1.6.8/25` (Edge 2), pair BGP `10.1.6.1` |
| Interface T0, VLAN 20 | `10.1.6.135/25` (Edge 1), pair BGP `10.1.6.129` |
| Bloc externe de gestion | `VPC-EXT-IP-Block`, `10.11.0.0/24` |
| Bloc inter-VPC de gestion | `VPC-PTGW-IP-Block`, `192.168.4.0/24` |
| Bloc externe du WLD | `dtgw-03a` (préconfiguré) |
| Bloc privé TGW du WLD | `Day0 Private Tgw Ip Block` (préconfiguré) |
| `Web-Subnet-Public` | `10.1.8.144/29` (valeur observée) |
| `App-Subnet-TGW` | `172.31.0.176/29` (CIDR fixe choisi) |
| `DB-Subnet-Private` | `192.168.2.0/29` (dans `192.168.2.0/24`, valeur observée) |

## 2.4 Plan de nommage

| Type d'objet | Nom |
|---|---|
| VPC (identifiant, nom affiché) | `Corp-VPC` ; `Shared-SVC-VPC` (affiché `Shared SVC - VPC`) |
| Sous-réseaux | `Web-Subnet-Public`, `App-Subnet-TGW`, `DB-Subnet-Private` |
| Machines virtuelles | `web-01a`, `app-01a`, `db-01a` |
| Groupes NSX (optionnels) | `grp-web`, `grp-app`, `grp-db`, `grp-console` |
| Service NSX (optionnel) | `TCP-8080` |

## 2.5 Flux attendus

| Source | Cible | Résultat | Raison |
|---|---|---|---|
| Console | `web-01a` | Autorisé | Sous-réseau Public, routé sans NAT |
| Console | `app-01a` (IP externe) | Autorisé | External IP (NAT 1 pour 1) |
| Console | `db-01a` | Bloqué | Private - VPC, invisible hors du VPC |
| `web-01a` | `app-01a` (IP interne) | Autorisé | Transit Gateway entre VPC |
| `web-01a` | `db-01a` | Bloqué | VPC différent, sous-réseau Private - VPC |
| `app-01a` | `web-01a` | Autorisé | Private - TGW atteint les autres VPC |
| `app-01a` | `db-01a` | Autorisé | Même VPC (`Shared SVC - VPC`) |
| `app-01a` | Console | Autorisé | Sortie par l'External IP |

## 2.6 Ordre de construction et dépendances

L'ordre de création n'est pas libre. Chaque objet dépend du précédent :

1. Les nœuds Edge et le cluster Edge doivent exister avant le Tier-0 (le T0 est placé sur le cluster).
2. Le Tier-0 et ses interfaces doivent exister avant la session BGP.
3. Les blocs IP doivent exister avant le profil de connectivité qui les référence.
4. Le profil de connectivité doit exister avant l'attachement des VPC.
5. Un VPC doit être attaché avant d'y créer un sous-réseau Public ou Private - TGW.
6. Les sous-réseaux doivent exister avant que leur portgroup apparaisse dans vCenter.
7. Les VM doivent être raccordées avant de relever leurs adresses IP et de tester.

## 2.7 Correspondance avec le manuel HOL-2704-02-VCF-L

| Module du manuel | Contenu | Section de ce dossier |
|---|---|---|
| Module 1 | Connectivité centralisée : Edge, Tier-0, BGP, blocs IP, Transit Gateway (domaine de gestion) | 3.1 |
| Module 2 | VPC `Corp-VPC` et `Shared SVC - VPC`, sous-réseaux, raccordement des VM, External IP, tests | 3.2 à 3.5 |
| Extension du projet | Applications statiques, isolation, vérification | 3.6 à 3.8 |
| Module 3 | Projets et locataires | Hors périmètre |

---

# Partie 3 : Mise en oeuvre pas à pas en ligne de commande

Chaque étape suit le même plan : objectif, raison d'être, explication des commandes, bloc de commandes, résultat attendu et statut de validation.

## 3.0 Préparation de la console d'administration

### 3.0.1 Vérifier les outils

**Objectif.** S'assurer que tous les outils nécessaires sont présents sur la console.

**Pourquoi.** Le laboratoire est hors connexion : aucun outil manquant ne pourra être installé. Il vaut mieux le constater avant de commencer.

**Explication des commandes.**

- `command -v` affiche le chemin d'un programme s'il est installé et ne renvoie rien sinon.
- `pwsh -Command "Get-Module -ListAvailable VMware.PowerCLI"` liste les versions installées du module PowerCLI.

```bash
command -v curl jq pwsh ssh scp nc ping
pwsh -Command "Get-Module -ListAvailable VMware.PowerCLI | Select Name,Version"
```

<img width="841" height="386" alt="image" src="https://github.com/user-attachments/assets/1274d2fc-d3c0-4ff8-84af-7ce5fb5e601f" />
<img width="1546" height="277" alt="image" src="https://github.com/user-attachments/assets/85c35ee7-b596-44d2-9a1b-fa0cb557e524" />


**Résultat attendu.** Sept chemins affichés et une ligne `VMware.PowerCLI` avec un numéro de version.



### 3.0.2 Définir les variables et la fonction `nsx`

**Objectif.** Centraliser les paramètres de connexion des deux domaines et disposer d'une commande courte pour appeler l'API NSX.

**Pourquoi.** Le projet touche deux NSX Manager. Une confusion entre les deux est la cause principale des échecs. Les fonctions `use_mgmt` et `use_wld` rendent le choix du domaine explicite avant chaque série de commandes. La fonction `nsx` évite de répéter l'authentification et affiche le code HTTP, ce qui permet de voir immédiatement un succès ou une erreur.

**Explication des commandes.**

- `export` rend une variable disponible pour les commandes lancées ensuite.
- `P` est la racine des objets du projet NSX `default` ; `P_REL` est la même racine sans le préfixe `/policy/api/v1`, nécessaire pour construire des chemins relatifs dans le JSON.
- `use_mgmt` et `use_wld` positionnent `NSX_HOST` sur le NSX du domaine choisi et l'affichent.
- La fonction `nsx METHODE CHEMIN [JSON]` envoie la requête avec `curl` : `-s` (silencieux), `-k` (ne pas vérifier le certificat auto-signé du laboratoire), `-u` (identifiants), `-X` (méthode), `-H` (type de contenu JSON), `-d` (corps de la requête), `-w '%{http_code}'` (renvoie le code HTTP). Le corps de réponse sort sur la sortie standard et le code HTTP sur la sortie d'erreur.

Le nom du NSX Manager du domaine de charge de travail n'est pas donné par le manuel. `nsx-wld01-a.site-a.vcf.lab` est une hypothèse à confirmer dans les favoris du navigateur (dossier Region A) ou par `nslookup`.

```bash
export NSX_USER="admin"
export NSX_PASS='VMware123!VMware123!'
export NSX_HOST_MGMT="nsx-mgmt-a.site-a.vcf.lab"
export NSX_HOST_WLD="nsx-wld01-a.site-a.vcf.lab"     # a confirmer

export P="/policy/api/v1/orgs/default/projects/default"
export P_REL="${P#/policy/api/v1}"

use_mgmt() { export NSX_HOST="$NSX_HOST_MGMT"; echo ">> domaine MANAGEMENT : $NSX_HOST"; }
use_wld()  { export NSX_HOST="$NSX_HOST_WLD";  echo ">> domaine WLD : $NSX_HOST"; }

nsx() {
  local m="$1" path="$2" body="$3" out code
  out=$(mktemp)
  if [ -n "$body" ]; then
    code=$(curl -sk -u "$NSX_USER:$NSX_PASS" -X "$m" "https://$NSX_HOST$path" -H 'Content-Type: application/json' -d "$body" -o "$out" -w '%{http_code}')
  else
    code=$(curl -sk -u "$NSX_USER:$NSX_PASS" -X "$m" "https://$NSX_HOST$path" -o "$out" -w '%{http_code}')
  fi
  cat "$out"; echo; echo "HTTP $code" >&2; rm -f "$out"
}
```
<img width="1860" height="645" alt="image" src="https://github.com/user-attachments/assets/7296f754-bbd9-482c-8c01-2cf6b2820820" />


**Règle de collage.** Ne collez jamais une commande `nsx ... '{json}'` répartie sur plusieurs lignes avec des `\`. Le terminal la coupe : `nsx` part sans corps (`Required request body is missing`) et le JSON est ensuite exécuté comme une commande (`command not found`). Le JSON est donc stocké dans une variable d'une seule ligne (`BODY='{...}'`), puis passé à `nsx PATCH "$chemin" "$BODY"`.

**Résultat attendu.** Aucune sortie. Les fonctions sont définies dans la session.



### 3.0.3 Tester la connexion à chaque NSX

**Objectif.** Vérifier que les deux NSX répondent et que chacun est relié au bon vCenter.

**Pourquoi.** Si le NSX du domaine de charge de travail n'est pas relié à `vc-wld01-a`, les sous-réseaux ne produiront aucun portgroup visible pour les VM. Mieux vaut le détecter tout de suite.

**Explication des commandes.**

- `GET /api/v1/fabric/compute-managers` liste les vCenter enregistrés dans NSX.
- `jq '.results[]|{display_name,server}'` ne garde que le nom et l'adresse de chaque vCenter.

```bash
use_mgmt; nsx GET /api/v1/fabric/compute-managers | jq '.results[]|{display_name,server}'
use_wld;  nsx GET /api/v1/fabric/compute-managers | jq '.results[]|{display_name,server}'
```
<img width="1786" height="575" alt="image" src="https://github.com/user-attachments/assets/38f8789b-99c9-443e-b799-5130b1e55d49" />


**Résultat attendu.** `HTTP 200` sur chaque appel. Le premier liste `vc-mgmt-a`, le second `vc-wld01-a`.



### 3.0.4 Ouvrir la session PowerCLI en mode Single

**Objectif.** Se connecter à un seul vCenter à la fois.

**Pourquoi.** Avec deux vCenter connectés, `Get-VM` renvoie les VM des deux, et `Set-NetworkAdapter` échoue avec l'erreur « must be managed by the same VC Server ». Le mode `Single` empêche cette ambiguïté.

**Explication des commandes.**

- `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore` accepte les certificats auto-signés du laboratoire.
- `-DefaultVIServerMode Single` limite la session à un seul serveur connecté.
- `Connect-VIServer` ouvre la connexion avec le compte du domaine choisi.
- `Disconnect-VIServer -Server *` ferme toutes les connexions avant de changer de domaine.

```powershell
pwsh
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false
Set-PowerCLIConfiguration -DefaultVIServerMode Single -Scope Session -Confirm:$false | Out-Null

# Domaine de gestion (section 3.1) :
Connect-VIServer -Server vc-mgmt-a.site-a.vcf.lab -User administrator@vsphere.local -Password 'VMware123!VMware123!'

# Domaine de charge de travail (sections 3.2 a 3.5) : se deconnecter d'abord
Disconnect-VIServer -Server * -Confirm:$false
Connect-VIServer -Server vc-wld01-a.site-a.vcf.lab -User administrator@wld.sso -Password 'VMware123!VMware123!'
$global:DefaultVIServers | Select-Object Name, User
```
<img width="1531" height="407" alt="image" src="https://github.com/user-attachments/assets/afd625b1-7f16-4b9d-bf09-78c8652c0854" />
<img width="1670" height="527" alt="image" src="https://github.com/user-attachments/assets/7e63d18b-6113-4dc5-bfbb-d73753af6c52" />

**Résultat attendu.** Un seul serveur listé par la dernière commande : `vc-wld01-a`, utilisateur `administrator@wld.sso`.



---

## 3.1 Module 1 (domaine de gestion) : Edge, Tier-0, BGP et Transit Gateway

Cette section correspond au Module 1 du manuel et ne concerne que le domaine de gestion. Elle n'a pas été exécutée lors de la mise au point : toutes ses étapes ont le statut « à valider ». Si votre Tier-0 `t0-mgmt-a` et vos sessions BGP existent déjà, vérifiez-les (contrôles en fin de section) et passez directement à la section 3.2.

```bash
use_mgmt
```
<img width="851" height="135" alt="image" src="https://github.com/user-attachments/assets/a9e62f65-88f8-4d0e-93cb-18ae1390de0e" />


### 3.1.A Nettoyer la connectivité distribuée initiale

**Objectif.** Retirer la configuration de connectivité distribuée par défaut du domaine de gestion.

**Pourquoi.** Le mode centralisé (Edge et Tier-0) ne peut pas coexister avec la connectivité distribuée initiale de la Transit Gateway. Le manuel fournit un script pour la retirer proprement.

**Explication des commandes.**

- `pwsh <script>` exécute le script PowerShell fourni par le manuel.
- `GET $P/transit-gateways` liste les Transit Gateways pour vérifier qu'aucune connexion distribuée ne subsiste.

```bash
pwsh /home/holuser/Documents/files/Disconnect-TGW.ps1
nsx GET $P/transit-gateways | jq '.results[] | {id, display_name}'
```
<img width="1260" height="530" alt="image" src="https://github.com/user-attachments/assets/6444d7e6-c041-49da-a756-c66464aba956" />
<img width="1230" height="245" alt="image" src="https://github.com/user-attachments/assets/29db9ec0-5784-4d91-b08f-854c57957311" />

**Résultat attendu.** Trois messages de succès en fin de script, puis la Transit Gateway `default` listée.



### 3.1.B Découvrir les identifiants vSphere et NSX

**Objectif.** Relever les identifiants (cluster, datastore, portgroup, vCenter, zones de transport) dont le déploiement des Edge a besoin.

**Pourquoi.** L'API NSX désigne les objets vSphere par leur identifiant interne (par exemple `domain-c9`) et non par leur nom. Il faut donc les lire avant de construire les requêtes.

**Explication des commandes.**

- `(Get-Cluster -Name ...).ExtensionData.MoRef.Value` renvoie l'identifiant interne du cluster ; même principe pour le datastore.
- `(Get-VDPortgroup -Name ...).Key` renvoie la clé du portgroup de gestion.
- `GET /api/v1/fabric/compute-managers` et `GET /api/v1/transport-zones` renvoient l'identifiant du vCenter et ceux des zones Overlay et VLAN.

Dans PowerCLI, connecté à `vc-mgmt-a` :

```powershell
Disconnect-VIServer -Server * -Confirm:$false
Connect-VIServer -Server vc-mgmt-a.site-a.vcf.lab -User administrator@vsphere.local -Password 'VMware123!VMware123!'
Get-Cluster -Name cluster-mgmt-01a | Select-Object Name, @{N='MoRef';E={$_.ExtensionData.MoRef.Value}}
Get-Datastore -Name vsan-mgmt-01a | Select-Object Name, @{N='MoRef';E={$_.ExtensionData.MoRef.Value}}
Get-VDPortgroup -Name mgmt-vds01-mgmt-01a | Select-Object Name, Key, @{N='VDS';E={$_.VDSwitch.Name}}
```
<img width="1432" height="462" alt="image" src="https://github.com/user-attachments/assets/022f4482-feca-4887-b02a-b8f9744aa763" />
<img width="1181" height="652" alt="image" src="https://github.com/user-attachments/assets/18238f52-90a8-46c0-938e-4d379497af98" />
<img width="1756" height="592" alt="image" src="https://github.com/user-attachments/assets/68a4fefc-7def-4b9d-91bd-8a8e0a19c468" />

<img width="682" height="285" alt="image" src="https://github.com/user-attachments/assets/6fd4cdc0-1ec5-441d-97fd-48fbc9ecbcfa" />

#### Trouver le portgroup de management et l'état des VM sur **wld01**

```bash
Get-VDPortgroup | Where-Object {$_.Name -match "mgmt|vm-network"} | Select-Object Name, Key, @{N="VDS";E={$_.VDSwitch.Name}}
Get-VM | Select-Object Name, PowerState, @{N="IPs";E={($_.Guest.IPAddress -join ", ")}}, @{N="ISOs";E={($_ | Get-CDDrive | Where-Object {$_.IsoPath} | ForEach-Object {$_.IsoPath}) -join ", "}}
```

<img width="1862" height="576" alt="image" src="https://github.com/user-attachments/assets/53e7d293-d0a4-4955-a290-98b64cb8f497" />

Dans bash :

```bash
nsx GET /api/v1/fabric/compute-managers | jq '.results[] | {id, display_name}'
nsx GET /api/v1/transport-zones | jq '.results[] | {id, display_name, transport_type}'
```
<img width="1320" height="157" alt="image" src="https://github.com/user-attachments/assets/ecda8f0e-f096-435d-b241-9dc456e60bc8" />
<img width="1841" height="531" alt="image" src="https://github.com/user-attachments/assets/660946c0-656a-43ff-a0fe-4f70f9f89631" />
<img width="1436" height="182" alt="image" src="https://github.com/user-attachments/assets/0dc5fa19-8669-47c4-a8f8-dfd90d6fd816" />


Stockez les valeurs réellement obtenues (celles ci-dessous sont les exemples du laboratoire d'origine) :

```bash
use_mgmt
export VC_ID="945c23fa-06b2-48d4-bbf8-54f819f1a228"
export CLUSTER_ID="domain-c9"
export DS_ID="datastore-15"
export MGMT_PG_ID="dvportgroup-23"
export TZ_OVERLAY="1b3a2f36-bfd1-443e-a0f6-4de01abc963e"
export TZ_VLAN="a95c914d-748d-497c-94ab-10d4647daeba"

env | grep -E '^(VC_ID|CLUSTER_ID|DS_ID|MGMT_PG_ID|TZ_OVERLAY|TZ_VLAN)='
```
<img width="1181" height="537" alt="image" src="https://github.com/user-attachments/assets/d65fc719-b593-4ef2-8a7f-15cb4276f922" />


**Résultat attendu.** Six variables renseignées avec des valeurs propres à votre laboratoire.



### 3.1.C Créer les portgroups trunk des Edge

**Objectif.** Créer deux portgroups trunk, `edge-trunk-fp-eth0` et `edge-trunk-fp-eth1`, qui relient les deux cartes de données de chaque Edge aux cartes physiques.

**Pourquoi.** Les Edge transportent plusieurs VLAN (TEP, uplinks) sur leurs cartes de données. Un portgroup trunk (`0-4094`) laisse passer tous les VLAN. L'assistant graphique créait ces portgroups implicitement ; en ligne de commande il faut les créer soi-même.

**Explication des commandes.**

- `Get-VDSwitch -Name` désigne le commutateur distribué de gestion.
- `New-VDPortgroup -VlanTrunkRange "0-4094"` crée un portgroup trunk. Le test `if (-not $pg1)` évite de le recréer s'il existe.
- `Get-VDPortgroup ... | Select Name, Key` affiche les clés à reporter dans `PG_FP0` et `PG_FP1`.

```powershell
$global:DefaultVIServers | Select-Object Name, User
$vds = Get-VDSwitch -Name "vds01-mgmt-01a" -ErrorAction Stop
$pg1 = Get-VDPortgroup -VDSwitch $vds -Name "edge-trunk-fp-eth0" -ErrorAction SilentlyContinue
if (-not $pg1) { $pg1 = New-VDPortgroup -VDSwitch $vds -Name "edge-trunk-fp-eth0" -VlanTrunkRange "0-4094" }
$pg2 = Get-VDPortgroup -VDSwitch $vds -Name "edge-trunk-fp-eth1" -ErrorAction SilentlyContinue
if (-not $pg2) { $pg2 = New-VDPortgroup -VDSwitch $vds -Name "edge-trunk-fp-eth1" -VlanTrunkRange "0-4094" }
Get-VDPortgroup -VDSwitch $vds -Name "edge-trunk-fp-eth0","edge-trunk-fp-eth1" | Select-Object Name, Key, @{N='VDS';E={$_.VDSwitch.Name}}
```
<img width="1462" height="532" alt="image" src="https://github.com/user-attachments/assets/eed7d5a1-b19f-4766-98c3-78a494b2acc7" />


Vérifiez dans la politique de teaming que `Uplink 1` correspond à `vmnic0` sur vos hôtes, sinon inversez les rôles. Reportez ensuite les clés lues :

```bash
use_mgmt
export PG_FP0="dvportgroup-6001"
export PG_FP1="dvportgroup-6002"
env | grep -E '^(VC_ID|CLUSTER_ID|DS_ID|MGMT_PG_ID|PG_FP0|PG_FP1|TZ_OVERLAY|TZ_VLAN)='
```
<img width="1366" height="482" alt="image" src="https://github.com/user-attachments/assets/376a8045-96d6-4e4a-adb1-088c4cfb2098" />


**Résultat attendu.** Deux portgroups listés avec leur clé.



### 3.1.D Créer le profil d'uplink des Edge

**Objectif.** Créer le profil d'uplink qui place les TEP des Edge sur le VLAN 18.

**Pourquoi.** Un profil d'uplink décrit le VLAN de transport et la règle de répartition entre les deux uplinks. Sans lui, les Edge n'auraient pas de tunnels Geneve fonctionnels.

**Explication des commandes.**

- `POST /api/v1/host-switch-profiles` crée le profil (API Manager).
- `transport_vlan: 18` fixe le VLAN des TEP ; `LOADBALANCE_SRCID` répartit les flux selon l'identifiant de port source.
- `tee` écrit la réponse dans un fichier tout en l'affichant ; `jq -r .id` en extrait l'identifiant.

```bash
BODY='{"resource_type":"UplinkHostSwitchProfile","display_name":"edge-uplink-profile-vlan18","transport_vlan":18,"teaming":{"policy":"LOADBALANCE_SRCID","active_list":[{"uplink_name":"uplink-1","uplink_type":"PNIC"},{"uplink_name":"uplink-2","uplink_type":"PNIC"}]}}'
nsx POST /api/v1/host-switch-profiles "$BODY" | tee /tmp/uplink-profile.json
export UPLINK_PROFILE_ID=$(jq -r .id /tmp/uplink-profile.json)
echo "UPLINK_PROFILE_ID=$UPLINK_PROFILE_ID"
```
<img width="1437" height="552" alt="image" src="https://github.com/user-attachments/assets/c5103590-157a-44d7-b3fb-cac72a7951b6" />


**Résultat attendu.** `HTTP 201` et un identifiant non vide.



### 3.1.E Déployer les deux nœuds Edge

**Objectif.** Déployer `edge-mgmt-01a` et `edge-mgmt-02a` (format Medium) avec leurs adresses de gestion et leurs TEP.

**Pourquoi.** Les Edge hébergent le Tier-0 et la session BGP. Le script construit le JSON de chaque nœud à partir de variables, ce qui évite de recopier deux fois une longue charge utile.

**Explication des commandes.**

- La boucle `for v in ...` signale toute variable manquante avant le déploiement.
- La fonction `create_edge` génère le fichier JSON d'un nœud (nom, IP de gestion, deux TEP), le valide avec `jq .` puis l'envoie par `POST /api/v1/transport-nodes`.
- `source` exécute le script dans la session courante, ce qui rend la fonction `nsx` visible (un `bash script.sh` ne la verrait pas).
- La boucle `until ... state == success` interroge l'état du déploiement toutes les 30 secondes.

```bash
cat << 'EOF' > /tmp/deploy_edges.sh
#!/usr/bin/env bash

create_edge() {
local name="$1" mgmt_ip="$2" tep1="$3" tep2="$4" out_file="$5"
local payload_file="/tmp/payload_${name}.json"

cat <<JSON > "$payload_file"
{
"display_name": "$name",
"node_deployment_info": {
"resource_type": "EdgeNode",
"deployment_type": "VIRTUAL_MACHINE",
"deployment_config": {
  "form_factor": "MEDIUM",
  "node_user_settings": {
    "cli_username": "admin",
    "cli_password": "VMware123!VMware123!",
    "root_password": "VMware123!VMware123!"
  },
  "vm_deployment_config": {
    "placement_type": "VsphereDeploymentConfig",
    "vc_id": "$VC_ID",
    "compute_id": "$CLUSTER_ID",
    "storage_id": "$DS_ID",
    "management_network_id": "$MGMT_PG_ID",
    "management_port_subnets": [{"ip_addresses": ["$mgmt_ip"], "prefix_length": 24}],
    "default_gateway_addresses": ["10.1.1.1"],
    "data_network_ids": ["$PG_FP0", "$PG_FP1"]
  }
},
"node_settings": {
  "hostname": "$name.site-a.vcf.lab",
  "enable_ssh": true,
  "allow_ssh_root_login": true
}
},
"host_switch_spec": {
"resource_type": "StandardHostSwitchSpec",
"host_switches": [{
  "host_switch_name": "nvds-edge",
  "host_switch_type": "NVDS",
  "host_switch_mode": "STANDARD",
  "host_switch_profile_ids": [{"key": "UplinkHostSwitchProfile", "value": "$UPLINK_PROFILE_ID"}],
  "pnics": [
    {"device_name": "fp-eth0", "uplink_name": "uplink-1"},
    {"device_name": "fp-eth1", "uplink_name": "uplink-2"}
  ],
  "ip_assignment_spec": {
    "resource_type": "StaticIpListSpec",
    "ip_list": ["$tep1", "$tep2"],
    "subnet_mask": "255.255.255.128",
    "default_gateway": "10.1.5.129"
  },
  "transport_zone_endpoints": [
    {"transport_zone_id": "$TZ_OVERLAY"},
    {"transport_zone_id": "$TZ_VLAN"}
  ]
}]
}
}
JSON

jq . "$payload_file" >/dev/null || { echo "JSON invalide : $payload_file"; return 1; }
nsx POST /api/v1/transport-nodes "$(cat "$payload_file")" | tee "$out_file"
}

create_edge edge-mgmt-01a 10.1.1.180 10.1.5.138 10.1.5.139 /tmp/edge1.json
create_edge edge-mgmt-02a 10.1.1.181 10.1.5.140 10.1.5.141 /tmp/edge2.json
EOF
chmod +x /tmp/deploy_edges.sh
grep -c 'set -e' /tmp/deploy_edges.sh

source /tmp/deploy_edges.sh
export EDGE1_ID=$(jq -r '.id // empty' /tmp/edge1.json)
export EDGE2_ID=$(jq -r '.id // empty' /tmp/edge2.json)
echo "EDGE1_ID=$EDGE1_ID | EDGE2_ID=$EDGE2_ID"

```
<img width="1457" height="537" alt="image" src="https://github.com/user-attachments/assets/454b8d2f-bedf-429c-b41a-5f3f3dc3811c" />

Attente du déploiement : 
```bash
wait_edge() {
  local id="$1" st n=0
  [ -z "$id" ] && { echo "Identifiant d'Edge vide : voir /tmp/edge1.json et /tmp/edge2.json"; return 1; }
  while [ $n -lt 40 ]; do
    st=$(nsx GET /api/v1/transport-nodes/$id/state 2>/dev/null | jq -r '.state // "inconnu"')
    echo "Edge $id : $st"
    case "$st" in success) return 0;; failed|error) return 1;; esac
    n=$((n+1)); sleep 30
  done
  return 2
}
wait_edge $EDGE1_ID
wait_edge $EDGE2_ID
```
<img width="1032" height="552" alt="image" src="https://github.com/user-attachments/assets/19d6a3ce-0a14-4ed9-af43-0774bf4bbe30" />

Voir les deux VMs en cours : 
<img width="1437" height="282" alt="image" src="https://github.com/user-attachments/assets/6439040b-640d-41ab-8672-d9366f229663" />
<img width="1916" height="500" alt="image" src="https://github.com/user-attachments/assets/d4cec9d0-a23c-4967-89eb-7c785adbbf62" />
<img width="981" height="247" alt="image" src="https://github.com/user-attachments/assets/44534f38-f3b4-420c-b764-78267dc976a0" />

L'état pending côté NSX peut durer encore quelques minutes : l'Edge doit démarrer, s'enregistrer auprès de NSX Manager, puis recevoir sa configuration de commutateur (TEP et zones de transport)
<img width="1897" height="517" alt="image" src="https://github.com/user-attachments/assets/4afec16b-c5b1-4535-8504-d7de64c1c815" />

**Résultat attendu.** Deux identifiants d'Edge, puis `Edge ... : OK` pour chacun après plusieurs minutes.

**Edge-1** :
<img width="837" height="442" alt="image" src="https://github.com/user-attachments/assets/17710f54-d1f1-4af1-80ed-bbe297a7ef87" />

**Edge-2**:
<img width="940" height="202" alt="image" src="https://github.com/user-attachments/assets/6366f568-e95c-4327-8ae2-3d00732862d5" />

<img width="1447" height="107" alt="image" src="https://github.com/user-attachments/assets/04b54545-054a-4b94-9ed3-b3f0e6ec11fc" />


### 3.1.F Créer le cluster Edge

**Objectif.** Regrouper les deux Edge dans le cluster `edgecl-mgmt-a` et relever les chemins des nœuds.

**Pourquoi.** Le Tier-0 se place sur un cluster, pas sur un nœud isolé. Les chemins des nœuds sont lus dans NSX plutôt qu'écrits en dur, car ils contiennent des identifiants propres à chaque déploiement.

**Explication des commandes.**

- `GET /api/v1/cluster-profiles?resource_type=EdgeHighAvailabilityProfile` récupère le profil de haute disponibilité par défaut.
- `POST /api/v1/edge-clusters` crée le cluster avec les deux membres.
- `select(.display_name|startswith("edge-mgmt-01a"))` filtre le nœud voulu parmi la liste des membres.

```bash
export HA_PROFILE=$(nsx GET "/api/v1/cluster-profiles?resource_type=EdgeHighAvailabilityProfile" 2>/dev/null | jq -r '.results[0].id // empty')
echo "HA_PROFILE=$HA_PROFILE | EDGE1_ID=$EDGE1_ID | EDGE2_ID=$EDGE2_ID"

cat <<EOF > /tmp/payload_edgecl.json
{
"display_name": "edgecl-mgmt-a",
"cluster_profile_bindings": [{"profile_id": "$HA_PROFILE", "resource_type": "EdgeHighAvailabilityProfile"}],
"members": [{"transport_node_id": "$EDGE1_ID"}, {"transport_node_id": "$EDGE2_ID"}]
}
EOF
jq . /tmp/payload_edgecl.json >/dev/null
nsx POST /api/v1/edge-clusters "$(cat /tmp/payload_edgecl.json)" | tee /tmp/edgecl.json

export EC_ID=$(jq -r '.id // empty' /tmp/edgecl.json)
export EC_PATH="/infra/sites/default/enforcement-points/default/edge-clusters/$EC_ID"
echo "EC_PATH=$EC_PATH"

export EN1_PATH=$(nsx GET /policy/api/v1$EC_PATH/edge-nodes 2>/dev/null | jq -r '.results[] | select(.display_name|startswith("edge-mgmt-01a")) | .path')
export EN2_PATH=$(nsx GET /policy/api/v1$EC_PATH/edge-nodes 2>/dev/null | jq -r '.results[] | select(.display_name|startswith("edge-mgmt-02a")) | .path')
echo "EN1_PATH=$EN1_PATH"; echo "EN2_PATH=$EN2_PATH"
```

**Résultat attendu.** `HTTP 201`, puis `EC_PATH`, `EN1_PATH` et `EN2_PATH` non vides.

<img width="1772" height="340" alt="image" src="https://github.com/user-attachments/assets/aa48336c-5f72-4bd0-9ff0-5ac338de9fed" />


### 3.1.G Créer les segments d'uplink, le Tier-0 et ses interfaces

**Objectif.** Créer les segments VLAN 19 et 20, le Tier-0 `t0-mgmt-a` en Actif/Passif, son placement sur le cluster Edge et ses trois interfaces externes.

**Pourquoi.** Les segments d'uplink relient le Tier-0 aux routeurs physiques. Les interfaces donnent au T0 une adresse sur chaque VLAN : Edge 1 sur les VLAN 19 et 20, Edge 2 sur le VLAN 19, comme dans le manuel.

**Explication des commandes.**

- `PATCH /policy/api/v1/infra/segments/<id>` crée un segment VLAN dans la zone de transport VLAN.
- `PATCH .../tier-0s/t0-mgmt-a` crée le Tier-0 ; `ha_mode: ACTIVE_STANDBY` choisit le mode Actif/Passif.
- `PATCH .../locale-services/default` rattache le T0 au cluster Edge via `edge_cluster_path`.
- Chaque `PATCH .../interfaces/<id>` crée une interface externe avec son segment, son nœud Edge et son adresse.

```bash
use_mgmt
export TZ_VLAN="a95c914d-748d-497c-94ab-10d4647daeba"
export EC_ID="84a11858-c746-49e3-9fe4-f43c3f2bfa63"
export EC_PATH="/infra/sites/default/enforcement-points/default/edge-clusters/$EC_ID"
export EN1_PATH="$EC_PATH/edge-nodes/0"
export EN2_PATH="$EC_PATH/edge-nodes/1"
for v in TZ_VLAN EC_PATH EN1_PATH EN2_PATH; do echo "$v=${!v}"; done

export TZ_VLAN_PATH="/infra/sites/default/enforcement-points/default/transport-zones/$TZ_VLAN"

export TZ_VLAN_PATH="/infra/sites/default/enforcement-points/default/transport-zones/$TZ_VLAN"

BODY='{"display_name":"seg-uplink-vlan19","vlan_ids":["19"],"transport_zone_path":"'"$TZ_VLAN_PATH"'"}'
nsx PATCH /policy/api/v1/infra/segments/seg-uplink-vlan19 "$BODY"
BODY='{"display_name":"seg-uplink-vlan20","vlan_ids":["20"],"transport_zone_path":"'"$TZ_VLAN_PATH"'"}'
nsx PATCH /policy/api/v1/infra/segments/seg-uplink-vlan20 "$BODY"

nsx PATCH /policy/api/v1/infra/tier-0s/t0-mgmt-a '{"display_name":"t0-mgmt-a","ha_mode":"ACTIVE_STANDBY"}'
BODY='{"edge_cluster_path":"'"$EC_PATH"'"}'
nsx PATCH /policy/api/v1/infra/tier-0s/t0-mgmt-a/locale-services/default "$BODY"

export L="/policy/api/v1/infra/tier-0s/t0-mgmt-a/locale-services/default"

BODY='{"type":"EXTERNAL","segment_path":"/infra/segments/seg-uplink-vlan19","edge_path":"'"$EN1_PATH"'","subnets":[{"ip_addresses":["10.1.6.7"],"prefix_len":25}]}'
nsx PATCH "$L/interfaces/e01-vlan19" "$BODY"
BODY='{"type":"EXTERNAL","segment_path":"/infra/segments/seg-uplink-vlan20","edge_path":"'"$EN1_PATH"'","subnets":[{"ip_addresses":["10.1.6.135"],"prefix_len":25}]}'
nsx PATCH "$L/interfaces/e01-vlan20" "$BODY"
BODY='{"type":"EXTERNAL","segment_path":"/infra/segments/seg-uplink-vlan19","edge_path":"'"$EN2_PATH"'","subnets":[{"ip_addresses":["10.1.6.8"],"prefix_len":25}]}'
nsx PATCH "$L/interfaces/e02-vlan19" "$BODY"

# Contôle
nsx GET /policy/api/v1/infra/tier-0s/t0-mgmt-a | jq '{id,ha_mode}'
nsx GET $L | jq '{edge_cluster_path}'
nsx GET $L/interfaces | jq -r '.results[]|[.id,.type,(.subnets[0].ip_addresses|join(","))]|@tsv'
```

**Résultat attendu.** `HTTP 200` sur chaque appel.

<img width="1342" height="540" alt="image" src="https://github.com/user-attachments/assets/1a9e252b-da0c-401c-9c94-8e4d316d7293" />
<img width="1556" height="522" alt="image" src="https://github.com/user-attachments/assets/6ab76708-3ff1-4fc5-a3c7-a662ab50f12d" />


### 3.1.H Configurer BGP

**Objectif.** Activer BGP sur le Tier-0 (ASN local 65003) et établir deux sessions avec les routeurs physiques (ASN 65000).

**Pourquoi.** BGP annonce au réseau physique les préfixes des VPC et apprend les routes externes. Sans session `ESTABLISHED`, la console n'aura aucune route vers les sous-réseaux publics.

**Explication des commandes.**

- `PATCH $L/bgp` active BGP, fixe l'ASN local et active ECMP.
- Chaque `PATCH $L/bgp/neighbors/<id>` déclare un pair : adresse, ASN distant, mot de passe d'authentification et adresses sources (celles des interfaces du T0 sur le VLAN concerné).
- `GET .../status` lit l'état de la session.

```bash
use_mgmt
echo "L=$L"
nsx GET $L/interfaces | jq -r '.results[]|[.id,(.subnets[0].ip_addresses|join(","))]|@tsv'

export L="/policy/api/v1/infra/tier-0s/t0-mgmt-a/locale-services/default"

nsx PATCH $L/bgp '{"enabled":true,"local_as_num":"65003","ecmp":true}'

BODY='{"neighbor_address":"10.1.6.1","remote_as_num":"65000","password":"VMware123!","source_addresses":["10.1.6.7","10.1.6.8"]}'
nsx PATCH $L/bgp/neighbors/tor-vlan19 "$BODY"
BODY='{"neighbor_address":"10.1.6.129","remote_as_num":"65000","password":"VMware123!","source_addresses":["10.1.6.135"]}'
nsx PATCH $L/bgp/neighbors/tor-vlan20 "$BODY"
```

**Résultat attendu.** Les deux sessions passent à `ESTABLISHED` après quelques dizaines de secondes.

<img width="1717" height="540" alt="image" src="https://github.com/user-attachments/assets/3f3838cf-e96b-4da2-9d16-02007e486bc3" />

Une session BGP met souvent 30 à 60 secondes à passer à Established. Lire l'état tout de suite après le PATCH affichera idle ou connect, et ce n'est pas une erreur. Utilisez plutôt cette boucle (six essais, 20 secondes d'écart) :

```bash
nsx GET $L/bgp/neighbors/tor-vlan19/status | jq .
nsx GET $L/bgp/neighbors | jq -r '.results[]?|[.id,.neighbor_address,.remote_as_num]|@tsv'
nsx GET $L/bgp | jq '{enabled,local_as_num,ecmp}'

# Confirmer l'identité du voisin
nsx GET $L/bgp/neighbors/tor-vlan19 | jq '{id,neighbor_address,remote_as_num,source_addresses}'

```

<img width="1476" height="332" alt="image" src="https://github.com/user-attachments/assets/26454247-2c46-4ff4-af51-4d637c7c0447" />
<img width="1917" height="216" alt="image" src="https://github.com/user-attachments/assets/2a283657-9950-4295-985a-28d1fd4afa44" />


### 3.1.I Créer les blocs d'adresses IP du domaine de gestion

**Objectif.** Créer `VPC-EXT-IP-Block` (externe) et `VPC-PTGW-IP-Block` (privé TGW).

**Pourquoi.** Les sous-réseaux VPC reçoivent leurs adresses à partir de ces réserves. Le bloc externe est annoncé en BGP ; le bloc privé TGW sert à l'interconnexion entre VPC.

**Explication des commandes.**

- `GET /policy/api/v1/infra/ip-blocks` liste les blocs existants pour éviter un doublon.
- `PATCH .../ip-blocks/<id>` crée un bloc avec son CIDR ; `visibility` vaut `EXTERNAL` ou `PRIVATE`.

```bash
nsx GET /policy/api/v1/infra/ip-blocks | jq -r '.results[]? | [.id,.display_name,.cidr,.visibility] | @tsv'

nsx PATCH /policy/api/v1/infra/ip-blocks/VPC-EXT-IP-Block '{"display_name":"VPC-EXT-IP-Block","cidr":"10.11.0.0/24","visibility":"EXTERNAL"}'
nsx PATCH /policy/api/v1/infra/ip-blocks/VPC-PTGW-IP-Block '{"display_name":"VPC-PTGW-IP-Block","cidr":"192.168.4.0/24","visibility":"PRIVATE"}'
```

**Résultat attendu.** `HTTP 200` ; les deux blocs apparaissent dans la liste.

<img width="1887" height="457" alt="image" src="https://github.com/user-attachments/assets/fb4ff106-dcb3-443a-8b20-c1f5f51ffde7" />

### 3.1.J Rattacher la Transit Gateway au Tier-0 et définir le profil de connectivité

**Objectif.** Connecter la Transit Gateway au Tier-0 et créer le profil de connectivité qui référence les blocs IP.

**Pourquoi.** Cette étape fait le lien entre les VPC et le réseau physique : sans attachement au Tier-0, les VPC du domaine de gestion n'ont pas de sortie. Le profil indique quels blocs utiliser pour les adresses externes et privées TGW.

**Explication des commandes.**

- `GET $P/transit-gateways/default` lit la Transit Gateway et son chemin.
- `PUT .../attachments/t0-mgmt-a-attachment` relie la TGW au Tier-0 (`connection_path`).
- `PATCH $P/vpc-connectivity-profiles/default` définit le profil : TGW, bloc externe et bloc privé TGW.
- `GET .../tier-0s/t0-mgmt-a/state` vérifie l'état réalisé du Tier-0.

```bash
nsx GET "$P/transit-gateways/default" | jq '{id, display_name, path}'
TGW_PATH=$(nsx GET "$P/transit-gateways/default" 2>/dev/null | jq -r '.path // empty')
[ -z "$TGW_PATH" ] && TGW_PATH="$P_REL/transit-gateways/default"
echo "TGW_PATH=$TGW_PATH"

BODY='{"display_name":"t0-mgmt-a-attachment","connection_path":"/infra/tier-0s/t0-mgmt-a"}'
nsx PUT "$P/transit-gateways/default/attachments/t0-mgmt-a-attachment" "$BODY" | jq '{id, display_name, connection_path}'

BODY='{"display_name":"default","transit_gateway_path":"'"$TGW_PATH"'","external_ip_blocks":["/infra/ip-blocks/VPC-EXT-IP-Block"],"private_tgw_ip_blocks":["/infra/ip-blocks/VPC-PTGW-IP-Block"]}'
nsx PATCH "$P/vpc-connectivity-profiles/default" "$BODY" | jq '{id, display_name, transit_gateway_path, external_ip_blocks, private_tgw_ip_blocks}'

nsx GET /policy/api/v1/infra/tier-0s/t0-mgmt-a/state | jq '.tier0_state // .'
```

**Résultat attendu.** Attachement créé, profil affichant les deux blocs, état du Tier-0 réalisé (équivalent du statut Success de l'interface). Si l'API refuse un champ, listez les attachements existants (`nsx GET $P/transit-gateways/default/attachments`) et comparez avec la documentation de votre version.

<img width="1730" height="532" alt="image" src="https://github.com/user-attachments/assets/734d6189-9499-4d1e-8c7d-3884444f0d8c" />


---
## 3.2 Domaine de charge de travail : création des VPC et rattachement

À partir de cette section, toutes les commandes visent le domaine de charge de travail (`vc-wld01-a` et son NSX).

### 3.2.A Basculer sur le domaine de charge de travail et inventorier l'existant

**Objectif.** Se placer sur le bon NSX et relever le projet, les VPC existants, le profil de connectivité et les blocs IP préconfigurés.

**Pourquoi.** Le manuel s'appuie sur des objets préexistants (profil de connectivité, blocs `dtgw-03a` et `Day0 Private Tgw Ip Block`). Il faut connaître leurs identifiants avant de créer les VPC, et vérifier qu'on n'écrase rien. Ces objets ne doivent être ni modifiés ni supprimés.

**Explication des commandes.**

- `use_wld` positionne `NSX_HOST` sur le NSX du domaine de charge de travail.
- `GET /policy/api/v1/orgs/default/projects` liste les projets ; `GET $P/vpcs` les VPC existants.
- `GET $P/vpc-connectivity-profiles` affiche le profil, sa Transit Gateway et ses blocs IP.
- `jq -r '...|@tsv'` met la sortie en colonnes lisibles.

```bash
use_wld
nsx GET /api/v1/fabric/compute-managers | jq '.results[]|{display_name,server}'
nsx GET /policy/api/v1/orgs/default/projects | jq -r '.results[].id'
nsx GET $P/vpcs | jq -r '.results[]|[.id,.display_name]|@tsv'
nsx GET $P/vpc-connectivity-profiles | jq '.results[]|{id,path,transit_gateway_path,external_ip_blocks,private_tgw_ip_blocks}'
nsx GET $P/ip-blocks 2>/dev/null | jq -r '.results[]?|[.id,.display_name,.cidr]|@tsv'
```

**Résultat attendu.** Le compute manager `vc-wld01-a`, le projet `default`, et un profil de connectivité qui référence une Transit Gateway, le bloc `dtgw-03a` et le bloc `Day0 Private Tgw Ip Block`. Notez l'identifiant du profil (souvent `default`).

<img width="1790" height="342" alt="image" src="https://github.com/user-attachments/assets/944a12ab-1c7f-425e-b2f2-9e4c05e29cce" />


### 3.2.B Créer les VPC et les rattacher au profil de connectivité

**Objectif.** Créer `Corp-VPC` et `Shared SVC - VPC` (avec le CIDR privé `192.168.2.0/24`), puis rattacher chacun au profil de connectivité.

**Pourquoi.** Un VPC par famille d'applications isole les tables de routage et évite les collisions d'adresses. Le rattachement est indispensable : sans lui, la création d'un sous-réseau `Private_TGW` échoue avec l'erreur `612924` (« not supported under isolated VPC without vpc attachment »). L'interface graphique le fait automatiquement, mais pas un simple `PATCH` d'API.

**Explication des commandes.**

- `PROF_PATH=$(nsx GET ... | jq -r '.path')` lit le chemin complet du profil, nécessaire pour l'attachement.
- `PATCH $P/vpcs/<id>` crée le VPC ; `private_ips` définit son préfixe privé.
- `PUT $P/vpcs/<id>/attachments/default` crée l'attachement et le relie au profil via `vpc_connectivity_profile`.
- Les trois `GET` finaux contrôlent les VPC et leurs attachements.

```bash
PROF_ID="default"
PROF_PATH=$(nsx GET "$P/vpc-connectivity-profiles/$PROF_ID" 2>/dev/null | jq -r '.path')
echo "PROF_PATH=$PROF_PATH"       # ne pas continuer si vide ou null

nsx PATCH $P/vpcs/Corp-VPC '{"display_name":"Corp-VPC"}'
nsx PATCH $P/vpcs/Shared-SVC-VPC '{"display_name":"Shared SVC - VPC","private_ips":["192.168.2.0/24"]}'

BODY='{"display_name":"default","vpc_connectivity_profile":"'"$PROF_PATH"'"}'
nsx PUT "$P/vpcs/Corp-VPC/attachments/default" "$BODY"
nsx PUT "$P/vpcs/Shared-SVC-VPC/attachments/default" "$BODY"

nsx GET $P/vpcs | jq -r '.results[]|[.id,.display_name,(.private_ips//[]|join(","))]|@tsv'
nsx GET $P/vpcs/Corp-VPC/attachments | jq .
nsx GET $P/vpcs/Shared-SVC-VPC/attachments | jq .
```

**Résultat attendu.** `PROF_PATH` du type `/orgs/default/projects/default/vpc-connectivity-profiles/default`, `HTTP 200` sur chaque création, deux VPC listés, chacun avec un attachement `default`.

<img width="1771" height="572" alt="image" src="https://github.com/user-attachments/assets/2c599c13-d040-4f6c-8f35-93482c2dcb9b" />

 ##### Vérification 

 ```bash
nsx GET "$P/vpcs" | jq -r '.results[]|[.id,.display_name,(.private_ips//[]|join(","))]|@tsv'
nsx GET "$P/vpcs/Corp-VPC/attachments" | jq '.results[]|{id,vpc_connectivity_profile}'
nsx GET "$P/vpcs/Shared-SVC-VPC/attachments" | jq '.results[]|{id,vpc_connectivity_profile}'
```

<img width="1725" height="455" alt="image" src="https://github.com/user-attachments/assets/b11f0bb2-cba7-4db4-bb6b-977e224e918f" />

## 3.3 Création des trois sous-réseaux

### 3.3.A Créer les sous-réseaux

**Objectif.** Créer `Web-Subnet-Public` (Public), `App-Subnet-TGW` (Private - Transit Gateway, CIDR fixe `172.31.0.176/29`) et `DB-Subnet-Private` (Private - VPC), avec DHCP distribué.

**Pourquoi.** Une application à trois couches expose chaque couche différemment : le Web est joignable depuis l'extérieur, l'application est joignable entre VPC, la base de données reste confinée à son VPC. Le sous-réseau App reçoit un CIDR fixe (le manuel décoche l'allocation automatique) pour que l'adresse reste prévisible.

**Explication des commandes.**

- `WEB`, `APP` et `DB` sont les corps JSON, chacun sur une ligne (voir la règle de collage en 3.0.2).
- `access_mode` vaut `Public`, `Private_TGW` ou `Private`.
- `ipv4_subnet_size: 8` demande 8 adresses (un /29) alloué automatiquement dans le bloc du profil ; `ip_addresses` impose au contraire un CIDR précis.
- `subnet_dhcp_config.mode: DHCP_SERVER` active le DHCP distribué.
- Les guillemets doubles autour de `"$WEB"` conservent le JSON intact.

```bash
WEB='{"display_name":"Web-Subnet-Public","access_mode":"Public","ipv4_subnet_size":8,"subnet_dhcp_config":{"mode":"DHCP_SERVER"}}'
APP='{"display_name":"App-Subnet-TGW","access_mode":"Private_TGW","ip_addresses":["172.31.0.176/29"],"subnet_dhcp_config":{"mode":"DHCP_SERVER"}}'
DB='{"display_name":"DB-Subnet-Private","access_mode":"Private","ipv4_subnet_size":8,"subnet_dhcp_config":{"mode":"DHCP_SERVER"}}'

nsx PATCH "$P/vpcs/Corp-VPC/subnets/Web-Subnet-Public" "$WEB"
nsx PATCH "$P/vpcs/Shared-SVC-VPC/subnets/App-Subnet-TGW" "$APP"
nsx PATCH "$P/vpcs/Shared-SVC-VPC/subnets/DB-Subnet-Private" "$DB"
```

**Résultat attendu.** `HTTP 200` sur les trois appels. Une erreur `612924` signifie que 3.2.B n'a pas été fait pour ce VPC.

<img width="1870" height="520" alt="image" src="https://github.com/user-attachments/assets/b4a9697e-47c3-4993-9e93-0e0335cb434d" />


### 3.3.B Contrôler les CIDR alloués et la passerelle

**Objectif.** Lire les adresses réellement allouées et l'état des sous-réseaux, puis les mémoriser.

**Pourquoi.** Ces CIDR servent à contrôler les adresses DHCP des VM et à construire les groupes NSX. La passerelle d'un sous-réseau VPC se lit dans `advanced_config` ou dans `/status`, et non dans un champ racine `gateway_address` : un `null` à cet endroit est normal tant que le sous-réseau n'est pas réalisé.

**Explication des commandes.**

- `GET $P/vpcs/<vpc>/subnets/<id>` lit la configuration, `GET .../status` l'état réalisé.
- `jq '{id,access_mode,ip_addresses,advanced_config}'` ne garde que les champs utiles.
- `export` mémorise les CIDR pour les étapes suivantes.

```bash
for p in Corp-VPC/subnets/Web-Subnet-Public Shared-SVC-VPC/subnets/App-Subnet-TGW Shared-SVC-VPC/subnets/DB-Subnet-Private; do
  echo "== $p"
  nsx GET "$P/vpcs/$p" 2>/dev/null | jq '{id,access_mode,ip_addresses,advanced_config}'
  nsx GET "$P/vpcs/$p/status" 2>/dev/null | jq .
done

export WEB_CIDR="10.1.8.144/29"
export APP_CIDR="172.31.0.176/29"
export DB_CIDR="192.168.2.0/29"
```

**Résultat attendu.** Web dans le bloc `dtgw-03a` (`10.1.8.144/29` observé), App en `172.31.0.176/29`, DB dans `192.168.2.0/24` (`192.168.2.0/29` observé). Adaptez les trois `export` aux valeurs affichées chez vous.

<img width="1791" height="555" alt="image" src="https://github.com/user-attachments/assets/88a79b2c-1e50-4f2f-b9fb-0001ef7001e8" />


## 3.4 Raccordement des machines virtuelles et External IP

On utilise : `web-01a`, `app-01a` et `db-01a` sont déjà présentes dans `dc-wld01-a` et `cluster-wld01-01a`.

### 3.4.A Ouvrir la session PowerCLI sur le domaine de charge de travail

**Objectif.** Ne se connecter qu'à `vc-wld01-a`.

**Pourquoi.** Si la session reste connectée à `vc-mgmt-a`, une VM du même nom (par exemple une coquille vide créée lors d'un essai précédent) peut être sélectionnée à la place de la vraie, et le raccordement échoue ou touche la mauvaise machine.

**Explication des commandes.** Voir 3.0.4. `$global:DefaultVIServers` liste les connexions actives.

```powershell
Set-PowerCLIConfiguration -DefaultVIServerMode Single -Scope Session -Confirm:$false | Out-Null
Disconnect-VIServer -Server * -Confirm:$false -ErrorAction SilentlyContinue
Connect-VIServer -Server vc-wld01-a.site-a.vcf.lab -User administrator@wld.sso -Password 'VMware123!VMware123!'
$global:DefaultVIServers | Select-Object Name, User
```

**Résultat attendu.** Un seul serveur : `vc-wld01-a`.

<img width="1402" height="600" alt="image" src="https://github.com/user-attachments/assets/ae451507-f812-4a9a-ab73-5200ed52dac2" />


### 3.4.B Sauvegarder l'état initial des cartes réseau

**Objectif.** Enregistrer le réseau d'origine de chaque VM avant toute modification.

**Pourquoi.** Cet enregistrement permet le retour arrière (3.8.B) et sert de preuve de l'état de départ.

**Explication des commandes.**

- `Get-VM ... | Get-NetworkAdapter` liste les cartes réseau des trois VM.
- `Select-Object Parent, Name, NetworkName, Type` garde la VM, la carte, son réseau et son type.
- `Export-Csv` écrit le résultat dans `/tmp/nics-avant.csv`.

```powershell
Get-VM web-01a,app-01a,db-01a | Select-Object Name, PowerState, @{N='Host';E={$_.VMHost.Name}}
Get-VM web-01a,app-01a,db-01a | Get-NetworkAdapter | Select-Object Parent, Name, NetworkName, Type |
  Export-Csv /tmp/nics-avant.csv -NoTypeInformation
Get-VM web-01a,app-01a,db-01a | Get-NetworkAdapter | Select-Object Parent, Name, NetworkName, Type
```

**Résultat attendu.** Trois VM listées, avec leur réseau actuel. Si elles n'existent pas dans `vc-wld01-a`, arrêtez-vous : c'est un problème de laboratoire et non de commande.

<img width="1607" height="601" alt="image" src="https://github.com/user-attachments/assets/ba81c10c-8c2e-4b6e-a614-f28bc226e078" />


### 3.4.C Vérifier la présence des portgroups des sous-réseaux

**Objectif.** Confirmer que vCenter voit un portgroup par sous-réseau.

**Pourquoi.** Chaque sous-réseau VPC est présenté à vCenter comme un portgroup NSX. Tant qu'il n'apparaît pas, la carte réseau d'une VM ne peut pas y être raccordée.

**Explication des commandes.** `Get-VirtualPortGroup` liste les portgroups ; `Where-Object Name -match` filtre sur les trois noms ; `Select-Object Name, Key` affiche le nom et la clé.

```powershell
Get-VirtualPortGroup | Where-Object Name -match 'Web-Subnet-Public|App-Subnet-TGW|DB-Subnet-Private' | Select-Object Name, Key
```

**Résultat attendu.** Trois portgroups (clés observées : `dvportgroup-15048`, `dvportgroup-15054` et `dvportgroup-15056`). Un délai d'une minute est possible après la création des sous-réseaux.

<img width="1912" height="287" alt="image" src="https://github.com/user-attachments/assets/011323f7-ad46-44fc-adaf-aee7c0137944" />


### 3.4.D Raccorder les cartes réseau

**Objectif.** Raccorder la carte 1 de `web-01a` à `Web-Subnet-Public`, celle d'`app-01a` à `App-Subnet-TGW` et celle de `db-01a` à `DB-Subnet-Private`.

**Pourquoi.** C'est ce raccordement qui place les VM dans les VPC et déclenche l'attribution des adresses par le DHCP distribué.

**Explication des commandes.**

- La fonction `Connect-Nic` prend un nom de VM et un nom de portgroup.
- `Get-VirtualPortGroup -Name` retrouve le portgroup ; `Get-NetworkAdapter | Select-Object -First 1` prend la première carte de la VM.
- `Set-NetworkAdapter -Portgroup ... -Confirm:$false` modifie la carte sans demander de confirmation.
- La dernière commande vérifie le réseau et l'état de connexion de chaque carte.

```powershell
function Connect-Nic($vm,$pgName){
  $pg  = Get-VirtualPortGroup -Name $pgName -ErrorAction Stop
  $nic = Get-VM -Name $vm -ErrorAction Stop | Get-NetworkAdapter | Select-Object -First 1
  $nic | Set-NetworkAdapter -Portgroup $pg -Confirm:$false | Select-Object Parent, NetworkName
}
Connect-Nic web-01a 'Web-Subnet-Public'
Connect-Nic app-01a 'App-Subnet-TGW'
Connect-Nic db-01a  'DB-Subnet-Private'

Get-VM web-01a,app-01a,db-01a | Get-NetworkAdapter | Select-Object Parent, NetworkName, @{N='Connected';E={$_.ConnectionState.Connected}}
```

**Résultat attendu.** Chaque VM sur son portgroup, avec `Connected` à `True`. En cas d'erreur « must be managed by the same VC Server », deux vCenter sont connectés : reprenez 3.4.A. En dernier recours, utilisez dans vSphere Client la fonction « Connect VMs » du sous-réseau, chemin validé par le manuel (p. 81 à 93).

<img width="1870" height="217" alt="image" src="https://github.com/user-attachments/assets/2bb6caee-bb36-4519-b5fa-d59bf123b10b" />


### 3.4.E Démarrer les VM et relever leurs adresses IP

**Objectif.** Obtenir l'adresse DHCP de chaque VM et vérifier qu'elle appartient au bon sous-réseau.

**Pourquoi.** Les tests de la section 3.5 utilisent ces adresses. Les relever évite de reposer sur des adresses supposées, ce qui était la cause de nombreux faux échecs.

**Explication des commandes.**

- `Start-VM` démarre les VM (sans erreur si elles tournent déjà) ; `Start-Sleep` laisse le temps à VMware Tools de remonter l'adresse.
- `$_.Guest.IPAddress` liste les adresses vues par VMware Tools ; le filtre `-notlike 'fe80*'` retire les adresses IPv6 locales.
- Les `export` côté bash mémorisent les adresses pour les tests.

```powershell
Start-VM -VM "web-01a","app-01a","db-01a" -ErrorAction SilentlyContinue
Start-Sleep -Seconds 60
Get-VM web-01a,app-01a,db-01a | Select-Object Name, PowerState,
  @{N='IP';E={($_.Guest.IPAddress | Where-Object {$_ -notlike 'fe80*'}) -join ','}}
```

<img width="1402" height="326" alt="image" src="https://github.com/user-attachments/assets/9b00d00e-f88f-4d1f-b61d-24e4b63c8ace" />

```bash
export IP_WEB="10.1.8.147"
export IP_APP="172.31.0.179"
export IP_DB="192.168.2.3"
env | grep -E '^IP_(WEB|APP|DB)='
```

**Résultat attendu.** Web dans `10.1.8.144/29`, App dans `172.31.0.176/29`, DB dans `192.168.2.0/29`. Une adresse vide après quelques minutes : `Restart-VMGuest -VM <vm>` puis nouvelle lecture.

<img width="936" height="337" alt="image" src="https://github.com/user-attachments/assets/114cdb14-daad-4c66-8703-e233d75aea66" />


### 3.4.F Assigner l'External IP à `app-01a` (étape en interface)

**Objectif.** Associer à `app-01a` une adresse externe en NAT 1 pour 1.

**Pourquoi.** Le sous-réseau App est en mode Private - Transit Gateway : sans External IP, `app-01a` n'est pas joignable depuis la console. Cette opération reste en interface car je ne dispose pas d'un chemin d'API fiable.



```bash
use_wld
PORTS="$P/vpcs/Shared-SVC-VPC/subnets/App-Subnet-TGW/ports"
nsx GET "$PORTS" | jq '.results[]|{id,display_name,external_address_binding}'

PORT_ID="default:ffa2180b-b39f-49a7-8a33-f401c5a0a3da"
ALLOC="$P/vpcs/Shared-SVC-VPC/ip-address-allocations/app-01a-ext"

nsx PATCH "$ALLOC" '{"display_name":"app-01a-ext","ip_address_block_visibility":"EXTERNAL","allocation_size":1}'

ALLOC_PATH=$(nsx GET "$ALLOC" | jq -r '.path // empty')
echo "ALLOC_PATH=$ALLOC_PATH"

if [ -n "$ALLOC_PATH" ]; then
  BODY='{"external_address_binding":{"allocated_external_ip_path":"'"$ALLOC_PATH"'"}}'
  nsx PATCH "$PORTS/$PORT_ID" "$BODY"
fi'

nsx GET "$PORTS/$PORT_ID" | jq '.external_address_binding'
export IP_APP_EXT=$(nsx GET "$ALLOC" | jq -r '.allocation_ips // .allocation_ip // empty')
echo "IP_APP_EXT=$IP_APP_EXT"
ping -c 2 "$IP_APP_EXT"
```

**Résultat attendu.** Une ligne External IP associée à `app-01a`.

<img width="1621" height="540" alt="image" src="https://github.com/user-attachments/assets/4414b0b2-6c30-4b8b-900a-50315cb45e35" />


---

## 3.5 Tests de connectivité du manuel (p. 100 à 108)

### 3.5.A Tests depuis la console

**Objectif.** Vérifier l'accès depuis la console (`10.1.10.130`) aux trois couches.

**Pourquoi.** Ces tests prouvent le comportement de chaque mode d'accès. Un test « bloqué » n'est probant que si le test positif correspondant réussit : une VM éteinte ou sans adresse « réussit » tous les tests négatifs. Les fonctions `expect_ok` et `expect_fail` rendent cette lecture explicite.


```bash
ping -c 2 -W 2 10.1.8.147     # web-01a 
ping -c 2 -W 2 $IP_APP_EXT    # app-01a 
ping -c 2 -W 2 192.168.2.3    # db-01a : échec (100 % de perte)
getent hosts web-01a.site-a.vcf.lab app-01a.site-a.vcf.lab
```

**Résultat attendu.** Deux `OK` puis un `OK ... (bloqué comme attendu)`. Si l'un des deux premiers échoue, ne passez pas aux tests SSH et corrigez la connectivité d'abord.

<img width="1022" height="270" alt="image" src="https://github.com/user-attachments/assets/49a37cfc-2eb4-498f-af1f-470cca903ec5" />
<img width="1000" height="265" alt="image" src="https://github.com/user-attachments/assets/82bdbaa9-710b-4088-b670-39791fec77dd" />
<img width="1260" height="210" alt="image" src="https://github.com/user-attachments/assets/b2139250-acb6-4883-a4e0-df748a93b6eb" />
<img width="1082" height="152" alt="image" src="https://github.com/user-attachments/assets/61640f1d-f944-48d7-8be0-23cc7a585cff" />


### 3.5.B Tests depuis `web-01a` et `app-01a`

**Objectif.** Vérifier les flux entre couches.

**Pourquoi.** Cela démontre que la Transit Gateway relie les VPC, que la base de données est invisible hors de son VPC, et que `app-01a` sort par son External IP.

**Explication des commandes.**

- `rsh` est une petite fonction qui ouvre une session SSH en `root` et exécute la commande passée en argument.
- `-o StrictHostKeyChecking=no` évite la question sur l'empreinte de la machine (laboratoire uniquement).
- Le mot de passe `VMware123!VMware123!` est demandé à chaque connexion.

```bash
rsh() { ssh -o StrictHostKeyChecking=no root@"$1" "${@:2}"; }

rsh web-01a.site-a.vcf.lab ping -c 2 -W 2 $IP_APP        # attendu : succes
rsh web-01a.site-a.vcf.lab ping -c 2 -W 2 $IP_DB         # attendu : echec

rsh app-01a.site-a.vcf.lab ping -c 2 -W 2 web-01a.site-a.vcf.lab   # attendu : succes
rsh app-01a.site-a.vcf.lab ping -c 2 -W 2 db-01a.site-a.vcf.lab    # attendu : succes
rsh app-01a.site-a.vcf.lab ping -c 2 -W 2 10.1.10.130              # attendu : succes
```

**Résultat attendu.** Conforme à la matrice du paragraphe 2.5. Le manuel écrit parfois `web-01a.vcf.lab` (p. 103) ; le nom complet de ce laboratoire est `web-01a.site-a.vcf.lab`.

<img width="1295" height="307" alt="image" src="https://github.com/user-attachments/assets/cad5a6c9-5895-4488-b787-b1c8343515cd" />


### 3.5.C Validation applicative sur `web-01a`

**Objectif.** Vérifier que le serveur Web répond après le raccordement.

**Pourquoi.** Le manuel redémarre le système invité de `web-01a` pour relancer Apache, puis teste la page d'accueil et le script CGI `app.py`, qui affiche les VM de l'application. Une réponse correcte confirme la connectivité de bout en bout.

**Explication des commandes.**

- `Restart-VMGuest` redémarre proprement l'OS invité (via VMware Tools).
- `curl -sk` interroge l'URL en HTTPS sans vérifier le certificat ; `-o /dev/null -w "HTTP %{http_code}"` n'affiche que le code HTTP.
- `head -30` limite l'affichage aux trente premières lignes.

```powershell
Restart-VMGuest -VM web-01a
```

<img width="1102" height="241" alt="image" src="https://github.com/user-attachments/assets/08aee0ab-af0f-4604-859e-a66bd722e689" />


```bash
sleep 60
curl -sk -o /dev/null -w "web-01a / : HTTP %{http_code}\n" https://web-01a.site-a.vcf.lab/
curl -sk https://web-01a.site-a.vcf.lab/cgi-bin/app.py | head -30
```

**Résultat attendu.** `HTTP 200`, puis un tableau mentionnant les trois VM. Un `HTTP 000` signifie un échec avant toute réponse (DNS, routage ou VM éteinte) : reprenez 3.5.A.

<img width="1712" height="522" alt="image" src="https://github.com/user-attachments/assets/6d8117bb-62ea-4731-9def-6f87cdf727a7" />


## 3.6 Extension du projet : deux applications statiques hors connexion

### 3.6.A Générer les fichiers sur la console

**Objectif.** Produire les deux applications `app-estiam` et `app-vcf-bases`, chacune avec `index.html`, `style.css` et `app.js`.

**Pourquoi.** Le laboratoire est en circuit fermé : aucune ressource externe (CDN, police Web) ne peut être utilisée. Les applications sont donc entièrement autonomes. Elles servent de charge de test applicative pour le réseau mis en place.

**Explication des commandes.**

- `cat << 'EOF' > fichier` écrit le texte qui suit dans le fichier, sans interpréter les variables (les apostrophes autour de `EOF` le garantissent).
- `mkdir -p` crée les répertoires s'ils n'existent pas.
- `grep -n 'app.js'` confirme que chaque page référence bien son script.

```bash
cat << 'SCRIPT_EOF' > /tmp/create_static_apps.sh
mkdir -p /tmp/apps/app-estiam /tmp/apps/app-vcf-bases

cat << 'EOF' > /tmp/apps/app-estiam/index.html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>ESTIAM-Paris - Projet 4 NSX</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header class="header-estiam">
<h1>ESTIAM-Paris : Projet 4 Réseau NSX</h1>
<p>Conception et automatisation d'une infrastructure réseau multi-applications sur VCF 9</p>
</header>
<main class="main-box">
<h2>Axes pédagogiques et techniques du projet</h2>
<ul>
<li>Gestion des passerelles : Transit Gateway centralisée, cluster NSX Edge et Tier-0 BGP.</li>
<li>Création des réseaux virtuels : isolation multi-VPC et blocs d'adresses IP.</li>
<li>Configuration des segments : sous-réseaux Public, Private-TGW et Private-VPC.</li>
<li>Segmentation et isolation : démontrées par les modes d'accès des sous-réseaux (la micro-segmentation distribuée dépend de la licence).</li>
</ul>
<button id="btn-info" type="button">Afficher l'état de validation</button>
<p id="status-msg" class="status-text"></p>
</main>
<script src="app.js"></script>
</body>
</html>
EOF

cat << 'EOF' > /tmp/apps/app-estiam/style.css
body { font-family: Arial, sans-serif; margin: 0; background: #f8fafc; color: #0f172a; }
.header-estiam { background: #1e3a8a; color: #ffffff; padding: 24px; }
.main-box { max-width: 820px; margin: 24px auto; background: #ffffff; padding: 24px; border: 1px solid #cbd5e1; }
button { background: #0284c7; color: #ffffff; border: none; padding: 10px 16px; cursor: pointer; margin-top: 12px; }
.status-text { margin-top: 12px; font-weight: bold; color: #1e3a8a; }
EOF

cat << 'EOF' > /tmp/apps/app-estiam/app.js
document.getElementById("btn-info").addEventListener("click", function () {
  document.getElementById("status-msg").textContent =
    "Application statique ESTIAM-Paris active sur l'infrastructure NSX VPC (hors connexion).";
});
EOF

cat << 'EOF' > /tmp/apps/app-vcf-bases/index.html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Notions de Base VCF - Projet 4</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header class="header-vcf">
<h1>Notions de Base : Réseau dans VMware Cloud Foundation (VCF)</h1>
<p>Repères essentiels sur VPC, Transit Gateway, Segments, NAT et Microsegmentation</p>
</header>
<main class="main-vcf">
<h2>Concepts clés à maîtriser</h2>
<ul>
<li><strong>VPC :</strong> Réseau virtuel isolé consommé en libre-service dans vCenter.</li>
<li><strong>Transit Gateway :</strong> Hub de connectivité inter-VPC et Nord-Sud (Distributed ou Centralized).</li>
<li><strong>Subnet Size :</strong> Nombre d'IP du segment (8 = /29, 16 = /28).</li>
<li><strong>NAT et External IP :</strong> Default Outbound NAT (SNAT) et translation 1:1 vers l'extérieur.</li>
</ul>
<button id="btn-vcf" type="button">Vérifier le rappel VCF</button>
<p id="vcf-msg" class="vcf-note"></p>
</main>
<script src="app.js"></script>
</body>
</html>
EOF

cat << 'EOF' > /tmp/apps/app-vcf-bases/style.css
body { font-family: Arial, sans-serif; margin: 0; background: #f1f5f9; color: #1e293b; }
.header-vcf { background: #0f766e; color: #ffffff; padding: 24px; }
.main-vcf { max-width: 820px; margin: 24px auto; background: #ffffff; padding: 24px; border: 1px solid #cbd5e1; }
button { background: #0f766e; color: #ffffff; border: none; padding: 10px 16px; cursor: pointer; margin-top: 12px; }
.vcf-note { margin-top: 12px; font-weight: bold; color: #0f766e; }
EOF

cat << 'EOF' > /tmp/apps/app-vcf-bases/app.js
document.getElementById("btn-vcf").addEventListener("click", function () {
  document.getElementById("vcf-msg").textContent =
    "Rappel validé : chaque segment VPC applique la visibilité et les règles NSX correspondantes.";
});
EOF
SCRIPT_EOF
bash /tmp/create_static_apps.sh && ls -la /tmp/apps/app-estiam /tmp/apps/app-vcf-bases
grep -n 'app.js' /tmp/apps/app-estiam/index.html /tmp/apps/app-vcf-bases/index.html
```

**Résultat attendu.** Trois fichiers par répertoire, et une ligne `grep` par `index.html`.

<img width="1492" height="550" alt="image" src="https://github.com/user-attachments/assets/732824f4-4490-4e0d-93df-1974d8c30de1" />


### 3.6.B Copier et publier sur `web-01a`

**Objectif.** Déposer les deux applications dans le répertoire servi par Apache sur `web-01a`.

**Pourquoi.** `web-01a` sert déjà du contenu Web en HTTPS (le manuel le valide) : inutile de créer un autre serveur. Le répertoire racine n'est pas documenté, donc on le découvre d'abord avant de copier.

**Explication des commandes.**

- `grep -rhi "^[[:space:]]*DocumentRoot" /etc/apache2 /etc/httpd` cherche la directive `DocumentRoot` dans les configurations Apache courantes.
- `ssh ... "mkdir -p ..."` crée les deux répertoires cibles sur `web-01a`.
- `scp` copie les fichiers de la console vers `web-01a`.

```bash
ls -l /tmp/apps/app-estiam /tmp/apps/app-vcf-bases

# Vérifier le serveur web qui tourne
ssh root@web-01a.site-a.vcf.lab 'ss -ltnp | grep -E ":(80|443) "; ps -eo pid,args | grep -Ei "[h]ttpd|[a]pache|[n]ginx|[l]ighttpd|[p]ython"; find / -xdev \( -name httpd.conf -o -name apache2.conf -o -name nginx.conf -o -name app.py -o -name "index.htm*" \) 2>/dev/null | head -20'

# Copier les fichiers et dossiers
export DOCROOT="/etc/nginx/html"
ssh root@web-01a.site-a.vcf.lab "mkdir -p $DOCROOT/app-estiam $DOCROOT/app-vcf-bases"
scp /tmp/apps/app-estiam/*    root@web-01a.site-a.vcf.lab:$DOCROOT/app-estiam/
scp /tmp/apps/app-vcf-bases/* root@web-01a.site-a.vcf.lab:$DOCROOT/app-vcf-bases/

# Corriger les droits des fichiers
ssh root@web-01a.site-a.vcf.lab 'cd /etc/nginx/html; ls -ld . app-estiam app-vcf-bases; ls -l app-estiam; chmod 755 app-estiam app-vcf-bases; chmod 644 app-estiam/* app-vcf-bases/*; echo "--- APRES"; ls -ld app-estiam app-vcf-bases; ls -l app-estiam'

# Test
for f in app-estiam app-vcf-bases; do
  for x in index.html style.css app.js; do
    curl -s -o /dev/null -w "$f/$x : HTTP %{http_code}\n" http://web-01a.site-a.vcf.lab/$f/$x
  done
done
```

Le serveur Web est nginx. Il écoute sur les ports 80 et 443, et sa page d'accueil est dans /etc/nginx/html.

- Copie des fichiers et dossiers  : 
<img width="1906" height="442" alt="image" src="https://github.com/user-attachments/assets/61b2710f-4bcb-4ecf-8bbb-6fd0c895aa73" />

- Test avec nginx :
<img width="1507" height="370" alt="image" src="https://github.com/user-attachments/assets/159f9e2a-d64c-4085-ab5e-5fd3dcd83051" />


### 3.6.C Tester les applications

**Objectif.** Confirmer que les six fichiers sont servis et que les pages portent le bon titre.

**Pourquoi.** Un code `200` sur le HTML, le CSS et le JavaScript prouve que l'application est complète et accessible depuis la console à travers le réseau VPC.

**Explication des commandes.** `curl -sk -o /dev/null -w "... %{http_code}"` affiche uniquement le code HTTP de chaque ressource ; `grep -o '<title>.*</title>'` extrait la balise de titre.

```bash
WEB_FQDN="web-01a.site-a.vcf.lab"
curl -s -o /dev/null -w "ESTIAM html : HTTP %{http_code}\n" http://$WEB_FQDN/app-estiam/index.html
curl -s -o /dev/null -w "ESTIAM css  : HTTP %{http_code}\n" http://$WEB_FQDN/app-estiam/style.css
curl -s -o /dev/null -w "ESTIAM js   : HTTP %{http_code}\n" http://$WEB_FQDN/app-estiam/app.js
curl -s -o /dev/null -w "VCF html    : HTTP %{http_code}\n" http://$WEB_FQDN/app-vcf-bases/index.html
curl -s -o /dev/null -w "VCF css     : HTTP %{http_code}\n" http://$WEB_FQDN/app-vcf-bases/style.css
curl -s -o /dev/null -w "VCF js      : HTTP %{http_code}\n" http://$WEB_FQDN/app-vcf-bases/app.js

curl -s http://$WEB_FQDN/app-estiam/index.html    | grep -o '<title>.*</title>'
curl -s http://$WEB_FQDN/app-vcf-bases/index.html | grep -o '<title>.*</title>'
```

**Résultat attendu.** Six lignes `HTTP 200` et deux titres. Le comportement du bouton JavaScript ne se teste pas avec `curl` : ouvrez `https://web-01a.site-a.vcf.lab/app-estiam/` dans le navigateur de la console pour le constater.

<img width="1687" height="601" alt="image" src="https://github.com/user-attachments/assets/25da4aff-5a81-4eb6-a312-709b1b2da272" />

#### Accès à l'interface 

**Site A** : http://web-01a.site-a.vcf.lab/app-estiam/index.html

<img width="1897" height="646" alt="image" src="https://github.com/user-attachments/assets/111b2642-ff16-42aa-a104-939d186575d6" />

**Site B** : 
<img width="1627" height="586" alt="image" src="https://github.com/user-attachments/assets/c69c047a-1094-488d-ab53-76e9acd1510d" />


## 3.7 Isolation et micro-segmentation

### 3.7.A Isolation prouvée par les modes d'accès

**Objectif.** Démontrer l'isolation sans politique de sécurité VPC.

**Pourquoi.** La licence active refuse l'écriture des politiques de sécurité VPC (voir 3.7.C). Le manuel démontre lui-même l'isolation par les modes d'accès : la matrice de tests de 3.5 constitue donc la preuve.

| Couche | Sous-réseau et mode | Exposition prouvée |
|---|---|---|
| Web | `Web-Subnet-Public` (Public) | Joignable directement depuis la console |
| Application | `App-Subnet-TGW` (Private - TGW) | Joignable entre VPC ; depuis la console seulement via l'External IP |
| Base de données | `DB-Subnet-Private` (Private - VPC) | Injoignable depuis la console et depuis `web-01a` ; joignable depuis `app-01a` (même VPC) |

**Statut.** À valider (dépend des résultats de 3.5).

### 3.7.B Annexe optionnelle : groupes et service TCP-8080

**Objectif.** Créer des groupes NSX et un service personnalisé.

**Pourquoi.** Ces objets d'inventaire peuvent exister sans politique de sécurité. Ils préparent une éventuelle micro-segmentation si la licence évolue.

**Explication des commandes.**

- `PATCH /policy/api/v1/infra/services/TCP-8080` définit un service TCP sur le port 8080.
- La fonction `group` construit un groupe contenant une adresse ou un CIDR et refuse de s'exécuter si le CIDR est vide.
- Les CIDR proviennent de l'étape 3.3.B.

```bash
use_wld
BODY='{"display_name":"TCP-8080","service_entries":[{"resource_type":"L4PortSetServiceEntry","id":"tcp-8080","display_name":"tcp-8080","l4_protocol":"TCP","destination_ports":["8080"]}]}'
nsx PATCH /policy/api/v1/infra/services/TCP-8080 "$BODY"

group() {
  local vpc="$1" name="$2" cidr="$3" body
  [ -z "$cidr" ] && { echo "SKIP $vpc / $name : CIDR vide" >&2; return 1; }
  body='{"display_name":"'"$name"'","expression":[{"resource_type":"IPAddressExpression","ip_addresses":["'"$cidr"'"]}]}'
  nsx PATCH "$P/vpcs/$vpc/groups/$name" "$body"
}
group Corp-VPC        grp-web     "$WEB_CIDR"
group Shared-SVC-VPC  grp-app     "$APP_CIDR"
group Shared-SVC-VPC  grp-db      "$DB_CIDR"
group Corp-VPC        grp-console "10.1.10.130"
```

**Résultat attendu.** `HTTP 200` sur chaque création.

<img width="1670" height="577" alt="image" src="https://github.com/user-attachments/assets/58355a58-ff80-4479-b961-b2c20f295834" />


### 3.7.C Documenter la limite de licence

**Objectif.** Produire une preuve que la licence active bloque les politiques de sécurité VPC.

**Pourquoi.** Une limite doit être démontrée pour être acceptée dans un dossier de recette. Le fichier de preuve conserve le code HTTP, le code d'erreur et la licence active.

**Explication des commandes.**

- Le `PATCH` d'une politique vide est la sonde : seul son code de retour importe.
- `2>&1 | tee` envoie sortie standard et erreurs dans le fichier tout en les affichant ; `tee -a` ajoute à la suite.
- `GET /api/v1/licenses` liste les licences installées.

```bash
BODY='{"display_name":"probe-licence","rules":[]}'
nsx PATCH "$P/vpcs/Corp-VPC/security-policies/probe-licence" "$BODY" 2>&1 | tee /tmp/preuve-licence-403.txt
nsx GET /api/v1/licenses 2>/dev/null | jq '.results[]? | {description, quota, expiry}' | tee -a /tmp/preuve-licence-403.txt
```

<img width="1837" height="220" alt="image" src="https://github.com/user-attachments/assets/f657ce0d-28ba-4c4b-95fc-79c9acd6cc46" />


**Résultat attendu.** `HTTP 403` et `error_code 505` avec la licence actuelle. Si la commande était acceptée un jour (autre licence), supprimez la sonde avec `nsx DELETE "$P/vpcs/Corp-VPC/security-policies/probe-licence"`. Le jeu de règles du sujet d'origine (autoriser HTTP vers le Web, SSH depuis la console, refuser le port 8080 et MySQL 3306 vers la base, règle finale de blocage) n'est pas reproduit ici car il n'est pas exécutable avec la licence actuelle. Une substitution possible, à présenter comme telle et non comme du pare-feu distribué NSX, est un pare-feu dans l'invité (`nftables` ou `iptables`) sur `web-01a`.



## 3.8 Vérification globale et retour arrière

### 3.8.A Inventaire des objets créés

**Objectif.** Dresser l'état final de la configuration.

**Pourquoi.** L'inventaire constitue la preuve de livraison et confirme que rien n'a été oublié. La dernière ligne de la boucle est volontairement tolérante : un `403` sur les politiques de sécurité est attendu et doit être documenté, pas masqué.

**Explication des commandes.** `GET .../attachments`, `.../subnets`, `.../groups` listent les objets de chaque VPC ; `head -c 300` limite l'affichage de la réponse sur les politiques de sécurité ; côté PowerShell, `Get-NetworkAdapter` et `Get-VM` relèvent le réseau et l'adresse des VM.

```bash
use_wld
nsx GET $P/vpcs | jq -r '.results[]|[.id,.display_name]|@tsv'
for v in Corp-VPC Shared-SVC-VPC; do
  echo "== $v"
  nsx GET $P/vpcs/$v/attachments 2>/dev/null | jq -r '.results[]?.id'
  nsx GET $P/vpcs/$v/subnets    2>/dev/null | jq -r '.results[]?|[.id,.access_mode,(.ip_addresses//[]|join(","))]|@tsv'
  nsx GET $P/vpcs/$v/groups     2>/dev/null | jq -r '.results[]?.display_name'
  nsx GET $P/vpcs/$v/security-policies 2>&1 | head -c 300
done
```

<img width="1200" height="557" alt="image" src="https://github.com/user-attachments/assets/f6e47d2b-2de9-42c8-a344-5f304125f9a6" />


```powershell
Get-VM web-01a,app-01a,db-01a | Get-NetworkAdapter | Select-Object Parent, NetworkName, @{N='Connected';E={$_.ConnectionState.Connected}}
Get-VM web-01a,app-01a,db-01a | Select-Object Name, PowerState, @{N='IP';E={($_.Guest.IPAddress|Where-Object {$_ -notlike 'fe80*'}) -join ','}}
```

**Résultat attendu.** Deux VPC, un attachement chacun, trois sous-réseaux, les groupes éventuels, trois VM raccordées avec leurs adresses.

<img width="1276" height="502" alt="image" src="https://github.com/user-attachments/assets/8d25983f-e251-4167-bd33-1923009e06e4" />


### 3.8.B Retour arrière

**Objectif.** Remettre le laboratoire dans son état initial, si nécessaire.

**Pourquoi.** Le laboratoire est partagé et réutilisable. La suppression se fait dans l'ordre inverse de la création, car NSX refuse de supprimer un objet dont un autre dépend (un sous-réseau encore connecté à une VM, par exemple).

**Procédure et explication des commandes.**

1. Libérez l'External IP d'`app-01a` en interface (App-Subnet-TGW, Configure, External IPs, UNASSIGN).
2. Remettez les cartes réseau sur leur réseau d'origine avec le fichier créé en 3.4.B : `Import-Csv` relit le fichier, puis `Set-NetworkAdapter` rétablit chaque carte.
3. Supprimez groupes, sous-réseaux, attachements, VPC et service avec `DELETE`. Les boucles parcourent les identifiants lus dans NSX.

```powershell
Import-Csv /tmp/nics-avant.csv | ForEach-Object {
  $pg = Get-VirtualPortGroup -Name $_.NetworkName
  Get-VM -Name $_.Parent | Get-NetworkAdapter -Name $_.Name | Set-NetworkAdapter -Portgroup $pg -Confirm:$false
}
```

```bash
use_wld
for v in Corp-VPC Shared-SVC-VPC; do
  for g in $(nsx GET $P/vpcs/$v/groups 2>/dev/null | jq -r '.results[]?.id'); do nsx DELETE $P/vpcs/$v/groups/$g; done
  for sn in $(nsx GET $P/vpcs/$v/subnets 2>/dev/null | jq -r '.results[]?.id'); do nsx DELETE $P/vpcs/$v/subnets/$sn; done
  nsx DELETE $P/vpcs/$v/attachments/default
  nsx DELETE $P/vpcs/$v
done
nsx DELETE /policy/api/v1/infra/services/TCP-8080
```

Ne touchez ni au profil de connectivité, ni à `dtgw-03a`, ni à `Day0 Private Tgw Ip Block` : ils préexistent et le manuel en dépend.



### 3.8.C Nettoyage des objets créés lors d'essais précédents

**Objectif.** Retirer les objets créés par erreur sur le mauvais domaine ou avec d'autres noms lors de tentatives antérieures.

**Pourquoi.** Des VPC ou des VM vides laissés sur le laboratoire encombrent l'inventaire et prêtent à confusion (deux VM de même nom sur deux vCenter). Il faut lister avant de supprimer et vérifier le domaine visé.

**Explication des commandes.** `echo $NSX_HOST` confirme le NSX ciblé ; `GET $P/vpcs` liste les VPC ; `Get-VM ... | Select-Object` affiche le nombre de vCPU, la mémoire et le système d'exploitation, ce qui permet de reconnaître une VM vide (sans OS) créée par un script. `Remove-VM` est volontairement commenté : la suppression suit la vérification.

```bash
echo "$NSX_HOST"
nsx GET $P/vpcs | jq -r '.results[]|[.id,.display_name]|@tsv'
# Anciens VPC eventuels : Three-Tier-VPC et Static-Apps-VPC (sous-reseaux web, app, db, estiam, vcf-basics ; groupes grp-*)
```

```powershell
# Connecte uniquement a vc-mgmt-a
Get-VM estiam-web-01a,vcf-basics-01a,web-01a,app-01a,db-01a -ErrorAction SilentlyContinue |
  Select-Object Name, PowerState, NumCpu, MemoryGB, @{N='OS';E={$_.Guest.OSFullName}}
# Suppression uniquement apres verification, et seulement sur vc-mgmt-a :
# Remove-VM -VM <nom> -DeletePermanently -Confirm:$false
```

Ne supprimez jamais les VM `web-01a`, `app-01a` et `db-01a` de `vc-wld01-a`.



---
# Partie 4 : Recette, exploitation et qualité

## 4.1 Critères d'acceptation

Le projet est considéré comme réussi lorsque tous les critères suivants sont remplis.

| N° | Critère | Preuve attendue |
|---|---|---|
| C1 | Deux VPC existent, chacun attaché au profil de connectivité | Sortie de `GET $P/vpcs` et des attachements (3.2.B) |
| C2 | Trois sous-réseaux existent avec les modes Public, Private - TGW et Private - VPC | Sortie de 3.3.B |
| C3 | Les CIDR obtenus sont conformes au plan d'adressage | Tableau du paragraphe 2.3 comparé à 3.3.B |
| C4 | `web-01a`, `app-01a` et `db-01a` sont raccordées au bon portgroup et ont une adresse du bon sous-réseau | Sorties de 3.4.D et 3.4.E |
| C5 | `app-01a` possède une External IP et répond depuis la console | Capture de 3.4.F, ping de 3.5.A |
| C6 | La matrice des flux du paragraphe 2.5 est respectée, avec contrôle positif avant chaque test négatif | Sortie de 3.5.A et 3.5.B |
| C7 | `cgi-bin/app.py` répond en `HTTP 200` | Sortie de 3.5.C |
| C8 | Les deux applications statiques sont servies (`HTTP 200` sur six fichiers) | Sortie de 3.6.C |
| C9 | La limite de licence sur les politiques de sécurité VPC est documentée | `/tmp/preuve-licence-403.txt` |
| C10 | L'inventaire final est conservé | Sortie de 3.8.A |

## 4.2 Dépannage

| Symptôme | Cause probable | Remède |
|---|---|---|
| `Required request body is missing` (`HTTP 400`, `error_code 220`), puis `command not found` sur le JSON | Commande `nsx ... '{json}'` collée sur plusieurs lignes, coupée par le terminal | Stocker le JSON dans une variable d'une ligne : `BODY='{...}'`, puis `nsx PATCH "$chemin" "$BODY"` |
| `VPC subnet ... with mode Private_TGW not supported under isolated VPC without vpc attachment` (`error_code 612924`) | Le VPC n'est pas rattaché à un profil de connectivité | Faire 3.2.B (attachement `default`) avant de créer le sous-réseau |
| `gateway_address` vaut `null` | Mauvais champ (la passerelle se lit dans `advanced_config` ou `/status`), ou sous-réseau non réalisé car VPC non rattaché | Rattacher le VPC, puis relire `.../status` (3.3.B) |
| `The DistributedPortGroupImpl ... must be managed by the same VC Server` | Deux vCenter connectés, `Get-VM` renvoie une VM du mauvais vCenter | Mode `Single`, déconnexion de tout, connexion à `vc-wld01-a` seulement (3.0.4 et 3.4.A) |
| `ping` ou `nc` sans réponse, `curl` à `HTTP 000` | VM inexistantes, vides (sans OS), adresses supposées, ou mauvais domaine | Utiliser les VM du WLD, relever les vraies adresses, tests avec contrôle positif (3.4 et 3.5) |
| `HTTP 403`, `error_code 505` sur les politiques de sécurité | Licence `VMware Cloud Foundation (cores)` | Documenter (3.7.C) et démontrer l'isolation par les modes d'accès (3.7.A) |
| Portgroups des sous-réseaux absents dans vCenter | Sous-réseaux récents ou NSX non relié à `vc-wld01-a` | Attendre une minute, vérifier 3.0.3 |
| Session BGP qui n'atteint pas `ESTABLISHED` | Mot de passe, adresse source ou ASN incorrects, VLAN d'uplink non relié | Comparer avec 3.1.H et vérifier les interfaces du Tier-0 |
| Apache ne répond plus après le raccordement | Service à relancer | `Restart-VMGuest -VM web-01a` (3.5.C) |

## 4.3 Sécurité et bonnes pratiques

- **Mots de passe.** Ceux de ce document (`VMware123!VMware123!`, `VMware123!`) sont propres au laboratoire de formation. En production, utilisez un coffre de secrets et ne laissez jamais de mot de passe dans un historique de commandes ou un dépôt.
- **Certificats.** L'option `curl -k` et `StrictHostKeyChecking=no` désactivent la vérification d'identité des serveurs. Elles sont acceptables dans un laboratoire fermé, pas en production.
- **Compte `root` en SSH.** Il est utilisé ici pour la simplicité du laboratoire. En production, préférez des comptes nominatifs, l'authentification par clé et le principe du moindre privilège.
- **Ordre et vérification.** Terminez chaque étape par sa commande de contrôle avant de passer à la suivante. Une erreur silencieuse est plus coûteuse à corriger en aval.
- **Suppressions.** Listez toujours avant de supprimer, vérifiez le domaine visé (`echo $NSX_HOST`) et ne supprimez jamais les objets préexistants du laboratoire (profil de connectivité, blocs `dtgw-03a` et `Day0 Private Tgw Ip Block`).
- **Traçabilité.** Conservez les sorties des commandes de contrôle : elles forment le dossier de preuves de la recette.

## 4.4 Risques et limites

| Risque ou limite | Effet | Mesure |
|---|---|---|
| Licence refusant les politiques de sécurité VPC | La micro-segmentation distribuée ne peut pas être démontrée | Isolation par modes d'accès, preuve de licence (3.7) |
| Noms de champs JSON propres à la version de NSX | Certaines commandes peuvent renvoyer un `HTTP 400` | Lire le message d'erreur, confronter à la documentation d'API de la version |
| Nom du NSX du domaine de charge de travail non documenté | Mauvaise cible d'API | Confirmer avec les favoris du navigateur et `nslookup` (3.0.2) |
| Étapes du Module 1 non exécutées lors de la mise au point | Statut « à valider » | Les rejouer ou vérifier l'existant avant de s'y fier |
| External IP attribuée en interface | Étape non scriptée | Contrôle optionnel par l'API, à valider |
| Laboratoire hors connexion | Impossible d'installer un outil manquant | Vérification des outils en 3.0.1 |

## 4.5 Évolutions possibles

- Activer la micro-segmentation distribuée dès qu'une licence l'autorise, en reprenant les groupes et le service `TCP-8080` de 3.7.B.
- Regrouper les blocs de commandes en scripts idempotents versionnés, avec journalisation des sorties.
- Reprendre les appels d'API dans un outil d'infrastructure as code pour déployer d'autres VPC.
- Traiter le Module 3 du manuel (projets, locataires, contrôle d'accès par rôle, quotas).
- Ajouter une supervision des sessions BGP et de l'état des Edge.

## 4.6 Conclusion

Ce dossier présente une démarche complète pour construire, en ligne de commande, un réseau multi-applications sur VMware Cloud Foundation 9 : cadrage et objectifs, cours sur les notions utilisées, architecture, procédure commentée étape par étape, tests de recette et exploitation. Il montre que chaque action de l'interface se traduit en appels d'API ou en commandes PowerCLI vérifiables, et que l'isolation attendue d'une application trois tiers peut être démontrée par les modes d'accès des sous-réseaux, même lorsque la licence limite les politiques de sécurité.

---

# Annexes

## Annexe A : Glossaire des sigles

| Sigle | Signification |
|---|---|
| API | Application Programming Interface |
| ASN | Autonomous System Number (numéro de système autonome) |
| BGP, eBGP | Border Gateway Protocol, BGP externe entre deux ASN différents |
| CIDR | Classless Inter-Domain Routing (notation `adresse/longueur du masque`) |
| DHCP | Dynamic Host Configuration Protocol |
| DFW | Distributed Firewall (pare-feu distribué NSX) |
| ECMP | Equal-Cost Multi-Path |
| Edge | Nœud NSX qui héberge les services centralisés |
| Geneve | Protocole d'encapsulation de l'overlay NSX |
| HA | High Availability (haute disponibilité) |
| NAT, SNAT | Network Address Translation, NAT de la source |
| SDN | Software-Defined Networking |
| TEP | Tunnel Endpoint |
| TGW | Transit Gateway |
| T0 | Tier-0 (routeur logique Nord-Sud) |
| VLAN | Virtual Local Area Network |
| VPC | Virtual Private Cloud |
| VRF | Virtual Routing and Forwarding |
| vNIC | Carte réseau virtuelle |
| WLD | Workload Domain (domaine de charge de travail) |

## Annexe B : Références dans le manuel HOL-2704-02-VCF-L

| Sujet | Pages du manuel |
|---|---|
| Topologie cible et CIDR indicatifs | p. 17 |
| Création des VPC | p. 59 à 65 |
| Création et configuration des sous-réseaux | p. 66 à 80 |
| Raccordement des VM aux sous-réseaux | p. 81 à 93 |
| External IP d'`app-01a` | p. 97 à 99 |
| Tests de connectivité et modes d'accès | p. 100 à 104 |
| Validation applicative (`cgi-bin/app.py`) | p. 105 à 108 |
| Suppression du bloc `Day0 Private TGW IP Block` du domaine de gestion | p. 51 |

## Annexe C : Fiche de recette

À compléter lors de l'exécution (colonnes « Obtenu » et « Visa »).

| Test | Commande ou action | Attendu | Obtenu | Visa |
|---|---|---|---|---|
| T1 | 3.2.B, attachements | Deux VPC attachés | | |
| T2 | 3.3.A et 3.3.B | Trois sous-réseaux, CIDR conformes | | |
| T3 | 3.4.D | Trois VM sur le bon portgroup | | |
| T4 | 3.4.E | Adresses dans les bons CIDR | | |
| T5 | 3.4.F | External IP sur `app-01a` | | |
| T6 | 3.5.A, console vers `web-01a` | Succès | | |
| T7 | 3.5.A, console vers `app-01a` | Succès | | |
| T8 | 3.5.A, console vers `db-01a` | Bloqué | | |
| T9 | 3.5.B, `web-01a` vers `app-01a` | Succès | | |
| T10 | 3.5.B, `web-01a` vers `db-01a` | Bloqué | | |
| T11 | 3.5.B, `app-01a` vers `web-01a`, `db-01a`, console | Succès | | |
| T12 | 3.5.C, `cgi-bin/app.py` | `HTTP 200` | | |
| T13 | 3.6.C, six fichiers des applications | `HTTP 200` | | |
| T14 | 3.7.C, preuve de licence | `HTTP 403`, `error_code 505` | | |
| T15 | 3.8.A, inventaire | Conforme au plan | | |
