# Azure Landing Zone – Complete Setup Reference Guide
**Version:** 1.1 | **Date:** 2026-07-09 | **ARB Status:** Approved for Dev Go-Live
**Audience:** Engineer setting up Azure Landing Zone with limited Azure experience
**Scope:** Development Landing Zone (Day 1–15) + Production Landing Zone (Day 30–90)

---

## HOW TO USE THIS DOCUMENT

Read it **top to bottom once** before touching Azure. Then follow the **Day-by-Day Implementation Plan** in Part 16.
Every section follows this pattern:
1. **What it is** – plain-English explanation
2. **What we build** – the decision made
3. **How to build it** – Terraform code + Azure Portal steps
4. **How to verify** – how you know it worked

---

## CHANGE LOG

| Version | Date | Section | Change | ARB Finding |
|---|---|---|---|---|
| 1.1 | 2026-07-09 | Part 7 | Added Route Tables / UDRs for all spoke subnets | R1 – Critical |
| 1.1 | 2026-07-09 | Part 7 | Added Network Watcher + NSG Flow Logs | R6 – High |
| 1.1 | 2026-07-09 | Part 7 | Added Azure Private DNS Resolver | R7 – High |
| 1.1 | 2026-07-09 | Part 8 | Replaced vague CA note with explicit enforcement schedule | R3 – Critical |
| 1.1 | 2026-07-09 | Part 8 | Added Entra ID Protection section | R10 – High |
| 1.1 | 2026-07-09 | Part 8 | Added Guest / External User Governance | R11 – High |
| 1.1 | 2026-07-09 | Part 8 | Added GitHub Actions OIDC federated credential setup | R19 – High |
| 1.1 | 2026-07-09 | Part 10 | Added Entra ID log integration to Log Analytics | R12 – High |
| 1.1 | 2026-07-09 | Part 10 | Added Sentinel basic setup (Day 8) | R5 – Critical |
| 1.1 | 2026-07-09 | Part 11 | Added budget variable validation guard | R4 – Critical |
| 1.1 | 2026-07-09 | Part 11 | Added Cost Anomaly Detection guidance | R13 – High |
| 1.1 | 2026-07-09 | Part 11 | Added VM auto-shutdown Terraform (moved from Day 60) | R14 – High |
| 1.1 | 2026-07-09 | Part 12 | Replaced single Key Vault with 3 purpose-separated vaults | R2 – Critical |
| 1.1 | 2026-07-09 | Part 13 | Added pre-commit hooks configuration | R16 – High |
| 1.1 | 2026-07-09 | Part 13 | Added destroy protection on critical resources | R30 – Medium |
| 1.1 | 2026-07-09 | Part 14 | Added tflint to Security Scan stage | R17 – High |
| 1.1 | 2026-07-09 | Part 14 | Added PR plan decoration to GitHub Actions | R18 – High |
| 1.1 | 2026-07-09 | Part 16 | Day 8: Added Sentinel basic connector setup | R5 – Critical |
| 1.1 | 2026-07-09 | Part 16 | Day 12–13: Added explicit CA enforcement schedule | R3 – Critical |
| 1.1 | 2026-07-09 | Part 17 | Added checklist items: UDRs, Network Watcher, Flow Logs, Sentinel, Entra ID Protection | Multiple |
| 1.1 | 2026-07-09 | Part 18 | Removed auto-shutdown and Sentinel from Day 60 (moved to Day 1 and Day 8) | R5, R14 |
| 1.1 | 2026-07-09 | New Part 21 | Added Production Enhancements section | Multiple |
| 1.1 | 2026-07-09 | New Appendix A | Added Deferred Enhancements appendix | Multiple |

---

## PART 1 – WHAT IS AN AZURE LANDING ZONE?

### Plain English Explanation
A Landing Zone is the **pre-built foundation** you set up in Azure *before* any application gets deployed. Think of it like buying land and connecting utilities (electricity, water, roads, security fence) before building a house. Without it, every team builds their own plumbing, their own security, their own network — creating chaos.

### What a Landing Zone Provides
| Concern | Without Landing Zone | With Landing Zone |
|---|---|---|
| Network | Every team creates their own VNet | One central hub, controlled spokes |
| Security | No consistent controls | Policies enforced automatically |
| Cost | Surprise bills, no visibility | Budgets, alerts, enforced SKU limits |
| Identity | Shared accounts, no governance | Groups, roles, PIM, break-glass |
| Compliance | Manual checks | Automated policy compliance |
| Monitoring | Logs scattered everywhere | Central Log Analytics workspace |

### Two Landing Zones We Build
```
DEV Landing Zone  →  Deploy in Days 1–15  (low cost, simplified)
PROD Landing Zone →  Deploy in Days 30–90 (full enterprise, hardened)
```

---

## PART 2 – BIG PICTURE ARCHITECTURE

```mermaid
graph TD
    TRG["🏢 Tenant Root Group\n(Your Azure AD)"]

    TRG --> PLATFORM["📦 mg-platform\n(Shared Infrastructure)"]
    TRG --> LZ["🚀 mg-landingzones\n(Workload Environments)"]
    TRG --> SANDBOX["🧪 mg-sandbox\n(Experiments)"]
    TRG --> DECOM["🗑️ mg-decommissioned\n(Retired)"]

    PLATFORM --> CONN["🌐 mg-platform-connectivity\nHub VNet, VPN, Bastion, DNS"]
    PLATFORM --> MGMT["📊 mg-platform-management\nLog Analytics, Automation"]
    PLATFORM --> IDENT["🔑 mg-platform-identity\nEntra ID, Domain Services"]

    LZ --> PROD["🏭 mg-lz-production\nProd Workloads"]
    LZ --> NONPROD["🔧 mg-lz-nonproduction\nDev / Test / UAT"]

    CONN --> SUB_DEV_HUB["📋 sub-dev-connectivity\n(Hub VNet, VPN, Bastion)"]
    NONPROD --> SUB_DEV_WL["📋 sub-dev-workload\n(Dev Applications)"]

    CONN --> SUB_PROD_HUB["📋 sub-prod-connectivity\n(Hub VNet, Firewall)"]
    MGMT --> SUB_PROD_MGMT["📋 sub-prod-management\n(Monitoring, Automation)"]
    IDENT --> SUB_PROD_IDENT["📋 sub-prod-identity\n(Domain Services)"]
    PROD --> SUB_PROD_WL["📋 sub-prod-workload\n(Production Applications)"]
```

---

## PART 3 – MANAGEMENT GROUP HIERARCHY

### What Are Management Groups?
Management Groups are **containers for subscriptions**. They exist purely for governance — you apply policies and RBAC at a management group level, and everything under it **inherits** those rules automatically.

> **Key rule**: A policy set at `mg-landingzones` automatically applies to `mg-lz-production` AND `mg-lz-nonproduction` without any extra configuration.

### Hierarchy Decision

```
Tenant Root Group
├── mg-platform                    ← Shared infrastructure (networking, monitoring, identity)
│   ├── mg-platform-connectivity   ← Hub VNets, VPN Gateway, Azure Firewall
│   ├── mg-platform-management     ← Log Analytics, Azure Automation, Update Management
│   └── mg-platform-identity       ← Entra ID Connect, Domain Controllers
├── mg-landingzones                ← All workload subscriptions live here
│   ├── mg-lz-production           ← Production workloads only
│   └── mg-lz-nonproduction        ← Dev, Test, UAT workloads
├── mg-sandbox                     ← Developer experiments, no prod data, auto-expire
└── mg-decommissioned              ← Moved here before deletion (prevents accidents)
```

### Policy Inheritance Map

| Management Group | Policies Applied Here | Inherited By |
|---|---|---|
| Tenant Root | Deny non-approved regions, Require HTTPS | Everything |
| mg-platform | No public IPs on VMs | Connectivity, Management, Identity subs |
| mg-landingzones | Require tags, Enforce private endpoints | All workload subs |
| mg-lz-production | CIS compliance, No public storage | Prod workload sub only |
| mg-lz-nonproduction | Relaxed SKU policy, Cost limits | Dev workload sub only |
| mg-sandbox | Auto-shutdown, 30-day resource expiry | Sandbox sub only |

### Terraform – Management Groups

```hcl
# modules/management-groups/main.tf

resource "azurerm_management_group" "platform" {
  name         = "mg-platform"
  display_name = "Platform"
}

resource "azurerm_management_group" "platform_connectivity" {
  name                       = "mg-platform-connectivity"
  display_name               = "Connectivity"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "platform_management" {
  name                       = "mg-platform-management"
  display_name               = "Management"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "platform_identity" {
  name                       = "mg-platform-identity"
  display_name               = "Identity"
  parent_management_group_id = azurerm_management_group.platform.id
}

resource "azurerm_management_group" "landingzones" {
  name         = "mg-landingzones"
  display_name = "Landing Zones"
}

resource "azurerm_management_group" "lz_production" {
  name                       = "mg-lz-production"
  display_name               = "Production"
  parent_management_group_id = azurerm_management_group.landingzones.id
}

resource "azurerm_management_group" "lz_nonproduction" {
  name                       = "mg-lz-nonproduction"
  display_name               = "NonProduction"
  parent_management_group_id = azurerm_management_group.landingzones.id
}

resource "azurerm_management_group" "sandbox" {
  name         = "mg-sandbox"
  display_name = "Sandbox"
}

resource "azurerm_management_group" "decommissioned" {
  name         = "mg-decommissioned"
  display_name = "Decommissioned"
}
```

### Verification
- Azure Portal → Management Groups → Confirm all 9 groups exist
- Click `mg-lz-nonproduction` → verify `sub-dev-workload` is under it

---

## PART 4 – SUBSCRIPTION STRATEGY

### What Are Subscriptions?
A subscription is a **billing and governance boundary** in Azure. Resources inside one subscription are billed together. You use multiple subscriptions to isolate environments, control costs independently, and apply different governance.

### Subscriptions to Create

| Subscription Name | Purpose | Management Group | Environment |
|---|---|---|---|
| `sub-dev-connectivity` | Hub VNet, VPN Gateway, Bastion, Private DNS | mg-platform-connectivity | Dev |
| `sub-dev-workload` | All Dev application resources | mg-lz-nonproduction | Dev |
| `sub-prod-connectivity` | Prod Hub VNet, Azure Firewall, ExpressRoute | mg-platform-connectivity | Prod |
| `sub-prod-management` | Log Analytics, Automation, Backup Vault | mg-platform-management | Prod |
| `sub-prod-identity` | Entra ID DS, Domain Controllers | mg-platform-identity | Prod |
| `sub-prod-workload` | All Production application resources | mg-lz-production | Prod |
| `sub-sandbox` | Developer experiments only | mg-sandbox | Sandbox |

### Subscription Ownership Model
Each subscription must have:
- **Owner**: Platform Engineering Team (via Entra group, not individuals)
- **Billing**: Linked to customer's Enterprise Agreement or Pay-As-You-Go
- **Budget**: Configured before any workloads are deployed

### Naming Standard
```
sub-{environment}-{purpose}

Examples:
sub-dev-connectivity
sub-dev-workload
sub-prod-management
sub-sandbox
```

### How to Create Subscriptions
> If the customer has an Enterprise Agreement (EA), subscriptions are created via the EA portal.
> For Pay-As-You-Go, they are created via Azure Portal > Subscriptions > Add.

After creation, move to the correct Management Group:
```bash
# Azure CLI – move subscription to management group
az account management-group subscription add \
  --name "mg-lz-nonproduction" \
  --subscription "sub-dev-workload"
```

---

## PART 5 – NAMING STANDARDS

### Convention Format
```
{resource-type}-{environment}-{region}-{name}-{instance}
```

### Region Short Codes
| Azure Region | Short Code |
|---|---|
| North Europe (Ireland) | neu |
| West Europe (Netherlands) | weu |

### Naming Examples

| Resource | Dev Example | Prod Example |
|---|---|---|
| Resource Group | `rg-dev-neu-connectivity-001` | `rg-prod-neu-connectivity-001` |
| VNet | `vnet-dev-neu-hub-001` | `vnet-prod-neu-hub-001` |
| Subnet | `snet-dev-neu-compute-001` | `snet-prod-neu-compute-001` |
| VPN Gateway | `vpng-dev-neu-hub-001` | `vpng-prod-neu-hub-001` |
| Bastion | `bas-dev-neu-hub-001` | `bas-prod-neu-hub-001` |
| Key Vault | `kv-dev-neu-platform-001` | `kv-prod-neu-platform-001` |
| Log Analytics | `law-dev-neu-platform-001` | `law-prod-neu-platform-001` |
| Storage Account | `stdevneupf001` | `stprodneupf001` |
| NSG | `nsg-dev-neu-compute-001` | `nsg-prod-neu-compute-001` |
| Route Table | `rt-dev-neu-spoke-001` | `rt-prod-neu-spoke-001` |
| Management Group | `mg-platform-connectivity` | ← same (no env in MG names) |

> **Storage Accounts**: No hyphens allowed. Max 24 chars. Use `st{env}{region}{purpose}{instance}`.

---

## PART 6 – MANDATORY TAGGING STANDARDS

