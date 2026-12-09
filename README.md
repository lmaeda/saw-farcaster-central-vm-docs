# SAW Farcaster Central VM Documentation

Documentation suite for designing, deploying, and operating **Snyk API & Web (SAW) Farcaster** scanning-agent VMs on Linux in Azure under a centralized operating model: the **Central Security Team** provisions, governs, and maintains the VMs and agent objects, while **Development Teams** consume them to register and scan internal targets without holding VM logins or agent tokens.

## Recommended Reading Order

1. Start with **[Architecture Evaluation](#architecture-evaluation)** to align on topology and routing decisions before building anything.
2. Use the **[Deployment](#day-1-deployment)** pair (TL;DR for execution, Reference for full design and governance) to stand up a VM, register the agent, and onboard a Dev Team.
3. Use the **[Operation](#day-2-operations)** pair (TL;DR for recurring runbooks, Reference for deep procedures and troubleshooting) for Day-2 fleet management, auditing, and lifecycle events.

## Documents in This Repository

### Architecture Evaluation

| File | Intended Use | Primary Audience |
|---|---|---|
| [`saw-farcaster-shift-left-architecture-evaluation.md`](./saw-farcaster-shift-left-architecture-evaluation.md) | Evaluates target-routing patterns (internal vs. public/external) and compares Farcaster topologies (per-team containers vs. single central VM vs. Hybrid Hub-and-Spoke). Use this during architecture review and design sign-off before provisioning. | Security Architects, Platform Engineering, AppSec Leads |

### Day-1 Deployment

| File | Intended Use | Primary Audience |
|---|---|---|
| [`saw-farcaster-deployment-tldr.md`](./saw-farcaster-deployment-tldr.md) | Short, scannable execution card for a single deployment set: (1) provision the Azure Linux VM and start the agent container, (2) register the agent in SAW and restrict it to teams, and (3) onboard a Dev Team. Covers three channels: SAW MCP, REST (`curl`), and SAW Web UI. | Central Security Team operators, Platform Engineers |
| [`saw-farcaster-deployment-reference.md`](./saw-farcaster-deployment-reference.md) | Full Day-1 companion to `saw-farcaster-deployment-tldr.md`. Use this for the governance model, security objectives, RBAC boundaries (SecOps vs. Developer vs. custom roles), detailed Azure/Linux/REST/UI steps, scaling/quota/cost design, and the customer decision register. | Central Security Team, Network & Platform Engineers, Auditors |

### Day-2 Operations

| File | Intended Use | Primary Audience |
|---|---|---|
| [`saw-farcaster-operation-tldr.md`](./saw-farcaster-operation-tldr.md) | Action-oriented Day-2 runbook card and cadence table (daily, weekly, monthly, on-request) covering fleet health (O1), Dev Team onboarding/offboarding (O2), coverage evidence (O3), image upgrades/rollback (O4), token rotation (O5), audit/reconciliation (O6), incident/token-leak response (O7), and decommission/DR (O8). | Central Security Team operators |
| [`saw-farcaster-operation-reference.md`](./saw-farcaster-operation-reference.md) | Full Day-2 companion to `saw-farcaster-operation-tldr.md`. Use this for the Security vs. Dev responsibility matrix, parameterized prompts with error handling, full API request/response examples, troubleshooting, and operational architectural decisions. | Central Security Team, AppSec Leads, Auditors |

### Supporting Assets

- [`images/`](./images/) — 23 redacted SAW Web UI screenshots referenced by the deployment and operation guides.

## Notes Before Use

- **Pilot validation required:** Linux, Azure CLI (`az`), `curl`, and browser automation prompts in the deployment and operation guides are marked **To validate in pilot** and should be run end-to-end on a non-production VM with a throwaway agent first.
- **Environment placeholders:** Replace all `<PLACEHOLDER>` values (such as `<SAW_BASE_URL>`, `<SAW_API_KEY>`, `<AGENT_ID>`, and `<KEY_VAULT_NAME>`) with values from your environment before running commands.
