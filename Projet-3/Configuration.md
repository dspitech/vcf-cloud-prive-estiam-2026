# Projet 3 : Automatisation du déploiement des machines virtuelles

| Information | Détail |
|---|---|
| **Titre** | Automatisation du déploiement des machines virtuelles avec VCF Automation |
| **Auteur** | Jihane FATHI (Équipe 3) |
| **Date de publication** | 16 décembre 2026 |
| **Dernière mise à jour** | 22 décembre 2026 |
| **Version** | 1.1.0 |
| **Statut** | deuxième publication |
| **Type de document** | Laboratoire technique |
| **Environnement** | VMware Cloud Foundation (VCF), lab HOL-2711-24-VCF-L |
| **Licence** | MIT |

---

## Sommaire

- [Présentation du projet](#présentation-du-projet)
- [1. Introduction et objectifs](#1-introduction-et-objectifs)
- [2. Environnement et architecture](#2-environnement-et-architecture)
- [3. Module 2 : création et gestion des VM](#3-module-2--création-et-gestion-des-vm)
- [4. Module 4 : compréhension du YAML](#4-module-4--compréhension-du-yaml)
- [5. Module 5 : création des blueprints](#5-module-5--création-des-blueprints)
- [6. Automatisation du déploiement Linux](#6-automatisation-du-déploiement-linux)
- [7. Configuration CPU, RAM et stockage](#7-configuration-cpu-ram-et-stockage)
- [8. Personnalisation cloud-init et diagnostic](#8-personnalisation-cloud-init-et-diagnostic)
- [9. Windows et Sysprep : limites](#9-windows-et-sysprep--limites)
- [10. Tests et bilan des objectifs](#10-tests-et-bilan-des-objectifs)
- [11. Conclusion](#11-conclusion)
- [12. Annexes](#12-annexes)
- [Table des figures](#table-des-figures)

---

## Présentation du projet

**Projet 3 : Automatisation du déploiement des machines virtuelles.** L'objectif est de mettre en place un système de création automatique de VM Linux et Windows.

| Objectif | Réalisation | État | Section |
|---|---|---|---|
| Création de blueprints | `hol-simple-vm` et `projet3-linux-cloudinit` | Réussi pour Linux | 5 et 6 |
| Paramétrage CPU, RAM et stockage | VM Classes et Storage Class | Partiel pour le stockage | 7 |
| Personnalisation avec cloud-init | Déclarée dans le YAML, non appliquée dans Ubuntu | Non validé | 8 |
| Personnalisation avec Sysprep | Aucune image Windows disponible | Non réalisé | 9 |
| Tests de déploiement | Création et connexion SSH sous Linux | Réussi pour Linux | 10 |

Le document distingue les résultats démontrés, les tentatives de personnalisation et les limites de l'environnement. Les captures sont des preuves authentiques du laboratoire, regroupées par étape. Les doublons identiques sont omis.

---

## 1. Introduction et objectifs

Dans une infrastructure virtualisée, créer manuellement chaque machine virtuelle entraîne des tâches répétitives et des écarts de configuration. Ce projet étudie l'automatisation du provisionnement avec VMware Cloud Foundation Automation dans le laboratoire HOL-2711-24-VCF-L. Il s'agit de définir les ressources dans des blueprints YAML, de déployer les VM de manière reproductible et de contrôler leur fonctionnement.

L'énoncé demande quatre résultats : création de blueprints, paramétrage CPU/RAM/stockage, personnalisation Linux avec cloud-init et Windows avec Sysprep, puis tests de déploiement. Les modules 2, 4 et 5 ont servi de progression pratique. Une deuxième session a permis de créer le blueprint `projet3-linux-cloudinit`.

| Exigence | Résultat constaté |
|---|---|
| Blueprints | Créés et validés pour Linux |
| CPU/RAM | 2 vCPU, 4 GiB ou 8 GiB selon la classe |
| Stockage | Storage Class configurée, taille du disque non démontrée |
| Cloud-init | Déclaré dans le YAML, non appliqué dans Ubuntu |
| Sysprep | Non réalisé : pas d'image Windows disponible |
| Tests | Création et connexion Linux réussies |

## 2. Environnement et architecture

La plateforme utilise VCF Automation et le service VM du Supervisor.

| Composant | Valeur |
|---|---|
| Projet | `new-scitech-app` |
| Namespace | `ns-new-scitech-app-7hmlb` |
| Image | `ubuntu-24-04-gold-ovf` |
| VM Classes | `best-effort-small`, `best-effort-medium` |
| Politique de stockage | `vsan-default-storage-policy` |
| Ressource Kubernetes | `VirtualMachine` |

**Chaîne fonctionnelle :**

```mermaid
flowchart LR
    A[Blueprint Design] --> B[Namespace existant]
    B --> C[CCI.Supervisor.Resource]
    C --> D[Déploiement]
    D --> E[VM sur vSphere]
    E --> F[Vérification console ou SSH]
```

*Figure 1. Environnement VMware Hands-on Labs au lancement du TP.*
Cette capture situe la plateforme utilisée pour les exercices.

*Figure 2. Accès aux outils du laboratoire.*
Le raccourci vers VCF Automation permet d'ouvrir l'environnement de déploiement.

*Figure 3. Écran de connexion à VCF Automation.*
L'authentification donne accès au projet et aux services de VM.

## 3. Module 2 : création et gestion des VM

### 3.1 Accéder au service VM

Ouvrir VCF Automation puis la zone Virtual Machine Service. Repérer le namespace et la liste des machines virtuelles avant de commencer.

*Figure 4. Navigation vers Virtual Machine Service.*
Repérage du service de machines virtuelles.

*Figure 5. Liste des VM et commandes de création.*
Le service fournit les actions de gestion des VM.

### 3.2 Sélectionner les paramètres

Créer une VM Ubuntu depuis l'image disponible. Choisir la classe, le stockage et le réseau autorisés. Confirmer le déploiement puis contrôler la présence de la VM dans la liste.

*Figure 6. Assistant de création de VM.*
Sélection de l'image et des paramètres de la machine.

*Figure 7. Choix de l'image et de la classe de VM.*
Les ressources sont définies via les classes proposées.

*Figure 8. Configuration complémentaire de la VM.*
Vérification des paramètres avant création.

*Figure 9. Récapitulatif du déploiement.*
Contrôle des ressources créées.

*Figure 10. Liste des machines virtuelles.*
La VM apparaît dans l'environnement.

### 3.3 Vérifier l'accès réseau et SSH

Un premier accès direct à l'adresse privée a expiré. Un Load Balancer a ensuite été configuré pour exposer SSH sur le port 22. Le terminal a finalement permis une connexion à Ubuntu.

*Figure 11. Premier essai SSH non abouti.*
La connexion directe à l'adresse privée expire.

```
holuser@console:~$ ssh holuser@172.30.0.67
ssh: connect to host 172.30.0.67 port 22: Connection timed out
```

*Figure 12. Accès au service Load Balancer.*
Le réseau est configuré pour publier le port SSH.

*Figure 13. Paramétrage du Load Balancer.*
Port TCP 22 vers la VM.

*Figure 14. Service réseau créé.*
Le Load Balancer apparaît dans la liste.

*Figure 15. Détails du Load Balancer.*
La publication SSH est visible.

*Figure 16. Session SSH réussie sur Ubuntu.*
La connexion au système invité valide l'accès réseau.

## 4. Module 4 : compréhension du YAML

Le module 4 montre comment une configuration graphique devient un manifeste YAML. Les propriétés essentielles sont `apiVersion`, `kind`, `metadata` et `spec`. La VM `vm-tlqk` a été créée avec Ubuntu 24.04 et la classe `best-effort-medium` (2 vCPU, 8 GiB).

- *Figure 17.* Présentation des paramètres de VM dans le module 4.
- *Figure 18.* Sélection de la VM de démonstration.
- *Figure 19.* Choix de la classe best-effort-medium.
- *Figure 20.* Revue du manifeste Kubernetes YAML.
- *Figure 21.* VM vm-tlqk affichée dans la liste.
- *Figure 22.* YAML de la VM après déploiement.

Ces éléments montrent le passage de la configuration guidée à une définition déclarative.

## 5. Module 5 : création des blueprints

### 5.1 Préparer le YAML et créer le blueprint

Ouvrir le fichier exemple `Simple VM Service VM.yaml` dans VS Code. Dans Blueprint Design, choisir **NEW FROM > Blank canvas**, nommer `hol-simple-vm`, sélectionner `new-scitech-app` et créer le canevas.

*Figure 23. Exemple de structure YAML dans le manuel.*
Le fichier sert de référence pour les ressources du blueprint.

*Figure 24. Fichiers YAML disponibles dans VS Code.*
Repérage du fichier Simple VM Service VM.yaml.

*Figure 25. Ouverture de Blueprint Design.*
Accès à l'éditeur de blueprints.

*Figure 26. Création depuis un canevas vierge.*
Choix Blank canvas.

*Figure 27. Nom et projet du blueprint.*
Création de hol-simple-vm.

*Figure 28. Éditeur Blueprint Design.*
Configuration du namespace.

*Figure 29. Code YAML du blueprint.*
Définition de la VM et du Load Balancer.

### 5.2 Résoudre une erreur et déployer

Une référence `outputs.sshCommand` pointait vers `LoadBalancer` sans ressource correctement déclarée, d'où l'erreur de validation. Le YAML complet a été repris et le déploiement a réussi, suivi d'une connexion SSH.

*Figure 30. Fenêtre de lancement du déploiement.*
Nom du déploiement et version Current Draft.

*Figure 31. Déploiement réussi du premier blueprint.*
Résultat positif de création des ressources.

*Figure 32. Connexion au système Ubuntu.*
Le terminal confirme l'accès à la VM.

*Figure 33. Condition de préparation du bootstrap côté VMware.*
Cette condition ne prouve pas que cloud-init a personnalisé Ubuntu.

## 6. Automatisation du déploiement Linux

Dans une nouvelle session, un blueprint dédié nommé `projet3-linux-cloudinit` a été créé. Le namespace existant a été référencé par `CCI.Supervisor.Namespace`, puis une ressource `CCI.Supervisor.Resource` a été ajoutée. Le manifeste `VirtualMachine` cible Ubuntu 24.04 avec `best-effort-small` et `vsan-default-storage-policy`.

```yaml
formatVersion: 2
inputs: {}
resources:
  CCI_Supervisor_Namespace_1:
    type: CCI.Supervisor.Namespace
    properties:
      name: ns-new-scitech-app-7hmlb
      existing: true
  CCI_Supervisor_Resource_1:
    type: CCI.Supervisor.Resource
    properties:
      context: ${resource.CCI_Supervisor_Namespace_1.id}
      manifest:
        apiVersion: vmoperator.vmware.com/v1alpha3
        kind: VirtualMachine
        metadata:
          name: projet3-ubuntu
        spec:
          className: best-effort-small
          imageName: ubuntu-24-04-gold-ovf
          powerState: PoweredOn
          storageClass: vsan-default-storage-policy
```

Le code ci-dessus restitue le squelette de déploiement documenté. La configuration cloud-init est présentée séparément dans la section 8.

- *Figure 34.* Canevas du nouveau blueprint.
- *Figure 35.* Propriétés du namespace.
- *Figure 36.* Association de la ressource Supervisor.
- *Figure 37.* Accès au projet et au namespace.
- *Figure 38.* YAML du namespace existant.
- *Figure 39.* Déclaration de la ressource VirtualMachine.
- *Figure 40.* Code complet du blueprint.
- *Figure 41.* Formulaire de déploiement du blueprint.
- *Figure 42.* Déploiement lancé.
- *Figure 43.* VM projet3-ubuntu en état Ready.
- *Figure 44.* Premier diagnostic cloud-init.
- *Figure 45.* Blueprint avec le bloc cloudInit.
- *Figure 46.* Manifeste réel de la VM contenant write_files.
- *Figure 47.* Condition VirtualMachineBootstrapReady et ressources matérielles.

## 7. Configuration CPU, RAM et stockage

La classe `best-effort-small` a été utilisée pour `projet3-ubuntu` (2 vCPU, 4 GiB). La classe `best-effort-medium` avait été sélectionnée dans le module 4 (2 vCPU, 8 GiB). La politique `vsan-default-storage-policy` a été renseignée dans le manifeste. Une faute de frappe dans cette valeur a causé un premier *Create Failed*, corrigé avant le déploiement *Create Successful*.

| VM | Classe | CPU | RAM | Stockage |
|---|---|---|---|---|
| **projet3-ubuntu** | best-effort-small | 2 vCPU | 4 GiB | vsan-default-storage-policy |
| **vm-tlqk** | best-effort-medium | 2 vCPU | 8 GiB | Politique du lab |

La capacité du disque n'a pas été confirmée par une preuve de type `lsblk` ou `Get-Disk` : le critère de dimensionnement du stockage reste partiellement démontré.

## 8. Personnalisation cloud-init et diagnostic

Le blueprint contenait un bloc `bootstrap.cloudInit.cloudConfig` demandant le hostname `projet3-ubuntu` et la création de `/tmp/projet3.txt`. Le test du blueprint et le déploiement ont réussi, mais la personnalisation attendue n'a pas été observée dans Ubuntu.

```yaml
bootstrap:
  cloudInit:
    cloudConfig:
      hostname: projet3-ubuntu
      write_files:
        - path: /tmp/projet3.txt
          permissions: '0644'
          content: |
            Projet 3
            Personnalisation automatique avec cloud-init
```

### 8.1 Activation et contrôle

Le premier statut était `disabled`, car le fichier `/etc/cloud/cloud-init.disabled` était présent. Après renommage du marqueur, nettoyage de l'état cloud-init et redémarrage, la datasource OVF a été détectée, mais le résultat est resté `degraded done`.

*Figure 48. Présence du fichier cloud-init.disabled.* Le marqueur désactive cloud-init.

```
holuser@console:~$ ls -l /etc/cloud/cloud-init.disabled
-rw-r--r-- 1 root root 132 Jan  9  2025 /etc/cloud/cloud-init.disabled
```

*Figure 49. Journal ds-identify avant redémarrage.* Cloud-init était désactivé au démarrage précédent.

```
holuser@console:~$ sudo cat /run/cloud-init/ds-identify.log | tail -30
[up 1.19s] ds-identify
disabled by marker file /etc/cloud/cloud-init.disabled
[up 1.19s] returning 2
...
```

*Figure 50. Cloud-init actif avec avertissement après redémarrage.* Le statut `done` ne signifie pas une personnalisation réussie.

```
holuser@console:~$ cloud-init status --wait --long
status: done
extended_status: degraded done
boot_status_code: enabled-by-generator
last_update: Thu, 01 Jan 1970 00:00:28 +0000
detail: DataSourceOVF [seed=com.vmware.guestInfo]
errors: []
recoverable_errors:
WARNING:
        - Unhandled non-multipart (text/x-not-multipart) userdata: 'b'{"networks":null,"websoc'...'
holuser@console:~$ cat /tmp/projet3.txt
cat: /tmp/projet3.txt: No such file or directory
```

### 8.2 Diagnostic de la datasource

Les journaux ont signalé « Unhandled non-multipart (text/x-not-multipart) userdata ». Le module `write_files` était disponible, mais ignoré faute de configuration applicable. VMware Tools fonctionnait et l'environnement OVF était accessible.

*Figure 51. Statut degraded done et avertissement user-data.* Le format reçu n'est pas reconnu comme cloud-config.

*Figure 52. Permissions du fichier user-data.txt.* La lecture du fichier est réservée à root.

```
holuser@console:~$ ls -l /var/lib/cloud/instance/user-data.txt
-rw------- 1 root root 350 Dec 13 18:00 /var/lib/cloud/instance/user-data.txt
holuser@console:~$ head -c 100 /var/lib/cloud/instance/user-data.txt
head: cannot open '/var/lib/cloud/instance/user-data.txt' for reading: Permission denied
```

- *Figure 53.* Vérification des règles sudo. Les permissions administrateur sont examinées.
- *Figure 54.* Informations d'instance retournées par cloud-init. Datasource OVF et hostname `console` visibles.
- *Figure 55.* Journaux cloud-init : données non interprétées. Le fichier cloud-config est vide.
- *Figure 56.* Analyse de l'exécution des modules cloud-init. Les modules ont été exécutés, mais pas la personnalisation attendue.
- *Figure 57.* Module write_files ignoré. Aucune configuration applicable n'est fournie.
- *Figure 58.* Module write_files présent dans cloud.cfg. Le module est disponible dans l'image Ubuntu.
- *Figure 59.* Service VMware Tools actif. Le service `open-vm-tools` fonctionne.
- *Figure 60.* Environnement OVF transmis à Ubuntu. Une propriété user-data est présente.

### 8.3 Analyse du contenu OVF

La propriété user-data OVF, décodée en Base64, contenait 350 octets de JSON avec des clés réseau et environnement, sans le texte `projet3`. Cette observation explique l'avertissement, sans établir avec certitude le composant responsable du problème de bootstrap.

*Figure 61. Identification du format JSON.* La donnée OVF décodée a une taille de 350 octets.

*Figure 62. Recherche des paramètres projet3 dans le JSON.* Aucune chaîne `projet3` n'a été trouvée.

> **Conclusion cloud-init :** la configuration est déclarée dans le blueprint et présente dans le manifeste de la VM, mais la création automatique du fichier `/tmp/projet3.txt` et le hostname demandé ne sont pas validés. La VM ne doit pas être présentée comme personnalisée avec succès.

## 9. Windows et Sysprep : limites

La liste VM Images accessible dans le laboratoire proposait Ubuntu et Photon OS, sans image Windows Server. Il n'a donc pas été possible de préparer une image Windows avec Sysprep ni de tester un déploiement Windows. Pour compléter cet objectif, il faudrait un environnement Windows Server autorisé, VMware Tools, une image généralisée avec Sysprep et un mécanisme de personnalisation tel qu'un fichier `unattend.xml`.

*Figure 63. Catalogue VM Images dans VCF Automation.*
Le catalogue accessible ne présente pas de template Windows utilisable.

## 10. Tests et bilan des objectifs

| Test | Preuve / résultat | État |
|---|---|---|
| Création VM Ubuntu | VM Ready / Powered On | Réussi |
| YAML Module 4 | Manifeste consulté | Réussi |
| Blueprint hol-simple-vm | Create Successful | Réussi |
| SSH | Terminal Ubuntu accessible | Réussi |
| Blueprint projet3-linux-cloudinit | TEST Successful | Réussi |
| Déploiement projet3-linux-cloudinit-test2 | Create Successful | Réussi |
| CPU / RAM | 2 vCPU / 4 GiB | Réussi |
| Stockage | Storage Class configurée | Partiel |
| Cloud-init | Fichier attendu absent | Non validé |
| Windows / Sysprep | Image absente | Non réalisé |

Les preuves doivent être interprétées au bon niveau : *TEST Successful* valide le blueprint, *Create Successful* valide la création des ressources et *Ready* confirme l'état de la VM. Seule la vérification dans Ubuntu permettrait de valider la personnalisation.

## 11. Conclusion

Ce projet a permis de mettre en place des blueprints YAML, de configurer les ressources matérielles et de réussir des déploiements automatisés de VM Ubuntu dans VMware Cloud Foundation Automation. Les exercices des modules 2, 4 et 5 ont fourni une progression logique allant de la création guidée à l'automatisation déclarative et à la validation des déploiements. Les incidents LoadBalancer et Storage Class ont été corrigés. La personnalisation cloud-init a fait l'objet d'une investigation technique approfondie, mais n'a pas abouti à la création automatique du fichier de test. La partie Windows/Sysprep n'a pas pu être réalisée dans le catalogue disponible. Le projet atteint donc l'objectif de déploiement automatisé Linux, mais pas l'ensemble des objectifs initiaux.

## 12. Annexes

Les captures suivantes complètent le parcours. Les doublons binaires identiques ne sont pas reproduits. Les captures de diagnostic et d'erreur sont conservées afin de retracer les tests, sans les présenter comme des réussites.

### Annexe A : ressources et réseau

- *Figure A.1.* Détail des ressources VM (capture 11)
- *Figure A.2.* YAML de la VM du module 2 (capture 12)
- *Figure A.3.* Détails réseau du Load Balancer (capture 16)

### Annexe B : vérifications cloud-init

- *Figure A.4.* Statut cloud-init sur une première VM (capture 37)

```
holuser@virtual-machine-1-ab8f4f9149:~$ cloud-init status --long
status: disabled
extended_status: disabled
boot_status_code: disabled-by-generator
detail: Cloud-init disabled by cloud-init-generator
errors: []
recoverable_errors: {}
```

- *Figure A.5.* Paramètres de démarrage Linux (capture 38)
- *Figure A.6.* Service cloud-init-local (capture 39) : `inactive (dead)`
- *Figure A.7.* Diagnostic datasource Linux (capture 40) : « No ds found [mode=search, notfound=disabled]. Disabled cloud-init »

### Annexe C : blueprints et manifestes

- *Figure A.8.* Code YAML du premier blueprint (capture 41)
- *Figure A.9.* Propriétés du blueprint (capture 42)
- *Figure A.10.* Options du manifeste (capture 44)
- *Figure A.11.* Fenêtre de la propriété spec (capture 45)
- *Figure A.12.* YAML du blueprint cloné (capture 46)
- *Figure A.13.* Code du blueprint dans l'éditeur (capture 47)
- *Figure A.14.* Configuration YAML détaillée (capture 48)
- *Figure A.15.* Manifeste YAML consulté (capture 50)

### Annexe D : informations cloud-init complémentaires

- *Figure A.16.* Informations cloud-init supplémentaires (capture 78)
- *Figure A.17.* Fin des données cloud-init (capture 79)

---

## Table des figures

| Figures | Thème | Section |
|---|---|---|
| 1 à 3 | Environnement et connexion | 2 |
| 4 à 16 | Création des VM, Load Balancer et SSH | 3 |
| 17 à 22 | YAML du module 4 | 4 |
| 23 à 33 | Premier blueprint | 5 |
| 34 à 47 | Blueprint `projet3-linux-cloudinit` | 6 |
| 48 à 62 | Diagnostic cloud-init | 8 |
| 63 | Catalogue d'images | 9 |
| A.1 à A.17 | Compléments | 12 |

---

*Note de confidentialité : une capture de diagnostic contenant une empreinte de mot de passe a été écartée de l'annexe. Les captures identiques ont été dédupliquées.*

*Sources : captures authentiques fournies par l'étudiante, manuel du laboratoire HOL-2711-24-VCF-L, documentation VMware VM Operator et VMware Cloud Foundation Automation. Aucun visuel de résultat n'a été inventé.*