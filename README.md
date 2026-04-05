# OpenClaw - Terraform GCP VM

Infrastructure VM sur Google Cloud Platform avec déploiement automatisé via Terraform.

## Architecture

Une VM en **europe-west1** avec accès SSH uniquement, isolée dans son propre VPC.

| Ressource | Nom | Description |
|-----------|-----|-------------|
| **VPC** | openclaw-vpc | Réseau virtuel isolé |
| **Subnet** | openclaw-subnet | 10.1.0.0/24 |
| **Firewall** | openclaw-allow-ssh | Port 22 uniquement |
| **VM** | vm-openclaw | Debian 12, e2-medium |

## Prérequis

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- Compte Google Cloud Platform (GCP)
- Clé SSH configurée

## Déploiement

```bash
# Configurer les credentials GCP
export GOOGLE_APPLICATION_CREDENTIALS="/chemin/vers/service-account.json"

# Créer le fichier de variables
cp terraform.tfvars.example terraform.tfvars
```

Éditer `terraform.tfvars` :

```hcl
project_id     = "votre-projet-gcp"
ssh_public_key = "ssh-ed25519 AAAA... user@host"
```

```bash
# Déployer l'infrastructure
terraform init
terraform plan
terraform apply
```

## Structure du projet

```
.
├── main.tf              # Infrastructure GCP (VPC, firewall, VM)
├── variables.tf         # Variables Terraform
├── provider.tf          # Provider Google Cloud
├── outputs.tf           # Outputs Terraform
└── terraform.tfvars     # Valeurs des variables (non commité)
```

## Sécurité

**Fichiers sensibles** (non commités) :

- `terraform.tfvars` - Variables Terraform
- `*.tfstate` - État Terraform
- `*.json` - Clés de service GCP

## Commandes utiles

```bash
terraform plan          # Prévisualiser les changements
terraform apply         # Appliquer les changements
terraform destroy       # Supprimer l'infrastructure
terraform output        # Afficher les outputs
```

## Accès SSH

```bash
ssh david@<IP_PUBLIQUE>
```

L'IP publique est affichée après `terraform apply` ou via `terraform output instance_ip`.
