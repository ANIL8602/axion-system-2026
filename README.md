# AXION SYSTEM 2026

<div align="center">

![Axion System 2026 architecture](assets/axion-architecture.svg)

**Azure Infrastructure as Code | Terraform Modules | Pre-Production Environment**

[Repository](https://github.com/ANIL8602/axion-system-2026) · [Terraform Documentation](https://developer.hashicorp.com/terraform) · [Azure Documentation](https://learn.microsoft.com/azure/)

</div>

## Overview

Axion System 2026 is a Terraform-based Azure infrastructure project. It separates environment configuration from reusable infrastructure modules so that Azure resources can be described in smaller, reusable components.

The currently committed environment folder is `environment/preprod`. Its configuration calls modules for:

- Azure Resource Group
- Virtual Network
- Subnet
- Public IP
- Linux Virtual Machine (including NIC and Network Security Group resources)
- Azure Database for PostgreSQL Flexible Server

> **Project scope:** This README describes the Terraform configuration currently present in this repository. It does not claim that the infrastructure has been deployed successfully.

## Architecture

```mermaid
flowchart TD
    A[Terraform CLI] --> B[environment/preprod]
    B --> C[Resource Group module]
    B --> D[Virtual Network module]
    B --> E[Subnet module]
    B --> F[Public IP module]
    B --> G[Virtual Machine module]
    B --> H[PostgreSQL Flexible Server module]
    C --> I[Azure Resource Group]
    D --> J[Azure VNet]
    E --> K[Azure Subnet]
    F --> L[Public IP]
    G --> M[Linux VM + NIC + NSG]
    H --> N[Azure PostgreSQL Flexible Server]
```

## Technology stack

| Area | Technology |
|---|---|
| Cloud provider | Microsoft Azure |
| Infrastructure as Code | Terraform |
| Provider | `hashicorp/azurerm` 5.6.0 |
| Compute | Azure Linux Virtual Machine (Ubuntu 22.04 image reference) |
| Networking | VNet, Subnet, Public IP, NIC, NSG |
| Database | Azure Database for PostgreSQL Flexible Server |

## Repository structure

```text
.
├── environment/
│   └── preprod/
│       ├── main.tf
│       ├── provider.tf
│       ├── variables.tf
│       └── .terraform.lock.hcl
├── modules/
│   ├── azurerm_resource_group/
│   ├── azurerm_virtual_network/
│   ├── azurerm_subnet/
│   ├── azurerm_public-ip/
│   ├── azurerm_virtual_machine/
│   └── azurerm_postgresql_flexible_server/
├── assets/
│   └── axion-architecture.svg
└── README.md
```

## How the configuration is organized

- **Environment layer:** `environment/preprod/main.tf` passes environment-specific values into the modules.
- **Module layer:** Each module owns a specific Azure resource group or resource family.
- **Iteration:** Several modules use Terraform `for_each` to create resources from maps.
- **Provider:** The pre-production configuration declares AzureRM provider version 5.6.0.

## Run locally

### 1. Prerequisites

Install and configure:

- Terraform CLI
- Azure CLI
- An Azure subscription with permission to create the resources in this project

Sign in to Azure:

```bash
az login
az account show
```

### 2. Open the environment folder

```bash
cd environment/preprod
```

### 3. Initialize and validate

```bash
terraform init
terraform fmt -check -recursive
terraform validate
```

### 4. Provide environment values securely

The configuration declares input variables. Supply the required values through a local, untracked `terraform.tfvars` file or another approved secret-management method. Do not commit passwords or other secrets.

### 5. Review the plan

```bash
terraform plan
```

Only apply after checking the target subscription, resource names, network exposure, and estimated cost:

```bash
terraform apply
```

## Security notes

- The current VM module defines an inbound SSH rule with source `*`. Restrict SSH to a trusted public IP, VPN, or managed access path before deploying.
- Keep PostgreSQL administrator passwords and VM credentials out of Git.
- The PostgreSQL module currently enables public network access. Configure restrictive firewall/network rules before using it.
- Review Azure costs and region/SKU availability before provisioning.

## Current project notes

- The repository currently contains a `preprod` environment directory; separate dev/qa/prod environments are not shown in the current tree.
- No Azure DevOps pipeline file is present at the repository root in the inspected tree. Run the documented Terraform commands locally unless you add a pipeline.
- Deployment status is not asserted by this documentation.

## Author

**Anil Kumar Kushwaha**

- GitHub: [@ANIL8602](https://github.com/ANIL8602)
- Portfolio: [DevOps Portfolio](https://anil8602.github.io/anil-devops-portfolio/)
- LinkedIn: [Connect](https://www.linkedin.com/in/anil2003/)
