# Règles du pare-feu distribué NSX (vDefend)

NSX Manager du domaine de gestion, lab HOL-2770-03-ANS-L. Stratégie VMware Validated Solution en trois niveaux.

## Préparation

| Action | Résultat |
|---|---|
| Pare-feu distribué sur cluster-mgmt-01a | Off → On |
| Groupe VCF-Created-Virtual-Machines (8 VM de gestion) dans la liste d'exclusion | Retiré, plus aucune VM exclue |

## Niveau 1 – Infrastructure (politique VCF Fleet)

| ID | Règle | Service | Action |
|---|---|---|---|
| 2025 | VCF Fleet → DNS | DNS-TCP, DNS-UDP | Allow |
| 2029 | VCF Fleet → NTP | NTP | Allow |
| 2030 | VCF Fleet → DHCP | DHCP | Allow |
| 2028 | VCF Fleet → Active Directory | Active Directory | Allow |
| 2024 | Active Directory → VCF Fleet | Active Directory | Allow |
| 2027 | VCF Fleet → Log | VCF_LOG | Allow |
| 2026 | VCF Fleet Lockdown | DNS, NTP, DHCP, LOG vers Any | Drop |

## Niveau 2 – Environment (37 règles)

| Politique | Règles |
|---|---|
| VCF Fleet Environment | 7 |
| VCF Fleet Management | 12 |
| VCF Management Domain | 9 |
| VCF WLD W01 | 9 |

Exemples : BASTION JH → VCF Fleet, TOOLS → VCF (HTTPS, SSH), Any → VCF Automation (HTTPS), sauvegardes.

## Niveau 3 – Application (35 règles)

| Politique | Règles |
|---|---|
| VCF Operations | 9 |
| Management | 11 |
| WLD W01 | 12 |
| Default Layer3 | 3 |

Exemples : FLEET OPS → FLEET (HTTPS), accès vCenter, flux entrants et sortants des ESXi de gestion.

## Journalisation

Option « Activate Logging For All Rules » activée sur toutes les politiques Environment et Application.

## Synthèse

82 règles distribuées, 11 politiques (Application 4, Environment 4, Infrastructure 2, Ethernet 1).
