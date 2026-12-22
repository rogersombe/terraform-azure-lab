# Hardened Identity-First Azure Baseline — Terraform PoC

## Project Overview

A technical proof of concept for an Azure infrastructure baseline built with Infrastructure as Code. It explores identity-based authentication, Azure RBAC, customer-managed encryption and network security, moving beyond manual "Click-Ops" towards repeatable, configuration-driven infrastructure.

The repository records **30/30 Checkov static security checks passing, with zero failures**. This is evidence of configuration-level security analysis, not proof of successful deployment, runtime behaviour or end-to-end connectivity.

**Checkov policy interpretation:** The `CKV_AZURE_189` check passed because the Key Vault has network restrictions configured through its IP allowlist. This result does not mean public network access is disabled. The current design permits public endpoint access from the explicitly allowlisted deployment IP, while denying other public network sources by default, subject to the configured `AzureServices` bypass.

The project demonstrates selected Azure identity and security controls through Terraform. It is a proof of concept, not a production-ready reference architecture.

---

## System Architecture

The proof of concept combines workload identity, Azure RBAC, customer-managed encryption and network access controls.

The diagram represents the relationships declared in the Terraform configuration. It does not imply that private DNS resolution, network reachability or end-to-end CMK operations have been validated.

```mermaid
flowchart TD
    subgraph IDENTITY["IDENTITY"]
        SA_ID["Storage Account<br/>System-Assigned Managed Identity"]
        ADMIN["Deploying Principal<br/>Terraform / Azure CLI identity"]
    end

    subgraph AUTH["AZURE RBAC AUTHORISATION"]
        STORAGE_ROLE["Key Vault Crypto Service<br/>Encryption User<br/>Scope: Key Vault"]
        ADMIN_ROLE["Key Vault Crypto Officer<br/>Scope: Key Vault"]
    end

    subgraph KEYVAULT["KEY MANAGEMENT"]
        KV["Azure Key Vault<br/>Premium SKU<br/>RBAC authorisation enabled"]
        KEY["RSA-HSM Key<br/>storage-encryption-key"]
    end

    subgraph STORAGE["STORAGE"]
        SA["Azure Storage Account<br/>Customer-Managed Key encryption<br/>Shared Key disabled"]
    end

    subgraph NETWORK["NETWORK ACCESS"]
        SPE["Storage Private Endpoint<br/>Blob service"]
        KPE["Key Vault Private Endpoint"]
        FW["Key Vault public endpoint<br/>Default-deny firewall<br/>Deploying IP allowlisted"]
    end

    SA_ID --> STORAGE_ROLE
    STORAGE_ROLE --> KV
    ADMIN --> ADMIN_ROLE
    ADMIN_ROLE --> KV
    KV --> KEY
    KEY --> SA
    SA_ID --> SA
    SA --> SPE
    KV --> KPE
    KV --> FW
```

## Architecture Diagrams (Graphviz)

Detailed diagrams are maintained in [`/docs`](./docs/). Each provides a different view of the Terraform configuration.

| Diagram | Question |
|---|---|
| [Integrated Architecture Overview](./docs/architecture-overview.svg) | How do identity, authorisation, encryption and network boundaries fit together? |
| [Infrastructure](./docs/infrastructure.svg) | What Azure resources are defined? |
| [Identity Flow](./docs/identity-flow.svg) | How are identities and permissions connected? |
| [Network Security](./docs/zero-trust.svg) | Where are the configured network boundaries and access paths? |
| [Dependency](./docs/dependency.svg) | What resource dependencies does Terraform define? |

The diagrams are derived from the Terraform source. They describe configured resources and relationships, not independently verified runtime behaviour.

To regenerate a diagram after changing its Graphviz source:

```powershell
dot -Tsvg .\docs\&lt;name&gt;.dot -o .\docs\&lt;name&gt;.svg
```

## What the Terraform Configuration Defines

### 1. Identity-Based Authentication

- **System-Assigned Managed Identity:** configured on the Storage account, providing an Azure-managed identity for service access without requiring stored application credentials.
- **Microsoft Entra ID authentication:** enabled for Azure Storage through the AzureRM provider configuration (`storage_use_azuread = true`).
- **Shared Key access disabled:** configured through `shared_access_key_enabled = false`, removing Storage account Shared Key authentication.

