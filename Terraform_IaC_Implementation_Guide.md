# Terraform IaC Implementation Guide
## AIS Landing Zone — Project Flow
**Audience:** Integration Architect (new to team)  
**Scope:** End-to-end guide — GitHub repo setup → module structure → environment config → CI/CD pipeline → first deployment  
**Date:** July 2026

---

## HOW TO READ THIS GUIDE

This guide follows one straight line: from an empty GitHub repository to a working DEV environment with APIM, Service Bus, Key Vault, and Logic Apps deployed by a CI/CD pipeline. Every file shown is real — copy it, fill in the values marked `# TODO`, and it will work.

The guide is in five parts:

1. **Concepts first** — what Terraform is and how it fits here (skip if you know Terraform)
2. **GitHub repository setup** — create the repo, branch rules, environments
3. **Terraform file structure** — every file, what it does, what goes in it
4. **CI/CD pipeline** — GitHub Actions workflows per environment
5. **First deployment walkthrough** — step by step from zero to DEV running

---

## PART 1 — CONCEPTS (What Terraform Does Here)

### What Terraform is

Terraform is a tool that reads `.tf` files you write, compares them against what actually exists in Azure, and creates/updates/deletes Azure resources to make reality match your files. Every Azure resource — a Key Vault, a Service Bus namespace, a subnet — is described in a `.tf` file. No one creates anything by clicking in the Azure portal.

```
You write .tf files  →  terraform plan (shows what will change)  →  terraform apply (makes it happen)
```

### Why one repository, three layers

The same Terraform code deploys to non-prod and prod. The only difference between them is the values — resource names, SKU sizes, feature flags. Those values live in `terraform.tfvars` files, one per layer deployment. The code itself never changes between environments.

```
shared-foundation/nonprod/terraform.tfvars   ← "10.162.7.0/24, nonprod subnets"
shared-foundation/prod/terraform.tfvars      ← "separate prod IP range"

platform/nonprod/terraform.tfvars            ← "Developer APIM SKU, Standard SB"
platform/prod/terraform.tfvars               ← "Premium APIM SKU, Premium SB"
```

Same code → different values → different environments. This guarantees PROD is not a surprise — it is exactly what ran in the non-prod layer.

### What "state" means

