# Identités, rôles et gouvernance – VCF Automation

Lab HOL-2711-21-VCF-L, organisation MedTech.

## Organisation et quotas

| Paramètre | Valeur |
|---|---|
| Type | All Apps |
| Quota zone z-wld-a | 30 GHz CPU / 50 Go RAM (réservations 1 GHz / 1 Go) |
| Stockage | vSAN Default Storage Policy, 250 Go |
| Réseau | distributed-vlan-connection-wld-a |

## Fournisseur d'identité

Custom LDAP (OpenLDAP) : auth.vcf.lab, port 30389, base DN dc=vcf,dc=lab. 6 groupes et 12 utilisateurs importés.

## Rôles

| Groupe ou compte | Rôle |
|---|---|
| MedTech-admins | Organization Administrator |
| MedTech-catalog-users, -developers, -org-members, -support-users, -users | Organization User |
| medtech.project | Project Administrator |
| MedTech-developers | Project Advanced User |
| MedTech-users | Project User |

## Politiques

| Politique | Portée | Paramètres |
|---|---|---|
| Lease Policy | Projet next-big-medtech-app | Bail 1 jour, total 5 jours, grâce 1 jour, mode Hard |
| Project Day 2 Policy | Projet, rôle Member | Power On et Power Off uniquement |
| Org Admin Day 2 Policy | Organisation | Actions Day 2 des administrateurs |
| project-iaas-policy | Projet | IaaS Resource |