### Why Tags Matter
Tags are how you answer: "Who owns this resource?", "Which team gets charged?", "What environment is this?"
Without tags, cost reports are useless and governance breaks down.

### Required Tags (Enforced by Policy – Resources Fail Without These)

| Tag Key | Example Value | Purpose |
|---|---|---|
| `Environment` | `dev` / `test` / `uat` / `prod` | Environment classification |
| `Application` | `platform` / `ecommerce` / `payments` | Owning application |
| `Owner` | `platform-team@company.com` | Accountable team email |
| `CostCenter` | `CC-1234` | Finance cost allocation |
| `BusinessUnit` | `IT-Platform` | Organizational unit |
| `ManagedBy` | `Terraform` | How resource is managed |

### Optional Tags

| Tag Key | Example | Purpose |
|---|---|---|
| `Project` | `LandingZone-2026` | Project tracking |
| `Department` | `Engineering` | Department reporting |
| `ExpiryDate` | `2026-12-31` | Sandbox auto-cleanup |

### Terraform Default Tags (apply to every resource)

```hcl
# environments/dev/locals.tf

locals {
  common_tags = {
    Environment  = "dev"
    Application  = "platform"
    Owner        = "platform-team@company.com"
    CostCenter   = "CC-1001"
    BusinessUnit = "IT-Platform"
    ManagedBy    = "Terraform"
  }
}
```

---

## PART 7 – NETWORK ARCHITECTURE

### Concept: Hub-and-Spoke
```
Hub = Your central "exchange" (VPN, Firewall, DNS all live here)
Spoke = Your workload networks (one per environment)
Peering = The private motorway connecting hub and spoke
```

All traffic between spokes MUST go through the hub. No spoke-to-spoke direct connectivity.

### Network Topology Diagram

```mermaid
graph TD
    subgraph "sub-dev-connectivity (Hub)"
        HUBVNET["🌐 vnet-dev-neu-hub-001\n10.0.0.0/16"]
        VPN["🔒 VPN Gateway\n10.0.0.0/27 GatewaySubnet"]
        BAS["🖥️ Azure Bastion\n10.0.1.0/26"]
        DNS["📡 Private DNS Zones\n(privatelink.*)"]
        FW_RES["🔥 AzureFirewallSubnet\n10.0.3.0/26 RESERVED"]
        SHARED["⚙️ SharedServicesSubnet\n10.0.2.0/24"]
        MGMT["🔧 ManagementSubnet\n10.0.4.0/24"]
    end

    subgraph "sub-dev-workload (Dev Spoke)"
        DEVVNET["🌐 vnet-dev-neu-spoke-001\n10.1.0.0/16"]
        APPGW["⚡ AppGatewaySubnet\n10.1.0.0/24"]
        PE["🔌 PrivateEndpointSubnet\n10.1.1.0/24"]
        COMPUTE["💻 ComputeSubnet\n10.1.2.0/24"]
        AKS_RES["☸️ FutureAKSSubnet\n10.1.4.0/22 RESERVED"]
    end

    INTERNET((🌍 Internet)) -->|P2S VPN| VPN
    VPN --> HUBVNET
    HUBVNET <-->|VNet Peering| DEVVNET
    BAS -->|RDP/SSH via browser| COMPUTE
    DNS -.->|DNS resolution| DEVVNET
```

### Complete IP Addressing Plan

#### Hub VNet – `10.0.0.0/16`

| Subnet | CIDR | Purpose | Notes |
|---|---|---|---|
| GatewaySubnet | 10.0.0.0/27 | VPN Gateway (Azure reserved name) | Must be /27 or larger |
| AzureBastionSubnet | 10.0.1.0/26 | Azure Bastion (Azure reserved name) | Must be /26 or larger |
| SharedServicesSubnet | 10.0.2.0/24 | DNS forwarders, shared tools | 254 hosts |
| AzureFirewallSubnet | 10.0.3.0/26 | RESERVED for future Azure Firewall | Do not use yet |
| ManagementSubnet | 10.0.4.0/24 | Management tools, Automation | 254 hosts |

#### Dev Spoke – `10.1.0.0/16`

| Subnet | CIDR | Purpose | Notes |
|---|---|---|---|
| AppGatewaySubnet | 10.1.0.0/24 | Application Gateway (WAF) | 254 hosts |
| PrivateEndpointSubnet | 10.1.1.0/24 | Private Endpoints for PaaS | 254 hosts |
| ComputeSubnet | 10.1.2.0/24 | VMs, App Services, Functions | 254 hosts |
| FutureAKSSubnet | 10.1.4.0/22 | RESERVED for AKS node pools | 1022 hosts |

#### Reserved for Future Environments

| Environment | VNet CIDR | Notes |
|---|---|---|
| Test Spoke | 10.2.0.0/16 | Do not allocate yet |
| UAT Spoke | 10.3.0.0/16 | Do not allocate yet |
| Prod Hub | 10.10.0.0/16 | Prod hub, separate from Dev |
| Prod Spoke | 10.11.0.0/16 | Prod workloads |

> **Rule**: Never overlap IP ranges. 10.0–10.3 for Dev/Non-Prod. 10.10+ for Prod. Reserve 10.4–10.9 for expansion.

### Terraform – Hub VNet

```hcl
# modules/networking-hub/main.tf

resource "azurerm_resource_group" "hub" {
  name     = "rg-dev-neu-connectivity-001"
  location = var.location
  tags     = var.tags
}

resource "azurerm_virtual_network" "hub" {
  name                = "vnet-dev-neu-hub-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  address_space       = ["10.0.0.0/16"]
  tags                = var.tags
}

resource "azurerm_subnet" "gateway" {
  name                 = "GatewaySubnet"    # Must be exactly this name
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.0.0/27"]
}

resource "azurerm_subnet" "bastion" {
  name                 = "AzureBastionSubnet"   # Must be exactly this name
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.1.0/26"]
}

resource "azurerm_subnet" "shared_services" {
  name                 = "SharedServicesSubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.2.0/24"]
}

resource "azurerm_subnet" "firewall" {
  name                 = "AzureFirewallSubnet"  # Reserved – do not deploy yet
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.3.0/26"]
}

resource "azurerm_subnet" "management" {
  name                 = "ManagementSubnet"
  resource_group_name  = azurerm_resource_group.hub.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.4.0/24"]
}
```

### Terraform – Dev Spoke VNet

```hcl
# modules/networking-spoke/main.tf

resource "azurerm_resource_group" "spoke" {
  name     = "rg-dev-neu-workload-001"
  location = var.location
  tags     = var.tags
}

resource "azurerm_virtual_network" "spoke" {
  name                = "vnet-dev-neu-spoke-001"
  resource_group_name = azurerm_resource_group.spoke.name
  location            = azurerm_resource_group.spoke.location
  address_space       = ["10.1.0.0/16"]
  tags                = var.tags
}

resource "azurerm_subnet" "appgateway" {
  name                 = "AppGatewaySubnet"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = ["10.1.0.0/24"]
}

resource "azurerm_subnet" "private_endpoints" {
  name                 = "PrivateEndpointSubnet"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = ["10.1.1.0/24"]

  private_endpoint_network_policies = "Disabled"
}

resource "azurerm_subnet" "compute" {
  name                 = "ComputeSubnet"
  resource_group_name  = azurerm_resource_group.spoke.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = ["10.1.2.0/24"]
}
```

### Terraform – VNet Peering (Hub ↔ Spoke)

```hcl
# modules/peering/main.tf

# Hub → Spoke
resource "azurerm_virtual_network_peering" "hub_to_spoke" {
  name                      = "peer-hub-to-devspoke"
  resource_group_name       = azurerm_resource_group.hub.name
  virtual_network_name      = azurerm_virtual_network.hub.name
  remote_virtual_network_id = azurerm_virtual_network.spoke.id

  allow_forwarded_traffic      = true
  allow_gateway_transit        = true   # Hub shares its VPN gateway
  use_remote_gateways          = false
}

# Spoke → Hub
resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  name                      = "peer-devspoke-to-hub"
  resource_group_name       = azurerm_resource_group.spoke.name
  virtual_network_name      = azurerm_virtual_network.spoke.name
  remote_virtual_network_id = azurerm_virtual_network.hub.id

  allow_forwarded_traffic      = true
  allow_gateway_transit        = false
  use_remote_gateways          = true   # Use the hub's VPN gateway
}
```

### VPN Gateway (Point-to-Site – Developer Access)

```hcl
# modules/vpn-gateway/main.tf

resource "azurerm_public_ip" "vpn" {
  name                = "pip-dev-neu-vpngw-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = var.tags
}

resource "azurerm_virtual_network_gateway" "vpn" {
  name                = "vpng-dev-neu-hub-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  type                = "Vpn"
  vpn_type            = "RouteBased"
  sku                 = "VpnGw1"        # Dev: VpnGw1. Prod: VpnGw2 or higher
  enable_bgp          = false
  tags                = var.tags

  ip_configuration {
    name                          = "vpngateway-ipconfig"
    public_ip_address_id          = azurerm_public_ip.vpn.id
    private_ip_address_allocation = "Dynamic"
    subnet_id                     = azurerm_subnet.gateway.id
  }

  vpn_client_configuration {
    address_space = ["172.16.0.0/24"]   # P2S client IPs – do not overlap with VNet ranges

    aad_tenant   = "https://login.microsoftonline.com/${var.tenant_id}"
    aad_audience = "41b23e61-6c1e-4545-b367-cd054e0ed4b4"  # Azure VPN App ID
    aad_issuer   = "https://sts.windows.net/${var.tenant_id}/"

    vpn_client_protocols = ["OpenVPN"]  # Required for Entra ID auth
  }
}
```

> **Note**: VPN Gateway takes 30–45 minutes to deploy. Start it early in Day 4.

### Azure Bastion

```hcl
# modules/bastion/main.tf

resource "azurerm_public_ip" "bastion" {
  name                = "pip-dev-neu-bastion-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = var.tags
}

resource "azurerm_bastion_host" "bastion" {
  name                = "bas-dev-neu-hub-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  sku                 = "Basic"   # Dev: Basic. Prod: Standard (for host scaling)
  tags                = var.tags

  ip_configuration {
    name                 = "bastion-ipconfig"
    subnet_id            = azurerm_subnet.bastion.id
    public_ip_address_id = azurerm_public_ip.bastion.id
  }
}
```

### NSG Design

```hcl
# modules/nsg/main.tf – Compute Subnet NSG

resource "azurerm_network_security_group" "compute" {
  name                = "nsg-dev-neu-compute-001"
  resource_group_name = azurerm_resource_group.spoke.name
  location            = azurerm_resource_group.spoke.location
  tags                = var.tags

  # INBOUND
  security_rule {
    name                       = "Allow-Bastion-SSH-RDP"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["22", "3389"]
    source_address_prefix      = "10.0.1.0/26"    # Bastion subnet only
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "Allow-Internal-VNet"
    priority                   = 200
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "VirtualNetwork"
    destination_address_prefix = "VirtualNetwork"
  }

  security_rule {
    name                       = "Deny-All-Inbound"
    priority                   = 4000
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  # OUTBOUND
  security_rule {
    name                       = "Allow-Internet-Outbound"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["80", "443"]
    source_address_prefix      = "*"
    destination_address_prefix = "Internet"
  }
}

resource "azurerm_subnet_network_security_group_association" "compute" {
  subnet_id                 = azurerm_subnet.compute.id
  network_security_group_id = azurerm_network_security_group.compute.id
}
```

### Private DNS Zones

```hcl
# modules/private-dns/main.tf

locals {
  dns_zones = [
    "privatelink.blob.core.windows.net",
    "privatelink.file.core.windows.net",
    "privatelink.vaultcore.azure.net",
    "privatelink.azurewebsites.net",
    "privatelink.database.windows.net",
    "privatelink.azurecr.io",
    "privatelink.servicebus.windows.net",
  ]
}

resource "azurerm_private_dns_zone" "zones" {
  for_each            = toset(local.dns_zones)
  name                = each.value
  resource_group_name = azurerm_resource_group.hub.name
  tags                = var.tags
}

# Link DNS zones to Hub VNet (so VMs in hub can resolve private endpoints)
resource "azurerm_private_dns_zone_virtual_network_link" "hub" {
  for_each              = toset(local.dns_zones)
  name                  = "link-hub-${replace(each.value, ".", "-")}"
  resource_group_name   = azurerm_resource_group.hub.name
  private_dns_zone_name = azurerm_private_dns_zone.zones[each.value].name
  virtual_network_id    = azurerm_virtual_network.hub.id
  registration_enabled  = false
  tags                  = var.tags
}

# Link DNS zones to Dev Spoke (so Dev VMs can also resolve private endpoints)
resource "azurerm_private_dns_zone_virtual_network_link" "dev_spoke" {
  for_each              = toset(local.dns_zones)
  name                  = "link-devspoke-${replace(each.value, ".", "-")}"
  resource_group_name   = azurerm_resource_group.hub.name
  private_dns_zone_name = azurerm_private_dns_zone.zones[each.value].name
  virtual_network_id    = azurerm_virtual_network.spoke.id
  registration_enabled  = false
  tags                  = var.tags
}
```

