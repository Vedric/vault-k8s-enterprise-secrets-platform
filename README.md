![Vault on AKS, secrets management on Azure](.github/banner.svg)

# Vault on AKS · Secrets for Kubernetes workloads

[![Terraform CI/CD](https://github.com/Vedric/vault-k8s-enterprise-secrets-platform/actions/workflows/terraform.yml/badge.svg)](https://github.com/Vedric/vault-k8s-enterprise-secrets-platform/actions/workflows/terraform.yml)

How should a pod receive a short-lived database password? This project deploys HashiCorp Vault on Azure Kubernetes Service and demonstrates two ways to deliver credentials. Follow a secret from the workload identity to the application, then inspect what happens when the credential rotates.

<p align="center">
  <img src="https://raw.githubusercontent.com/hashicorp/design-system/main/packages/flight-icons/svg/vault-color-24.svg" height="32" alt="Vault" title="Vault"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/6844498?s=200&v=4" height="32" alt="Azure" title="Azure"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/kubernetes/icon/color/kubernetes-icon-color.svg" height="32" alt="Kubernetes" title="Kubernetes"> &nbsp;
  <img src="https://raw.githubusercontent.com/hashicorp/design-system/main/packages/flight-icons/svg/terraform-color-24.svg" height="32" alt="Terraform" title="Terraform"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/helm/icon/color/helm-icon-color.svg" height="32" alt="Helm" title="Helm"> &nbsp;
  <img src="https://www.postgresql.org/media/img/about/press/elephant.png" height="32" alt="PostgreSQL" title="PostgreSQL"> &nbsp;
  <img src="https://github.com/external-secrets.png?size=64" height="32" alt="External Secrets Operator" title="External Secrets Operator"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/prometheus/icon/color/prometheus-icon-color.svg" height="32" alt="Prometheus" title="Prometheus"> &nbsp;
  <img src="https://github.com/grafana/grafana/raw/04775ec940c07837bbe8a3f5fb84befb6910989a/public/app/plugins/datasource/loki/img/loki_icon.svg" height="32" alt="Loki" title="Loki"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/7195757?s=200&v=4" height="32" alt="Grafana" title="Grafana">
</p>

[Architecture](#architecture) · [Secret delivery](#secret-delivery) · [Quick start](#quick-start) · [Operations](#operations) · [Documentation](#documentation)

## Architecture

Three Vault replicas use integrated Raft storage. Azure Key Vault provides auto-unseal through workload identity. Applications authenticate to Vault with Kubernetes service accounts. Vault policies determine which paths each identity can read.

```mermaid
flowchart TD
  A[Pod service account] --> B[Kubernetes auth]
  B --> C[Vault on AKS]
  K[Azure Key Vault] -->|Auto-unseal| C
  C --> R[Raft storage]
  C -->|Dynamic credentials| P[PostgreSQL]
  C -->|Secret data| V[Vault Agent]
  C -->|Secret data| E[External Secrets Operator]
  V --> F[Mounted file]
  E --> S[Kubernetes Secret]
```

[Architecture overview](docs/architecture.md) · [Dynamic credentials and PKI](docs/dynamic-secrets.md)

### 🔐 Tenant boundaries

Each team has a KV v2 prefix and HCL policies. Shared infrastructure values have a separate read-only path. These controls operate within one Vault OSS deployment. Review the [multi-tenancy design](docs/multi-tenancy.md) before choosing an isolation model.

```text
secret/team-platform/
secret/team-appdev/
secret/team-data/
secret/shared/infra/
```

## Secret delivery

| Pattern | What the application reads | What to verify during rotation |
| --- | --- | --- |
| **Vault Agent sidecar** | A file rendered inside the pod | Check that the template updates and the process rereads the file. |
| **External Secrets Operator** | A Kubernetes Secret synced from Vault | Check refresh settings and RBAC. Restart workloads that consume secrets as environment variables. |

Choose the Agent when the application can reload files and you want to avoid persisting values in Kubernetes Secrets. Choose ESO when an existing application already expects the Kubernetes Secret API. [Compare both implementations](docs/secret-injection.md).

## Quick start

> **Azure costs**  
> This walkthrough creates billable resources. Confirm the subscription, region and Terraform plan before applying changes. Keep state files and initialization output out of source control.

<details>
<summary><strong>Prerequisites and Azure access</strong></summary>

Use a development subscription with Contributor access and review permissions for the state backend and workload identities.

| Purpose | Minimum versions |
| --- | --- |
| Provisioning | Terraform 1.5, Azure CLI 2.50 |
| Cluster operations | Helm 3.12, kubectl 1.32 |
| Validation | bats-core 1.10, TFLint 0.50, Checkov 3.0 |
| Scripting | jq 1.6, OpenSSL 1.1 |

</details>

### 1 · Prepare the development environment

Run the commands from the repository root in Bash. Choose a globally unique storage account name and use the same name in `terraform/environments/dev/backend.tfvars`. Skip backend creation if your environment already has one.

```bash
az login
az account set --subscription "<your-subscription-id>"
az account show --query '{name:name, id:id}'

STATE_ACCOUNT="<unique-storage-account-name>"
az group create --name rg-vault-terraform-state --location westeurope
az storage account create \
  --name "$STATE_ACCOUNT" \
  --resource-group rg-vault-terraform-state \
  --location westeurope \
  --sku Standard_LRS \
  --encryption-services blob
az storage container create --name tfstate --account-name "$STATE_ACCOUNT"
```

### 2 · Review the plan and connect to AKS

```bash
export TF_VAR_subscription_id=$(az account show --query id -o tsv)
make validate
make init
make plan
```

Review the saved plan. Continue only if it targets the intended environment.

```bash
make apply
az aks get-credentials \
  --resource-group rg-vault-k8s-dev \
  --name aks-vault-k8s-dev
kubectl config current-context
```

### 3 · Deploy and initialize Vault

```bash
make vault-deploy-dry-run
make vault-deploy
```

> **First initialization only**  
> Run `make vault-init` once for a new cluster. Protect the recovery keys and initial root token immediately. For an existing cluster, follow the [seal recovery runbook](docs/runbooks/seal-recovery.md).

Provide the bootstrap token through a private shell prompt. Keep shell tracing disabled. Use a scoped identity for routine operations.

```bash
read -rsp "Vault bootstrap token: " VAULT_TOKEN
echo
export VAULT_TOKEN
make vault-configure
kubectl exec -n vault vault-0 -- vault status
```

Confirm that Vault is initialized and unsealed. From an authenticated Vault CLI with the necessary permissions, run `vault operator raft list-peers` and check for a leader and the expected peers.

### 4 · Exercise both delivery patterns

```bash
make postgresql-deploy
make vault-dynamic-secrets
make eso-deploy
make sample-deploy
make observability-deploy
make configure-audit
unset VAULT_TOKEN
```

Verify that both applications can authenticate without logging secret values. Follow the [rotation procedure](docs/runbooks/secret-rotation.md) and check whether each application picks up the new credential.

## Operations

| Question | Where to start |
| --- | --- |
| Is the deployment healthy? | Run `make test` and review the [observability guide](docs/observability.md). |
| Why did a renewal fail? | Correlate Vault audit events in Loki with lease and application metrics in Grafana. |
| Can a team read another team's data? | Review [Vault policies](vault/) and test authorization with the intended service account. |
| What changes before the next rollout? | Run `make lint` and `make security-scan`, then review the Terraform plan. |

<details>
<summary><strong>Design decisions and development costs</strong></summary>

| Choice | Operational impact |
| --- | --- |
| Integrated Raft | Vault manages its own storage and quorum. |
| Azure CNI and Calico | Pods use virtual network addresses and namespace traffic policies. |
| Workload identity | The Azure identity used for unsealing is separate from application authentication. |
| Prometheus, Grafana and Loki | Operators can investigate service metrics and audit events together. |

The original development estimate was approximately €75–80 per month for two Standard B2s v2 nodes, managed disks, Key Vault and Log Analytics. Check current prices, region and ingestion volume. Review retained storage, backups and state before using `make destroy` in a disposable environment.

</details>

## Documentation

[Terraform](terraform/) · [Helm values](helm/) · [Kubernetes workloads](kubernetes/) · [Vault configuration](vault/) · [Monitoring](monitoring/) · [Bats tests](tests/bats/)

- [Seal recovery](docs/runbooks/seal-recovery.md)
- [Secret rotation](docs/runbooks/secret-rotation.md)
- [Multi-tenancy](docs/multi-tenancy.md)
- [Dynamic secrets](docs/dynamic-secrets.md)
- [Injection patterns](docs/secret-injection.md)
- [Observability](docs/observability.md)

## License

MIT
