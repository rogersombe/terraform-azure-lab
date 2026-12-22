# Hardened Identity-First Azure Baseline — Terraform PoC

## Project Overview
A Technical Proof of Concept for a secure, automated Azure baseline, built with Infrastructure-as-Code. Moving beyond manual "Click-Ops," it orchestrates core platform components with a focus on identity-first authentication and Zero-Trust network principles.

The Terraform configuration has been assessed using Checkov static security analysis, with the repository recording 30/30 checks passing and zero failures. This provides evidence of configuration-level security checks, not proof of successful deployment or runtime behaviour.

The project is a technical proof of concept exploring identity-based authentication, access control, encryption and network security in Azure.

---

## System Architecture

Identity proves who it is → trust grants one specific permission → encryption follows from that trust → and everything sits behind a private network boundary.

```mermaid
flowchart TD
    subgraph IDENTITY["IDENTITY - who am I?"]
        SA_ID["Storage Account<br/>System-Assigned Identity<br/>no keys, no passwords"]
    end

    subgraph TRUST["TRUST - what am I allowed to do?"]
        KV["Key Vault Premium<br/>RBAC authorization plane<br/>grants the identity ONE role on ONE key"]
    end

    subgraph ENCRYPT["ENCRYPTION - proven by trust"]
        STORAGE["Storage Account<br/>encrypted with customer-managed key<br/>shared keys disabled"]
    end

    subgraph BOUNDARY["NETWORK BOUNDARY - private only"]
        PE["Private Endpoints<br/>Key Vault + Storage<br/>no public internet path"]
    end

    SA_ID -->|"authenticates as itself"| KV
    KV -->|"unwraps the encryption key for"| STORAGE
    STORAGE -.->|"reachable only via"| PE
    KV -.->|"reachable only via"| PE

    classDef identity fill:#0b3d91,stroke:#0a2540,color:#fff
    classDef trust fill:#1b6ec2,stroke:#0a2540,color:#fff
    classDef encrypt fill:#107c10,stroke:#0a2540,color:#fff
    classDef boundary fill:#2d2d2d,stroke:#555,color:#fff
    class SA_ID identity
    class KV trust
    class STORAGE encrypt
    class PE boundary
```

---

## Architecture Diagrams (Graphviz)

Detailed architecture diagrams live in [`/docs`](./docs/). Each answers one question:

| Diagram | Question |
|---------|----------|
| [Infrastructure](./docs/infrastructure.svg) | What Azure resources exist? |
| [Identity Flow](./docs/identity-flow.svg) | How does trust move through the system? |
| [Zero Trust](./docs/zero-trust.svg) | Where are the network boundaries? |
| [Dependency](./docs/dependency.svg) | In what order does Terraform build this? |

Diagrams are derived from Terraform source and verified against `main.tf`. Re-render with:
`dot -Tsvg docs/<name>.dot -o docs/<name>.svg`

---

## What This Deploys (verified)

### Identity-Based Authentication

* **System-Assigned Managed Identity** on the Storage account, providing an identity for accessing Azure services without storing application credentials.
* **Microsoft Entra ID authentication** enabled for Azure Storage through the AzureRM provider (`storage_use_azuread = true`).
* **Shared Key access disabled** (`shared_access_key_enabled = false`), removing account-key-based authentication to the Storage account.

### Azure RBAC Authorisation

Key Vault authorisation is configured to use **Azure role-based access control (Azure RBAC)** rather than the legacy Key Vault access-policy model (`rbac_authorization_enabled = true`).

This places Key Vault data-plane permissions within Azure's standard role-assignment model. Permissions are assigned through role definitions and scopes, following Azure's resource hierarchy.

The Terraform configuration defines two role assignments, both scoped to the Key Vault:

| Principal | Role | Purpose |
|---|---|---|
| Deploying principal | `Key Vault Crypto Officer` | Manage cryptographic operations on keys in the vault, including key creation and rotation. |
| Storage account's managed identity | `Key Vault Crypto Service Encryption User` | Perform the cryptographic wrap and unwrap operations required for customer-managed key encryption. |

**Scope consideration:** These assignments are scoped to the vault, not to an individual key. The Storage identity is granted the cryptographic permissions defined by its role at that vault scope; the configuration does not implement a separate key-level role assignment.

**Propagation consideration:** Azure RBAC role assignments are subject to asynchronous propagation. The Terraform configuration uses `depends_on` to ensure the deploying principal's role assignment is created before the   encryption key resource. This establishes deployment ordering, although it does not guarantee that RBAC propagation has completed before the subsequent operation.

### Customer-Managed Encryption

* **Azure Key Vault (Premium SKU)** with purge protection and soft-delete enabled.
* **RSA-HSM encryption key** with a configured expiry date, used as the customer-managed key (CMK) for Azure Storage encryption.
* The Storage account's system-assigned managed identity is assigned the `Key Vault Crypto Service Encryption User` role at Key Vault scope, enabling the cryptographic operations required for CMK integration.