The configuration establishes the identity and authentication settings. It does not independently demonstrate that every client or application is using the intended authentication path.

### 2. Azure RBAC Authorisation

Key Vault authorisation is configured to use **Azure role-based access control (Azure RBAC)** rather than the legacy Key Vault access-policy model (`rbac_authorization_enabled = true`).

The Terraform configuration defines two role assignments, both scoped to the Key Vault:

| Principal | Role | Purpose |
|---|---|---|
| Deploying principal | `Key Vault Crypto Officer` | Provides cryptographic management permissions, including key creation and rotation. |
| Storage account's managed identity | `Key Vault Crypto Service Encryption User` | Provides the cryptographic permissions required for customer-managed key operations. |

**Scope consideration:** Both assignments are made at Key Vault scope, not individual key scope. The Storage identity therefore receives the permissions defined by its role at that vault scope.

**Propagation consideration:** Azure RBAC role assignments are subject to asynchronous propagation. The Terraform configuration uses `depends_on` to establish ordering between the deploying principal's role assignment and the encryption key resource. This establishes a Terraform dependency; it does not guarantee that Azure RBAC propagation has completed before the subsequent operation.

### 3. Customer-Managed Encryption

- **Azure Key Vault Premium SKU:** configured with soft-delete and purge protection.
- **RSA-HSM key:** an RSA-HSM key is defined in Key Vault with a configured expiry date.
- **Storage managed identity:** assigned the `Key Vault Crypto Service Encryption User` role at Key Vault scope.
- **Customer-managed key integration:** the Storage account is configured to use a Key Vault key for customer-managed encryption.

These settings describe the intended CMK integration. The Terraform declarations alone do not prove that the Storage service successfully completed runtime key operations.

### 4. Network Security — Configured Boundaries

The Terraform configuration establishes different network controls for Storage and Key Vault. They should not be described as having identical private-only access models.

**Storage account**

- Public network access is disabled (`public_network_access_enabled = false`).
- A private endpoint is provisioned for the Blob service.
- Shared Key access is disabled.

**Key Vault**

- Public network access is enabled.
- The network firewall uses a default-deny action.
- The deploying workstation's public IP is explicitly allowlisted.
- The `AzureServices` bypass is configured.
- A private endpoint is also provisioned.

**Virtual network and subnet**

- Virtual network address space: `10.0.0.0/16`.
- Private endpoints are provisioned in the `10.0.3.0/24` subnet.
- The subnet is associated with a Network Security Group.
- Its inbound rule permits TCP traffic from the VNet address range (`10.0.0.0/16`) to any destination port.

The NSG rule is an internal-source restriction, not a narrowly scoped service-level rule.

**Configuration limitations**

The repository does not configure private DNS zones or VNet links for the private endpoints. Creating a private endpoint does not, by itself, demonstrate that private DNS resolution or end-to-end connectivity works.

The NSG association also does not prove that its rules are enforced on private endpoint traffic. Private endpoint network-policy settings and enforcement behaviour require separate validation.

### 5. Design Note — Key Vault Access Routes

An earlier deployment iteration set `public_network_access_enabled = false` on Key Vault while also declaring an IP allowlist. The recorded deployment attempt failed with:

```text
Error: checking for presence of existing Key "storage-encryption-key"
StatusCode=403 Code="Forbidden"
Message="Public network access is disabled and request is not from a trusted
service nor via an approved private link."
InnerError={"code":"ForbiddenByConnection"}
```

The practical lesson from this test is that disabling public network access prevents the workstation from using the public endpoint. An IP allowlist does not override that setting.

The current configuration takes a different approach:

| Route | Actor | Configured access |
|---|---|---|
| Workstation | Terraform deploying principal | Public Key Vault endpoint, default-deny firewall and explicit IP allowlist |
| Private endpoint | Private network clients | Key Vault private endpoint provisioned in the VNet |

The Storage account's managed identity is assigned the Key Vault cryptographic role for customer-managed key operations. However, the complete runtime network path used for those operations has not been demonstrated by the configuration alone.

**Production consideration:** A VNet-integrated build agent could allow deployment from within the network boundary, removing the dependency on a workstation's changing public IP. Private DNS configuration and private endpoint network-policy behaviour should also be validated as part of a production-ready design.