### Route Tables / User Defined Routes (UDRs)
> **ARB Critical Finding R1** — Route tables must exist before Azure Firewall is added. Without them, spoke traffic bypasses the firewall entirely when it is deployed.

```hcl
# modules/route-tables/main.tf

resource "azurerm_route_table" "spoke" {
  name                          = "rt-dev-neu-spoke-001"
  resource_group_name           = azurerm_resource_group.spoke.name
  location                      = azurerm_resource_group.spoke.location
  bgp_route_propagation_enabled = false   # Disable BGP propagation – use explicit routes only
  tags                          = var.tags

  route {
    name                   = "default-to-hub"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualNetworkGateway"
    # When Azure Firewall is added: change next_hop_type to "VirtualAppliance"
    # and set next_hop_in_ip_address to the Firewall private IP
  }

  route {
    name           = "blackhole-rfc1918-a"
    address_prefix = "10.0.0.0/8"
    next_hop_type  = "VirtualNetworkGateway"
    # Routes RFC-1918 space through hub — prevents spoke-to-spoke bypass
  }
}

# Associate route table with all spoke subnets
resource "azurerm_subnet_route_table_association" "compute" {
  subnet_id      = azurerm_subnet.compute.id
  route_table_id = azurerm_route_table.spoke.id
}

resource "azurerm_subnet_route_table_association" "private_endpoints" {
  subnet_id      = azurerm_subnet.private_endpoints.id
  route_table_id = azurerm_route_table.spoke.id
}

resource "azurerm_subnet_route_table_association" "appgateway" {
  subnet_id      = azurerm_subnet.appgateway.id
  route_table_id = azurerm_route_table.spoke.id
}
```

> **When Azure Firewall is added (Production):** Change `next_hop_type` to `"VirtualAppliance"` and set `next_hop_in_ip_address` to the Firewall's private IP. Only the route table needs updating — no subnet or peering changes required.

### Network Watcher
> **ARB High Finding R6** — Required for NSG flow logs and all network diagnostics.

```hcl
# modules/network-watcher/main.tf

resource "azurerm_resource_group" "network_watcher" {
  name     = "NetworkWatcherRG"    # Azure convention — keep this exact name
  location = var.location
  tags     = var.tags
}

resource "azurerm_network_watcher" "main" {
  name                = "nw-dev-neu-001"
  resource_group_name = azurerm_resource_group.network_watcher.name
  location            = azurerm_resource_group.network_watcher.location
  tags                = var.tags
}
```

**Verification:**
```bash
az network watcher list --output table
# Should show nw-dev-neu-001 in northeurope with ProvisioningState = Succeeded
```

### NSG Flow Logs
> **ARB High Finding R6** — Without flow logs there is no network traffic history for security investigations.

```hcl
# modules/nsg/flow-logs.tf

# Storage account for flow log retention
resource "azurerm_storage_account" "flowlogs" {
  name                     = "stdevneunsgflow001"
  resource_group_name      = azurerm_resource_group.hub.name
  location                 = azurerm_resource_group.hub.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  min_tls_version          = "TLS1_2"
  https_traffic_only_enabled      = true
  allow_nested_items_to_be_public = false
  tags                     = var.tags
}

resource "azurerm_network_watcher_flow_log" "compute_nsg" {
  network_watcher_name = azurerm_network_watcher.main.name
  resource_group_name  = azurerm_resource_group.network_watcher.name
  name                 = "flowlog-nsg-compute"

  network_security_group_id = azurerm_network_security_group.compute.id
  storage_account_id        = azurerm_storage_account.flowlogs.id
  enabled                   = true

  retention_policy {
    enabled = true
    days    = 30    # Dev: 30 days. Prod: 90 days minimum
  }

  traffic_analytics {
    enabled               = true
    workspace_id          = azurerm_log_analytics_workspace.platform.workspace_id
    workspace_region      = azurerm_log_analytics_workspace.platform.location
    workspace_resource_id = azurerm_log_analytics_workspace.platform.id
    interval_in_minutes   = 10
  }
}
```

### Azure Private DNS Resolver
> **ARB High Finding R7** — DNS zone links alone don't resolve private endpoint names for VPN-connected developers. The DNS Resolver handles hybrid name resolution.

```hcl
# modules/private-dns/resolver.tf

resource "azurerm_private_dns_resolver" "hub" {
  name                = "dnsresolver-dev-neu-hub-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  virtual_network_id  = azurerm_virtual_network.hub.id
  tags                = var.tags
}

# Inbound endpoint — VPN clients send DNS queries here
resource "azurerm_private_dns_resolver_inbound_endpoint" "hub" {
  name                    = "inbound-neu-001"
  private_dns_resolver_id = azurerm_private_dns_resolver.hub.id
  location                = azurerm_resource_group.hub.location
  tags                    = var.tags

  ip_configurations {
    private_ip_allocation_method = "Dynamic"
    subnet_id                    = azurerm_subnet.shared_services.id
  }
}
```

> **VPN client DNS config:** After deployment, note the inbound endpoint private IP from the portal and set it as the DNS server in the VPN client profile. This ensures developers resolving `mystorageaccount.blob.core.windows.net` get the private IP, not the public IP.

**Verification:**
```bash
az dns-resolver list --resource-group rg-dev-neu-connectivity-001 --output table
```

---

## PART 8 – IDENTITY & RBAC

### Concept: Entra ID Groups → Roles → Scope
Never assign roles directly to individual users. Always:
```
User → (member of) → Entra Group → (role assigned to) → Scope (MG / Sub / RG)
```

### Entra ID Group Design

| Group Name | Members | Purpose |
|---|---|---|
| `grp-platform-admins` | Platform engineers | Full platform management |
| `grp-network-admins` | Network engineers | Network resource management |
| `grp-security-admins` | Security team | Security configuration |
| `grp-dev-contributors` | Senior developers | Deploy resources in dev |
| `grp-developers` | All developers | Read + limited deploy in dev |
| `grp-readers` | Stakeholders, managers | Read-only everywhere |
| `grp-auditors` | Compliance, audit team | Read logs, policies, compliance |
| `grp-breakglass-admins` | 2 emergency accounts only | Emergency access (never used daily) |

### RBAC Assignment Matrix

| Group | Scope | Azure Role | Reason |
|---|---|---|---|
| `grp-platform-admins` | Tenant Root MG | Owner | Must manage all subscriptions |
| `grp-network-admins` | mg-platform-connectivity | Network Contributor | Manage networking only |
| `grp-security-admins` | Tenant Root MG | Security Admin | View + manage security |
| `grp-security-admins` | Tenant Root MG | Security Reader | Read security posture |
| `grp-dev-contributors` | sub-dev-workload | Contributor | Deploy dev workloads |
| `grp-developers` | RG level only | Contributor on specific RGs | Narrowest possible scope |
| `grp-readers` | mg-landingzones | Reader | Read-only on all workloads |
| `grp-auditors` | Tenant Root MG | Reader + Monitoring Reader | Full read for compliance |
| Terraform SP | Tenant Root MG | Owner (temporary bootstrap) | Deploys landing zone |

### PIM – Privileged Identity Management

PIM means: **no one has permanent high privilege**. They request it, provide a justification, it gets approved, and it auto-expires.

| Role | Who | Max Duration | Requires Approval |
|---|---|---|---|
| Global Administrator | Break glass only | 1 hour | Yes – 2 approvers |
| Owner (subscription) | Platform admins | 4 hours | Yes – 1 approver |
| User Access Administrator | Platform admins | 2 hours | Yes – 1 approver |
| Security Admin | Security admins | 8 hours | No – self-activate |

### Terraform – Entra Groups

```hcl
# modules/entra-groups/main.tf

resource "azuread_group" "platform_admins" {
  display_name     = "grp-platform-admins"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "network_admins" {
  display_name     = "grp-network-admins"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "security_admins" {
  display_name     = "grp-security-admins"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "dev_contributors" {
  display_name     = "grp-dev-contributors"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "developers" {
  display_name     = "grp-developers"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "readers" {
  display_name     = "grp-readers"
  security_enabled = true
  mail_enabled     = false
}

resource "azuread_group" "auditors" {
  display_name     = "grp-auditors"
  security_enabled = true
  mail_enabled     = false
}
```

### Terraform – RBAC Assignments

```hcl
# modules/role-assignments/main.tf

# Dev Contributors → Dev Workload Subscription
resource "azurerm_role_assignment" "dev_contributors_sub" {
  scope                = "/subscriptions/${var.sub_dev_workload_id}"
  role_definition_name = "Contributor"
  principal_id         = azuread_group.dev_contributors.object_id
}

# Network Admins → Connectivity Subscription
resource "azurerm_role_assignment" "network_admins_conn" {
  scope                = "/subscriptions/${var.sub_dev_connectivity_id}"
  role_definition_name = "Network Contributor"
  principal_id         = azuread_group.network_admins.object_id
}

# Readers → Landing Zones MG
resource "azurerm_role_assignment" "readers_lz" {
  scope                = "/providers/Microsoft.Management/managementGroups/mg-landingzones"
  role_definition_name = "Reader"
  principal_id         = azuread_group.readers.object_id
}
```

### Break Glass Accounts (CRITICAL – Do This on Day 1)

Break glass accounts are **emergency admin accounts** used only if Entra ID is broken and no one can log in.

**Setup procedure:**
1. Create 2 accounts: `breakglass01@yourtenant.onmicrosoft.com` and `breakglass02@...`
2. Assign Global Administrator permanently (not via PIM)
3. Use 64+ character random passwords — store in physical safe + encrypted vault
4. **Exclude from ALL Conditional Access policies** (or you lock yourself out)
5. Set up alerts so you are notified immediately when these accounts are used
6. Never use them for daily work — test login quarterly to verify they work

### Conditional Access Policies

| Policy Name | Condition | Action |
|---|---|---|
| CA-001-Require-MFA-All-Users | All users, all apps | Require MFA |
| CA-002-Block-Legacy-Auth | Legacy auth protocols | Block |
| CA-003-Require-Compliant-Device-Admins | Platform/Security admins | Require Entra-joined + compliant device |
| CA-004-Block-Risky-Sign-ins | Sign-in risk: High | Block |
| CA-005-Require-MFA-Azure-Management | Access to Azure Portal | Require MFA (separate from CA-001) |

### Conditional Access Enforcement Schedule
> **ARB Critical Finding R3** — CA policies must have defined enforcement dates. Policies that stay in Report-Only indefinitely provide zero protection.

| Policy | Start in | Move to Enforce on | Who approves enforcement |
|---|---|---|---|
| CA-001-Require-MFA-All-Users | Report-Only Day 12 | Day 14 (if no blocking users in logs) | Security Admin |
| CA-002-Block-Legacy-Auth | Report-Only Day 12 | Day 14 (verify no legacy clients in sign-in logs first) | Security Admin |
| CA-003-Require-Compliant-Device-Admins | Report-Only Day 12 | Day 30 (wait until all admin devices are enrolled) | Platform Admin |
| CA-004-Block-Risky-Sign-ins | Requires Entra ID Protection enabled first — see below | Day 16 | Security Admin |
| CA-005-Require-MFA-Azure-Management | Report-Only Day 12 | Day 14 | Security Admin |

**Before enforcing any policy:**
1. Portal → Entra ID → Security → Conditional Access → Workbooks → **Conditional Access Insights**
2. Confirm zero legitimate users appear in the "Failure" column
3. Confirm break glass accounts are excluded from the policy
4. Get written approval from the Security Admin
5. Change policy state from **Report-Only** → **On**

### Entra ID Protection
> **ARB High Finding R10** — Required for risk-based Conditional Access (CA-004) to function. Without it, risk scores are never calculated and CA-004 does nothing.

**Enable via Azure Portal:**
1. Portal → Entra ID → Security → Identity Protection
2. Enable **User risk policy**: Block when user risk = High
3. Enable **Sign-in risk policy**: Require MFA when sign-in risk = Medium or High
4. Enable **MFA registration policy**: Require all users to register MFA

**Weekly operational task:** Portal → Identity Protection → Risky Users → Review and dismiss or confirm each entry.

> Identity Protection is included in Entra ID P2 (part of Microsoft 365 E3/E5 or purchased separately). Confirm the customer has P2 licences before enabling.

### Guest & External User Governance
> **ARB High Finding R11** — Without explicit governance, guest users accumulate with no expiry or review.

**Configure External Collaboration Settings:**
1. Portal → Entra ID → External Identities → External Collaboration Settings
2. Set **Guest invite restrictions**: Only admins and users in the Guest Inviter role can invite
3. Set **Collaboration restrictions**: Allow invitations only to specified domains (add customer partner domains)

**Guest Access Review (configure quarterly):**
1. Portal → Identity Governance → Access Reviews → New Access Review
2. Scope: Guest users only
3. Frequency: Quarterly
4. Reviewer: Group owners
5. Action on non-response: Remove access