Terraform keeps a record of everything it has created — called the **state file**. It lives in an Azure Storage Account (not on anyone's laptop). Every time you run Terraform it reads the state, checks Azure, and works out what needs to change. Each layer has its own state file — foundation, platform, and each integration — so changes to one layer never touch another.

### What modules are

Instead of writing the same APIM configuration for both nonprod and prod, you write it once as a **module** and call it from each layer's `main.tf`. A module is just a folder of `.tf` files with input variables and output values.

```
modules/api-management/      ← written once
platform/nonprod/main.tf     ← calls the module with nonprod values (Developer SKU)
platform/prod/main.tf        ← calls the same module with prod values (Premium SKU)
```

### Three-layer architecture — why it matters

This is the most important concept in the repo design. The AIS platform has three distinct layers that must be kept separate:

```
Layer 1 — shared-foundation    Spoke VNet, subnets, NSGs, peering
                               Deployed once per subscription
                               Everything else depends on this

Layer 2 — platform             Shared AIS services: APIM, Key Vault,
                               Service Bus namespace, Event Grid domain
                               Deployed once, shared by ALL integrations
                               Reads Layer 1 outputs

Layer 3 — integrations         Per-integration resources: Logic App
                               workflows, Function Apps, specific queues,
                               specific APIM API definitions
                               One folder per integration
                               Deployed independently
                               Reads Layer 2 outputs
```

**Why not put everything in one folder?**

If all 6 integrations and the shared platform live in one `main.tf`, every deployment touches everything. A change to one Logic App triggers a plan across all APIM policies, all queues, all Function Apps. This slows delivery, increases risk, and means teams cannot work independently.

With three layers:
- A change to integration A does not touch integration B
- Platform resources (APIM, Key Vault) deploy and stabilise once — integrations build on top
- Adding a new integration = add one new folder, no changes to platform layer
- Each layer has its own state file and its own pipeline

**How layers communicate**

Each layer exposes outputs. The next layer reads them via `terraform_remote_state`:

```
Layer 1 outputs → subnet IDs, VNet ID, resource group name
Layer 2 reads Layer 1 outputs → knows which subnet to inject APIM into
Layer 2 outputs → APIM ID, Key Vault ID, Service Bus namespace name
Layer 3 reads Layer 2 outputs → knows where to register its API, which namespace to add queues to
```

---

### IPAM, Hub-Spoke, and What Terraform Actually Creates

This is important to understand before writing a single line of Terraform.

**What IPAM means**

IPAM (IP Address Management) is the process the platform networking team uses to track which IP ranges are already in use across all Azure networks in the organisation. When they provide a range — such as `10.162.7.0/24` — they are **reserving** it in their register to prevent another team from using the same IPs. They have not created anything in Azure. Creating the VNet with that range is your responsibility via Terraform.

**What already exists vs what you create**

```
ALREADY EXISTS — Platform team owns, do not recreate
─────────────────────────────────────────────────────
Hub VNet
  ├── Azure Firewall / NVA
  ├── ExpressRoute / VPN Gateway
  ├── Central Private DNS Zones
  └── Management and monitoring resources

YOU CREATE — via Terraform in flow-landing-zone repo
─────────────────────────────────────────────────────
Spoke VNet  (10.162.7.0/24  — IPAM allocated range)
  ├── snet-apim-flow-nonprod-gwc
  ├── snet-app-flow-nonprod-gwc
  ├── snet-pe-flow-nonprod-gwc
  ├── snet-runner-flow-nonprod-gwc
  └── snet-data-flow-nonprod-gwc
  └── VNet Peering request → Hub  (you create this side only)
                                   Platform team accepts their side
```

Platform resources are never recreated by Terraform. They are referenced as **read-only data sources** — Terraform reads their IDs and names but does not manage them.

**Where the spoke VNet lives**

The spoke VNet sits in a dedicated network resource group, separate from application resource groups:

```
flow-nonprod subscription
│
├── rg-flow-network-gwc     ← Spoke VNet, subnets, NSGs, UDRs
│                              (shared across DEV, SIT, UAT)
│
├── rg-flow-dev-gwc         ← DEV application resources
├── rg-flow-sit-gwc         ← SIT application resources
└── rg-flow-uat-gwc         ← UAT application resources
```

The network resource group is kept separate because the VNet is shared across all three non-prod environments and has different access control requirements from application resources.

**The peering handshake — a manual step**

VNet peering requires both sides to accept. Terraform creates the peering request from the spoke side. The platform team must then accept it on the hub side — this is a manual action they perform, not something Terraform can do on your behalf. Factor this into your Phase 2 timeline — raise the peering request as soon as the spoke VNet is deployed, and allow 1–2 business days for the platform team to accept.

Until the peering is accepted, the spoke has no connectivity to the hub firewall, DNS zones, or ExpressRoute. No private endpoint DNS resolution will work until this handshake is complete.

---

## PART 2 — GITHUB REPOSITORY SETUP

### Step 1 — Create the repository

In your GitHub organisation:

```
Repository name:  flow-landing-zone
Visibility:       Private
Default branch:   main
Add .gitignore:   Terraform  (GitHub provides this template)
```

The `.gitignore` template for Terraform excludes `.terraform/` directories, `*.tfstate` files, and `*.tfvars` files that may contain local secrets from being committed.

### Step 2 — Branch protection rules

Go to **Settings → Branches → Add rule** for branch name pattern `main`:

- [x] Require a pull request before merging
- [x] Require approvals: **1** (senior reviewer from the project team)
- [x] Require status checks to pass before merging — add: `validate`
- [x] Require branches to be up to date before merging
- [x] Do not allow bypassing the above settings

### Step 3 — GitHub Environments

Go to **Settings → Environments** and create four environments:

| Environment Name | Protection Rules |
|-----------------|-----------------|
| `dev` | None (auto-deploys on merge to main) |
| `sit` | Required reviewer: QA lead |
| `uat` | Required reviewer: Integration Architect |
| `prod` | Required reviewer: Platform Admin; wait timer: 5 minutes |

### Step 4 — GitHub Secrets per environment

For each environment, add these secrets under **Settings → Environments → [env] → Secrets**:

| Secret Name | Value | Notes |
|------------|-------|-------|
| `AZURE_CLIENT_ID` | App Registration client ID | From Step 5 below |
| `AZURE_TENANT_ID` | Entra ID tenant ID | Same for all envs |
| `AZURE_SUBSCRIPTION_ID` | Subscription ID for that env | Different per env |

> These are not passwords — they are identifiers. The actual authentication happens via OIDC (no password ever stored in GitHub).

### Step 5 — Create OIDC Federated Credentials in Azure

Do this once per environment in Azure Entra ID. For each environment:

1. Go to **Entra ID → App registrations → New registration**
2. Name: `sp-flow-github-dev` (replace `dev` per environment)
3. After creation, go to **Certificates & secrets → Federated credentials → Add credential**
4. Scenario: **GitHub Actions deploying Azure resources**
5. Fill in:
   - Organisation: `your-github-org`
   - Repository: `flow-landing-zone`
   - Entity: **Environment**
   - GitHub environment name: `dev`
6. Save. Copy the **Application (client) ID** — this is `AZURE_CLIENT_ID` for the dev environment secret.

Then assign the App Registration as **Contributor** on the correct subscription:
```
Azure Portal → Subscriptions → flow-nonprod → Access control (IAM) → Add role assignment
Role: Contributor
Member: sp-flow-github-dev   (and sp-flow-github-sit, sp-flow-github-uat)

Azure Portal → Subscriptions → flow-prod → Access control (IAM) → Add role assignment
Role: Contributor
Member: sp-flow-github-prod
```

> Note: DEV, SIT, and UAT pipeline identities all target the `flow-nonprod` subscription. PROD targets `flow-prod`. Each identity still has its own OIDC credential scoped to its GitHub Environment, so a DEV pipeline run cannot act as a PROD identity even though they share the same subscription boundary on non-prod.

---

## PART 3 — TERRAFORM FILE STRUCTURE

### Full repository layout

```
flow-landing-zone/
│
├── modules/                          # Reusable building blocks — written once
│   ├── api-management/               # APIM instance
│   ├── logic-app-workflow/           # Single Logic App Standard workflow
│   ├── function-app/                 # Single Function App
│   ├── service-bus-namespace/        # Service Bus namespace
│   ├── service-bus-queue/            # Queue on an existing namespace
│   ├── event-grid/                   # Event Grid domain or topic
│   ├── key-vault/                    # Key Vault instance
│   ├── sql-database/                 # Azure SQL
│   └── cosmos-db/                    # CosmosDB account
│
├── shared-foundation/                # LAYER 1 — Spoke VNet, subnets, NSGs
│   ├── nonprod/                      # One deployment covers DEV/SIT/UAT
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── terraform.tfvars
│   │   ├── backend.tf
│   │   └── versions.tf
│   └── prod/                         # Separate deployment for PROD
│       └── ...
│
├── platform/                         # LAYER 2 — Shared AIS services
│   ├── nonprod/                      # APIM, Key Vault, SB namespace — shared by all integrations
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf                # Exposes APIM ID, KV ID, SB namespace for Layer 3
│   │   ├── terraform.tfvars
│   │   ├── backend.tf
│   │   └── versions.tf
│   └── prod/
│       └── ...
│
├── integrations/                     # LAYER 3 — One folder per integration
│   ├── _template/                    # Copy this to add a new integration
│   │   ├── nonprod/
│   │   │   ├── main.tf               # Declare only what THIS integration needs
│   │   │   ├── variables.tf
│   │   │   ├── terraform.tfvars
│   │   │   ├── backend.tf
│   │   │   └── versions.tf
│   │   └── prod/
│   │       └── ...
│   │
│   ├── feedstock-ingest/             # Integration 1: Scale → ERP
│   │   ├── nonprod/                  # Uses: Logic App + 2 SB queues
│   │   └── prod/
│   │
│   ├── production-batch/             # Integration 2: Pro Digit → ERP
│   │   ├── nonprod/                  # Uses: Logic App + Function App + 1 SB queue
│   │   └── prod/
│   │
│   ├── compliance-check/             # Integration 3: Sanctions screening
│   │   ├── nonprod/                  # Uses: Function App only
│   │   └── prod/
│   │
│   ├── maintmaster-costs/            # Integration 4: Maintenance → ERP
│   │   ├── nonprod/                  # Uses: Logic App + CosmosDB
│   │   └── prod/
│   │
│   └── [future-integration]/         # Add new folder here — no other layer changes needed
│
├── policies/                         # Custom Azure Policy definitions
│   └── enforce-tags.json
│
└── .github/
    └── workflows/
        ├── pr-validate.yml           # Runs on every pull request
        ├── foundation-nonprod.yml    # Layer 1 — non-prod deploy
        ├── foundation-prod.yml       # Layer 1 — prod deploy
        ├── platform-nonprod.yml      # Layer 2 — non-prod deploy
        ├── platform-prod.yml         # Layer 2 — prod deploy
        └── integration-deploy.yml    # Layer 3 — reusable, called per integration
```

**Key rule:** Each layer has its own pipeline and its own state file. Layer 3 integrations are deployed independently — deploying `feedstock-ingest` never touches `compliance-check`.

---

### 3.1 versions.tf (identical copy in every layer folder)

This pins the Terraform and provider versions so all developers and the pipeline use exactly the same version. Without this, someone on a newer Terraform version could generate a plan that others cannot apply.

Place this file in every deployable folder: `shared-foundation/nonprod/`, `shared-foundation/prod/`, `platform/nonprod/`, `platform/prod/`, and every `integrations/<name>/nonprod/` and `integrations/<name>/prod/`.

```hcl
# shared-foundation/nonprod/versions.tf
# Identical copy in: platform/nonprod/, platform/prod/,
#                    integrations/<name>/nonprod/, integrations/<name>/prod/

terraform {
  required_version = ">= 1.8, < 2.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.110"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 2.50"
    }
  }
}

provider "azurerm" {
  features {}
  # Authentication via OIDC in CI/CD (environment variables set by GitHub Actions)
  # For local development: az login, then terraform plan
  use_oidc = true
}

provider "azurerm" {
  alias           = "connectivity"
  subscription_id = var.connectivity_subscription_id
  use_oidc        = true
  features {}
}
```

> The `connectivity` provider alias is needed so Layer 1 can read hub VNet details that live in a different subscription. Layers 2 and 3 read everything they need from `terraform_remote_state` and do not require this alias.

---

### 3.2 backend.tf (one per layer deployment — key differs per layer)

This tells Terraform where to store the state file. Every layer has its own state file, identified by a unique `key`. The storage account and container are shared across all layers.

```hcl
# shared-foundation/nonprod/backend.tf

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "foundation/nonprod/terraform.tfstate"
  }
}
```

```hcl
# platform/nonprod/backend.tf

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "platform/nonprod/terraform.tfstate"
  }
}
```

```hcl
# integrations/feedstock-ingest/nonprod/backend.tf
# (each integration gets its own unique key)

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "integrations/feedstock-ingest/nonprod/terraform.tfstate"
  }
}
```

```hcl
# platform/prod/backend.tf  (prod uses a separate storage account in flow-prod subscription)

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-prod-gwc"
    storage_account_name = "stflowtfstateprod001"
    container_name       = "tfstate"
    key                  = "platform/prod/terraform.tfstate"
  }
}
```

> The state storage account must exist **before** you run any Terraform. It is created manually once (see Part 5 Step 0). The `key` is the only value that changes between layers — the storage account and container are reused by all layers in the same subscription.

---

### 3.3 variables.tf (each layer declares only what it needs)

Each layer has its own `variables.tf` — they are not shared. Layer 1 needs hub VNet details and subnet prefixes. Layer 2 needs the Log Analytics workspace ID. Layer 3 inherits everything it needs from Layer 2 state and only declares integration-specific settings.

```hcl
# shared-foundation/nonprod/variables.tf  — Layer 1 variables

variable "location" {
  description = "Azure region for all resources"
  type        = string
}

variable "address_space" {
  description = "IPAM-allocated VNet address space (e.g. 10.162.7.0/24)"
  type        = string
}

variable "connectivity_subscription_id" {
  description = "Subscription ID of the platform connectivity subscription (read-only)"
  type        = string
}

variable "hub_vnet_name" {
  description = "Name of the hub VNet in the connectivity subscription"
  type        = string
}

variable "hub_vnet_resource_group" {
  description = "Resource group of the hub VNet"
  type        = string
}

variable "subnet_apim_prefix"   { type = string }
variable "subnet_app_prefix"    { type = string }
variable "subnet_pe_prefix"     { type = string }
variable "subnet_runner_prefix" { type = string }
variable "subnet_data_prefix"   { type = string }

variable "tags" {
  description = "Common tags applied to all resources"
  type        = map(string)
}
```

```hcl
# platform/nonprod/variables.tf  — Layer 2 variables
# No hub VNet variables here — Layer 2 reads subnet IDs from Layer 1 state.

variable "location" {
  description = "Azure region for all resources"
  type        = string
}

variable "log_analytics_workspace_id" {
  description = "Resource ID of the central Log Analytics workspace"
  type        = string
}

variable "tags" {
  description = "Common tags applied to all resources"
  type        = map(string)
}
```

```hcl
# integrations/_template/nonprod/variables.tf  — Layer 3 variables
# Minimal — platform resource IDs come from terraform_remote_state, not variables.

variable "environment" {
  description = "Environment name: dev, sit, uat"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "tags" {
  description = "Common tags applied to all resources"
  type        = map(string)
}
```

---

### 3.4 terraform.tfvars (one per layer, matching that layer's variables.tf)

```hcl
# shared-foundation/nonprod/terraform.tfvars  — Layer 1

location      = "germanywestcentral"
address_space = "10.162.7.0/24"   # IPAM-allocated range

connectivity_subscription_id = "TODO: platform connectivity subscription ID"

# The hub VNet is shared platform infrastructure — there is ONE hub for the whole organisation.
# Both the nonprod spoke and the prod spoke peer into this same hub.
# The "prod" in the hub name is the hub's own classification, not your spoke's environment.
hub_vnet_name           = "vnet-hub-prod-gwc"
hub_vnet_resource_group = "rg-connectivity-prod-gwc"

# Subnet prefixes carved from the /24 (see §5 of the design document)
subnet_apim_prefix   = "10.162.7.0/27"    # 32 addresses — APIM
subnet_app_prefix    = "10.162.7.32/26"   # 64 addresses — Logic Apps, Functions
subnet_pe_prefix     = "10.162.7.96/26"   # 64 addresses — all private endpoints
subnet_runner_prefix = "10.162.7.160/27"  # 32 addresses — GitHub Actions runner
subnet_data_prefix   = "10.162.7.192/27"  # 32 addresses — SQL, CosmosDB endpoints

tags = {
  project             = "flow"
  workload            = "foundation"
  managed-by          = "terraform"
  data-classification = "internal"
}
```

```hcl
# platform/nonprod/terraform.tfvars  — Layer 2

location                   = "germanywestcentral"
log_analytics_workspace_id = "TODO: /subscriptions/.../workspaces/law-platform-gwc"

tags = {
  project             = "flow"
  workload            = "platform"
  owner               = "your-team@organisation.com"
  cost-centre         = "your-cost-centre-code"
  managed-by          = "terraform"
  data-classification = "internal"
}
```

```hcl
# platform/prod/terraform.tfvars  — Layer 2 PROD (key differences from nonprod)
# APIM and Service Bus SKU upgrade is done in main.tf directly (hardcoded per environment folder),
# not via a variable — this avoids accidental SKU downgrade from a wrong tfvars value.

location                   = "germanywestcentral"
log_analytics_workspace_id = "TODO: /subscriptions/.../workspaces/law-platform-gwc"

tags = {
  project             = "flow"
  workload            = "platform"
  environment         = "prod"
  owner               = "your-team@organisation.com"
  cost-centre         = "your-cost-centre-code"
  managed-by          = "terraform"
  data-classification = "internal"
}
```

```hcl
# integrations/feedstock-ingest/nonprod/terraform.dev.tfvars  — Layer 3 (DEV)

environment = "dev"
location    = "germanywestcentral"

tags = {
  project             = "flow"
  workload            = "feedstock-ingest"
  environment         = "dev"
  managed-by          = "terraform"
  data-classification = "internal"
}
```

> For Layer 3, each integration has three tfvars files: `terraform.dev.tfvars`, `terraform.sit.tfvars`, `terraform.uat.tfvars`. The CI/CD workflow passes the correct one using `-var-file=terraform.${{ inputs.environment }}.tfvars`.

---

### 3.5 shared-foundation — Spoke networking (deploys first)

This module creates the spoke VNet, subnets, NSGs, VNet peering to the hub, and private endpoint DNS registrations. Everything else depends on outputs from this module.

```hcl
# shared-foundation/variables.tf

variable "environment"     { type = string }
variable "location"        { type = string }
variable "project"         { type = string }
variable "address_space"   { type = string  # e.g. "10.10.0.0/22" — provided by platform IPAM }
variable "hub_vnet_id"     { type = string }
variable "tags"            { type = map(string) }
```

```hcl
# shared-foundation/main.tf

locals {
  prefix = "${var.project}-${var.environment}"
  region = "gwc"   # germanywestcentral abbreviation used in names
}

# ── Resource Group ──────────────────────────────────────────────────────────
resource "azurerm_resource_group" "spoke" {
  name     = "rg-${local.prefix}-${local.region}"
  location = var.location
  tags     = var.tags
}

# ── Spoke Virtual Network ────────────────────────────────────────────────────
resource "azurerm_virtual_network" "spoke" {
  name                = "vnet-${local.prefix}-${local.region}"
  location            = var.location
  resource_group_name = azurerm_resource_group.spoke.name
  address_space       = [var.address_space]
  tags                = var.tags
}

# ── Subnets ──────────────────────────────────────────────────────────────────
resource "azurerm_subnet" "apim" {
  name                 = "snet-apim-${local.prefix}-${local.region}"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = [cidrsubnet(var.address_space, 3, 0)]  # /25 → /27 slice
}

resource "azurerm_subnet" "app" {
  name                 = "snet-app-${local.prefix}-${local.region}"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = [cidrsubnet(var.address_space, 2, 1)]
  delegation {
    name = "app-service-delegation"
    service_delegation {
      name = "Microsoft.Web/serverFarms"
      actions = ["Microsoft.Network/virtualNetworks/subnets/action"]
    }
  }
}

resource "azurerm_subnet" "private_endpoints" {
  name                 = "snet-pe-${local.prefix}-${local.region}"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = [cidrsubnet(var.address_space, 2, 2)]
}

# ── NSG on every subnet ───────────────────────────────────────────────────────
resource "azurerm_network_security_group" "apim" {
  name                = "nsg-apim-${local.prefix}-${local.region}"
  location            = var.location
  resource_group_name = azurerm_resource_group.spoke.name
  tags                = var.tags

  # APIM requires these inbound rules for management plane
  security_rule {
    name                       = "Allow-APIM-Management"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "3443"
    source_address_prefix      = "ApiManagement"
    destination_address_prefix = "VirtualNetwork"
  }
  security_rule {
    name                       = "Allow-APIM-LoadBalancer"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "6390"
    source_address_prefix      = "AzureLoadBalancer"
    destination_address_prefix = "VirtualNetwork"
  }
}

resource "azurerm_subnet_network_security_group_association" "apim" {
  subnet_id                 = azurerm_subnet.apim.id
  network_security_group_id = azurerm_network_security_group.apim.id
}

resource "azurerm_network_security_group" "app" {
  name                = "nsg-app-${local.prefix}-${local.region}"
  location            = var.location
  resource_group_name = azurerm_resource_group.spoke.name
  tags                = var.tags
}

resource "azurerm_subnet_network_security_group_association" "app" {
  subnet_id                 = azurerm_subnet.app.id
  network_security_group_id = azurerm_network_security_group.app.id
}

# ── VNet Peering: Spoke → Hub ─────────────────────────────────────────────────
resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  name                         = "peer-${local.prefix}-to-hub"
  resource_group_name          = azurerm_resource_group.spoke.name
  virtual_network_name         = azurerm_virtual_network.spoke.name
  remote_virtual_network_id    = var.hub_vnet_id
  allow_forwarded_traffic      = true
  allow_virtual_network_access = true
  use_remote_gateways          = true   # Use hub's ExpressRoute/VPN gateway
}
# Note: The platform team must accept the peering on the hub side.
# This is a manual step or handled via a platform vending workflow.
```

```hcl
# shared-foundation/outputs.tf
# These outputs are consumed by service modules via terraform_remote_state

output "spoke_vnet_id"              { value = azurerm_virtual_network.spoke.id }
output "subnet_apim_id"             { value = azurerm_subnet.apim.id }
output "subnet_app_id"              { value = azurerm_subnet.app.id }
output "subnet_private_endpoints_id" { value = azurerm_subnet.private_endpoints.id }
output "resource_group_name"        { value = azurerm_resource_group.spoke.name }
output "location"                   { value = azurerm_resource_group.spoke.location }
```

---

### 3.6 Module: Key Vault (full example)

This is a complete module. Other modules (APIM, Service Bus, etc.) follow the same pattern.

```hcl
# modules/key-vault/variables.tf

variable "name"                { type = string }
variable "resource_group_name" { type = string }
variable "location"            { type = string }
variable "subnet_pe_id"        { type = string  # private endpoint subnet }
variable "log_analytics_workspace_id" { type = string }
variable "purge_protection_enabled"   {
  type    = bool
  default = false   # false for dev/sit/uat, true for prod
}
variable "tags"                { type = map(string) }
```

```hcl
# modules/key-vault/main.tf

data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "this" {
  name                        = var.name
  location                    = var.location
  resource_group_name         = var.resource_group_name
  tenant_id                   = data.azurerm_client_config.current.tenant_id
  sku_name                    = "standard"

  # No legacy access policies — use Azure RBAC only
  enable_rbac_authorization   = true

  # Soft delete always on; purge protection only for prod
  soft_delete_retention_days  = 90
  purge_protection_enabled    = var.purge_protection_enabled

  # No public network access — private endpoint only
  public_network_access_enabled = false

  network_acls {
    bypass         = "AzureServices"
    default_action = "Deny"
  }

  tags = var.tags
}

# Private Endpoint for Key Vault
resource "azurerm_private_endpoint" "kv" {
  name                = "pe-${var.name}"
  location            = var.location
  resource_group_name = var.resource_group_name
  subnet_id           = var.subnet_pe_id
  tags                = var.tags

  private_service_connection {
    name                           = "psc-${var.name}"
    private_connection_resource_id = azurerm_key_vault.this.id
    subresource_names              = ["vault"]
    is_manual_connection           = false
  }
}
# Note: DNS A record must be registered in the central Private DNS Zone
# (privatelink.vaultcore.azure.net) by the platform team after this deploys.

# Diagnostic settings — send audit logs to central Log Analytics
resource "azurerm_monitor_diagnostic_setting" "kv" {
  name                       = "diag-${var.name}"
  target_resource_id         = azurerm_key_vault.this.id
  log_analytics_workspace_id = var.log_analytics_workspace_id

  enabled_log { category = "AuditEvent" }
  metric { category = "AllMetrics" enabled = false }
}

# Alert: secret near expiry (30 days)
resource "azurerm_monitor_metric_alert" "secret_expiry" {
  name                = "alert-${var.name}-secret-expiry"
  resource_group_name = var.resource_group_name
  scopes              = [azurerm_key_vault.this.id]
  description         = "Key Vault secret expiring within 30 days"
  severity            = 3

  criteria {
    metric_namespace = "Microsoft.KeyVault/vaults"
    metric_name      = "DaysUntilExpiry"
    aggregation      = "Average"
    operator         = "LessThan"
    threshold        = 30
  }
}
```

```hcl
# modules/key-vault/outputs.tf

output "key_vault_id"   { value = azurerm_key_vault.this.id }
output "key_vault_name" { value = azurerm_key_vault.this.name }
output "key_vault_uri"  { value = azurerm_key_vault.this.vault_uri }
```

---

### 3.7 Module: Service Bus (full example)

```hcl
# modules/service-bus/variables.tf

variable "name"                { type = string }
variable "resource_group_name" { type = string }
variable "location"            { type = string }
variable "sku"                 { type = string  # "Standard" or "Premium" }
variable "subnet_pe_id"        { type = string }
variable "log_analytics_workspace_id" { type = string }
variable "queues" {
  description = "Map of queue names to configuration"
  type = map(object({
    max_size_megabytes                   = number
    default_message_ttl                  = string
    dead_lettering_on_message_expiration = bool
  }))
  default = {}
}
variable "tags" { type = map(string) }
```

```hcl
# modules/service-bus/main.tf

resource "azurerm_servicebus_namespace" "this" {
  name                = var.name
  location            = var.location
  resource_group_name = var.resource_group_name
  sku                 = var.sku

  # No local auth — managed identity only
  local_auth_enabled            = false
  public_network_access_enabled = false

  tags = var.tags
}

# Queues — created from the var.queues map
resource "azurerm_servicebus_queue" "this" {
  for_each            = var.queues
  name                = each.key
  namespace_id        = azurerm_servicebus_namespace.this.id

  max_size_in_megabytes                = each.value.max_size_megabytes
  default_message_ttl                  = each.value.default_message_ttl
  dead_lettering_on_message_expiration = each.value.dead_lettering_on_message_expiration
  enable_partitioning                  = var.sku == "Premium" ? false : true
}

# Private Endpoint (Premium SKU only — Standard does not support PE)
resource "azurerm_private_endpoint" "sb" {
  count               = var.sku == "Premium" ? 1 : 0
  name                = "pe-${var.name}"
  location            = var.location
  resource_group_name = var.resource_group_name
  subnet_id           = var.subnet_pe_id
  tags                = var.tags

  private_service_connection {
    name                           = "psc-${var.name}"
    private_connection_resource_id = azurerm_servicebus_namespace.this.id
    subresource_names              = ["namespace"]
    is_manual_connection           = false
  }
}

# Dead-letter queue alert
resource "azurerm_monitor_metric_alert" "dlq" {
  for_each            = var.queues
  name                = "alert-${var.name}-${each.key}-dlq"
  resource_group_name = var.resource_group_name
  scopes              = [azurerm_servicebus_namespace.this.id]
  description         = "Dead-letter messages detected on queue ${each.key}"
  severity            = 2

  criteria {
    metric_namespace = "Microsoft.ServiceBus/namespaces"
    metric_name      = "DeadLetteredMessages"
    aggregation      = "Total"
    operator         = "GreaterThan"
    threshold        = 0
    dimension {
      name     = "EntityName"
      operator = "Include"
      values   = [each.key]
    }
  }
}

resource "azurerm_monitor_diagnostic_setting" "sb" {
  name                       = "diag-${var.name}"
  target_resource_id         = azurerm_servicebus_namespace.this.id
  log_analytics_workspace_id = var.log_analytics_workspace_id

  enabled_log { category = "OperationalLogs" }
  metric { category = "AllMetrics" enabled = true }
}
```

```hcl
# modules/service-bus/outputs.tf

output "namespace_id"   { value = azurerm_servicebus_namespace.this.id }
output "namespace_name" { value = azurerm_servicebus_namespace.this.name }
output "endpoint"       { value = azurerm_servicebus_namespace.this.endpoint }
```

---

### 3.8 Layer 1 — shared-foundation/nonprod/main.tf

Layer 1 creates the spoke VNet and subnets. It runs once for non-prod (shared across DEV, SIT, UAT) and once for prod. It does not deploy APIM, Key Vault, or any integration resources.

```hcl
# shared-foundation/nonprod/main.tf
# Layer 1 — spoke VNet, subnets, NSGs, VNet peering to hub.
# Deploy once; shared across DEV, SIT, and UAT.

data "azurerm_virtual_network" "hub" {
  provider            = azurerm.connectivity
  name                = var.hub_vnet_name
  resource_group_name = var.hub_vnet_resource_group
}

resource "azurerm_resource_group" "network" {
  name     = "rg-flow-network-gwc"
  location = var.location
  tags     = var.tags
}

module "spoke_network" {
  source = "../../modules/spoke-network"

  resource_group_name = azurerm_resource_group.network.name
  location            = var.location
  vnet_name           = "vnet-flow-nonprod-gwc"
  address_space       = var.address_space   # 10.162.7.0/24 from IPAM

  subnets = {
    apim   = { prefix = var.subnet_apim_prefix   }   # /27 — APIM instance
    app    = { prefix = var.subnet_app_prefix    }   # /26 — Logic Apps, Functions
    pe     = { prefix = var.subnet_pe_prefix     }   # /26 — all private endpoints
    runner = { prefix = var.subnet_runner_prefix }   # /27 — GitHub Actions runner
    data   = { prefix = var.subnet_data_prefix   }   # /27 — SQL, CosmosDB endpoints
  }

  hub_vnet_id = data.azurerm_virtual_network.hub.id
  tags        = var.tags
}
```

```hcl
# shared-foundation/nonprod/outputs.tf
# Subnet IDs are read by Layer 2 (platform) via terraform_remote_state.

output "subnet_apim_id"   { value = module.spoke_network.subnet_ids["apim"] }
output "subnet_app_id"    { value = module.spoke_network.subnet_ids["app"] }
output "subnet_pe_id"     { value = module.spoke_network.subnet_ids["pe"] }
output "subnet_runner_id" { value = module.spoke_network.subnet_ids["runner"] }
output "subnet_data_id"   { value = module.spoke_network.subnet_ids["data"] }
output "vnet_id"          { value = module.spoke_network.vnet_id }
```

---

### 3.9 Layer 2 — platform/nonprod/main.tf

Layer 2 reads Layer 1 state to get subnet IDs, then creates the shared platform services. Every integration in Layer 3 will share these resources — they are never recreated per integration.

**Important:** Queues are NOT declared here. Each integration declares its own queues in Layer 3. The Service Bus namespace is shared; the queue resources belong to their respective integration layer.

```hcl
# platform/nonprod/main.tf
# Layer 2 — shared AIS services: APIM, Key Vault, Service Bus namespace.
# All integrations share these resources — deploy once, read by all Layer 3 stacks.

# ── Read Layer 1 state to get subnet IDs ─────────────────────────────────────
data "terraform_remote_state" "foundation" {
  backend = "azurerm"
  config = {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "foundation/nonprod/terraform.tfstate"
  }
}

locals {
  subnet_apim_id = data.terraform_remote_state.foundation.outputs.subnet_apim_id
  subnet_pe_id   = data.terraform_remote_state.foundation.outputs.subnet_pe_id
}

resource "azurerm_resource_group" "platform" {
  name     = "rg-flow-platform-gwc"
  location = var.location
  tags     = var.tags
}

# ── Key Vault — stores secrets for all integrations ───────────────────────────
module "key_vault" {
  source = "../../modules/key-vault"

  name                       = "kv-flow-platform-001"
  resource_group_name        = azurerm_resource_group.platform.name
  location                   = var.location
  subnet_pe_id               = local.subnet_pe_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  purge_protection_enabled   = false   # true in prod
  tags                       = var.tags
}

# ── Service Bus namespace — queues added per integration in Layer 3 ───────────
module "service_bus" {
  source = "../../modules/service-bus"

  name                       = "sb-flow-nonprod-gwc"
  resource_group_name        = azurerm_resource_group.platform.name
  location                   = var.location
  sku                        = "Standard"   # Premium in prod (required for private endpoint)
  subnet_pe_id               = local.subnet_pe_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  tags                       = var.tags
  queues                     = {}   # Queues declared in integrations/ layer, not here
}

# ── APIM — shared gateway for all integrations ────────────────────────────────
module "apim" {
  source = "../../modules/api-management"

  name                       = "apim-flow-nonprod-gwc"
  resource_group_name        = azurerm_resource_group.platform.name
  location                   = var.location
  sku_name                   = "Developer_1"   # Premium_1 in prod
  subnet_apim_id             = local.subnet_apim_id
  key_vault_id               = module.key_vault.key_vault_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  publisher_name             = "Group IT"
  publisher_email            = "your-team@organisation.com"
  tags                       = var.tags

  depends_on = [module.key_vault]
}
```

---

### 3.10 Layer 2 — platform/nonprod/outputs.tf

These outputs are read by every integration in Layer 3 via `terraform_remote_state`. If you add a new shared resource to Layer 2 (e.g. an Event Grid domain), add its ID here so integrations can reference it.

```hcl
# platform/nonprod/outputs.tf

output "apim_id"                     { value = module.apim.apim_id }
output "apim_gateway_url"            { value = module.apim.gateway_url }
output "key_vault_id"                { value = module.key_vault.key_vault_id }
output "key_vault_uri"               { value = module.key_vault.key_vault_uri }
output "service_bus_namespace_name"  { value = module.service_bus.namespace_name }
output "service_bus_namespace_id"    { value = module.service_bus.namespace_id }
output "resource_group_name"         { value = azurerm_resource_group.platform.name }
output "subnet_app_id"               { value = data.terraform_remote_state.foundation.outputs.subnet_app_id }
output "subnet_pe_id"                { value = data.terraform_remote_state.foundation.outputs.subnet_pe_id }
output "log_analytics_workspace_id"  { value = var.log_analytics_workspace_id }
```

---

### 3.11 Layer 3 — integrations/_template/nonprod/main.tf

This is the starting point for every new integration. Copy the `_template/` folder, rename it, and edit only the resources the integration actually needs. Delete the rest.

```hcl
# integrations/_template/nonprod/main.tf
# TEMPLATE — copy this folder to integrations/<integration-name>/
# Read Layer 2 state for shared resource IDs. Declare only what THIS integration needs.

# ── Read Layer 2 state ────────────────────────────────────────────────────────
data "terraform_remote_state" "platform" {
  backend = "azurerm"
  config = {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "platform/nonprod/terraform.tfstate"
  }
}

locals {
  # Use these locals throughout — avoids repeating the long data source path
  apim_id             = data.terraform_remote_state.platform.outputs.apim_id
  key_vault_id        = data.terraform_remote_state.platform.outputs.key_vault_id
  key_vault_uri       = data.terraform_remote_state.platform.outputs.key_vault_uri
  sb_namespace_name   = data.terraform_remote_state.platform.outputs.service_bus_namespace_name
  sb_namespace_id     = data.terraform_remote_state.platform.outputs.service_bus_namespace_id
  subnet_app_id       = data.terraform_remote_state.platform.outputs.subnet_app_id
  subnet_pe_id        = data.terraform_remote_state.platform.outputs.subnet_pe_id
  rg_name             = data.terraform_remote_state.platform.outputs.resource_group_name
  log_analytics_ws_id = data.terraform_remote_state.platform.outputs.log_analytics_workspace_id
}

# ── Integration-specific resources ────────────────────────────────────────────
# Keep what this integration needs. Remove what it does not.
# NEVER redeclare APIM, Key Vault, or the SB namespace — those are Layer 2.

# --- Service Bus queue(s) for this integration --------------------------------
module "queue_inbound" {
  source = "../../../modules/service-bus-queue"

  name         = "REPLACE-integration-name-inbound"   # TODO: set queue name
  namespace_id = local.sb_namespace_id

  config = {
    max_size_megabytes                   = 1024
    default_message_ttl                  = "P14D"
    dead_lettering_on_message_expiration = true
  }
}

# --- Logic App for workflow orchestration ------------------------------------
module "logic_app" {
  source = "../../../modules/logic-app-workflow"

  name                       = "la-flow-REPLACE-${var.environment}"   # TODO: set name
  resource_group_name        = local.rg_name
  location                   = var.location
  subnet_app_id              = local.subnet_app_id
  key_vault_id               = local.key_vault_id
  service_bus_namespace      = local.sb_namespace_name
  log_analytics_workspace_id = local.log_analytics_ws_id
  tags                       = var.tags
}

# --- Function App (only if this integration needs custom compute) -------------
# module "function_app" {
#   source = "../../../modules/function-app"
#   name   = "func-flow-REPLACE-${var.environment}"
#   ...
# }

# --- CosmosDB (only if this integration needs its own document store) ---------
# module "cosmos" {
#   source = "../../../modules/cosmos-db"
#   ...
# }
```

---

## PART 4 — CI/CD PIPELINE (GitHub Actions)

The three-layer architecture requires three distinct workflow types:

| Workflow | Trigger | What it deploys |
|----------|---------|----------------|
| `pr-validate.yml` | Every pull request | Validates syntax and security for all changed layers |
| `foundation-nonprod.yml` | Merge to main (if `shared-foundation/**` changed) | Layer 1: spoke VNet, subnets |
| `platform-nonprod.yml` | Merge to main (if `platform/**` changed) | Layer 2: APIM, Key Vault, Service Bus namespace |
| `integration-deploy.yml` | Reusable — called per integration | Layer 3: one integration's Logic Apps, queues, Functions |
| `foundation-prod.yml` / `platform-prod.yml` | Git tag `release/prod-*` | PROD equivalent of Layers 1 & 2, with manual approval |

---

### 4.1 PR Validation workflow (runs on every pull request)

The validate job runs `terraform fmt` and `terraform validate` across all three layers, then `tfsec` for security findings. It uses `-backend=false` so no state connection is needed.

```yaml
# .github/workflows/pr-validate.yml

name: PR Validation

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  validate:
    name: Validate All Layers
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Format Check (entire repo)
        run: terraform fmt -check -recursive .

      - name: Validate — Layer 1 (foundation)
        working-directory: shared-foundation/nonprod
        run: |
          terraform init -backend=false
          terraform validate

      - name: Validate — Layer 2 (platform)
        working-directory: platform/nonprod
        run: |
          terraform init -backend=false
          terraform validate

      - name: Run tflint
        uses: terraform-linters/setup-tflint@v4
        with:
          tflint_version: latest
      - run: tflint --recursive

      - name: Run tfsec (security scan)
        uses: aquasecurity/tfsec-action@v1.0.3
        with:
          working_directory: .
          soft_fail: false   # blocks merge on HIGH/CRITICAL findings
```

---

### 4.2 Layer 1 deploy — foundation-nonprod.yml

Deploys the spoke VNet and subnets. Triggers only when files under `shared-foundation/` change — not on every merge, so routine integration PRs do not re-run the network layer.

```yaml
# .github/workflows/foundation-nonprod.yml

name: Deploy Foundation (Non-Prod)

on:
  push:
    branches: [main]
    paths:
      - 'shared-foundation/**'
      - 'modules/spoke-network/**'

permissions:
  contents: read
  id-token: write

jobs:
  deploy-foundation:
    name: Deploy Layer 1 — Non-Prod
    runs-on: ubuntu-latest
    environment: nonprod    # uses shared nonprod secrets (one subscription)
    defaults:
      run:
        working-directory: shared-foundation/nonprod

    steps:
      - uses: actions/checkout@v4

      - uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Init
        run: terraform init -input=false
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Plan & Apply
        run: |
          terraform plan -out=tfplan -input=false -var-file=terraform.tfvars
          terraform apply -auto-approve tfplan
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

---

### 4.3 Layer 2 deploy — platform-nonprod.yml

Same pattern as 4.2, but scoped to `platform/**` path changes. Layer 2 runs **after** Layer 1 (foundation must already exist and its state must be readable).

```yaml
# .github/workflows/platform-nonprod.yml

name: Deploy Platform (Non-Prod)

on:
  push:
    branches: [main]
    paths:
      - 'platform/**'
      - 'modules/api-management/**'
      - 'modules/key-vault/**'
      - 'modules/service-bus/**'

permissions:
  contents: read
  id-token: write

jobs:
  deploy-platform:
    name: Deploy Layer 2 — Non-Prod
    runs-on: ubuntu-latest
    environment: nonprod
    defaults:
      run:
        working-directory: platform/nonprod

    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Init
        run: terraform init -input=false
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Plan & Apply
        run: |
          terraform plan -out=tfplan -input=false -var-file=terraform.tfvars
          terraform apply -auto-approve tfplan
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

---

### 4.4 Layer 3 deploy — integration-deploy.yml (reusable)

This is a **reusable workflow** (using `workflow_call`). Each integration calls it; you do not write a new workflow per integration. Parameters: `integration_name` (folder name under `integrations/`) and `environment` (dev, sit, uat, prod).

```yaml
# .github/workflows/integration-deploy.yml
# Reusable — called by other workflows, not triggered directly.

name: Deploy Integration (Reusable)

on:
  workflow_call:
    inputs:
      integration_name:
        description: "Folder name under integrations/ (e.g. feedstock-ingest)"
        required: true
        type: string
      environment:
        description: "Target environment: dev, sit, uat, prod"
        required: true
        type: string
      layer_path:
        description: "nonprod or prod"
        required: true
        type: string
        default: nonprod

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    name: Deploy ${{ inputs.integration_name }} to ${{ inputs.environment }}
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    defaults:
      run:
        working-directory: integrations/${{ inputs.integration_name }}/${{ inputs.layer_path }}

    steps:
      - uses: actions/checkout@v4

      - uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Init
        run: terraform init -input=false
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Plan
        id: plan
        run: terraform plan -out=tfplan -input=false -var-file=terraform.${{ inputs.environment }}.tfvars
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

**How to call it from a per-integration trigger workflow:**

```yaml
# .github/workflows/deploy-feedstock-ingest.yml
# Triggers on merge to main when feedstock-ingest files change.

name: Deploy feedstock-ingest

on:
  push:
    branches: [main]
    paths: ['integrations/feedstock-ingest/**']
  push:
    tags: ['release/sit-*', 'release/uat-*', 'release/prod-*']

jobs:
  deploy-dev:
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: feedstock-ingest
      environment: dev
      layer_path: nonprod
    secrets: inherit

  deploy-sit:
    needs: deploy-dev
    if: startsWith(github.ref, 'refs/tags/release/sit-')
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: feedstock-ingest
      environment: sit
      layer_path: nonprod
    secrets: inherit
```

> Each integration has one trigger workflow that calls the reusable workflow for each environment. The reusable workflow handles authentication and Terraform execution — you only change the `integration_name`.

---

### 4.5 PROD deploy workflow (manual approval gate)

```yaml
# .github/workflows/deploy-prod.yml

name: Deploy PROD

on:
  push:
    tags:
      - 'release/prod-*'    # triggered by: git tag release/prod-20260901 && git push --tags

permissions:
  contents: read
  id-token: write

jobs:
  plan-prod:
    name: Plan PROD (no apply yet)
    runs-on: ubuntu-latest
    environment: prod    # GitHub pauses here — platform admin must approve before apply
    defaults:
      run:
        working-directory: platform/prod

    steps:
      - uses: actions/checkout@v4

      - uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Init
        run: terraform init -input=false
        env:
          ARM_USE_OIDC:        true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Plan
        run: terraform plan -out=tfplan -input=false -var-file=terraform.tfvars
        env:
          ARM_USE_OIDC:        true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Upload plan as artefact
        uses: actions/upload-artifact@v4
        with:
          name: prod-tfplan
          path: platform/prod/tfplan
          retention-days: 1

  apply-prod:
    name: Apply PROD (runs only after plan job completes)
    needs: plan-prod
    runs-on: ubuntu-latest
    environment: prod
    defaults:
      run:
        working-directory: platform/prod

    steps:
      - uses: actions/checkout@v4

      - uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Download plan artefact
        uses: actions/download-artifact@v4
        with:
          name: prod-tfplan
          path: platform/prod/

      - name: Terraform Init
        run: terraform init -input=false
        env:
          ARM_USE_OIDC:        true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        env:
          ARM_USE_OIDC:        true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

---

## PART 5 — FIRST DEPLOYMENT WALKTHROUGH (DEV, Step by Step)

### Prerequisites checklist

Before running any Terraform:

- [ ] `flow-nonprod` and `flow-prod` subscriptions provisioned by the infrastructure team
- [ ] State storage account created in `rg-flow-tfstate-gwc` (manual, one-time — see Step 0)
- [ ] App Registration `sp-flow-github-dev` created with OIDC federated credential
- [ ] `sp-flow-github-dev` assigned Contributor on `flow-dev` subscription
- [ ] `sp-flow-github-dev` assigned Reader on platform connectivity subscription (to read hub VNet)
- [ ] GitHub secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` set on `dev` environment
- [ ] IPAM address space confirmed by platform networking team
- [ ] Central Log Analytics workspace resource ID obtained from platform team
- [ ] Hub VNet name and resource group confirmed from platform team

---

### Step 0 — Bootstrap: Create state storage account (one-time manual step)

This is the one thing you cannot do with Terraform (you need somewhere to store state before you can run Terraform). Run this in Azure Cloud Shell or locally with `az login`:

```bash
# Set variables
SUBSCRIPTION_ID="TODO: flow-dev subscription ID"
RESOURCE_GROUP="rg-flow-tfstate-dev-gwc"
STORAGE_ACCOUNT="stflowdevtfstate001"
LOCATION="germanywestcentral"

# Switch to the dev subscription
az account set --subscription $SUBSCRIPTION_ID

# Create resource group for state
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION \
  --tags project=flow environment=dev managed-by=manual

# Create storage account
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2 \
  --allow-blob-public-access false \
  --min-tls-version TLS1_2

# Enable blob versioning (keeps state history)
az storage account blob-service-properties update \
  --account-name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --enable-versioning true \
  --enable-delete-retention true \
  --delete-retention-days 30

# Create container
az storage container create \
  --name tfstate \
  --account-name $STORAGE_ACCOUNT
```

Repeat for sit, uat, prod by changing the variable values.

---

### Step 1 — Clone the repository and create your first branch

```bash
git clone https://github.com/your-github-org/flow-landing-zone.git
cd flow-landing-zone

# Never work directly on main — always a feature branch
git checkout -b feature/initial-dev-setup
```

---

### Step 2 — Fill in terraform.tfvars for each layer

The three-layer structure has three `terraform.tfvars` files:

| File | What to fill in |
|------|----------------|
| `shared-foundation/nonprod/terraform.tfvars` | IPAM address space (`10.162.7.0/24`), hub VNet name, subnet prefixes |
| `platform/nonprod/terraform.tfvars` | Log Analytics workspace ID, location, tags |
| `integrations/<name>/nonprod/terraform.dev.tfvars` | Integration-specific settings (queue names, environment tag) |

Replace all `TODO:` values with the real values from the platform team (subscription IDs, VNet names, Log Analytics workspace ID, IPAM address space).

---

### Step 3 — Run Terraform locally to validate Layer 1 first (no apply yet)

Always start with Layer 1 — it has no upstream dependencies.

```bash
cd shared-foundation/nonprod

# Initialise — downloads providers and connects to state backend
terraform init

# Validate syntax
terraform validate

# Preview what will be created — read only, safe to run
terraform plan -var-file=terraform.tfvars
```

Then validate Layer 2 (which reads Layer 1 state — Layer 1 must be deployed first):

```bash
cd ../../platform/nonprod
terraform init
terraform validate
terraform plan -var-file=terraform.tfvars
```

Read the plan output carefully:
- `+` = resource will be created
- `~` = resource will be modified
- `-` = resource will be destroyed (should be zero on first run)

---

### Step 4 — Raise a pull request

```bash
git add shared-foundation/ platform/ modules/
git commit -m "feat: initial non-prod setup — spoke network, APIM, Key Vault, Service Bus"
git push origin feature/initial-dev-setup
```

Open a pull request on GitHub: `feature/initial-dev-setup → main`

The `pr-validate.yml` workflow runs automatically:
- Terraform format check (all layers)
- Terraform validate (Layers 1 and 2)
- tflint
- tfsec

If all pass, request review from a senior team member.

---

### Step 5 — Merge triggers Layer 1 + Layer 2 deploy

Once the PR is approved and merged to `main`, two workflows run automatically (triggered by path filters):

1. `foundation-nonprod.yml` — deploys spoke VNet, subnets, NSGs, VNet peering
2. `platform-nonprod.yml` — reads Layer 1 state, deploys APIM, Key Vault, Service Bus namespace

Watch them run under **Actions** in GitHub. Layer 1 must complete before Layer 2 starts. First full deployment creates ~25–30 resources across both layers.

> The VNet peering step requires the platform networking team to accept the peering on the hub side before DNS resolution works. Raise this request as soon as Layer 1 completes.

---

### Step 6 — Promote to SIT

When DEV is stable and integration tests pass:

```bash
git tag release/sit-20260815
git push origin release/sit-20260815
```

**This creates a tag, not a branch. No pull request is needed.** A tag is a fixed label pointing to the exact commit currently on `main` — it does not move. It is visible in GitHub under **Tags** (not Branches). Nothing in your working directory changes.

A pull request was already raised and approved when the code was merged to `main`. Promotion to SIT, UAT, and PROD is just tagging that same commit — there is no new code and nothing to review via PR. The approval happens inside GitHub Actions at the environment protection gate, not via a PR.

Pushing the tag triggers the integration deploy workflow (the `tags: ['release/sit-*']` filter in the workflow file matches). GitHub pauses at the `sit` environment protection rule and asks the QA lead to approve. After approval, the same Terraform code that ran in DEV runs again with `terraform.sit.tfvars` values — same code, different variable file.

---

### Step 7 — Promote to PROD

When UAT sign-off is received:

```bash
git tag release/prod-20260901
git push origin release/prod-20260901
```

This triggers `platform-prod.yml` (and the relevant integration deploy workflows). GitHub pauses at the `prod` environment protection rule. The Platform Admin reviews the Terraform plan artefact, then approves. Apply runs.

---

## QUICK REFERENCE — Commands You Will Use Daily

```bash
# Check what is in state (what Terraform knows it manages)
terraform state list

# See current state of one resource
terraform state show module.key_vault.azurerm_key_vault.this

# Plan without applying (safe)
terraform plan -var-file=terraform.tfvars

# Apply a saved plan
terraform apply tfplan

# Destroy a single resource (use with caution — dev only)
terraform destroy -target=module.service_bus.azurerm_servicebus_queue.this["feedstock-delivery-inbound"]

# If Azure portal was used to change something, bring state back in sync
terraform refresh -var-file=terraform.tfvars

# Format all .tf files
terraform fmt -recursive
```

---

## GLOSSARY — Terraform Terms

| Term | Meaning |
|------|---------|
| `provider` | Plugin that talks to Azure — `azurerm` is the Azure provider |
| `resource` | A single Azure resource (Key Vault, subnet, etc.) declared in `.tf` |
| `module` | A folder of `.tf` files called as a unit — the reusable building block |
| `data source` | Reads an existing resource without managing it — used for hub VNet, DNS zones |
| `variable` | Input parameter to a module or environment |
| `output` | Value produced by a module, usable by the calling environment |
| `tfvars` | File containing variable values — one per environment |
| `state` | Terraform's record of what it has created — stored in Azure Storage |
| `plan` | Preview of what `apply` will do — never changes anything |
| `apply` | Executes the plan — creates/modifies/deletes resources |
| `backend` | Where the state file is stored — Azure Storage Account |
| `OIDC` | How GitHub Actions authenticates to Azure without a password |
| `depends_on` | Tells Terraform one module must finish before another starts |

---

*This guide covers the initial platform setup end to end. SIT, UAT, and PROD follow the same pattern with stricter variable values and approval gates.*

---

## PART 6 — HOW TO ADD A NEW INTEGRATION

This is the most frequent task on this platform. An integration is one business flow — for example, a Tamtron scale sending delivery data to IFS Cloud. Each integration lives in its own folder under `integrations/` and has its own Terraform state. Adding one does not touch Layer 1 or Layer 2.

### What "adding an integration" means in practice

| Task | Where it happens | Touches Layer 1? | Touches Layer 2? |
|------|-----------------|-----------------|-----------------|
| New Logic App workflow | `integrations/<name>/` | No | No |
| New Service Bus queue | `integrations/<name>/` | No | No |
| New Function App | `integrations/<name>/` | No | No |
| New CosmosDB collection | `integrations/<name>/` | No | No |
| New APIM API definition | `integrations/<name>/` (reads APIM ID from Layer 2) | No | No |
| Expand spoke subnet | `shared-foundation/nonprod/` | **Yes** | No |
| Add a new shared service (e.g. Event Grid domain) | `platform/nonprod/` | No | **Yes** |

The key rule: **Layer 3 only adds. It never replaces what Layer 2 already manages.**

---

### Step-by-step: Add a new integration

#### 1. Copy the template folder

```bash
cd integrations/
cp -r _template/ my-new-integration/
```

Your folder structure is now:

```
integrations/
├── _template/              (keep — next developer needs this)
└── my-new-integration/
    ├── nonprod/
    │   ├── main.tf         ← edit this
    │   ├── variables.tf    ← edit this
    │   ├── backend.tf      ← edit this
    │   ├── versions.tf     ← leave unchanged
    │   ├── terraform.dev.tfvars
    │   ├── terraform.sit.tfvars
    │   └── terraform.uat.tfvars
    └── prod/
        └── ...
```

---

#### 2. Edit backend.tf — give this integration its own state key

Each integration needs a unique state key so its state is isolated from all other integrations.

```hcl
# integrations/my-new-integration/nonprod/backend.tf

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-gwc"
    storage_account_name = "stflowtfstate001"
    container_name       = "tfstate"
    key                  = "integrations/my-new-integration/nonprod/terraform.tfstate"
    # ↑ This key is unique per integration — change it for every new folder
  }
}
```

---

#### 3. Edit main.tf — declare only what this integration needs

The `terraform_remote_state` block at the top is identical in every integration — it is how you read the APIM ID, Key Vault ID, and Service Bus namespace from Layer 2. Do not change it.

Below the `locals {}` block, add or remove resource blocks to match what the integration actually needs. Three examples follow.

---

**Example A — Logic App only (simplest pattern)**

An integration that polls a REST API and writes to IFS Cloud. No queue needed.

```hcl
# integrations/my-new-integration/nonprod/main.tf
# (terraform_remote_state block and locals from _template — unchanged)

module "logic_app" {
  source = "../../../modules/logic-app-workflow"

  name                       = "la-flow-my-new-integration-${var.environment}"
  resource_group_name        = local.rg_name
  location                   = var.location
  subnet_app_id              = local.subnet_app_id
  key_vault_id               = local.key_vault_id
  service_bus_namespace      = local.sb_namespace_name
  log_analytics_workspace_id = local.log_analytics_ws_id
  tags                       = var.tags
}
```

That's it. One module call. Terraform will create one Logic App Standard resource and its associated storage account and app service plan, wired to the shared Key Vault and Log Analytics workspace.

---

**Example B — Logic App + Service Bus queue (event-driven pattern)**

An integration that receives messages from a plant system and forwards them to IFS. The queue decouples the two systems.

```hcl
# integrations/my-new-integration/nonprod/main.tf
# (terraform_remote_state block and locals unchanged)

# Queue on the shared Service Bus namespace
module "queue_inbound" {
  source = "../../../modules/service-bus-queue"

  name         = "my-new-integration-inbound"
  namespace_id = local.sb_namespace_id

  config = {
    max_size_megabytes                   = 1024
    default_message_ttl                  = "P14D"
    dead_lettering_on_message_expiration = true
  }
}

# Logic App reads from the queue and sends to IFS
module "logic_app" {
  source = "../../../modules/logic-app-workflow"

  name                       = "la-flow-my-new-integration-${var.environment}"
  resource_group_name        = local.rg_name
  location                   = var.location
  subnet_app_id              = local.subnet_app_id
  key_vault_id               = local.key_vault_id
  service_bus_namespace      = local.sb_namespace_name
  log_analytics_workspace_id = local.log_analytics_ws_id
  tags                       = var.tags

  depends_on = [module.queue_inbound]
}
```

---

**Example C — Logic App + Function App + CosmosDB (stateful enrichment pattern)**

An integration that receives compliance check requests, enriches them using a Function App (calling an external API), and stores results in CosmosDB for audit.

```hcl
# integrations/my-new-integration/nonprod/main.tf
# (terraform_remote_state block and locals unchanged)

module "queue_requests" {
  source = "../../../modules/service-bus-queue"

  name         = "my-new-integration-requests"
  namespace_id = local.sb_namespace_id
  config = {
    max_size_megabytes                   = 1024
    default_message_ttl                  = "P7D"
    dead_lettering_on_message_expiration = true
  }
}

# Function App — handles enrichment logic (stateless compute)
module "function_app" {
  source = "../../../modules/function-app"

  name                       = "func-flow-my-new-integration-${var.environment}"
  resource_group_name        = local.rg_name
  location                   = var.location
  subnet_app_id              = local.subnet_app_id
  key_vault_id               = local.key_vault_id
  log_analytics_workspace_id = local.log_analytics_ws_id
  tags                       = var.tags
}

# CosmosDB — stores audit records for this integration only
module "cosmos" {
  source = "../../../modules/cosmos-db"

  name                = "cosmos-flow-my-new-integration-${var.environment}"
  resource_group_name = local.rg_name
  location            = var.location
  subnet_pe_id        = local.subnet_pe_id
  tags                = var.tags
}

# Logic App — orchestrates the overall flow
module "logic_app" {
  source = "../../../modules/logic-app-workflow"

  name                       = "la-flow-my-new-integration-${var.environment}"
  resource_group_name        = local.rg_name
  location                   = var.location
  subnet_app_id              = local.subnet_app_id
  key_vault_id               = local.key_vault_id
  service_bus_namespace      = local.sb_namespace_name
  log_analytics_workspace_id = local.log_analytics_ws_id
  tags                       = var.tags

  depends_on = [module.queue_requests, module.function_app, module.cosmos]
}
```

Notice that APIM, Key Vault, and the Service Bus namespace are **not** declared here — they already exist in Layer 2. This integration only adds the resources specific to its own workload.

---

#### 4. Fill in terraform.dev.tfvars

```hcl
# integrations/my-new-integration/nonprod/terraform.dev.tfvars

environment = "dev"
location    = "germanywestcentral"

tags = {
  environment  = "dev"
  project      = "flow"
  workload     = "my-new-integration"
  managed-by   = "terraform"
}
```

Copy to `terraform.sit.tfvars` and `terraform.uat.tfvars`, changing `environment` value only.

---

#### 5. Add the CI/CD trigger workflow

Create one new workflow file for this integration. It calls the reusable `integration-deploy.yml` for each environment gate.

```yaml
# .github/workflows/deploy-my-new-integration.yml

name: Deploy my-new-integration

on:
  push:
    branches: [main]
    paths: ['integrations/my-new-integration/**', 'modules/**']
  push:
    tags: ['release/sit-*', 'release/uat-*', 'release/prod-*']

jobs:
  # DEV: auto on every merge to main (if integration files changed)
  deploy-dev:
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: my-new-integration
      environment: dev
      layer_path: nonprod
    secrets: inherit

  # SIT: triggered by release/sit-* tag; requires QA lead approval
  deploy-sit:
    needs: deploy-dev
    if: startsWith(github.ref, 'refs/tags/release/sit-')
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: my-new-integration
      environment: sit
      layer_path: nonprod
    secrets: inherit

  # UAT: triggered by release/uat-* tag; requires Integration Architect approval
  deploy-uat:
    needs: deploy-sit
    if: startsWith(github.ref, 'refs/tags/release/uat-')
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: my-new-integration
      environment: uat
      layer_path: nonprod
    secrets: inherit

  # PROD: triggered by release/prod-* tag; requires Platform Admin approval + 5 min wait
  deploy-prod:
    needs: deploy-uat
    if: startsWith(github.ref, 'refs/tags/release/prod-')
    uses: ./.github/workflows/integration-deploy.yml
    with:
      integration_name: my-new-integration
      environment: prod
      layer_path: prod
    secrets: inherit
```

---

#### 6. Push and raise a PR

```bash
git checkout -b feature/add-my-new-integration
git add integrations/my-new-integration/ .github/workflows/deploy-my-new-integration.yml
git commit -m "feat: add my-new-integration — Logic App + queue"
git push origin feature/add-my-new-integration
```

The `pr-validate.yml` workflow will run format check and tfsec. The new integration's `main.tf` is validated but not applied — apply only happens after merge to `main`.

---

### Summary: what changes when you add an integration

| File / folder | Changed? |
|--------------|----------|
| `shared-foundation/` | No |
| `platform/` | No |
| `modules/` | Only if you need a new module type |
| `integrations/my-new-integration/` | Yes — new folder |
| `.github/workflows/deploy-my-new-integration.yml` | Yes — new file |
| Any other integration folder | No |

This is the extensibility guarantee of the three-layer architecture. Adding the tenth integration is exactly as simple as adding the first.