---

## Static Security Analysis

The repository records **30/30 Checkov checks passing, with zero failures**.

The scan was performed using Checkov 3.2.504.

Checkov provides static analysis of infrastructure configuration. A passing result does not establish that resources deployed successfully, that network paths are reachable, or that the resulting environment behaves securely at runtime.

The `CKV_AZURE_189` result deserves particular attention. Although its description refers to disabling Key Vault public network access, the policy also accepts a Key Vault with configured network restrictions, including IP rules. Consequently, its passing result must not be interpreted as evidence that the public endpoint is disabled.

To rerun the analysis:

```powershell
checkov --framework terraform -d .
```

---

## Roadmap — Next Iterations

The following are potential improvements. They are not implemented in the current Terraform baseline.

- **VNet-integrated build agent:** Move deployment into the network boundary and remove the dependency on a workstation public IP allowlist.
- **Private DNS configuration:** Implement and validate private DNS zones and VNet links for the provisioned private endpoints.
- **Conditional Access:** Develop identity controls for human access, including MFA and device-compliance requirements. This is a separate human identity control plane, not implemented in this workload-identity Terraform baseline.
- **Remote state backend:** Introduce an Azure Blob Storage backend and appropriate state-management controls for collaborative deployment.
- **Queue properties refactor:** Migrate to the `azurerm_storage_account_queue_properties` resource.
- **CMK resource refactor:** Review the Key Vault key and Storage CMK resource arguments against the relevant AzureRM provider version.

---

## Technical Stack

| Area | Technology |
|---|---|
| Infrastructure as Code | Terraform (HCL) |
| Cloud platform | Microsoft Azure |
| Identity | Microsoft Entra ID |
| Authorisation | Azure RBAC |
| Key management | Azure Key Vault Premium / RSA-HSM |
| Encryption | Azure Storage customer-managed keys |
| Network security | Virtual Network, NSG, Private Endpoints |
| Static security analysis | Checkov |
| Automation | PowerShell |
| Version control | Git / GitHub |

---

## Deployment

The following commands describe the basic Terraform workflow:

```powershell
terraform init
terraform validate
terraform plan
terraform apply
```

Requirements:

- An authenticated Azure CLI session (`az login`).
- Terraform version 1.x or later.
- An appropriately permissioned Azure principal.
- A `terraform.tfvars` file supplying the required `deployment_ip` variable.

The `deployment_ip` variable is the public IP address permitted through the Key Vault firewall for the deploying workstation's Key Vault operations, including key creation and rotation. The `terraform.tfvars` file is gitignored and should not be committed.

Review the Terraform plan before applying changes.

---

## Repository Structure

.
├── docs/
│   ├── architecture-overview.dot # Integrated architecture (Graphviz source)
│   ├── architecture-overview.svg # Integrated architecture (rendered)
│   ├── infrastructure.dot       # Azure resource graph (source)
│   ├── infrastructure.svg       # Azure resource graph (rendered)
│   ├── identity-flow.dot        # Identity and authorisation flow (source)
│   ├── identity-flow.svg        # Identity and authorisation flow (rendered)
│   ├── zero-trust.dot            # Network boundaries (source)
│   ├── zero-trust.svg            # Network boundaries (rendered)
│   ├── dependency.dot            # Terraform dependencies (source)
│   └── dependency.svg            # Terraform dependencies (rendered)
├── main.tf                      # Azure resource and security configuration
├── providers.tf                 # AzureRM provider and Entra identity data source
├── variables.tf                 # Input variable declarations
├── outputs.tf                   # Exported resource metadata
├── .gitignore                   # Excludes Terraform state, variables and secrets
└── README.md                    # Project documentation
```

---

## Project Scope

This repository is a technical proof of concept exploring selected identity, authorisation, encryption and network-security controls in Azure.

It demonstrates how Terraform can express relationships between workload identities, Azure RBAC assignments, Key Vault and Storage resources, and network boundaries.

It does not claim to be a complete Zero Trust implementation or a production-validated architecture. Further work is required to validate deployment behaviour, private DNS, network connectivity, RBAC propagation and runtime customer-managed key operations.