**Guest Lifecycle rules:**
| Rule | Setting |
|---|---|
| Who can invite guests | Platform Team only (via Guest Inviter role) |
| Guest access expires | 90 days (enforced via access review) |
| Guest can see directory | No (restrict to their assigned resources only) |
| Domains allowed | Allowlist of known partner domains only |

### GitHub Actions OIDC Setup
> **ARB High Finding R19** — Without these steps, engineers configure a client secret instead of OIDC, creating a stored credential risk.

```bash
# Run after creating the App Registration in Part 13

# Federated credential for GitHub Actions main branch
az ad app federated-credential create \
  --id <app-id> \
  --parameters '{
    "name": "github-actions-main",
    "issuer": "https://token.actions.githubusercontent.com",
    "subject": "repo:<your-org>/<your-repo>:ref:refs/heads/main",
    "audiences": ["api://AzureADTokenExchange"]
  }'

# Federated credential for GitHub Actions pull requests
az ad app federated-credential create \
  --id <app-id> \
  --parameters '{
    "name": "github-actions-pr",
    "issuer": "https://token.actions.githubusercontent.com",
    "subject": "repo:<your-org>/<your-repo>:pull_request",
    "audiences": ["api://AzureADTokenExchange"]
  }'
```

Add these to GitHub repository variables (not secrets):
| Variable | Value |
|---|---|
| `AZURE_CLIENT_ID` | App Registration Client ID |
| `AZURE_TENANT_ID` | Your Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Target subscription ID |

---

## PART 9 – GOVERNANCE & AZURE POLICIES

### What Are Azure Policies?
Azure Policies are **automated rules** that either prevent non-compliant resources from being created (Deny) or flag them (Audit) or automatically fix them (DeployIfNotExists).

### Policy Architecture

```mermaid
graph TD
    TRG["Tenant Root Group"] -->|"Initiatives: Region restriction\nRequired: HTTPS, TLS 1.2"| P1["Applied to ALL subscriptions"]
    LZ["mg-landingzones"] -->|"Initiatives: Tagging required\nPrivate endpoints enforced"| P2["Applied to all workloads"]
    NONPROD["mg-lz-nonproduction"] -->|"Policy: VM SKU restrictions\nBudget enforcement"| P3["Dev/Test/UAT only"]
    PROD["mg-lz-production"] -->|"Policy: CIS compliance\nNo public storage\nDiagnostics enforced"| P4["Prod only"]
```

### Core Policies to Assign

#### At Tenant Root (applies everywhere)

| Policy | Effect | Built-in ID |
|---|---|---|
| Allowed locations | Deny | `e56962a6-4747-49cd-b67b-bf8b01975c4f` |
| Require HTTPS on Storage | Deny | `404c3081-a854-4457-ae30-26a93ef643f9` |
| Require secure transfer (Storage) | Deny | `404c3081-a854-4457-ae30-26a93ef643f9` |
| Audit VMs without Managed Disks | Audit | `06a78e20-9358-41c9-923c-fb736d382a4d` |

#### At mg-landingzones

| Policy | Effect | Notes |
|---|---|---|
| Require tag: Environment | Deny | Custom policy |
| Require tag: CostCenter | Deny | Custom policy |
| Require tag: Owner | Deny | Custom policy |
| Deny public IP on NICs | Deny | Built-in |
| Deploy diagnostic settings | DeployIfNotExists | Built-in initiative |

#### At mg-lz-nonproduction

| Policy | Effect | Notes |
|---|---|---|
| Allowed VM SKUs | Deny | Allow B-series + small D-series only |
| Deny Premium SSD | Deny | Allow Standard SSD / HDD only |

#### At mg-lz-production

| Policy | Effect | Notes |
|---|---|---|
| No public storage accounts | Deny | Built-in |
| Enable Defender for Cloud | DeployIfNotExists | Built-in |
| Deny unencrypted disks | Deny | Built-in |

### Terraform – Allowed Regions Policy

```hcl
# modules/policies/allowed-regions.tf

resource "azurerm_policy_assignment" "allowed_regions" {
  name                 = "allow-northeurope-westeurope"
  display_name         = "Restrict Deployments to North and West Europe"
  policy_definition_id = "/providers/Microsoft.Authorization/policyDefinitions/e56962a6-4747-49cd-b67b-bf8b01975c4f"
  scope                = "/providers/Microsoft.Management/managementGroups/mg-landingzones"

  parameters = jsonencode({
    listOfAllowedLocations = {
      value = ["northeurope", "westeurope", "global"]
    }
  })
}
```

### Terraform – Require Tags Policy (Custom)

```hcl
# modules/policies/require-tags.tf

resource "azurerm_policy_definition" "require_environment_tag" {
  name         = "require-environment-tag"
  policy_type  = "Custom"
  mode         = "All"
  display_name = "Require Environment tag on all resources"

  policy_rule = jsonencode({
    if = {
      field = "tags['Environment']"
      exists = "false"
    }
    then = {
      effect = "Deny"
    }
  })
}

resource "azurerm_management_group_policy_assignment" "require_env_tag" {
  name                 = "require-environment-tag"
  display_name         = "Require Environment tag"
  policy_definition_id = azurerm_policy_definition.require_environment_tag.id
  management_group_id  = "/providers/Microsoft.Management/managementGroups/mg-landingzones"
}
```

### Terraform – VM SKU Restrictions

```hcl
# modules/policies/vm-sku-restrictions.tf

resource "azurerm_policy_assignment" "allowed_vm_skus" {
  name                 = "allowed-vm-skus-nonprod"
  display_name         = "Restrict VM SKUs in NonProduction"
  policy_definition_id = "/providers/Microsoft.Authorization/policyDefinitions/cccc23c7-8427-4f31-a4b3-13c5f2b23a5e"
  scope                = "/providers/Microsoft.Management/managementGroups/mg-lz-nonproduction"

  parameters = jsonencode({
    listOfAllowedSKUs = {
      value = [
        "Standard_B1s", "Standard_B1ms", "Standard_B2s", "Standard_B2ms",
        "Standard_B4ms", "Standard_B8ms",
        "Standard_D2s_v5", "Standard_D4s_v5", "Standard_D8s_v5"
      ]
    }
  })
}
```

---

## PART 10 – MONITORING & OBSERVABILITY

### Monitoring Architecture

```mermaid
graph LR
    subgraph "All Subscriptions"
        ACT["📋 Activity Logs"]
        DIAG["📊 Diagnostic Settings\n(VNet, NSG, Bastion, VPN)"]
        DEF["🛡️ Defender for Cloud"]
    end

    subgraph "sub-dev-connectivity"
        LAW["📦 Log Analytics Workspace\nlaw-dev-neu-platform-001\n90-day retention (dev)"]
        AM["📈 Azure Monitor\nMetrics + Alerts"]
        AI["💡 Application Insights\n(app telemetry)"]
    end

    subgraph "Alerting"
        AG["🔔 Action Group\nEmail + Teams webhook"]
        ALT["⚡ Alert Rules\nVPN down, Cost spike\nResource deletion"]
    end

    ACT --> LAW
    DIAG --> LAW
    DEF --> LAW
    LAW --> AM
    AM --> ALT
    ALT --> AG
```

### Log Analytics Workspace

```hcl
# modules/log-analytics/main.tf

resource "azurerm_resource_group" "monitoring" {
  name     = "rg-dev-neu-monitoring-001"
  location = var.location
  tags     = var.tags
}

resource "azurerm_log_analytics_workspace" "platform" {
  name                = "law-dev-neu-platform-001"
  resource_group_name = azurerm_resource_group.monitoring.name
  location            = azurerm_resource_group.monitoring.location
  sku                 = "PerGB2018"
  retention_in_days   = 90    # Dev: 90 days. Prod: 365 days minimum
  tags                = var.tags
}
```

### Diagnostic Settings – Enable on Everything

```hcl
# modules/diagnostics/main.tf – Example for VPN Gateway

resource "azurerm_monitor_diagnostic_setting" "vpn_gateway" {
  name                       = "diag-vpng-dev-neu-hub-001"
  target_resource_id         = azurerm_virtual_network_gateway.vpn.id
  log_analytics_workspace_id = azurerm_log_analytics_workspace.platform.id

  enabled_log {
    category = "GatewayDiagnosticLog"
  }
  enabled_log {
    category = "TunnelDiagnosticLog"
  }
  enabled_log {
    category = "RouteDiagnosticLog"
  }

  metric {
    category = "AllMetrics"
    enabled  = true
  }
}
```

### Action Group (Alert Notifications)

```hcl
# modules/alerts/action-groups.tf

resource "azurerm_monitor_action_group" "platform_alerts" {
  name                = "ag-dev-platform-critical"
  resource_group_name = azurerm_resource_group.monitoring.name
  short_name          = "plt-critical"
  tags                = var.tags

  email_receiver {
    name                    = "Platform Team"
    email_address           = var.platform_team_email
    use_common_alert_schema = true
  }

  webhook_receiver {
    name                    = "Teams Webhook"
    service_uri             = var.teams_webhook_url
    use_common_alert_schema = true
  }
}
```

### Key Alert Rules

```hcl
# modules/alerts/alert-rules.tf

# Alert: Resource deletion in production
resource "azurerm_monitor_activity_log_alert" "resource_deletion" {
  name                = "alert-resource-deletion-prod"
  resource_group_name = azurerm_resource_group.monitoring.name
  scopes              = ["/subscriptions/${var.sub_prod_workload_id}"]
  tags                = var.tags

  criteria {
    category       = "Administrative"
    operation_name = "Microsoft.Resources/subscriptions/resourceGroups/delete"
    level          = "Warning"
  }

  action {
    action_group_id = azurerm_monitor_action_group.platform_alerts.id
  }
}

# Alert: VPN Gateway disconnect
resource "azurerm_monitor_metric_alert" "vpn_tunnel_down" {
  name                = "alert-vpn-tunnel-down"
  resource_group_name = azurerm_resource_group.monitoring.name
  scopes              = [azurerm_virtual_network_gateway.vpn.id]
  severity            = 0   # Critical
  tags                = var.tags

  criteria {
    metric_namespace = "Microsoft.Network/virtualNetworkGateways"
    metric_name      = "TunnelEgressBytes"
    aggregation      = "Average"
    operator         = "LessThan"
    threshold        = 1
  }

  action {
    action_group_id = azurerm_monitor_action_group.platform_alerts.id
  }
}
```

### Useful KQL Queries

```kusto
-- Failed login attempts (last 24 hours)
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize FailedAttempts = count() by UserPrincipalName, IPAddress
| order by FailedAttempts desc

-- RBAC changes (who changed what permissions)
AzureActivity
| where OperationNameValue contains "roleAssignment"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup, SubscriptionId
| order by TimeGenerated desc

-- NSG rule hits (what traffic is being blocked)
AzureNetworkAnalytics_CL
| where FlowType_s == "MaliciousFlow" or NSGRule_s contains "Deny"
| summarize count() by NSGName_s, DestPort_d, SourceIP_s
| order by count_ desc

-- Resource deployments in last 7 days
AzureActivity
| where TimeGenerated > ago(7d)
| where ActivityStatusValue == "Success"
| where OperationNameValue endswith "write"
| project TimeGenerated, Caller, ResourceGroup, OperationNameValue
```

### Entra ID Log Integration
> **ARB High Finding R12** — Identity events (sign-ins, RBAC changes, PIM activations) are the most critical security data and must flow into Log Analytics from Day 8.

```hcl
# modules/monitoring/entra-logs.tf

resource "azurerm_monitor_aad_diagnostic_setting" "entra_logs" {
  name                       = "diag-entraid-to-law"
  log_analytics_workspace_id = azurerm_log_analytics_workspace.platform.id

  enabled_log { category = "SignInLogs" }
  enabled_log { category = "AuditLogs" }
  enabled_log { category = "NonInteractiveUserSignInLogs" }
  enabled_log { category = "ServicePrincipalSignInLogs" }
  enabled_log { category = "RiskyUsers" }
  enabled_log { category = "UserRiskEvents" }
}
```

**Verification — confirm logs are flowing:**
```kusto
-- Run in Log Analytics after 30 minutes
SigninLogs
| where TimeGenerated > ago(1h)
| summarize count() by ResultType
| order by count_ desc
-- Should show entries if any users have signed in
```

### Microsoft Sentinel – Basic Setup (Day 8)
> **ARB Critical Finding R5** — Sentinel must be active from Day 8. A 45-day window without security detection exposes the platform during its most vulnerable period.

```hcl
# modules/sentinel/main.tf

resource "azurerm_sentinel_log_analytics_workspace_onboarding" "dev" {
  workspace_id = azurerm_log_analytics_workspace.platform.id
}
```

**After Terraform apply — enable these free data connectors in the portal:**
1. Portal → Microsoft Sentinel → Data Connectors
2. Enable: **Microsoft Entra ID** → Connect
3. Enable: **Azure Activity** → Connect
4. Enable: **Microsoft Defender for Cloud** → Connect

**Enable these analytics rules immediately (zero extra cost):**
| Rule Name | Detects |
|---|---|
| Sign-in from unfamiliar location | Account compromise |
| Multiple failed authentication attempts | Brute force attack |
| Privileged role assigned outside PIM | RBAC abuse |
| Rare subscription-level operation by user | Unusual admin activity |