### Network Security — Boundaries and Limitations

The Terraform configuration establishes different network controls for Storage and Key Vault. They should not be described as having identical private-only access models.

* **Storage account:** public network access is disabled (`public_network_access_enabled = false`). A private endpoint is provisioned for the Blob service.
* **Key Vault:** public network access is enabled, with a default-deny firewall, the deploying workstation's IP allowlisted, and the `AzureServices` bypass configured.
* **Private endpoints:** endpoints are provisioned for Key Vault and the Storage Blob service in the `10.0.3.0/24` subnet.
* **Network Security Group:** associated with the endpoints subnet. Its inbound rule permits TCP traffic from the entire VNet address range (`10.0.0.0/16`) to any destination port. This is an internal-source restriction, not a narrowly scoped service-level rule.

**Important limitation:** The repository does not configure private DNS zones or VNet links for these private endpoints. Their creation therefore does not, by itself, demonstrate that private DNS resolution or end-to-end connectivity is working. The NSG association is also not proof that its rules are enforced on private endpoint traffic; private endpoint network policies must be considered separately.

#### Design note — Key Vault access routes

An earlier deployment iteration set `public_network_access_enabled = false` on Key Vault while also declaring an IP allowlist. The recorded deployment attempt failed with:

```text
Error: checking for presence of existing Key "storage-encryption-key"
StatusCode=403 Code="Forbidden"
Message="Public network access is disabled and request is not from a trusted
service nor via an approved private link."
InnerError={"code":"ForbiddenByConnection"}
```

The practical lesson from this test is that disabling public network access prevents the workstation from using the public endpoint, regardless of the IP allowlist. The allowlist does not override that setting.

The current configuration takes a different approach:

| Route | Actor | Configured access |
|---|---|---|
| Workstation | Terraform deploying principal | Public Key Vault endpoint, default-deny firewall and explicit IP allowlist |
| Private endpoint | Provisioned for Key Vault access | Private endpoint in the VNet |

The Storage account's managed identity is assigned the Key Vault cryptographic role for customer-managed key operations. However, the Terraform configuration alone does not prove the complete runtime network path used for those operations.

**Production consideration:** A VNet-integrated build agent would allow deployment from within the network boundary, removing the dependency on a workstation's changing public IP. Private DNS configuration and network-policy behaviour should also be validated as part of a production-ready design.
### Verified by Static Analysis
* **30/30 Checkov security checks passing, zero failures** — covering encryption, network isolation, TLS, key management, shared-key suppression, private endpoints, and identity. Re-runnable with `checkov -d .`

---

## Roadmap (next iterations)
*Honestly scoped — designed for, not yet implemented in this repository:*

* **VNet-integrated build agent** — the deploying workstation is currently permitted through the Key Vault firewall by IP. This is a lab compromise. Production runs the deployment from inside the network boundary, removing the allowlist and the dynamic-IP dependency entirely.
* **Conditional Access** — automated MFA and device-compliance policies. *(Human identity control plane; this repository is workload identity.)*
* **Remote state backend** — Azure Blob Storage backend with state locking for team collaboration.
* **Queue properties refactor** — migrate to the `azurerm_storage_account_queue_properties` resource ahead of AzureRM v5.0.
* **CMK resource refactor** — migrate `key_vault_id` and `key_name` to updated argument syntax ahead of AzureRM v5.0.

---

## Technical Stack
* **Orchestration:** Terraform (HCL)
* **Cloud Provider:** Microsoft Azure
* **Authorization:** Azure RBAC
* **Security Scanning:** Checkov (Static Analysis Security Testing)
* **Automation:** PowerShell Core
* **Version Control:** Git / GitHub

---

## Deploy
```bash
terraform init
terraform validate
terraform plan
terraform apply
```
> Requires an authenticated Azure CLI session (`az login`) and Terraform ≥ 1.x.
>
> `terraform.tfvars` must supply `deployment_ip` — the public IP of the deploying workstation, permitted through the Key Vault firewall for key creation and rotation (data-plane operations). This file is gitignored.

---

## Repository Structure
```bash
.
├── docs/
│   ├── infrastructure.dot   # Physical resource graph (source)
│   ├── infrastructure.svg   # Physical resource graph (rendered)
│   ├── identity-flow.dot    # Identity & trust chain (source)
│   ├── identity-flow.svg    # Identity & trust chain (rendered)
│   ├── zero-trust.dot       # Network boundary flow (source)
│   ├── zero-trust.svg       # Network boundary flow (rendered)
│   ├── dependency.dot       # Terraform creation order (source)
│   └── dependency.svg       # Terraform creation order (rendered)
├── main.tf          # Primary orchestration logic (RG, Storage, VNET, Key Vault, RBAC, Endpoints)
├── providers.tf     # AzureRM provider + Entra identity data source
├── variables.tf     # Input declarations for environment abstraction
├── outputs.tf       # Exported resource metadata
├── .gitignore       # Excludes .tfstate, .tfvars, and secrets
└── README.md        # Project documentation
```
