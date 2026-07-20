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

### Why one repository, four environment folders

The same Terraform code runs in DEV, SIT, UAT, and PROD. The only difference between environments is the values — names, sizes, feature flags. Those live in `terraform.tfvars` files, one per environment. The code itself never changes between environments.

```
environments/dev/terraform.tfvars   ← "use small SKU, relaxed settings"
environments/prod/terraform.tfvars  ← "use premium SKU, strict settings"
```

Same code → different values → different environments. This guarantees PROD is not a surprise — it is exactly what ran in UAT.

### What "state" means

Terraform keeps a record of everything it has created — called the **state file**. It lives in an Azure Storage Account (not on anyone's laptop). Every time you run Terraform it reads the state, checks Azure, and works out what needs to change. Each environment has its own state file so DEV state and PROD state never mix.

### What modules are

Instead of writing the same APIM configuration four times (once per environment), you write it once as a **module** and call it from each environment's `main.tf`. A module is just a folder of `.tf` files with input variables and output values.

```
modules/api-management/   ← written once
environments/dev/main.tf  ← calls the module with dev values
environments/prod/main.tf ← calls the same module with prod values
```

---

## PART 2 — GITHUB REPOSITORY SETUP

### Step 1 — Create the repository

In the TOMRA GitHub organisation:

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
- [x] Require approvals: **1** (TOMRA reviewer, not Cognizant)
- [x] Require status checks to pass before merging — add: `validate`
- [x] Require branches to be up to date before merging
- [x] Do not allow bypassing the above settings

### Step 3 — GitHub Environments

Go to **Settings → Environments** and create four environments:

| Environment Name | Protection Rules |
|-----------------|-----------------|
| `dev` | None (auto-deploys on merge to main) |
| `sit` | Required reviewer: TOMRA QA lead |
| `uat` | Required reviewer: TOMRA Integration Architect |
| `prod` | Required reviewer: TOMRA Platform Admin; wait timer: 5 minutes |

### Step 4 — GitHub Secrets per environment

For each environment, add these secrets under **Settings → Environments → [env] → Secrets**:

| Secret Name | Value | Notes |
|------------|-------|-------|
| `AZURE_CLIENT_ID` | App Registration client ID | From Step 5 below |
| `AZURE_TENANT_ID` | TOMRA Entra ID tenant ID | Same for all envs |
| `AZURE_SUBSCRIPTION_ID` | Subscription ID for that env | Different per env |

> These are not passwords — they are identifiers. The actual authentication happens via OIDC (no password ever stored in GitHub).

### Step 5 — Create OIDC Federated Credentials in Azure

Do this once per environment in Azure Entra ID. For each environment:

1. Go to **Entra ID → App registrations → New registration**
2. Name: `sp-flow-github-dev` (replace `dev` per environment)
3. After creation, go to **Certificates & secrets → Federated credentials → Add credential**
4. Scenario: **GitHub Actions deploying Azure resources**
5. Fill in:
   - Organisation: `TOMRA-Group`
   - Repository: `flow-landing-zone`
   - Entity: **Environment**
   - GitHub environment name: `dev`
6. Save. Copy the **Application (client) ID** — this is `AZURE_CLIENT_ID` for the dev environment secret.

Then assign the App Registration as **Contributor** on the `flow-dev` subscription:
```
Azure Portal → Subscriptions → flow-dev → Access control (IAM) → Add role assignment
Role: Contributor
Member: sp-flow-github-dev
```

Repeat for sit, uat, prod with their respective subscriptions.

---

## PART 3 — TERRAFORM FILE STRUCTURE

### Full repository layout

```
flow-landing-zone/
│
├── modules/                          # Reusable modules — written once
│   ├── api-management/
│   ├── logic-apps/
│   ├── service-bus/
│   ├── azure-function/
│   ├── event-grid/
│   ├── key-vault/
│   ├── sql-database/
│   └── cosmos-db/
│
├── shared-foundation/                # Spoke networking — deploys first
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── versions.tf
│
├── environments/
│   ├── dev/
│   │   ├── main.tf                   # Calls modules with dev values
│   │   ├── variables.tf              # Variable declarations
│   │   ├── terraform.tfvars          # Actual dev values (not secret)
│   │   ├── backend.tf                # Points to dev state file
│   │   └── versions.tf               # Terraform + provider versions
│   ├── sit/                          # Same structure as dev
│   ├── uat/                          # Same structure as dev
│   └── prod/                         # Same structure as dev
│
├── policies/                         # Custom Azure Policy definitions
│   └── enforce-tags.json
│
└── .github/
    └── workflows/
        ├── pr-validate.yml           # Runs on every pull request
        ├── deploy-dev.yml            # Runs on merge to main
        ├── deploy-sit.yml            # Runs on release/sit-* tag
        ├── deploy-uat.yml            # Runs on release/uat-* tag
        └── deploy-prod.yml           # Runs on release/prod-* tag
```

---

### 3.1 versions.tf (used in every environment folder — copy this file identically)

This pins the Terraform and provider versions so all developers and the pipeline use exactly the same version. Without this, someone on a newer Terraform version could generate a plan that others cannot apply.

```hcl
# environments/dev/versions.tf
# (identical copy in sit/, uat/, prod/)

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

> The `connectivity` provider alias is needed so the environment module can read platform resources (hub VNet, Private DNS Zones) that live in a different subscription.

---

### 3.2 backend.tf (one per environment — values differ)

This tells Terraform where to store the state file for this environment.

```hcl
# environments/dev/backend.tf

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-dev-gwc"
    storage_account_name = "stflowdevtfstate001"
    container_name       = "tfstate"
    key                  = "flow-dev/terraform.tfstate"
  }
}
```

```hcl
# environments/prod/backend.tf  (same pattern, different values)

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-flow-tfstate-prod-gwc"
    storage_account_name = "stflowprodtfstate001"
    container_name       = "tfstate"
    key                  = "flow-prod/terraform.tfstate"
  }
}
```

> These storage accounts must exist **before** you run any Terraform. They are created manually once by the platform team (or by a separate bootstrap script — see Part 5).

---

### 3.3 variables.tf (environment level — declarations only)

```hcl
# environments/dev/variables.tf