> **Cost note:** Sentinel charges per GB of data ingested beyond the first 10 GB/day free tier. For a Dev environment with basic connectors, expect ~£30–80/month. Entra ID and Azure Activity logs are free within Sentinel.

---

## PART 11 – FINOPS & COST MANAGEMENT

### Budget Design

| Subscription | Monthly Budget | Alert at |
|---|---|---|
| sub-dev-connectivity | **[CUSTOMER TO CONFIRM]** | 50%, 75%, 90%, 100% |
| sub-dev-workload | **[CUSTOMER TO CONFIRM]** | 50%, 75%, 90%, 100% |
| sub-prod-connectivity | **[CUSTOMER TO CONFIRM]** | 50%, 75%, 90%, 100% |
| sub-prod-workload | **[CUSTOMER TO CONFIRM]** | 50%, 75%, 90%, 100% |

> **ARB Critical Finding R4 — DEPLOYMENT BLOCKER:** Do not run `terraform apply` on the budget module until the customer has signed off on actual budget values. The variable below enforces this.

```hcl
# environments/dev/variables.tf – budget validation

variable "dev_workload_budget_amount" {
  type        = number
  description = "Monthly budget for dev workload subscription in EUR. Must be confirmed by customer — do not use a placeholder."

  validation {
    condition     = var.dev_workload_budget_amount > 0
    error_message = "Budget amount must be a positive number agreed with the customer finance team."
  }
}

variable "dev_connectivity_budget_amount" {
  type        = number
  description = "Monthly budget for dev connectivity subscription in EUR."

  validation {
    condition     = var.dev_connectivity_budget_amount > 0
    error_message = "Budget amount must be a positive number agreed with the customer finance team."
  }
}
```

### Terraform – Budgets

```hcl
# modules/budgets/main.tf

resource "azurerm_consumption_budget_subscription" "dev_workload" {
  name            = "budget-dev-workload-monthly"
  subscription_id = "/subscriptions/${var.sub_dev_workload_id}"

  amount     = var.dev_workload_budget_amount
  time_grain = "Monthly"

  time_period {
    start_date = "2026-07-01T00:00:00Z"
    end_date   = "2027-12-01T00:00:00Z"
  }

  notification {
    enabled        = true
    threshold      = 50
    operator       = "GreaterThan"
    threshold_type = "Actual"
    contact_emails = [var.platform_team_email]
  }

  notification {
    enabled        = true
    threshold      = 75
    operator       = "GreaterThan"
    threshold_type = "Actual"
    contact_emails = [var.platform_team_email]
  }

  notification {
    enabled        = true
    threshold      = 90
    operator       = "GreaterThan"
    threshold_type = "Actual"
    contact_emails = [var.platform_team_email, var.finance_team_email]
  }

  notification {
    enabled        = true
    threshold      = 100
    operator       = "GreaterThan"
    threshold_type = "Forecast"    # Forecast = warn before you hit it
    contact_emails = [var.platform_team_email, var.finance_team_email]
  }
}
```

### Cost Optimization Rules

| Resource | Dev Rule | Prod Rule |
|---|---|---|
| VMs | Shutdown 18:00–08:00 weekdays, all weekend | Always on (unless auto-scale) |
| Dev/Test VMs | Use B-series (burstable) | Use D/E-series (consistent) |
| Storage | LRS (Locally Redundant) | ZRS (Zone Redundant) |
| Log Analytics | 90 days retention | 365 days |
| VPN Gateway | VpnGw1 | VpnGw2 minimum |
| Reserved Instances | None (dev changes too much) | 1-year RI for stable workloads |

### Cost Anomaly Detection
> **ARB High Finding R13** — This free built-in feature catches unexpected spend spikes that threshold-based budget alerts miss.

**Enable via Azure Portal (not available in Terraform):**
1. Portal → Cost Management → Cost Alerts → + Add
2. Select: **Anomaly alert**
3. Scope: Each subscription individually
4. Notification email: Platform team + Finance team
5. Repeat for all 4 subscriptions

> Anomaly detection uses ML to detect unusual patterns (e.g., 100 VMs accidentally deployed). It fires within hours of detection, well before the 50% budget threshold alert would trigger.

### VM Auto-Shutdown (Dev Environment)
> **ARB High Finding R14** — Moved from 60-day roadmap to Day 1. Dev VMs running 24/7 cost 3× more than necessary.

```hcl
# modules/compute/auto-shutdown.tf
# Apply this to every VM deployed in the dev environment

resource "azurerm_dev_test_global_vm_shutdown_schedule" "dev_vm" {
  virtual_machine_id = var.vm_id    # Pass the VM resource ID
  location           = var.location
  enabled            = true

  daily_recurrence_time = "1800"    # Shutdown at 18:00 UTC
  timezone              = "UTC"

  notification_settings {
    enabled         = true
    time_in_minutes = 30            # Warn 30 minutes before shutdown
    email           = var.platform_team_email
  }
}
```

> **Cost saving example:** A Standard_D4s_v5 VM at €0.19/hour costs €139/month running 24/7. With auto-shutdown (10 hours/day weekdays only), cost drops to €38/month — a 73% saving with zero performance impact.

---

## PART 12 – SECURITY ARCHITECTURE (DEFENDER FOR CLOUD)

### Security Architecture Diagram

```mermaid
graph TD
    subgraph "Zero Trust Perimeter"
        CA["Conditional Access\n(Identity Verification)"]
        MFA["MFA Required\n(All Users)"]
    end

    subgraph "Network Security"
        NSG["NSGs\n(Subnet Level)"]
        BASTION["Bastion\n(No Public RDP/SSH)"]
        PE["Private Endpoints\n(No Public PaaS)"]
    end

    subgraph "Data Security"
        KV["Key Vault\n(All secrets here)"]
        CMK["Customer Managed Keys\n(Prod: encrypt everything)"]
        TLS["TLS 1.2+ enforced\n(via Policy)"]
    end

    subgraph "Threat Detection"
        DFC["Defender for Cloud\n(Security Posture)"]
        SENT["Microsoft Sentinel\n(SIEM – Phase 2)"]
        DFS["Defender for Servers"]
        DFST["Defender for Storage"]
        DFKV["Defender for Key Vault"]
        DFC["Defender for Containers"]
    end

    CA --> MFA
    MFA --> NSG
    NSG --> BASTION
    BASTION --> PE
    PE --> KV
    KV --> CMK
    DFC --> DFS
    DFC --> DFST
    DFC --> DFKV
    DFC --> SENT
```

### Defender for Cloud Plans

| Plan | Dev | Prod | Monthly Cost (est.) |
|---|---|---|---|
| Defender for Servers (P1) | Disabled (too expensive for dev) | Enabled | ~€10/server/month |
| Defender for Servers (P2) | Disabled | Enable for critical VMs | ~€15/server/month |
| Defender for Storage | Enabled | Enabled | ~€10/storage/month |
| Defender for Key Vault | Enabled | Enabled | ~€0.02/10k transactions |
| Defender for Containers | Disabled | Enabled when AKS exists | ~€5/vCore/month |
| Defender for SQL | Disabled | Enabled when SQL exists | ~€15/server/month |
| Defender CSPM (Free) | Enabled | Enabled | Free |

### Terraform – Enable Defender for Cloud

```hcl
# modules/security/defender.tf

resource "azurerm_security_center_subscription_pricing" "storage" {
  tier          = "Standard"
  resource_type = "StorageAccounts"
}

resource "azurerm_security_center_subscription_pricing" "keyvault" {
  tier          = "Standard"
  resource_type = "KeyVaults"
}

# Prod only – enable Servers plan
resource "azurerm_security_center_subscription_pricing" "servers_prod" {
  count         = var.environment == "prod" ? 1 : 0
  tier          = "Standard"
  resource_type = "VirtualMachines"
  subplan       = "P1"
}

resource "azurerm_security_center_contact" "contact" {
  email               = var.security_team_email
  phone               = var.security_team_phone
  alert_notifications = true
  alerts_to_admins    = true
}

resource "azurerm_security_center_auto_provisioning" "mma" {
  auto_provision = "On"
}
```

### Key Vault Design – Three Purpose-Separated Vaults
> **ARB Critical Finding R2** — A single Key Vault creates a single blast radius. Separating by concern limits the impact of any misconfiguration or breach.

| Vault | Name | Contains | Who has access |
|---|---|---|---|
| Terraform Vault | `kv-dev-neu-terraform-001` | SP credentials, state storage keys, pipeline secrets | Terraform SP + Platform Admins only |
| Platform Vault | `kv-dev-neu-platform-001` | VPN certificates, DNS keys, platform shared secrets | Platform Admins + Security Admins |
| App Team Vault | `kv-dev-neu-appteam-001` | Application connection strings, API keys, app secrets | Dev Contributors + Application Managed Identities |

```hcl
# modules/key-vault/main.tf

locals {
  key_vaults = {
    terraform = {
      name    = "kv-dev-neu-terraform-001"
      purpose = "terraform-secrets"
    }
    platform = {
      name    = "kv-dev-neu-platform-001"
      purpose = "platform-secrets"
    }
    appteam = {
      name    = "kv-dev-neu-appteam-001"
      purpose = "appteam-secrets"
    }
  }
}

resource "azurerm_key_vault" "vaults" {
  for_each            = local.key_vaults
  name                = each.value.name
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  tenant_id           = var.tenant_id
  sku_name            = "standard"
  tags                = merge(var.tags, { Purpose = each.value.purpose })

  purge_protection_enabled        = true
  soft_delete_retention_days      = 90
  public_network_access_enabled   = false
  enabled_for_disk_encryption     = each.key == "platform" ? true : false
  enabled_for_deployment          = false
  enabled_for_template_deployment = false

  network_acls {
    default_action = "Deny"
    bypass         = "AzureServices"
  }
}

# Terraform vault: Terraform SP gets Secrets Officer, Platform Admins get Administrator
resource "azurerm_role_assignment" "kv_terraform_sp" {
  scope                = azurerm_key_vault.vaults["terraform"].id
  role_definition_name = "Key Vault Secrets Officer"
  principal_id         = azuread_service_principal.terraform.object_id
}

resource "azurerm_role_assignment" "kv_terraform_admins" {
  scope                = azurerm_key_vault.vaults["terraform"].id
  role_definition_name = "Key Vault Administrator"
  principal_id         = azuread_group.platform_admins.object_id
}

# Platform vault: Platform Admins + Security Admins
resource "azurerm_role_assignment" "kv_platform_admins" {
  scope                = azurerm_key_vault.vaults["platform"].id
  role_definition_name = "Key Vault Administrator"
  principal_id         = azuread_group.platform_admins.object_id
}

resource "azurerm_role_assignment" "kv_platform_security" {
  scope                = azurerm_key_vault.vaults["platform"].id
  role_definition_name = "Key Vault Reader"
  principal_id         = azuread_group.security_admins.object_id
}

# App team vault: Dev Contributors get Secrets User (read-only), not Officer
resource "azurerm_role_assignment" "kv_appteam_devs" {
  scope                = azurerm_key_vault.vaults["appteam"].id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azuread_group.dev_contributors.object_id
}

resource "azurerm_role_assignment" "kv_appteam_admins" {
  scope                = azurerm_key_vault.vaults["appteam"].id
  role_definition_name = "Key Vault Administrator"
  principal_id         = azuread_group.platform_admins.object_id
}
```

---

## PART 13 – TERRAFORM REPOSITORY ARCHITECTURE

### Repository Structure

```
landing-zone/                          # Root of the repo
│
├── bootstrap/                         # Run ONCE manually to create Terraform state storage
│   ├── main.tf                        # Creates storage account + container for tfstate
│   └── README.md                      # Instructions for first-run
│
├── modules/                           # Reusable modules – never called directly
│   ├── management-groups/
│   ├── subscriptions/
│   ├── networking-hub/
│   ├── networking-spoke/
│   ├── vpn-gateway/
│   ├── bastion/
│   ├── peering/
│   ├── private-dns/
│   ├── nsg/
│   ├── route-tables/
│   ├── policies/
│   ├── monitoring/
│   ├── log-analytics/
│   ├── alerts/
│   ├── action-groups/
│   ├── identity/
│   ├── entra-groups/
│   ├── role-assignments/
│   ├── key-vault/
│   ├── budgets/
│   ├── diagnostics/
│   └── security/
│
├── environments/                      # Called by CI/CD – environment-specific config
│   ├── dev/
│   │   ├── main.tf                    # Calls modules with dev values
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── providers.tf
│   │   ├── backend.tf                 # Terraform state location
│   │   └── terraform.tfvars           # Dev-specific values
│   ├── test/
│   ├── uat/
│   └── prod/
│       └── terraform.tfvars           # Prod-specific values (larger SKUs, more resources)
│
├── pipelines/                         # CI/CD pipeline definitions
│   ├── azure-devops/
│   │   ├── landing-zone-pipeline.yml
│   │   └── templates/
│   └── github-actions/
│       └── .github/workflows/
│           └── landing-zone.yml
│
└── docs/                              # Architecture documentation
    └── architecture.md
```

