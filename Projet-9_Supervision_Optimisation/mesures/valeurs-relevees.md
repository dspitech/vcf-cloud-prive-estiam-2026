# Valeurs relevées

Valeurs mesurées pendant les deux Hands-on Labs (9 décembre 2026).

## 1. Cluster cluster-wld01-01a (VCF Operations)

| Indicateur | Valeur |
|---|---|
| Hôtes | 3 sur 3 en marche (esx-05a, esx-06a, esx-07a), DRS et HA activés |
| Alertes | Critical 0, Immediate 0, Warning 1, Info 0 |
| Capacité restante | 32 % (76,86 Go), 24 VM, contrainte : Memory Demand |
| Temps restant | > 1 an |
| Utilisation CPU | 14,38 % (12,29 à 22,23 % sur la période) |
| Contention CPU | 0,26 à 0,49 % |
| Pire CPU Ready | 2,03 % |
| Utilisation mémoire | 57,87 % |
| Host Usage mémoire | ~33,9 à ~57,4 Go |
| Demand Workload mémoire | 69,05 à 72,26 % |
| Contention mémoire / ballooning | 0 % / 0 Ko |
| IOPS / débit stockage | 2 079,6 IOPS / 26,16 Mo/s |
| Latence disque | 2,27 ms |
| Réseau | 28,4 Mo/s, paquets perdus 0 % |

## 2. Réseau de l'hôte esx-05a

| Indicateur | Valeur |
|---|---|
| Débit émis | 506 à 21 768 Ko/s (pic au démarrage des VM de test) |
| Débit reçu max | ~1 949 Ko/s |
| Paquets perdus (émis / reçus) | 0 / 0 |

## 3. Stockage

| Indicateur | Valeur |
|---|---|
| Alertes stockage | 2 Warning par jour, 0 critique, 0 immédiate |
| Capacité vSAN | ~2,5 To utilisés sur ~6,3 To |
| Santé vSAN | 2 clusters entre 81 et 100 |
| Types | 2 clusters HCI, 2 ESA, 0 OSA |
| Latence vSAN | ~3,3 ms pour 250 à 1 300 IOPS |

## 4. esxtop sur esx-05a

### CPU (au repos)

| Indicateur | Valeur |
|---|---|
| Worlds / VM / vCPU | 2 514 / 8 / 20 |
| PCPU USED moyen | 41 % |
| PCPU UTIL moyen | 43 % |
| %RDY des VM | < 5 % pour toutes |

### Test CPU : VM perf-01a (4 vCPU, stress-ng 5 min)

| vCPU | %USED avant | %USED pendant | %RUN pendant |
|---|---|---|---|
| vcpu-0 | 0,14 | 103,35 | 100,01 |
| vcpu-1 | 0,32 | 99,48 | 100,03 |
| vcpu-2 | 0,18 | 99,42 | 99,99 |
| vcpu-3 | 0,24 | 99,47 | 99,99 |

%WAIT : 99,6-99,8 % avant, 0 % pendant. %RDY : 0,00 à 0,04 % pendant. PCPU USED moyen de l'hôte : 59 % pendant le test.

### Mémoire

| Indicateur | Valeur |
|---|---|
| PMEM | 81 918 Mo (vmk 684, other 44 213, free 37 020) |
| VMKMEM state | high (aucune pression) |
| PSHARE | 492 Mo partagés, 318 Mo économisés |
| SWAP / ZIP / MEMCTL | 0 / 0 / 0 |

### Test disque : fio (lecture séquentielle 4k, iodepth 64)

| Mesure (vmhba2, NVMe vSAN) | Avant | Pendant |
|---|---|---|
| Commandes/s | 328,19 | 14 083,57 |
| Lectures/s | 16 | 13 604,82 |
| Lecture (Mo/s) | 2,53 | 56,16 |
| DAVG | 0,59 ms | 0,87 ms |
| KAVG | 0 ms | 0 ms |

Vue par VM pendant le test : perf-01a à 41 780 commandes/s, 163,21 Mo/s en lecture, latence 1,28 ms.

## 5. Mémoire configurée et consommée par VM

| VM | Configurée (Mo) | Consommée (Mo) |
|---|---|---|
| Client0 | 16 464 | 1 352 |
| vna-wld01-02a | 8 278 | 7 674 |
| vks-01 | 8 257 | 2 871 |
| harbor-trivy | 4 408 | 321 |
| perf-01a | 4 164 | 2 109 |
| argocd | 2 358 | 330 |
| web-01a | 2 097 | 234 |
| harbor-redis | 1 328 | 155 |

## 6. VMmark 4.1

| Élément | Valeur |
|---|---|
| Exécution dans le lab | 1 tile, charge Standby, 120 s : 6 phases PASS, 0 FAIL |
| Fichier de référence (5 tiles) | 3,91 @ 5 Tiles (Applications 4,69, Infrastructure 0,78) |

## 7. VCF Health et Diagnostics

| Élément | Valeur |
|---|---|
| Findings actifs | 1 : ESX_AdmissionControl_KB_318075 (Best Practice, Immediate), sur cluster-mgmt-01a et cluster-wld01-01a |
| Catalogue | 890 règles |
| Findings historiques | aucun |
| Instance instance-a | Good |
| Certificats | 28 actifs, 0 problème |
| NTP, DNS, vCenter, ESX, vSAN, NSX | 0 problème |
| Hôtes ESX | 7, tous Connected |
| Cluster VCF Operations | ONLINE, 1 nœud (BDD libre 87,65 %), 1 Cloud Proxy (indisponibilité 0 %), 27 adaptateurs |
| Log Management | 0 alerte |
