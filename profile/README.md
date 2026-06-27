<div align="center">

<img src="https://raw.githubusercontent.com/Talonbots/talonbots-labs/main/branding/assets/raptor-hero-deglow.png" alt="TalonBots Labs" width="200">

# TalonBots Labs

> **Automate everything. Nuke the evidence.**

</div>

TalonBots Labs deploys **production-grade bots and agents across every major cloud** — reproducibly, cost-consciously, and without surprises. We build it as code, film the build, and tear it all down before the bill arrives.

Every demo is **Infrastructure-as-Code**. Every episode ends with `terraform destroy`. Every repo tells you what it costs *before* you run it.

## 🦅 The monorepo

Everything lives in **[`talonbots-labs`](https://github.com/Talonbots/talonbots-labs)** — one clone, one place to follow along. Each platform is its own self-contained series:

| Series | Platform | What we deploy |
|--------|----------|----------------|
| `platforms/azure` | Microsoft Azure | Bots on ACI, Functions, AKS — **live** |
| `platforms/gcp` | Google Cloud | Agents on Cloud Run, GKE |
| `platforms/aws` | Amazon Web Services | Lambdas, ECS, automation |
| `platforms/oracle` | Oracle Cloud | Always-Free-tier bots |
| `platforms/proxmox` | Self-hosted Proxmox | Local agent deployments |
| `platforms/openstack` | OpenStack | Private-cloud automation |
| `ai/` | Cross-platform | LiteLLM, MCP servers, agent patterns |

## 📐 Ground rules

- **IaC only** — Terraform, Bicep, or cloud-native. No click-ops.
- **Ephemeral by default** — `apply` → record → `destroy`. Nothing left billing.
- **Cost up front** — every series ships a cost-guard and a teardown checklist.
- **Reproducible** — if it doesn't `apply` clean from a fresh clone, there's an issue open about it.
- **Sanitized** — generic, original demos only. Assume every frame is public forever.

## 🧰 Stack

`Terraform` · `Ansible` · `Docker` · `Python` · `Bash` · `Azure` · `GCP` · `AWS` · `Oracle Cloud` · `Proxmox` · `OpenStack` · `LiteLLM` · `MCP`

---

<div align="center">

*Owned and operated by Solar Hawk LLC · [talonbots.com](https://talonbots.com)*
*YouTube channel launching soon. PRs and issues welcome.*

</div>