### Bootstrap – Terraform State Storage (Run Once, Manually)

```hcl
# bootstrap/main.tf
# Run this BEFORE anything else – it creates where Terraform saves its state

terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.110"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.sub_dev_connectivity_id
}

resource "azurerm_resource_group" "tfstate" {
  name     = "rg-dev-neu-tfstate-001"
  location = "northeurope"
  tags = {
    Environment  = "platform"
    ManagedBy    = "Terraform-Bootstrap"
    Application  = "terraform-state"
  }
}

resource "azurerm_storage_account" "tfstate" {
  name                     = "stdevneutfstate001"    # Must be globally unique
  resource_group_name      = azurerm_resource_group.tfstate.name
  location                 = azurerm_resource_group.tfstate.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  # Security
  min_tls_version                 = "TLS1_2"
  https_traffic_only_enabled      = true
  allow_nested_items_to_be_public = false
  shared_access_key_enabled       = false  # Use Entra ID auth only

  tags = azurerm_resource_group.tfstate.tags
}

resource "azurerm_storage_container" "tfstate" {
  name                  = "tfstate"
  storage_account_name  = azurerm_storage_account.tfstate.name
  container_access_type = "private"
}
```

### Remote State Backend Configuration

```hcl
# environments/dev/backend.tf

terraform {
  backend "azurerm" {
    resource_group_name  = "rg-dev-neu-tfstate-001"
    storage_account_name = "stdevneutfstate001"
    container_name       = "tfstate"
    key                  = "dev/landing-zone.tfstate"
    use_oidc             = true   # Use workload identity (no stored secrets)
  }
}
```

### State Isolation Strategy (One State File Per Domain)

```
tfstate/
├── dev/
│   ├── bootstrap.tfstate      # Terraform state storage itself
│   ├── management-groups.tfstate
│   ├── networking.tfstate
│   ├── identity.tfstate
│   ├── policies.tfstate
│   ├── monitoring.tfstate
│   └── budgets.tfstate
└── prod/
    ├── networking.tfstate
    ├── identity.tfstate
    └── ...
```

> **Why separate state files?** If all resources are in one state file, a failed plan blocks everything. Separate state files mean networking can deploy independently of monitoring.

### Provider Configuration

```hcl
# environments/dev/providers.tf

terraform {
  required_version = ">= 1.8"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.110"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 2.53"
    }
  }
}

# Default provider – Dev Connectivity subscription
provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy    = false
      recover_soft_deleted_key_vaults = true
    }
    resource_group {
      prevent_deletion_if_contains_resources = true
    }
  }
  subscription_id = var.sub_dev_connectivity_id
  use_oidc        = true
}

# Alias for Dev Workload subscription
provider "azurerm" {
  alias           = "dev_workload"
  features        {}
  subscription_id = var.sub_dev_workload_id
  use_oidc        = true
}
```

### Terraform Service Principal (CI/CD Identity)

Use **Workload Identity Federation** – no stored secrets, ever.

```bash
# One-time setup – create service principal for Terraform

# 1. Create the App Registration
az ad app create --display-name "sp-terraform-landingzone"

# 2. Create service principal
az ad sp create --id <app-id>

# 3. Add federated credential for Azure DevOps
az ad app federated-credential create \
  --id <app-id> \
  --parameters '{
    "name": "ado-federated-cred",
    "issuer": "https://vstoken.dev.azure.com/<your-org>",
    "subject": "sc://<your-org>/<your-project>/sc-terraform-landingzone",
    "audiences": ["api://AzureADTokenExchange"]
  }'

# 4. Assign Owner at Tenant Root (temporary for bootstrap)
az role assignment create \
  --assignee <sp-object-id> \
  --role "Owner" \
  --scope "/providers/Microsoft.Management/managementGroups/<tenant-id>"
```

### Pre-Commit Hooks
> **ARB High Finding R16** — Catch format and lint issues locally before they fail the CI/CD pipeline.

Add this file to the repository root:

```yaml
# .pre-commit-config.yaml

repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.92.0
    hooks:
      - id: terraform_fmt
        args: ["--args=-recursive"]
      - id: terraform_validate
        args: ["--args=-no-color"]
      - id: terraform_tflint
        args:
          - "--args=--config=__GIT_WORKING_DIR__/.tflint.hcl"
      - id: terraform_checkov
        args:
          - "--args=--soft-fail"
          - "--args=--framework=terraform"
```

**Install locally (one-time per developer machine):**
```bash
pip install pre-commit
pre-commit install    # Run from repo root — hooks now run on every git commit
pre-commit run --all-files    # Run manually against all files
```

### Destroy Protection on Critical Resources
> **ARB Medium Finding R30** — Prevent accidental destruction of networking and identity infrastructure.

```hcl
# Add lifecycle block to all critical resources

resource "azurerm_virtual_network" "hub" {
  # ... existing config unchanged ...

  lifecycle {
    prevent_destroy = true    # terraform destroy will error on this resource
  }
}

resource "azurerm_virtual_network_gateway" "vpn" {
  # ... existing config unchanged ...

  lifecycle {
    prevent_destroy = true
  }
}

resource "azurerm_log_analytics_workspace" "platform" {
  # ... existing config unchanged ...

  lifecycle {
    prevent_destroy = true
  }
}
```

> To intentionally destroy a protected resource, temporarily remove the `lifecycle` block, apply the change, then run destroy. This two-step process prevents accidents while still allowing intentional teardown.

---

## PART 14 – CI/CD PIPELINE (AZURE DEVOPS)

### Pipeline Architecture

```mermaid
graph LR
    DEV["👨‍💻 Developer\nPushes to feature/*"] --> PR["Pull Request\nto develop branch"]
    PR --> VAL["✅ Validate Stage\nterraform fmt\nterraform validate\ntflint"]
    VAL --> SEC["🔍 Security Scan\ncheckov\ntfsec\nSecret scanning"]
    SEC --> PLAN["📋 Terraform Plan\nShows what will change"]
    PLAN --> APPROVE["👍 Manual Approval\n(for dev: optional)\n(for prod: required)"]
    APPROVE --> APPLY["🚀 Terraform Apply\nDeploys to Azure"]
    APPLY --> TEST["🧪 Post-Validation\nVerify resources exist"]
```

### Azure DevOps YAML Pipeline

```yaml
# pipelines/azure-devops/landing-zone-pipeline.yml

trigger:
  branches:
    include:
      - main
      - develop
  paths:
    include:
      - environments/dev/**
      - modules/**

variables:
  - group: terraform-vars-dev          # Variable group in Azure DevOps (non-secret values)
  - name: TF_VERSION
    value: "1.8.5"
  - name: WORKING_DIR
    value: "environments/dev"

pool:
  vmImage: ubuntu-latest

stages:

  # ── STAGE 1: VALIDATE ───────────────────────────────────────────────────────
  - stage: Validate
    displayName: "Validate Terraform"
    jobs:
      - job: validate
        steps:
          - task: TerraformInstaller@1
            inputs:
              terraformVersion: $(TF_VERSION)

          - script: terraform fmt -check -recursive
            displayName: "Check Terraform formatting"
            workingDirectory: $(WORKING_DIR)

          - script: terraform init -backend=false
            displayName: "Terraform Init (no backend)"
            workingDirectory: $(WORKING_DIR)

          - script: terraform validate
            displayName: "Terraform Validate"
            workingDirectory: $(WORKING_DIR)

  # ── STAGE 2: SECURITY SCAN ──────────────────────────────────────────────────
  - stage: SecurityScan
    displayName: "Security Scanning"
    dependsOn: Validate
    jobs:
      - job: checkov
        steps:
          - script: |
              pip install checkov
              checkov -d $(WORKING_DIR) \
                --framework terraform \
                --output junitxml \
                --output-file checkov-results.xml \
                --soft-fail
            displayName: "Run Checkov"

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: checkov-results.xml

      - job: tfsec
        steps:
          - script: |
              curl -s https://raw.githubusercontent.com/aquasecurity/tfsec/master/scripts/install_linux.sh | bash
              tfsec $(WORKING_DIR) --format junit --out tfsec-results.xml
            displayName: "Run tfsec"

      - job: tflint
        displayName: "TFLint"
        steps:
          - script: |
              curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash
              tflint --init
              tflint --recursive --format junit > tflint-results.xml || true
            displayName: "Run tflint"

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: tflint-results.xml
              testRunTitle: "tflint Results"

  # ── STAGE 3: PLAN ────────────────────────────────────────────────────────────
  - stage: Plan
    displayName: "Terraform Plan"
    dependsOn: SecurityScan
    jobs:
      - job: plan
        steps:
          - task: TerraformInstaller@1
            inputs:
              terraformVersion: $(TF_VERSION)

          - task: TerraformTaskV4@4
            displayName: "Terraform Init"
            inputs:
              provider: azurerm
              command: init
              workingDirectory: $(WORKING_DIR)
              backendServiceArm: "sc-terraform-landingzone"   # Service connection name
              backendAzureRmResourceGroupName: "rg-dev-neu-tfstate-001"
              backendAzureRmStorageAccountName: "stdevneutfstate001"
              backendAzureRmContainerName: "tfstate"
              backendAzureRmKey: "dev/landing-zone.tfstate"

          - task: TerraformTaskV4@4
            displayName: "Terraform Plan"
            inputs:
              provider: azurerm
              command: plan
              workingDirectory: $(WORKING_DIR)
              commandOptions: "-out=tfplan -var-file=terraform.tfvars"
              environmentServiceNameAzureRM: "sc-terraform-landingzone"

          - publish: $(WORKING_DIR)/tfplan
            artifact: tfplan

  # ── STAGE 4: APPROVAL + APPLY ────────────────────────────────────────────────
  - stage: Apply
    displayName: "Terraform Apply"
    dependsOn: Plan
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: apply
        environment: "dev-landing-zone"     # Has approval gate configured in Azure DevOps
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: tfplan

                - task: TerraformInstaller@1
                  inputs:
                    terraformVersion: $(TF_VERSION)

                - task: TerraformTaskV4@4
                  displayName: "Terraform Apply"
                  inputs:
                    provider: azurerm
                    command: apply
                    workingDirectory: $(WORKING_DIR)
                    commandOptions: "tfplan"
                    environmentServiceNameAzureRM: "sc-terraform-landingzone"
```

### GitHub Actions Alternative

```yaml
# .github/workflows/landing-zone.yml

name: Landing Zone Deploy

on:
  push:
    branches: [main]
    paths: ["environments/dev/**", "modules/**"]
  pull_request:
    branches: [main]

permissions:
  id-token: write    # Required for OIDC / workload identity
  contents: read
  pull-requests: write    # Required for PR plan decoration

env:
  TF_VERSION: "1.8.5"
  WORKING_DIR: environments/dev
  ARM_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}
  ARM_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
  ARM_SUBSCRIPTION_ID: ${{ vars.AZURE_SUBSCRIPTION_ID }}
  ARM_USE_OIDC: "true"

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Az CLI login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Terraform fmt check
        run: terraform fmt -check -recursive
        working-directory: ${{ env.WORKING_DIR }}

      - name: Terraform Init
        run: terraform init
        working-directory: ${{ env.WORKING_DIR }}

      - name: Terraform Validate
        run: terraform validate
        working-directory: ${{ env.WORKING_DIR }}

      - name: Run Checkov
        uses: bridgecrewio/checkov-action@master
        with:
          directory: ${{ env.WORKING_DIR }}
          soft_fail: true

  plan:
    needs: validate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - run: terraform init
        working-directory: ${{ env.WORKING_DIR }}

      - run: terraform plan -out=tfplan -var-file=terraform.tfvars
        working-directory: ${{ env.WORKING_DIR }}

      - name: Save plan as text
        run: terraform show -no-color tfplan > tfplan.txt
        working-directory: ${{ env.WORKING_DIR }}

      - uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: ${{ env.WORKING_DIR }}/tfplan

      - name: Post Plan Summary to PR
        uses: actions/github-script@v7
        if: github.event_name == 'pull_request'
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          script: |
            const fs = require('fs');
            let plan = '';
            try {
              plan = fs.readFileSync('${{ env.WORKING_DIR }}/tfplan.txt', 'utf8');
            } catch(e) {
              plan = 'Plan output not available as text. Download the tfplan artifact.';
            }
            const body = [
              '## Terraform Plan Output',
              '> Generated from commit ' + context.sha.substring(0, 7),
              '',
              '<details><summary>Show Plan</summary>',
              '',
              '```',
              plan.substring(0, 60000),
              '```',
              '</details>'
            ].join('\n');
            await github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body
            });

  apply:
    needs: plan
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: dev-landing-zone       # Requires manual approval in GitHub Environments
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: ${{ env.WORKING_DIR }}
      - run: terraform init
        working-directory: ${{ env.WORKING_DIR }}
      - run: terraform apply tfplan
        working-directory: ${{ env.WORKING_DIR }}