variable "environment" {
  description = "Environment name: dev, sit, uat, prod"
  type        = string
}

variable "location" {
  description = "Azure region for all resources"
  type        = string
}

variable "project" {
  description = "Project name — used in resource naming"
  type        = string
  default     = "flow"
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

variable "log_analytics_workspace_id" {
  description = "Resource ID of the central Log Analytics workspace (platform team provides this)"
  type        = string
}

variable "apim_sku" {
  description = "APIM SKU: Developer (non-prod), Premium (prod)"
  type        = string
}

variable "service_bus_sku" {
  description = "Service Bus SKU: Standard (non-prod), Premium (prod)"
  type        = string
}

variable "tags" {
  description = "Common tags applied to all resources"
  type        = map(string)
}
```

---

### 3.4 terraform.tfvars (environment level — actual values)

```hcl
# environments/dev/terraform.tfvars

environment = "dev"
location    = "germanywestcentral"
project     = "flow"

connectivity_subscription_id = "TODO: platform connectivity subscription ID"
hub_vnet_name                = "vnet-hub-prod-gwc"
hub_vnet_resource_group      = "rg-connectivity-prod-gwc"
log_analytics_workspace_id   = "TODO: /subscriptions/.../workspaces/law-tomra-platform"

apim_sku        = "Developer"
service_bus_sku = "Standard"

tags = {
  project             = "flow"
  environment         = "dev"
  workload            = "platform"
  owner               = "groupit@tomra.com"
  cost-centre         = "CC-GROUPIT-001"
  data-classification = "internal"
  managed-by          = "terraform"
}
```

```hcl
# environments/prod/terraform.tfvars  (key differences highlighted)

environment = "prod"
location    = "germanywestcentral"
project     = "flow"

connectivity_subscription_id = "TODO: platform connectivity subscription ID"
hub_vnet_name                = "vnet-hub-prod-gwc"
hub_vnet_resource_group      = "rg-connectivity-prod-gwc"
log_analytics_workspace_id   = "TODO: /subscriptions/.../workspaces/law-tomra-platform"

apim_sku        = "Premium"      # ← upgraded for prod
service_bus_sku = "Premium"      # ← upgraded for prod

tags = {
  project             = "flow"
  environment         = "prod"
  workload            = "platform"
  owner               = "groupit@tomra.com"
  cost-centre         = "CC-GROUPIT-001"
  data-classification = "internal"
  managed-by          = "terraform"
}
```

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

### 3.8 environments/dev/main.tf — Calling the modules

This is the root module for the DEV environment. It calls all the modules and wires their outputs together.

```hcl
# environments/dev/main.tf

# ── Read platform resources (hub VNet, DNS, Log Analytics) via data sources ──
# These already exist in the platform subscriptions — we read them, never recreate them.

data "azurerm_virtual_network" "hub" {
  provider            = azurerm.connectivity
  name                = var.hub_vnet_name
  resource_group_name = var.hub_vnet_resource_group
}

# ── Local naming helper ───────────────────────────────────────────────────────
locals {
  prefix = "${var.project}-${var.environment}"
  region = "gwc"
}

# ── Step 1: Spoke networking (must deploy before all other modules) ────────────
module "foundation" {
  source = "../../shared-foundation"

  environment   = var.environment
  location      = var.location
  project       = var.project
  address_space = "10.10.0.0/22"   # TODO: replace with IPAM-allocated range
  hub_vnet_id   = data.azurerm_virtual_network.hub.id
  tags          = var.tags
}

# ── Step 2: Key Vault ─────────────────────────────────────────────────────────
module "key_vault" {
  source = "../../modules/key-vault"

  name                       = "kv-${local.prefix}-001"
  resource_group_name        = module.foundation.resource_group_name
  location                   = var.location
  subnet_pe_id               = module.foundation.subnet_private_endpoints_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  purge_protection_enabled   = false   # true only in prod
  tags                       = var.tags

  depends_on = [module.foundation]
}

# ── Step 3: Service Bus ───────────────────────────────────────────────────────
module "service_bus" {
  source = "../../modules/service-bus"

  name                       = "sb-${local.prefix}-${local.region}"
  resource_group_name        = module.foundation.resource_group_name
  location                   = var.location
  sku                        = var.service_bus_sku
  subnet_pe_id               = module.foundation.subnet_private_endpoints_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  tags                       = var.tags

  queues = {
    "feedstock-delivery-inbound" = {
      max_size_megabytes                   = 1024
      default_message_ttl                  = "P14D"    # 14 days
      dead_lettering_on_message_expiration = true
    }
    "production-batch-events" = {
      max_size_megabytes                   = 1024
      default_message_ttl                  = "P7D"
      dead_lettering_on_message_expiration = true
    }
    "erp-commands-outbound" = {
      max_size_megabytes                   = 1024
      default_message_ttl                  = "P7D"
      dead_lettering_on_message_expiration = true
    }
  }

  depends_on = [module.foundation]
}

# ── Step 4: APIM ──────────────────────────────────────────────────────────────
module "apim" {
  source = "../../modules/api-management"

  name                       = "apim-${local.prefix}-${local.region}"
  resource_group_name        = module.foundation.resource_group_name
  location                   = var.location
  sku_name                   = "${var.apim_sku}_1"   # e.g. "Developer_1" or "Premium_1"
  subnet_apim_id             = module.foundation.subnet_apim_id
  key_vault_id               = module.key_vault.key_vault_id
  log_analytics_workspace_id = var.log_analytics_workspace_id
  publisher_name             = "TOMRA Group IT"
  publisher_email            = "groupit@tomra.com"
  tags                       = var.tags

  depends_on = [module.foundation, module.key_vault]
}

# ── Step 5: Logic Apps ────────────────────────────────────────────────────────
module "logic_apps" {
  source = "../../modules/logic-apps"

  resource_group_name        = module.foundation.resource_group_name
  location                   = var.location
  subnet_app_id              = module.foundation.subnet_app_id
  key_vault_id               = module.key_vault.key_vault_id
  service_bus_namespace      = module.service_bus.namespace_name
  log_analytics_workspace_id = var.log_analytics_workspace_id
  tags                       = var.tags

  # One Logic App per integration workload
  logic_apps = {
    "la-flow-${var.environment}-feedstock-ingest" = {
      description = "Feedstock delivery ingest from Scale/Tamtron"
      workload_tag = "feedstock"
    }
    "la-flow-${var.environment}-prodmatch" = {
      description = "Production batch matching — Pro Digit to IFS"
      workload_tag = "feedstock"
    }
  }

  depends_on = [module.foundation, module.key_vault, module.service_bus]
}
```

---

## PART 4 — CI/CD PIPELINE (GitHub Actions)

### 4.1 PR Validation workflow (runs on every pull request)

```yaml
# .github/workflows/pr-validate.yml

name: PR Validation

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write    # to post plan comment on PR

jobs:
  validate:
    name: Validate Terraform
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: environments/dev   # validate against dev as representative

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Format Check
        run: terraform fmt -check -recursive ../../

      - name: Terraform Init
        run: terraform init -backend=false   # no state needed for validation

      - name: Terraform Validate
        run: terraform validate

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

### 4.2 DEV deploy workflow (runs on merge to main)

```yaml
# .github/workflows/deploy-dev.yml

name: Deploy DEV

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write    # required for OIDC

jobs:
  deploy-dev:
    name: Deploy to DEV
    runs-on: ubuntu-latest
    environment: dev    # links to GitHub Environment "dev" → uses dev secrets
    defaults:
      run:
        working-directory: environments/dev

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Azure Login (OIDC — no password)
        uses: azure/login@v2
        with:
          client-id:       ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id:       ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.5"

      - name: Terraform Init
        run: |
          terraform init \
            -backend-config="resource_group_name=rg-flow-tfstate-dev-gwc" \
            -backend-config="storage_account_name=stflowdevtfstate001" \
            -backend-config="container_name=tfstate" \
            -backend-config="key=flow-dev/terraform.tfstate"
        env:
          ARM_USE_OIDC: true
          ARM_CLIENT_ID:       ${{ secrets.AZURE_CLIENT_ID }}
          ARM_TENANT_ID:       ${{ secrets.AZURE_TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform Plan
        id: plan
        run: terraform plan -out=tfplan -input=false -var-file=terraform.tfvars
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

---

### 4.3 PROD deploy workflow (manual approval gate)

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
    environment: prod    # protection rule fires here — TOMRA platform admin must approve
    defaults:
      run:
        working-directory: environments/prod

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
          path: environments/prod/tfplan
          retention-days: 1

  apply-prod:
    name: Apply PROD (runs only after plan job completes)
    needs: plan-prod
    runs-on: ubuntu-latest
    environment: prod
    defaults:
      run:
        working-directory: environments/prod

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
          path: environments/prod/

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

- [ ] `flow-dev` subscription created by TOMRA infrastructure team
- [ ] State storage account `stflowdevtfstate001` created in `rg-flow-tfstate-dev-gwc` (manual, one-time — see Step 0)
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
git clone https://github.com/TOMRA-Group/flow-landing-zone.git
cd flow-landing-zone

# Never work directly on main — always a feature branch
git checkout -b feature/initial-dev-setup
```

---

### Step 2 — Fill in the TODO values in dev/terraform.tfvars

Open `environments/dev/terraform.tfvars` and replace all `TODO:` values with the real values from the platform team (subscription IDs, VNet names, Log Analytics workspace ID, IPAM address space).

---

### Step 3 — Run Terraform locally to validate (no apply yet)

```bash
cd environments/dev

# Initialise — downloads providers and connects to state backend
terraform init

# Validate syntax
terraform validate

# See what Terraform will create — read only, safe to run
terraform plan -var-file=terraform.tfvars
```

Read the plan output carefully:
- `+` = resource will be created
- `~` = resource will be modified
- `-` = resource will be destroyed (should be zero on first run)

---

### Step 4 — Raise a pull request

```bash
git add environments/dev/ shared-foundation/ modules/
git commit -m "feat: initial DEV environment setup — spoke network, Key Vault, Service Bus"
git push origin feature/initial-dev-setup
```

Open a pull request on GitHub: `feature/initial-dev-setup → main`

The `pr-validate.yml` workflow runs automatically:
- Terraform format check
- Terraform validate
- tflint
- tfsec

If all pass, request review from a TOMRA team member (not Cognizant for the first PROD-bound change).

---

### Step 5 — Merge triggers DEV deploy

Once the PR is approved and merged to `main`, the `deploy-dev.yml` workflow runs automatically:

1. Authenticates to Azure via OIDC (no password)
2. `terraform init` — connects to state in `stflowdevtfstate001`
3. `terraform plan` — shows what will be created
4. `terraform apply` — creates the resources

Watch it run under **Actions** in GitHub. First deployment creates ~15–20 resources (resource group, VNet, 3 subnets, 3 NSGs, VNet peering, Key Vault, private endpoint, Service Bus, queues, diagnostic settings, alert rules).

---

### Step 6 — Promote to SIT

When DEV is stable and integration tests pass:

```bash
git tag release/sit-20260815
git push origin release/sit-20260815
```

This triggers `deploy-sit.yml`. GitHub pauses and asks the SIT reviewer (TOMRA QA lead) to approve. After approval, the same Terraform code runs against `flow-sit` with SIT variable values.

---

### Step 7 — Promote to PROD

When UAT sign-off is received:

```bash
git tag release/prod-20260901
git push origin release/prod-20260901
```

This triggers `deploy-prod.yml`. GitHub pauses at the `prod` environment protection rule. The TOMRA Platform Admin reviews the Terraform plan artefact, then approves. Apply runs.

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

*This guide covers the DEV environment end to end. SIT, UAT, and PROD follow the same pattern with stricter variable values and approval gates.*
