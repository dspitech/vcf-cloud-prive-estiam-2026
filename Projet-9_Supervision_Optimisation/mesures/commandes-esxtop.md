# Commandes esxtop utilisées

esxtop affiche en temps réel la consommation d'un hôte ESX (CPU, mémoire, disque, réseau).

## Accès

```sh
ssh root@esx-05a
esxtop
```

## Vues

| Touche | Vue |
|---|---|
| `c` | CPU |
| `m` | Mémoire |
| `d` | Adaptateurs disque |
| `u` | Périphériques disque |
| `v` | Disque par VM |
| `n` | Réseau |
| `p` | Gestion de l'énergie |
| `x` | vSAN |

## Commandes d'affichage

| Commande | Effet |
|---|---|
| `h` | Aide |
| `V` | Afficher seulement les VM |
| `e` + GID | Déplier une VM (voir chaque vCPU et thread) |
| `L` + 25 | Élargir la colonne NAME |
| `U` / `R` / `N` | Trier par %USED / %RDY / GID |

## Colonnes CPU à surveiller

| Colonne | Signification | Repère |
|---|---|---|
| `%USED` | Temps CPU utilisé | ~100 % = un cœur complet |
| `%RUN` | Temps d'exécution | — |
| `%WAIT` | Temps d'attente (inactif ou E/S) | élevé au repos |
| `%RDY` | Prêt mais en attente d'un cœur | < 5 % par vCPU |
| `PCPU USED(%)` | Charge de chaque cœur physique | proche de 100 % = saturation |

## Mémoire

| Indicateur | Repère |
|---|---|
| `VMKMEM state` | high = aucune pression ; soft, hard, low = pression |
| `SWAP`, `ZIP`, `MEMCTL` | doivent rester à 0 |

## Disque

| Colonne | Repère |
|---|---|
| `DAVG` | Latence du périphérique, < 10 ms |
| `KAVG` | Latence du noyau, proche de 0 |
| `GAVG` | Latence vue par la VM (DAVG + KAVG) |

## Réseau

| Colonne | Repère |
|---|---|
| `%DRPTX`, `%DRPRX` | Paquets perdus, doivent rester à 0 |

## Tests de charge lancés dans la VM perf-01a

```sh
./stress-cpu.sh        # stress-ng sur 4 CPU pendant 5 minutes
sh fio-seqreads.sh     # fio : lecture séquentielle 4k, iodepth 64, 1 Go
```