```

---

## PART 15 – BACKUP & DISASTER RECOVERY

### Recovery Targets

| Workload Type | RPO (max data loss) | RTO (max downtime) | Strategy |
|---|---|---|---|
| Virtual Machines | 24 hours | 4 hours | Azure Backup – VM snapshot |
| Azure SQL Database | 1 hour | 1 hour | Built-in geo-redundant backup |
| Storage Accounts | 0 (geo-sync) | 1 hour | GRS / RA-GRS |
| Key Vault | Near-zero (soft delete 90d) | 30 min | Soft delete + purge protection |
| Platform Config (Terraform) | Git history | 1 hour | Re-deploy from repo |

### Backup Vault

```hcl
# modules/backup/main.tf

resource "azurerm_resource_group" "backup" {
  name     = "rg-prod-neu-backup-001"
  location = var.location
  tags     = var.tags
}

resource "azurerm_recovery_services_vault" "backup" {
  name                = "rsv-prod-neu-platform-001"
  resource_group_name = azurerm_resource_group.backup.name
  location            = azurerm_resource_group.backup.location
  sku                 = "Standard"
  tags                = var.tags

  soft_delete_enabled = true   # 14-day soft delete (cannot be disabled in prod)
}

resource "azurerm_backup_policy_vm" "daily" {
  name                = "bkpol-vm-daily"
  resource_group_name = azurerm_resource_group.backup.name
  recovery_vault_name = azurerm_recovery_services_vault.backup.name

  backup {
    frequency = "Daily"
    time      = "02:00"
  }

  retention_daily {
    count = 30   # Keep 30 daily backups
  }

  retention_weekly {
    count    = 12    # Keep 12 weekly
    weekdays = ["Sunday"]
  }

  retention_monthly {
    count    = 12    # Keep 12 monthly
    weekdays = ["Sunday"]
    weeks    = ["First"]
  }
}
```

---

## PART 16 – DAY-BY-DAY IMPLEMENTATION PLAN

### Prerequisites Checklist (Complete BEFORE Day 1)

- [ ] Customer has provided Azure Tenant ID
- [ ] Customer has created or provided Subscription IDs (or EA access to create them)
- [ ] Customer has confirmed regions: **North Europe** + **West Europe**
- [ ] Customer has confirmed on-premises IP ranges (to avoid overlap with 10.0.0.0/8)
- [ ] Customer has confirmed monthly budgets per subscription
- [ ] Break glass account emails agreed
- [ ] Platform team email for alerts confirmed
- [ ] Azure DevOps org created OR GitHub org agreed
- [ ] Terraform >= 1.8 available locally for bootstrap

---

### DAY 1 – Foundation Setup

**Goal**: Get Terraform working and Management Groups created.

```bash
# Step 1: Login to Azure as Global Admin
az login
az account set --subscription "<sub-dev-connectivity-id>"

# Step 2: Run Bootstrap (creates Terraform state storage)
cd landing-zone/bootstrap
terraform init
terraform plan
terraform apply   # Type 'yes' when prompted

# Step 3: Create Terraform Service Principal
az ad app create --display-name "sp-terraform-landingzone"
# Note the appId from output

az ad sp create --id <appId>
# Note the objectId from output

# Step 4: Assign Owner at Tenant Root (temporary for bootstrap only)
az role assignment create \
  --assignee <sp-objectId> \
  --role "Owner" \
  --scope "/providers/Microsoft.Management/managementGroups/<tenantId>"

# Step 5: Deploy Management Groups
cd environments/dev
terraform init
terraform apply -target=module.management_groups
```

**Verification**:
- Azure Portal → Management Groups → All 9 groups visible
- Terraform state file exists in storage account

---

### DAY 2 – Subscriptions & Resource Groups

```bash
# Move subscriptions to correct management groups
az account management-group subscription add \
  --name "mg-platform-connectivity" \
  --subscription "<sub-dev-connectivity-id>"

az account management-group subscription add \
  --name "mg-lz-nonproduction" \
  --subscription "<sub-dev-workload-id>"

# Deploy resource groups
terraform apply -target=module.resource_groups
```

**Verification**:
- Each subscription appears under its correct management group
- Resource groups exist in correct subscriptions

---

### DAY 3 – Hub Network

```bash
# Deploy Hub VNet + all subnets + NSGs
terraform apply -target=module.networking_hub
```

**Verification**:
```bash
az network vnet show \
  --name vnet-dev-neu-hub-001 \
  --resource-group rg-dev-neu-connectivity-001

# Check all 5 subnets exist
az network vnet subnet list \
  --vnet-name vnet-dev-neu-hub-001 \
  --resource-group rg-dev-neu-connectivity-001 \
  --output table
```

---

### DAY 4 – VPN Gateway + Bastion (Start Early – VPN takes 45 min)

```bash
# Start VPN first (takes 30–45 min)
terraform apply -target=module.vpn_gateway &

# While VPN deploys, deploy Bastion
terraform apply -target=module.bastion
```

**Verification**:
- Azure Portal → Virtual Network Gateways → Status = "Succeeded"
- Azure Portal → Bastions → Status = "Succeeded"
- Test Bastion: Connect to a test VM via browser (no public IP needed)

---

### DAY 5 – Dev Spoke + Peering + Private DNS

```bash
terraform apply -target=module.networking_spoke
terraform apply -target=module.peering
terraform apply -target=module.private_dns
```

**Verification**:
```bash
# Verify peering is connected
az network vnet peering list \
  --vnet-name vnet-dev-neu-hub-001 \
  --resource-group rg-dev-neu-connectivity-001 \
  --output table
# PeeringState should be "Connected"

# Verify DNS zones
az network private-dns zone list --output table
```

---

### DAY 6 – Azure Policies

```bash
terraform apply -target=module.policies
```

**Test policy is working**:
```bash
# Try to create resource in wrong region – should FAIL
az group create \
  --name test-policy-violation \
  --location "eastus"
# Expected: Error: 'eastus' is not in the allowed locations list
```

---

### DAY 7 – Entra Groups + RBAC

```bash
terraform apply -target=module.entra_groups
terraform apply -target=module.role_assignments
```

**Verification**:
- Azure Portal → Entra ID → Groups → All 8 groups visible
- Portal → Subscriptions → Access Control (IAM) → Check assignments

**Manually add members to groups**:
```bash
# Add a user to platform admins group
az ad group member add \
  --group "grp-platform-admins" \
  --member-id "<user-object-id>"
```

---

### DAY 8 – Log Analytics + Sentinel + Defender for Cloud

**Goal:** Central logging live, security detection active, Defender baseline enabled.

```bash
terraform apply -target=module.log_analytics
terraform apply -target=module.diagnostics
terraform apply -target=module.security
terraform apply -target=module.sentinel
```

**After Terraform apply — enable Sentinel connectors in portal (takes 10 minutes):**
1. Portal → Microsoft Sentinel (select `law-dev-neu-platform-001`)
2. Data Connectors → Microsoft Entra ID → Open connector page → Connect
3. Data Connectors → Azure Activity → Open connector page → Connect subscription
4. Data Connectors → Microsoft Defender for Cloud → Connect

**Enable Sentinel analytics rules:**
1. Sentinel → Analytics → Rule templates
2. Filter by: Severity = High
3. Enable: "Sign-ins from IPs that attempt sign-ins to disabled accounts"
4. Enable: "Bulk changes to privileged account permissions"

**Verification:**
- Portal → Log Analytics → Workspace exists, retention = 90 days
- Portal → Sentinel → Overview shows data connectors as "Connected"
- Portal → Defender for Cloud → Plans: Storage = Standard, Key Vault = Standard
- Portal → Monitor → Diagnostic settings on Hub VNet = Enabled

---

### DAY 9 – Key Vault + Budgets

```bash
terraform apply -target=module.key_vault
terraform apply -target=module.budgets
```

**Verification**:
- All 3 Key Vaults exist with no public access
- Azure Portal → Cost Management → Budgets → Budget alerts configured

---

### DAY 10–11 – CI/CD Pipeline Setup

1. Create Azure DevOps project (or GitHub repo)
2. Import Terraform code into repo
3. Create Service Connection using the SP from Day 1
4. Import the pipeline YAML from `pipelines/azure-devops/landing-zone-pipeline.yml`
5. Create the `dev-landing-zone` environment with an approval gate
6. Run first pipeline – verify Validate and Plan stages pass
7. Approve Apply for dev

---

### DAY 12–13 – Break Glass Accounts + Conditional Access Enforcement

**Create break glass accounts (Azure Portal only — never via Terraform):**
1. Portal → Entra ID → Users → New User
2. Create `breakglass01@yourtenant.onmicrosoft.com` — 64-char random password
3. Create `breakglass02@yourtenant.onmicrosoft.com` — different 64-char password
4. Assign Global Administrator permanently to both (not via PIM)
5. Store passwords: physical safe (printed) + encrypted password manager
6. Test login for both accounts — confirm they work before Day 15

**Create Conditional Access policies (enforce per schedule):**

| Day | Action |
|---|---|
| Day 12 | Create all 5 CA policies in **Report-Only** mode |
| Day 12 | Verify break glass accounts are excluded from every policy |
| Day 13 | Review Conditional Access Insights workbook — confirm zero blocking of legitimate users |
| Day 14 | Enforce CA-001 (MFA all users) and CA-002 (Block legacy auth) |
| Day 14 | Enforce CA-005 (MFA for Azure Management) |
| Day 30 | Enforce CA-003 (Compliant device for admins) after admin devices enrolled |
| Day 16 | Enforce CA-004 (Block risky sign-ins) after Entra ID Protection active |

> **Never enforce a CA policy without first confirming zero false positives in Report-Only mode for at least 24 hours.**

---

### DAY 14 – Full Validation

```bash
# Run full Terraform plan – should show 0 changes if everything is done
terraform plan
# Expected output: "No changes. Your infrastructure matches the configuration."

# Check Defender for Cloud score
az security secure-score list --output table

# Check policy compliance
az policy state summarize --management-group mg-landingzones
```

Run through the Security Checklist in Part 17.

---

### DAY 15 – Customer Handover

Deliverables to hand over:
- [ ] This reference document
- [ ] Terraform repo with all code in CI/CD
- [ ] Architecture diagrams
- [ ] RBAC matrix
- [ ] Break glass account credentials (in physical safe + Azure Key Vault)
- [ ] Alert runbook (what to do when each alert fires)
- [ ] 30-day operations schedule (access reviews, cost review, security review)

---

## PART 17 – SECURITY HARDENING CHECKLIST

Use this before going live (Day 14).

### Management & Governance
- [ ] All 9 management groups created
- [ ] All subscriptions in correct management groups
- [ ] Region restriction policy is active and tested
- [ ] Tag enforcement policies are active and tested
- [ ] VM SKU restriction policy is active (non-prod only)
- [ ] No direct user role assignments (all via groups)

### Network Security
- [ ] No public IPs on any VM NICs
- [ ] NSGs attached to all subnets (not just created, but associated)
- [ ] VPN Gateway deployed and connectivity tested
- [ ] Bastion deployed and tested
- [ ] All PaaS services using private endpoints (no public access)
- [ ] Private DNS zones linked to all VNets
- [ ] Route tables correct (traffic routing through hub)
- [ ] VNet peering state = Connected on both sides
- [ ] Route tables deployed and associated to all spoke subnets
- [ ] Network Watcher deployed in northeurope and westeurope
- [ ] NSG flow logs enabled on all NSGs and sending to Log Analytics
- [ ] Azure Private DNS Resolver deployed and inbound endpoint IP noted

### Identity & Access
- [ ] MFA enabled for all users (CA policy active)
- [ ] Legacy authentication blocked (CA policy active)
- [ ] Break glass accounts created and excluded from CA policies
- [ ] Break glass accounts tested (login tested successfully)
- [ ] PIM configured for high-privilege roles
- [ ] No permanent Owner assignments (except Terraform SP and break glass)
- [ ] Service principal uses OIDC (no stored client secret)
- [ ] Access reviews scheduled (quarterly)
- [ ] CA policy enforcement schedule agreed and documented
- [ ] CA policies enforced (not just Report-Only) before Day 15
- [ ] Entra ID Protection user risk and sign-in risk policies enabled
- [ ] Guest invitation restricted to Platform Team only

### Monitoring & Security
- [ ] Log Analytics workspace collecting all diagnostic logs
- [ ] Activity logs streaming to Log Analytics
- [ ] Critical alert rules active (resource deletion, VPN down, cost spike)
- [ ] Action groups configured with working email/Teams webhook
- [ ] Defender for Cloud plans enabled (Storage, Key Vault minimum)
- [ ] Defender Secure Score > 70% before go-live
- [ ] Microsoft Sentinel active with 3 data connectors (Entra ID, Azure Activity, Defender for Cloud)
- [ ] Entra ID sign-in and audit logs flowing to Log Analytics
- [ ] At least 3 Sentinel analytics rules enabled
- [ ] Entra ID Protection enabled (requires P2 licence)
- [ ] Cost Anomaly Detection configured on all subscriptions

### Cost Controls
- [ ] Budgets configured on all subscriptions
- [ ] All 4 threshold alerts (50/75/90/100%) configured
- [ ] Finance team and platform team on alert email list
- [ ] Tags enforced by policy (no untagged resources)

### Terraform & CI/CD
- [ ] Terraform state in locked storage account
- [ ] Terraform state access via Entra ID (not storage keys)
- [ ] CI/CD pipeline requires approval before apply
- [ ] Security scanning (Checkov/tfsec) passes on all code
- [ ] No hardcoded secrets in any `.tf` files or pipeline YAML
- [ ] All `.tfvars` files with sensitive values are in `.gitignore`

---

## PART 18 – 30 / 60 / 90 DAY ROADMAP

### Days 30 – Production Landing Zone

| Task | Owner |
|---|---|
| Create Production subscriptions (connectivity, management, identity, workload) | Platform Team |
| Deploy Prod Hub VNet (10.10.0.0/16) with Azure Firewall Premium | Network Team |
| Deploy Prod Spoke VNet (10.11.0.0/16) | Network Team |
| Enable ExpressRoute or S2S VPN to on-premises | Network Team |
| Deploy dedicated Log Analytics for Prod (365-day retention) | Platform Team |
| Enable Defender for Servers on production VMs | Security Team |
| Apply CIS / NIST compliance initiative to mg-lz-production | Security Team |
| Configure DDoS Protection Standard on Prod Hub VNet | Network Team |
| Implement Prod CI/CD pipeline with mandatory dual approvals | DevOps Team |

### Days 60 – Hardening & Automation

| Task | Owner |
|---|---|
| Configure Sentinel advanced analytics rules (UEBA, Fusion, custom KQL rules) | Security Team |
| Implement Azure Monitor Workbooks (platform, security, cost dashboards) | Platform Team |
| Run first access review (all role assignments) | Security Team |
| Enable Azure Policy Remediation tasks (fix non-compliant existing resources) | Platform Team |
| Reserved Instance purchasing for stable Prod workloads | FinOps Team |

### Days 90 – Operational Excellence

| Task | Owner |
|---|---|
| Operational handover to customer team | Platform Team |
| Train customer team on: Azure Portal navigation, alert response, Terraform workflow | Platform Team |
| Conduct DR drill (simulate VM failure, restore from backup) | Operations Team |
| First monthly FinOps review meeting | FinOps Team |
| Platform maturity assessment (Secure Score, Policy compliance %) | Security Team |
| Plan next phase: workload onboarding (AKS / App Services / Data Platform) | Architecture Team |

---

## PART 19 – RACI MATRIX

| Activity | Platform Eng | Security | Network | Dev Team | Customer |
|---|---|---|---|---|---|
| Management Group design | R/A | C | I | I | A |
| Subscription creation | R | C | I | I | A |
| Network design | C | C | R/A | I | A |
| Policy assignment | R/A | C | C | I | I |
| RBAC design | R | A | C | C | I |
| Monitoring setup | R/A | C | C | I | I |
| Defender for Cloud | C | R/A | I | I | I |
| Terraform code | R/A | C | C | C | I |
| CI/CD setup | R/A | C | I | C | I |
| Budgets | R | I | I | I | A |
| Break glass accounts | R | A | I | I | A |
| Access reviews | C | R/A | I | I | I |

**R** = Responsible | **A** = Accountable | **C** = Consulted | **I** = Informed

---

## PART 20 – QUICK REFERENCE CARD

### Key Azure CLI Commands

```bash
# Show all management groups
az account management-group list --output table

# Show subscriptions in a management group
az account management-group show --name "mg-lz-nonproduction" --expand --output table

# Show all resource groups
az group list --output table

# Show VNet details
az network vnet list --output table

# Show VPN Gateway status
az network vnet-gateway list --output table

# Show active policies
az policy assignment list --scope "/subscriptions/<subid>" --output table

# Show policy compliance
az policy state summarize --output table

# Show role assignments
az role assignment list --scope "/subscriptions/<subid>" --output table

# Show budget status
az consumption budget list --output table

# Show Defender for Cloud secure score
az security secure-score list --output table

# Terraform plan with specific var file
terraform plan -var-file=terraform.tfvars -out=tfplan

# Terraform apply approved plan
terraform apply tfplan

# Terraform state list (see all resources Terraform knows about)
terraform state list

# Terraform import (add existing resource to state)
terraform import azurerm_resource_group.example /subscriptions/<subid>/resourceGroups/<rgname>
```

### Most Common Problems & Fixes

| Problem | Likely Cause | Fix |
|---|---|---|
| `Subscription is not registered to use namespace` | Resource provider not registered | `az provider register --namespace Microsoft.Network` |
| Policy blocks resource creation | Policy is set to Deny | Add exemption in Azure Portal → Policy → Exemptions |
| VNet peering fails | Both sides must be created | Deploy both peerings in the same `terraform apply` |
| Terraform state locked | Previous apply didn't complete | `terraform force-unlock <lock-id>` |
| Break glass login fails | Account expired or blocked by CA | Remove from CA scope, then investigate |
| VPN gateway takes too long | Expected behavior | Wait – it always takes 30–45 min |
| Private endpoint DNS not resolving | DNS zone not linked to VNet | Link zone to VNet in private-dns module |
| Budget alert not firing | Alert email in spam | Check junk folder; whitelist `azure-noreply@microsoft.com` |

---

## PART 21 – PRODUCTION ENHANCEMENTS

> These components are **not required for the 15-day Dev Landing Zone** but must be designed and implemented before the Production Landing Zone goes live (Days 30–90). Each item links to the ARB finding that requires it.

### Azure Firewall Premium (Production Hub)
When Production Hub is deployed, replace the reserved `AzureFirewallSubnet` placeholder with Azure Firewall Premium.

```hcl
# Production only – environments/prod/main.tf

resource "azurerm_public_ip" "firewall" {
  name                = "pip-prod-neu-firewall-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  allocation_method   = "Static"
  sku                 = "Standard"
  zones               = ["1", "2", "3"]    # Zone-redundant in Prod
  tags                = var.tags
}

resource "azurerm_firewall" "hub" {
  name                = "afw-prod-neu-hub-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  sku_name            = "AZFW_VNet"
  sku_tier            = "Premium"          # Premium for IDPS, TLS inspection
  zones               = ["1", "2", "3"]
  tags                = var.tags

  ip_configuration {
    name                 = "firewall-ipconfig"
    subnet_id            = azurerm_subnet.firewall.id
    public_ip_address_id = azurerm_public_ip.firewall.id
  }
}
```

**After deploying Firewall, update spoke route table** (this is why UDRs were created in Dev — only the IP changes):
```hcl
route {
  name                   = "default-to-hub"
  address_prefix         = "0.0.0.0/0"
  next_hop_type          = "VirtualAppliance"
  next_hop_in_ip_address = azurerm_firewall.hub.ip_configuration[0].private_ip_address
}
```

### DDoS Protection Standard (Production Hub VNets)
```hcl
# Production only

resource "azurerm_network_ddos_protection_plan" "prod" {
  name                = "ddos-prod-neu-001"
  resource_group_name = azurerm_resource_group.hub.name
  location            = azurerm_resource_group.hub.location
  tags                = var.tags
}

# Attach to Prod Hub VNet
resource "azurerm_virtual_network" "hub_prod" {
  # ... existing config ...
  ddos_protection_plan {
    id     = azurerm_network_ddos_protection_plan.prod.id
    enable = true
  }
}
```

> Cost: ~€2,500/month flat fee covering unlimited protected resources. Justified for Production — not for Dev.

### Just-in-Time VM Access (Production)
Configure in Defender for Cloud after Defender for Servers P2 is enabled:
1. Portal → Defender for Cloud → Workload Protections → Just-in-time VM access
2. Select VM → Enable JIT
3. Configure allowed ports: 22 (SSH), 3389 (RDP)
4. Max request time: 3 hours
5. Allowed source IPs: My IP only (or corporate IP range)

This replaces the static NSG rule allowing Bastion access with a time-limited, auditable rule.

### Sentinel Advanced Analytics Rules (Production)
After enabling Sentinel in Production, configure these analytics rule types:
- **UEBA** (User Entity Behaviour Analytics): Baseline normal behaviour, alert on anomalies
- **Fusion** (ML correlation): Detect multi-stage attacks automatically
- **Scheduled rules**: Custom KQL queries running on a schedule
- **NRT rules** (Near Real-Time): Alert within 5 minutes of a security event

### Reserved Instances (Production — after 30 days of usage data)
```bash
# Step 1: Get Azure Advisor RI recommendations after 30 days
az advisor recommendation list \
  --category Cost \
  --output table | grep "Reserved"

# Step 2: Review in portal
# Portal → Cost Management → Reservations → + Add
# Select: Virtual Machines, 1-year term, scope = sub-prod-workload
# Estimated saving shown before purchase
```

> Typical saving: 35–40% for 1-year RI vs. on-demand pricing on stable Prod workloads.

### Terraform Drift Detection Pipeline (Days 60+)
```yaml
# pipelines/azure-devops/drift-detection.yml

schedules:
  - cron: "0 6 * * 1-5"
    displayName: "Nightly Drift Detection (Mon-Fri 06:00 UTC)"
    branches:
      include: [main]
    always: true

stages:
  - stage: DriftDetection
    jobs:
      - job: drift
        steps:
          - task: TerraformInstaller@1
            inputs:
              terraformVersion: "1.8.5"

          - task: TerraformTaskV4@4
            displayName: "Terraform Init"
            inputs:
              provider: azurerm
              command: init
              workingDirectory: environments/prod
              backendServiceArm: "sc-terraform-landingzone"
              backendAzureRmResourceGroupName: "rg-prod-neu-tfstate-001"
              backendAzureRmStorageAccountName: "stprodneutfstate001"
              backendAzureRmContainerName: "tfstate"
              backendAzureRmKey: "prod/landing-zone.tfstate"

          - script: |
              terraform plan -detailed-exitcode -out=drift.tfplan
              EXIT_CODE=$?
              if [ $EXIT_CODE -eq 2 ]; then
                echo "##vso[task.logissue type=error]DRIFT DETECTED: Manual changes found in production"
                echo "##vso[task.complete result=Failed]DRIFT DETECTED"
              elif [ $EXIT_CODE -eq 0 ]; then
                echo "No drift detected - infrastructure matches Terraform state"
              fi
            displayName: "Check for Drift"
            workingDirectory: environments/prod
```

---

## APPENDIX A – DEFERRED ENHANCEMENTS

These ARB findings are **intentionally deferred** — they provide value but were excluded from v1.1 because they either require significant implementation effort, are production-only concerns, or depend on components not yet available.

| ID | Finding | Deferred Reason | Target Version / Phase |
|---|---|---|---|
| R8 | Deploy diagnostic settings via DINE policy (auto-enforce on new resources) | Medium effort — requires managed identity on policy assignment | v1.2 / Day 30 |
| R9 | Formal policy exemption process with Terraform exemption resource | Requires ServiceNow or GitHub Issues integration | v1.2 / Day 30 |
| R15 | Terraform native test suite (`*.tftest.hcl` per module) | High effort — 6+ hours, requires stable modules first | v1.2 / Day 60 |
| R20 | DDoS Protection Standard on Dev Hub | €2,500/month — not justified for Dev environment | Production only |
| R21 | Automated secret rotation for Key Vault (Key Vault rotation policy + Automation runbook) | Medium effort — requires runbook authoring | v1.2 / Day 60 |
| R22 | Reserved Instance purchasing timeline and process | Requires 30 days of production usage data before purchase | Day 60 |
| R23 | Subscription vending module (self-service new subscription creation) | High effort — requires subscription creation API permissions | v2.0 |
| R24 | Split `mg-platform-connectivity` into nonprod and prod sub-groups | Low effort but requires policy reassignment — do at prod go-live | Day 30 |
| R25 | Create `sub-test-workload` and `sub-uat-workload` subscriptions | Customer must confirm test/UAT timeline first | Day 30 |
| R26 | Spoke-to-spoke isolation via Firewall rules or NSG deny rules | Requires Azure Firewall to be deployed first | Day 30 (Prod) |
| R27 | Formal governance lifecycle process (quarterly policy review calendar) | Operational process — requires customer team engagement | Day 60 |
| R28 | Migrate from legacy `azurerm_monitor_diagnostic_setting` to Data Collection Rules (DCR) | Breaking change — requires agent migration across all VMs | v2.0 |
| R29 | Nightly drift detection pipeline on Dev environment | Lower priority — Production drift detection is the critical path | v1.2 / Day 60 |
| R32 | Named Locations in Conditional Access (corporate office IP ranges) | Requires customer to provide office IP CIDR ranges | Day 30 |

**How to action a deferred item:**
1. Pick it up at the target phase
2. Raise a PR against the relevant module
3. Reference the ARB finding ID (e.g., `# ARB-R8`) in the PR description
4. Get Platform or Security team review before merge

---

*This document covers all 9 domains from the Azure Landing Zone Enterprise Prompt Library plus Backup/DR, Security Checklist, and the complete Implementation Roadmap. v1.1 incorporates all Critical and High findings from the ARB review of v1.0 (Azure_LandingZone_ARB_Review.md). Use it alongside the prompt library to generate deeper architecture content for each section.*
