# SAW Farcaster Deployment Reference: Central Provisioning, Agent Registration and Dev Team Onboarding

**Audience:** the Central Security Team that provisions, governs and maintains Snyk API & Web (SAW) Farcaster scanning-agent VMs for all Development Teams, and the platform and network engineers who help it.
**Companion:** [saw-farcaster-deployment-tldr.md](saw-farcaster-deployment-tldr.md) is the short, scannable version of this document.

> **Validation notice.** Every Linux, `az` and `curl` command and every Claude in Chrome prompt in this document is **To validate in pilot**. They were prepared from public documentation, source review and a few live observations of the SAW web UI. Nobody has run the Linux steps. Run the whole flow first on a non-production VM with a throwaway agent. Treat any "expected output" below as the output to look for, not as a recorded result. Sample JSON is illustrative: field names come from the sources, values are placeholders.

> **Substitute your environment values.** Every `<PLACEHOLDER>` is yours to fill. Routes that are not in the reviewed sources appear as `<SAW_BASE_URL>/<ROUTE_PLACEHOLDER>` (for example `<LABEL_ENDPOINT>`, `<TEAMS_ENDPOINT>`, `<AUDIT_LOG_ENDPOINT>`), and UI controls that were not observed appear as `[UI ...]`. Substitute the values from your tenant's API reference and UI. **SAW has no VM-provisioning or fleet API.**

> **Screenshot note.** The screenshots in this document are **real, already redacted** captures of generic SAW screens, taken live with Claude in Chrome (tenant names, agent ID and e-mail were replaced with generic examples). Any refreshed capture you take in a customer tenant must be redacted again (tenant and organization names, agent names, IDs, user names, e-mail addresses, target names and URLs) before you store or share it. A screen that has no image yet is shown as a single line `> Screenshot not yet captured: <screen>`, so gaps stay explicit. No image was invented for them. How the images were captured and how to refresh them: see the note at the end of Section 3.0.

## Evidence labels used in this document

| Label | Meaning |
|---|---|
| **Documented** | Stated in public SAW documentation, the public agent repository, the public API reference, or Microsoft, Canonical or Docker documentation. |
| **Source-reviewed** | Read in public source code (agent v3.0.79, SAW MCP server 1.3.0). Not run on Linux. Behaviour can change between releases. |
| **Observed in SAW UI** | Seen live in a SAW tenant with Claude in Chrome. Visible labels and URL paths can be used as exact selectors. Not a guarantee for other tenants or later releases. |
| **To validate in pilot** | A recommendation or inference that has not been run in your environment. All Linux and Azure commands and all Chrome prompts carry this label. |

Where a choice belongs to the customer, the text says "Decision" and proposes a default. These decisions are listed in Section 4.8.

---

# 1. Objective & Governance Model

## 1.1 Objective

The Central Security Team provisions, governs and maintains SAW Farcaster VMs on Linux in Azure and provides them as standard scanning environments to every Development Team. Dev Teams register their own internal targets and run DAST scans through these VMs, without ever holding a VM login or an agent token.

A **deployment set** consists of three parts:

1. **Provision** the VM and start the agent container from the fleet template.
2. **Register** the agent in SAW and restrict it to the teams that own targets in its network segment and environment tier.
3. **Onboard** a Dev Team onto the agent.

## 1.2 Security objectives

| # | Objective | How this document meets it |
|---|---|---|
| O1 | The agent token is a network-segment credential and must not leak | Key Vault custody, a `0600` file on the VM, token-safe verification, a "never run" list, rotation on any exposure |
| O2 | Scanning must reach only approved internal targets | Isolation by VNet, subnet, NSG and Azure Firewall rules. Team restriction in SAW is only an access control. |
| O3 | Production must stay separate from non-production | One agent and VM per network segment x environment tier. Production only with written approval. |
| O4 | Every scan start is a human decision | Confirmation gates in every channel. Prompts and scripts never start scans on their own. |
| O5 | Coverage is proven, not assumed | Endpoints CSV per scan with 2xx rows for each expected route. "Zero findings" is not coverage. |
| O6 | The fleet is auditable | Agent register, target register, scheduled inventory reconciliation, SAW audit-log export, firewall and Key Vault logs |
| O7 | Every VM is the same | One golden configuration, one compose template, one naming and tag convention |

## 1.3 Principles that do not change

1. **Two planes, two credentials.** The agent token lives only on the VM, read from Key Vault. SAW API keys live only on workstations or CI, never on the VM. If the API key is placed where the token belongs, the agent fails with `invalid base58 digit`. **Documented** / **Source-reviewed**
2. **SAW cannot provision VMs.** Build and change VMs only with Azure CLI or infrastructure as code (IaC). The SAW side has only agent, target, team and scan objects, reached through the web UI, the REST API or the MCP server. A VM or fleet endpoint is not in the sources.
3. **The network is the boundary, not SAW.** A Farcaster agent forwards scan traffic to whatever its container network can reach. **To validate in pilot**
4. **One container per agent token, one agent per VM.** The Kubernetes example in the public repository uses `replicas: 1`. Whether two agents may share one VM is not documented. **Documented**; the one-per-VM rule is a Decision.
5. **A human approves each scan start.** **Documented**

## 1.4 SAW roles and the RBAC boundary: Security Team versus Dev Team

### 1.4.1 Roles observed in the tenant

**Observed in SAW UI** (Settings, Roles). The Roles page has two tabs: **Custom** (with an **Add role** button) and **Built-In**.

| Built-in role | Permissions seen |
|---|---|
| **Admin** | All actions: Account Settings, Audit Log, Billing, Change Finding, Change Finding State, Change Risk, Change Target Settings, Correlation Admin, Correlation Viewer, Create Target, Delete Target, Discovery, Discovery Read-Only, Domain Management, Manage Credentials, Move Targets, Role Assignment, Scanning Agent Management, Start Re-test, Start Scan, Team Management, User Management, View Target |
| **Billing** | Billing |
| **Developer** | Change Finding, Change Finding State, Change Risk, Change Target Settings, Correlation Viewer, Domain Management, Start Re-test, Start Scan, View Target. **No Create Target. No Scanning Agent Management.** |
| **Owner** | All actions. Cannot be reassigned. |
| **SecOps** | Admin minus billing. Includes Scanning Agent Management, Create Target, Delete Target, Role Assignment, Team Management, User Management, Audit Log, Domain Management and Start Scan. |

![Settings, Roles page, Custom tab: no custom roles exist yet, with an Add role button at the top right and a link "Add a custom role".](./images/03-roles-custom-tab.jpg)

*Figure 1. Roles page, Custom tab (generic screen). Observed in SAW UI. Custom roles are added here and assigned to users.*

![Settings, Roles page, Built-In tab: the Admin role with its full permission list. The other built-in roles follow below it.](./images/04-roles-built-in-admin.jpg)

*Figure 2. Roles page, Built-In tab (generic screen). Observed in SAW UI. The Admin role lists all permissions, including Scanning Agent Management, Role Assignment and Audit Log.*

> Screenshot not yet captured: Settings > Roles > Custom tab > Add role dialog (needed for option A in Section 1.4.2).

**Mapping used in this document.**

| Side | Role |
|---|---|
| Central Security Team | **SecOps** (built-in), or a custom role containing at least Scanning Agent Management, Team Management, Create Target, Start Scan and Audit Log. Use Owner or Admin only for the tenant administrator. |
| Dev Teams | **Developer** (built-in) plus team scoping, or a custom role "Developer plus Create Target" (Decision below) |

Do not assume an API key can be limited to one team. API-key scoping is **To validate in pilot**.

### 1.4.2 Decision: how Dev Teams register targets

Developer has no **Create Target**. Target registration therefore needs one of these. Record the choice in the agent register.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Custom role "Developer plus Create Target"** | On the Custom tab, Add role, copy the Developer permissions, add Create Target. Assign it to the members of each Dev Team. | Self-service, short lead time | Whether team scoping limits where the role may create targets and which agents it may assign: **To validate in pilot** (T-RBAC-1, T-RBAC-2). Create Target is a wide permission if scoping does not hold. |
| **B. Request process** | The Dev Team sends the intake request (Section 3, S5). A Security user (SecOps) registers the target, assigns the agent and labels it. The Dev Team then edits settings and scans. | Strongest control. Security sees every new target. | Slower. Load on Security. |
| **C. Built-in Developer only** | As B for registration. Developers use only the built-in role. | No custom role to maintain | Same lead time as B |

**Recommendation (Decision):** B or C during the pilot, then A once T-RBAC-1 and T-RBAC-2 pass. Whether Developer can assign a scanning agent to a target (it holds Change Target Settings) is **To validate in pilot**.

### 1.4.3 Responsibility matrix

The Security Team owns everything that can widen what a scan can reach. Dev Teams own everything about their own applications.

| Activity | Security Team (SecOps or custom) | Dev Team (Developer or custom) | Object or resource | Channels | Evidence |
|---|---|---|---|---|---|
| Resource group, VNet, subnet, NSG, route to firewall | Owns | Requests access for its target ranges | Azure | Azure CLI or IaC only | **Documented** (Microsoft) |
| Egress rules (API and hub hostnames, UDP and TCP 443), TLS-inspection bypass | Owns, with the network team | none | Azure Firewall | Azure CLI or IaC | **Documented** |
| Outbound rules to each team's target CIDR | Owns and approves each request | Requests: CIDR, ports, DNS names | Azure | Azure CLI or IaC | **To validate in pilot** |
| Image approval: `<PINNED_TAG>` plus `<PINNED_DIGEST>`, monthly review | Owns | Is told of windows | Container image | n/a | **Documented** (registry); policy is a Decision |
| VM build, patching, reboot windows, Docker, compose template | Owns | No VM login, no `docker` group | Azure VM | Azure CLI, IaC, configuration management | **To validate in pilot** |
| Create the agent, read the token once, store it in Key Vault | Owns (Scanning Agent Management in SAW, Key Vault Secrets Officer in Azure) | Never sees the token | Agent, Key Vault secret | MCP: no tool. REST: documented, not yet run (P13). UI: Add agent dialog, observed. | **Documented** / **Source-reviewed** / **Observed in SAW UI** |
| Restrict the agent to teams | Owns | Asks for its team to be added | Agent `teams` field, UI scope | MCP: no tool. REST `POST` and `PATCH`. UI: Add agent dialog and Edit agent. | **Documented**; `PATCH` of `teams` and the Edit agent control: **To validate in pilot** |
| Agent health: `online`, `fallback`, `latest_handshake`, `agent_version` | Owns monitoring and alerts | Reads before starting a scan | Agent record | MCP get and list, REST, UI detail page | **Documented** / **Source-reviewed** / **Observed in SAW UI** |
| SAW teams, users and role assignment | Owns (Team Management, User Management, Role Assignment) | none | Teams, users | REST, UI. MCP: list and get teams only. | **Observed in SAW UI** (permissions); routes: placeholder |
| Register an internal target | Sets policy, keeps the approved-target register (or registers it, option B) | Owns (needs Create Target: option A) | Target | MCP, REST, UI | **Documented** / **Source-reviewed** |
| Assign the agent to a target | Checks against the register | Owns, for agents its team may use | Target `scanning_agent.id` | MCP `probely_update_target`, REST `PATCH /targets/{id}/`, UI target settings or bulk action **Assign scanning agent** | **Source-reviewed** / **Observed in SAW UI**; enforcement of team restriction **To validate in pilot** |
| Label a target with the owning team | Sets the convention `team-<TEAM_SLUG>` | Applies it | Label | MCP (when creating), REST (`<LABEL_ENDPOINT>`), UI Labels | **Source-reviewed** |
| Upload the API schema | none | Owns | Target API scan settings | REST `upload_api_schema_file`, UI. MCP not reliable. | **Documented** / **Source-reviewed** |
| Authentication: non-production scanning identity in the SAW credential store | Sets policy: no production users | Owns | Target `site` fields, credentials | MCP for headers and web login. REST and UI for all. | **Source-reviewed** |
| Approve a scan start | Approves production scans in writing | Named approver for non-production scans | Scan | Process | **Documented** (gate); who approves is a Decision |
| Start, stop or cancel a scan | May stop any scan in an emergency | Owns for its targets (Start Scan) | Scan | MCP, REST, UI Scan button | **Documented** / **Source-reviewed** / **Observed in SAW UI** |
| Triage findings and change state | Oversees risk acceptance | Owns (Change Finding State) | Finding | Reading: MCP, REST, UI | **Observed in SAW UI** (permission names) |
| Coverage evidence: endpoints CSV | Audits it | Produces it and gates CI on it | Scan endpoints | REST, UI. MCP: no tool. | **Documented** |
| Audit log export | Owns (Audit Log permission) | none | Audit log | UI CSV export only. No API known. | **Observed in SAW UI** |
| Rotate token, upgrade, decommission | Owns | Accepts a re-link | Agent, targets | MCP: no tool. REST and UI. | Endpoints **Documented**, effects **To validate in pilot** |

### 1.4.4 What the team restriction does and does not do

| Claim | Status |
|---|---|
| An agent can be created with an optional team restriction. `POST /scanning-agents/` takes `teams`. The UI dialog has the checkbox "Restrict scanning agent's scope to selected teams". | **Documented** / **Observed in SAW UI** |
| The restriction limits which teams can assign the agent to their targets | **To validate in pilot** (T-RBAC-1) |
| The restriction hides other teams' targets, scans or findings | Not in the sources. **To validate in pilot** |
| The restriction behaves the same in UI, REST with a team member's key, and MCP | **To validate in pilot** (T-RBAC-2) |
| The restriction limits which hosts or ranges the agent may scan | **No.** Destinations come from the target URL and the network. Use NSG and firewall rules. |
| The restriction protects Azure platform addresses (`169.254.169.254`, `168.63.129.16`) | **No.** Use test P17 and a host rule (for example in the `DOCKER-USER` chain). **To validate in pilot** |

Developer has no Scanning Agent Management, so Dev Team users on that role should not be able to create agents (**To validate in pilot**). If a custom role or a wrong assignment lets them, the backstop is detection: a scheduled `GET /scanning-agents/` inventory reconciled against the agent register.

## 1.5 Prerequisites

| # | Prerequisite | Owner | Notes |
|---|---|---|---|
| 1 | Decisions agreed: tenancy model (segment x tier), egress control, TLS-inspection bypass, kernel or userspace mode, secrets ownership, Dev Team role option (Section 1.4.2) | Security leadership, platform team | Steps below assume the recommended answers |
| 2 | Azure subscription with rights to create a VM, a Key Vault and role assignments in one resource group. Check policy for images, sizes, regions and tags | Cloud team | Check the regional vCPU quota with `az vm list-skus` |
| 3 | A VNet and a private agent subnet in the region of the targets (or a peered VNet) with a route to them | Cloud team | Targets see the **VM's private IP** as the source. Allow it on their firewalls. |
| 4 | An egress path with hostname filtering (Azure Firewall, DNS proxy on, route from the agent subnet) | Network team | New VNets have no default internet egress. **Documented** (Microsoft) |
| 5 | A SAW tenant, a Security user with SecOps or an equivalent custom role, a SAW API key that can manage scanning agents and targets, and the IDs of the owning teams | Security operations | The key inherits the permissions of its user: **To validate in pilot**. REST agent creation: P13. |
| 6 | The Dev Teams exist under Settings, Teams, with their members and (optionally) a target quota | Security operations | The Teams page shows Team, Users, API keys, Targets and Target quota. **Observed in SAW UI** |
| 7 | An approved pinned tag `<PINNED_TAG>` (a reviewed `v3.0.N` release) and its recorded `<PINNED_DIGEST>` | Security operations | Never `latest`, `v2` or the floating `v3`. `v3.0.79` was current on 8 December 2026. **Documented** |
| 8 | An internal DNS resolver address and a forwarding path from the firewall DNS proxy | Network team | Needed so internal target names resolve |
| 9 | An agent register and a target register (spreadsheet or CMDB) | Security operations | Decision |
| 10 | Naming and tag convention (below) | Security operations | Decision |

Roles used by the Azure steps:

| Role | Work | Permission (typical) |
|---|---|---|
| Cloud engineer | VM, Key Vault, networking | Contributor on the resource group, plus a role-assignment right |
| Network engineer | Firewall and DNS proxy rules, TLS-inspection bypass | Azure Firewall policy contributor |
| Security operator | SAW-side steps, token handling | `Key Vault Secrets Officer` on the vault; SecOps in SAW |
| VM administrator | Steps on the VM | `Virtual Machine Administrator Login` |
| VM managed identity | Reads one secret at start | `Key Vault Secrets User`, scoped to one secret |

Azure role names are **To validate in pilot** against your subscription.

Naming and tagging (Decision, a proposal):

| Object | Pattern |
|---|---|
| SAW agent | `fc-<ENV_TIER>-<SEGMENT>-<NN>` |
| Azure VM | `vm-saw-fc-<ENV_TIER>-<SEGMENT>-<NN>` |
| Key Vault secret | `saw-fc-<ENV_TIER>-<SEGMENT>-<NN>-token` |
| Subnet | `snet-saw-fc-<ENV_TIER>-<SEGMENT>` |
| SAW target label | `team-<TEAM_SLUG>` |
| Azure tags | `service=saw-farcaster`, `owner=<SECURITY_TEAM_ID>`, `env=<ENV_TIER>`, `segment=<SEGMENT>`, `saw-agent-id=<AGENT_ID>`, `image-tag=<PINNED_TAG>`, `cost-center=<COST_CENTER>` |

The agent ID is not a secret and may be a tag. The token never appears in a name, tag or label.

---

# 2. Detailed System & Sequence Visuals

## 2.1 Component interactions

Two planes and two credentials. Solid lines are control or credential flow. Dashed lines are outbound runtime flow.

```mermaid
flowchart LR
    subgraph WS["Security workstation or CI"]
        KEY["SAW API key<br/>MCP, REST, Chrome session"]
        AZCLI["Azure CLI or IaC"]
    end
    subgraph SAWP["SAW Control Plane"]
        API["Console and REST API"]
        MCP["SAW MCP server<br/>list and get agents, target and scan tools"]
        AGOBJ["Agent object<br/>teams restriction"]
        TGOBJ["Targets, scans, findings"]
    end
    subgraph AZR["Azure subscription"]
        subgraph SNET["Agent subnet"]
            VM["Farcaster VM<br/>no public IP"]
            CT["Agent container<br/>probely-agent, NET_ADMIN only"]
        end
        KV[("Key Vault<br/>one secret per agent")]
        FW["Azure Firewall<br/>FQDN network rules, DNS proxy"]
    end
    HUB["Regional Farcaster hub"]
    subgraph TGT["Internal target network"]
        APP["Dev Team targets<br/>approved CIDRs only"]
    end
    KEY --> API
    KEY --> MCP
    MCP --> API
    API --> AGOBJ
    API --> TGOBJ
    AZCLI --> VM
    AZCLI --> KV
    AGOBJ -->|"token shown once"| KV
    KV -->|"managed identity reads one secret"| VM
    VM --> CT
    CT -.->|"outbound tunnel, UDP 443 then TCP 443"| FW
    FW -.-> HUB
    HUB -.-> API
    TGOBJ -->|"scanning_agent.id"| AGOBJ
    CT -.->|"scan traffic"| APP
```

## 2.2 Network and security boundaries

Isolation comes from the subnet, NSG and firewall layers, not from SAW team restriction.

```mermaid
flowchart TB
    subgraph SUB["Azure subscription"]
        subgraph VN["VNet"]
            subgraph AGS["Agent subnet snet-saw-fc-ENV-SEGMENT"]
                NSG["NSG: explicit inbound deny from any source<br/>outbound allow only approved CIDRs and firewall path"]
                VM["Farcaster VM<br/>no public IP, Trusted Launch, Secure Boot"]
                MI["System-assigned managed identity"]
            end
            BAS["Bastion subnet<br/>admin access via Entra login"]
            PE["Private Endpoint<br/>Key Vault, optional"]
            UDR["Route table<br/>0.0.0.0/0 to Azure Firewall"]
        end
        KV[("Key Vault<br/>RBAC, purge protection<br/>Secrets User on ONE secret")]
        FW["Azure Firewall<br/>network rules by FQDN, DNS proxy on<br/>TLS inspection bypass for SAW hosts"]
        LOG["Log sink<br/>Azure Monitor, firewall and Key Vault logs"]
    end
    INTDNS["Internal DNS resolver"]
    TGT["Approved target CIDRs<br/>allow VM private IP as source"]
    subgraph SAWC["Public SAW endpoints, outbound only"]
        API["api.REGION.probely.com<br/>TCP 443"]
        HUB["hub.farcaster hostname<br/>UDP 443, TCP 443 fallback"]
    end
    BAS -->|"SSH over private path"| VM
    VM --> UDR
    UDR --> FW
    FW -->|"allow"| API
    FW -->|"allow"| HUB
    FW -->|"DNS forward"| INTDNS
    VM -->|"allow approved ports"| TGT
    MI -->|"read one secret"| KV
    PE -.-> KV
    FW -.-> LOG
    KV -.-> LOG
    NSG -.->|"governs"| VM
    NOTE["No inbound from the internet or VNet<br/>Agent has no listening port"]
    NSG -.-> NOTE
```

## 2.3 RBAC and ownership boundary

```mermaid
flowchart LR
    subgraph SECT["Central Security Team: SecOps or custom role"]
        SA["Azure IaC: VNet, subnet, NSG, firewall rules, VM build"]
        SB["Image approval: pinned tag plus digest"]
        SC["SAW agent object: create, team restriction, rotate, delete"]
        SD["Key Vault: token custody, Secrets Officer"]
        SE["Fleet monitoring and audit: online, fallback, version, audit log export"]
    end
    subgraph DEVT["Development Team: Developer or custom role"]
        DA["Register target, skip reachability check"]
        DB["Assign permitted agent, label target with team"]
        DC["Upload schema by REST or UI, configure test identity"]
        DD["Approve and start scan"]
        DE["Triage findings, endpoints CSV coverage gate"]
    end
    subgraph AZB["Azure"]
        VMB["Farcaster VM: one agent, token from Key Vault"]
        KVB[("Key Vault")]
    end
    subgraph SAWB["SAW tenant"]
        AGB["Scanning agent restricted to teams"]
        TGB["Targets, scans, findings"]
    end
    SA --> VMB
    SB --> VMB
    SD --> KVB
    KVB -.->|"managed identity reads one secret"| VMB
    SC --> AGB
    SE -.->|"read only"| AGB
    VMB -.->|"outbound tunnel"| AGB
    DA --> TGB
    DB --> TGB
    DC --> TGB
    DD --> TGB
    DE --> TGB
    TGB -.->|"scanning_agent.id"| AGB
```

## 2.4 Provisioning sequence

```mermaid
sequenceDiagram
    autonumber
    participant SEC as "Security operator"
    participant NET as "Network engineer"
    participant AZ as "Azure control plane"
    participant KV as "Key Vault"
    participant VM as "Farcaster VM"
    participant SAW as "SAW API"
    participant HUB as "Farcaster hub"

    SEC->>SAW: "GET agents and targets: validate tenant and key"
    SEC->>AZ: "az vm create: private, Trusted Launch, managed identity"
    SEC->>AZ: "az keyvault create: RBAC, purge protection"
    NET->>AZ: "Firewall FQDN rules, DNS proxy, inspection bypass, route"
    SEC->>VM: "Kernel WireGuard check, install Docker"
    SEC->>SAW: "POST agent with name and teams"
    SAW-->>SEC: "Agent id, no token"
    SEC->>SAW: "POST generate"
    SAW-->>SEC: "Token returned once"
    SEC->>KV: "az keyvault secret set, token piped, never displayed"
    SEC->>AZ: "Grant Secrets User on one secret to VM identity"
    VM->>KV: "az login identity, secret show into 0600 file"
    SEC->>VM: "Write compose file, docker compose up"
    VM->>SAW: "Download agent configuration over TCP 443"
    VM->>HUB: "WireGuard tunnel, UDP 443 then TCP fallback"
    SEC->>VM: "Grep log markers: up marker, run mode, failure lines"
    SEC->>SAW: "GET agent: online true, fallback, agent version"
```

## 2.5 Dev Team onboarding sequence

```mermaid
sequenceDiagram
    autonumber
    participant DEV as "Dev Team"
    participant SEC as "Security Team"
    participant AZ as "Azure NSG and Firewall"
    participant SAW as "SAW API"
    participant VM as "Farcaster VM"
    participant APP as "Dev Team target"

    DEV->>SEC: "Request: hostnames, CIDRs, ports, tier, approver, team slug"
    SEC->>SEC: "Map to existing agent, or decide on a new one"
    SEC->>AZ: "Open outbound rules and DNS for the target ranges"
    SEC->>SAW: "Add team to the agent restriction"
    SEC->>VM: "Reachability test from a throwaway container"
    VM->>APP: "HTTP status check, 401 or 403 is acceptable"
    SEC-->>DEV: "Agent id, name, allowed tier, label convention"
    DEV->>SAW: "Register target with reachability check skipped"
    DEV->>SAW: "Assign agent, apply team label, upload schema"
    DEV->>DEV: "Named approver says yes"
    DEV->>SAW: "Start first scan api_normal"
    SAW->>VM: "Scan job over the tunnel"
    VM->>APP: "Scan traffic"
    DEV->>SAW: "Download endpoints CSV, gate on 2xx rows"
    SEC->>SAW: "List agent targets, record in target register"
```

## 2.6 State transitions: agent and VM lifecycle

```mermaid
stateDiagram-v2
    [*] --> Planned
    Planned: Planned
    Planned --> VmProvisioned : "az vm create and keyvault create succeed"
    VmProvisioned: VM provisioned, no agent yet
    VmProvisioned --> HostReady : "Kernel check and Docker installed"
    HostReady: Host ready
    HostReady --> AgentRegistered : "Agent created in SAW, token generated"
    AgentRegistered: Agent registered, token only in Key Vault
    AgentRegistered --> TokenDelivered : "Managed identity writes 0600 env file"
    TokenDelivered: Token delivered to VM
    TokenDelivered --> Starting : "docker compose up"
    Starting: Container starting, wait 4 minutes
    Starting --> OnlineUdp : "up marker and online true and fallback false"
    Starting --> OnlineTcp : "online true and fallback true"
    Starting --> Failed : "failure line in logs or still disconnected"
    OnlineUdp: Online over UDP
    OnlineTcp: Online over TCP fallback
    Failed: Failed
    OnlineTcp --> OnlineUdp : "UDP 443 opened"
    Failed --> HostReady : "fix egress, CA or token, recreate container"
    OnlineUdp --> Assigned : "first team target assigned"
    OnlineTcp --> Assigned : "accepted with slower scans"
    Assigned: Assigned, serving a team
    Assigned --> Degraded : "online false or handshake stale"
    Degraded: Degraded
    Degraded --> OnlineUdp : "container recovers"
    Assigned --> Decommissioning : "decommission approved"
    Decommissioning: Decommissioning
    Decommissioning --> [*] : "targets re-linked, agent deleted, VM removed via IaC"
```

## 2.7 Decision flow: where does a team go?

```mermaid
flowchart TD
    REQ["Dev Team request"] --> Q1{"Existing agent in the<br/>same segment and tier?"}
    Q1 -->|"yes"| Q2{"Team needs isolation from<br/>other teams or large scan load?"}
    Q1 -->|"no"| NEW["Build new agent and VM<br/>S2 to S4"]
    Q2 -->|"no"| ADD["Add team to the existing<br/>agent restriction"]
    Q2 -->|"yes"| OPTB["Option B: dedicated agent,<br/>VM and subnet"]
    ADD --> RULES["Open outbound rules and DNS"]
    NEW --> RULES
    OPTB --> RULES
    RULES --> TEST["Reachability test<br/>from throwaway container"]
    TEST --> GO["Dev Team registers target<br/>and runs first approved scan"]
```

---

# 3. Step by Step Comprehensive Implementation User Guide (3 Execution Channels)

The five steps are S1 validate the tenant and key, S2 create the agent and store the token, S3 provision the VM and start the container, S4 verify online, S5 onboard a Dev Team. Every step has the same layout: an **Objective & Governance Model** section (objectives, RBAC for the step, prerequisites), **Detailed System & Sequence Visuals**, then **Option 1** (AI agent prompts via the SAW MCP), **Option 2** (REST via cURL) and **Option 3** (SAW web UI with Claude in Chrome, screenshots, verification checkpoints and fallback). S3 is VM-local: its commands appear once and apply to all channels.

## 3.0 Setup, conventions and safety rules for all channels

**Variables used across this section.**

| Placeholder | Meaning |
|---|---|
| `<SAW_BASE_URL>` | REST base for your tenant region, for example `https://api.<REGION>.probely.com`. Use the host in your SAW API documentation. |
| `<SAW_API_KEY>` | SAW API key (a JWT). **Not** the agent token. Workstation or CI only. |
| `<AGENT_NAME>`, `<AGENT_ID>` | Agent name and ID |
| `<TEAM_ID>`, `<TEAM_NAME>`, `<TEAM_SLUG>` | Owning team identifiers |
| `<TARGET_NAME>`, `<TARGET_ID>`, `<INTERNAL_URL>` | Target name, top-level ID (not `site.id`), private URL |
| `<SCAN_ID>`, `<SCHEMA_FILE_PATH>` | Scan ID and the Postman or OpenAPI file |
| `<RESOURCE_GROUP>`, `<REGION>`, `<VNET>`, `<SUBNET>`, `<VM_NAME>` | Azure placement |
| `<ADMIN_USER>`, `<SSH_PUBLIC_KEY_PATH>`, `<ADMIN_GROUP_OBJECT_ID>`, `<SUBSCRIPTION_ID>` | Admin identity |
| `<KEY_VAULT_NAME>`, `<SECRET_NAME>` | Key Vault and secret that hold the agent token |
| `<PINNED_TAG>`, `<PINNED_DIGEST>` | Reviewed image tag and its digest |
| `<CORP_CA_PEM_PATH>`, `<COMBINED_CA_BUNDLE_PATH>` | TLS-inspection root, and a bundle of public roots plus that root |
| `<INTERNAL_DNS_IP>`, `<TARGET_CIDR>`, `<HUB_HOSTNAME>` | Resolver, target range, regional hub |
| `<EXPECTED_ORG>` | The organization name you expect to see in the SAW UI |

**REST shell setup (once per shell).** The key is read once with `read -rs`, written to a `0600` header file, and never appears in the process list or shell history. The examples below show the explicit `-H "Authorization: JWT <SAW_API_KEY>"` form for clarity. In practice replace that header with `-H "@$HOME/.saw-auth-header"` (curl 7.55 or later).

```bash
umask 077
read -rs -p 'SAW API key: ' SAW_KEY_IN; echo
printf 'Authorization: JWT %s\n' "$SAW_KEY_IN" > "$HOME/.saw-auth-header"
unset SAW_KEY_IN

# When finished with REST calls:
shred -u "$HOME/.saw-auth-header"       # best effort on SSDs. Revoking the key is the real protection.
```

**Safety rules for every channel.**

- Start read-only. Report before changing.
- Stop before any Save, Start Scan, Generate, Regenerate, Delete, Unlink or Verify action and wait for a written "yes".
- Never read, copy, screenshot or repeat a token, password, API key or `Authorization` value.
- Paste only marker lines from logs into chat or tickets, never raw output.
- If a token appears anywhere it should not, rotate it (Section 4.7).

**Which channel for which action.**

| # | SAW-side action | Option 1: MCP | Option 2: REST | Option 3: Web UI |
|---|---|---|---|---|
| 1 | Validate tenant and key | `probely_get_user`, `probely_list_teams`, `probely_list_scanning_agents`, `probely_list_targets` | `GET /scanning-agents/`, `GET /targets/` | Settings menu check |
| 2 | List agents (duplicate check) | `probely_list_scanning_agents` | `GET /scanning-agents/` | Scanning Agents list |
| 3 | Create agent with `teams` | **No MCP tool exists** | `POST /scanning-agents/` (**Documented**, not yet run, P13) | Add agent dialog (**Observed in SAW UI**) |
| 4 | Generate token | **No MCP tool exists** | `POST /scanning-agents/{id}/generate/` (**Documented**, not yet run, P13) | Human clicks Generate |
| 5 | Verify online | `probely_get_scanning_agent` | `GET /scanning-agents/{id}/` | Agent detail page |
| 6 | Restrict or extend teams | **No MCP tool exists** | `PATCH /scanning-agents/{id}/` (`teams` update **To validate in pilot**, T-RBAC-1) | Edit agent (control **To validate in pilot**) |
| 7 | Register target | `probely_create_web_target`, `probely_create_api_target_from_openapi`, `probely_create_api_target_from_postman` | `POST /targets/` | Targets, Add |
| 8 | Upload schema | Not reliable (schema not stored) | `POST /targets/{id}/upload_api_schema_file/` | Target settings, Scanner tab, API Scanning Settings |
| 9 | Assign agent to target | `probely_update_target` | `PATCH /targets/{id}/` | Target settings, or bulk action Assign scanning agent |
| 10 | List targets of an agent | No documented MCP tool: `<MCP_TOOL_NAME>` | `GET /scanning-agents/{id}/targets/` | Targets filter Scanning agent, agent detail page |
| 11 | Start and monitor scan | `probely_start_scan`, `probely_get_scan`, `probely_stop_scan`, `probely_cancel_scan` | `POST /targets/{id}/scan_now/`, `GET .../scans/{scan_id}/` | Scan button |
| 12 | Coverage CSV | **No MCP tool exists** | `GET /targets/{id}/scans/{scan_id}/endpoints/` | Scan page endpoints view |
| 13 | Audit log | No documented MCP tool | No API known: `<SAW_BASE_URL>/<AUDIT_LOG_ENDPOINT>` | Settings, Audit Log, CSV export |

**Gaps in MCP 1.3.0 (all Source-reviewed).** Creating an API target from a Postman collection does not store the collection, and a later scan is refused. When a scan start is refused the MCP can crash with `'str' object has no attribute 'update'`, which hides the real error: check the schema first and use REST to see the real error. `probely_get_target_settings` returns 404: read `site.api_scan_settings` from `probely_get_target`. No tool exists for domain verification, endpoint coverage, agent creation, token generation or agent deletion. Re-check these against newer MCP versions.

**MCP template skeleton.** Every Option 1 template follows this layout. Fill the parameters, then paste.

```text
ROLE: You are operating the SAW MCP for the Central Security Team. Use only the SAW MCP.
MODE: <READ_ONLY | PROPOSE_THEN_WAIT_FOR_YES>
PARAMETERS: <list the filled placeholders>
STEPS: <numbered tool calls>
OUTPUT: <the fields to report, and what to leave out>
ON ERROR: <rule per error class>
NEVER: print or request any token or API key. Never start a scan. Never call a delete tool.
```

**Common ON ERROR handling for all templates.**

| Error you see | Instruction to give the agent |
|---|---|
| Tool not found or not exposed | Stop. State that no MCP tool exists for this step and name the REST or UI path. Do not guess another tool. |
| Empty counts everywhere | Report "possible wrong tenant or key". Do not create anything. |
| 401 | Report "API key rejected". Do not retry in a loop. Ask the human to check the key. |
| 403 | Report "permission denied". Do not retry. Report the object and the action. |
| 404 | Report the ID that was not found. Do not create a replacement. |
| 5xx or timeout | Retry the same read call once. Never retry a write call before re-reading state. |
| `'str' object has no attribute 'update'` on scan start | Report that the real error is hidden. Ask the human to repeat the call through REST. Do not retry. |
| A token or key appears in any output | Stop. Do not repeat it. Tell the human to rotate it. |

**Common REST status handling.** Only the endpoints, the field names `name` and `teams`, the token response shape `{"token": "<TOKEN>"}`, and `DELETE` returning 204 are in the sources. Every other status code below is **To validate in pilot**.

| Status | Meaning | Default action |
|---|---|---|
| 200 | Read or update succeeded | Continue |
| 201 | Created (expected for `POST` that creates) | Record the new ID |
| 204 | Deleted (documented for `DELETE`) | Not used during onboarding |
| 400 | Invalid body or parameter | Read the error body (it holds no token), fix, resend once |
| 401 | Missing or invalid key | Check the key. Do not loop. |
| 403 | Key valid, permission missing | Check the user's role (Section 1.4) and the tenant |
| 404 | Unknown ID | Check the ID |
| 429 | Rate limited (not in the sources) | Back off. Rate limit: `<SAW_RATE_LIMIT>`, confirm in your tenant. |
| 5xx, timeout | Transient or unknown result | Retry `GET` with backoff, at most 3 attempts. For writes, read state first. |

**Retry policy.**

| Call | Safe to retry blindly | Rule |
|---|---|---|
| Any `GET` | Yes | Backoff, at most 3 attempts |
| `PATCH` agent or target | After a re-read | Re-read, compare, resend |
| `POST` agent, target, `generate`, `scan_now` | **No** | List or read state first |
| `DELETE` agent | Not part of onboarding | Decommission only (Section 4.7) |

**Claude in Chrome session and safety model (Option 3 in every step).**

- **Read-only first.** Every workflow starts with a prompt that reports where it is and changes nothing.
- **Stop points.** Claude stops before any button with the visible text Generate, Save, Scan, Start, Add anyway (a human decision), Delete agent, Delete target, Unlink, Verify.
- **Human-only actions.** The human signs in, passes MFA, clicks Generate, copies the token, and picks local files in the file picker.
- **Never read secrets.** Claude never reads, copies, screenshots or repeats a token, password, key or `Authorization` value. If a pop-up shows one, the human closes it. No screenshot while a token pop-up is open.
- **Wrong tenant.** If the page is not the expected organization, stop and tell the human.
- **Selectors.** Use the visible text and the URL path `/scanning-agents/` observed in the tenant (list below). Do not use class names. Where a control was not observed, the text uses `[UI ...]` and a note. **Observed in SAW UI** selectors: left nav Dashboard, Discovery, Targets, Findings, Scans; bottom Settings menu: Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log, Labels; Scanning agents page: button **Add agent**, filters **Status** and **Team**, columns Status, Name, Last seen, Scope, Targets; dialog **Add Scanning Agent** with **Name**, checkbox **Restrict scanning agent's scope to selected teams**, **Select**, **Cancel**, **Generate**; agent detail buttons **Delete agent** and **Edit agent**; Targets page button **Add**, filters Risk, Type, Tech, Verified, Scanning agent, Team, Label, Scan status, bulk actions **Delete target**, **Assign scanning agent**, **Change access scope**, per-row gear and **Scan** button; Audit log fields Users, Start date, End date (UTC) and button **Export**; Roles tabs Custom and Built-In, button **Add role**; Teams page button **Add team**; **ADD TARGET** panel with Name, URL, a **Web app / API** choice, **API Type** (OpenAPI, Postman Collection, GraphQL, Bruno Collection), Postman source **URL** or **File** (**Import Postman Collection file**), Labels, Access Scope, **Scanning Agent** (pencil, default NO AGENT) and the buttons **Cancel**, **Add** and **Add & Configure**; target settings tabs Authentication, Encryption, Scanner, Profile, Reports, Technologies and Integrations, the buttons **Scan activity**, **Configuration console** and **Scan** (with a dropdown), and on the Scanner tab the sections **API Scanning Settings** and **SCANNING AGENT** (Agent name, **Unlink**, **Save**); scan panel tabs **Overview**, **Coverage** and **Findings**.
- **Session state.** Use a dedicated Chrome profile for SAW. Sign in as a named human, not a shared account. A session timeout mid-workflow means: stop, let the human sign in again, then restart that workflow from its first read-only check. Do not keep a SAW tab open next to a tab that shows a token.
- **Screenshots.** Take them with the computer tool, action screenshot, with `save_to_disk` true, on read-only pages only. Redact before storing. **To validate in pilot**

**General fallback for Option 3.**

| Situation | Fallback |
|---|---|
| Claude cannot find a control by its visible text | Ask it to describe the page. Do the step manually, or use REST. |
| UI changed after a SAW release | Stop. Switch the step to REST. Record the change. |
| Page shows a pop-up with a token | Human closes it. Claude takes no screenshot. |
| Session expired | Human signs in. Restart that workflow from the read-only check. |
| Claude clicked a gated button | Stop. For Generate: rotate the token. For Scan: stop the scan (`probely_stop_scan`, REST, or UI) and tell the target owner. |

### How these screenshots were captured and how to refresh them

The images in `images/` were captured live with Claude in Chrome from generic SAW screens and are already redacted. **Any refreshed capture must be redacted again** (tenant and organization names, agent names, IDs, user names, e-mail addresses, target names and URLs) before it is stored or shared. To refresh one, use this read-only prompt (**To validate in pilot**):

> Open Snyk API & Web in Chrome. Navigate to `<SCREEN>` using only the visible menu path I give you (for example Settings, then Scanning Agents). Read-only: do not click Add, Save, Generate, Scan, Start, Delete or Unlink, and do not open any pop-up that shows a token. Take one screenshot with the computer tool (action screenshot, save_to_disk true) and tell me the saved file path so that I can redact the tenant name, agent names, IDs, user names and e-mail addresses before I store the image.

Each Option 3 below embeds the image for its screen, with a numbered click path, what to verify and a fallback. A screen with no image is a single `> Screenshot not yet captured: <screen>` line.

---

## S1. Objective & Governance Model: validate the tenant and the API key

**Objectives.** Confirm the right SAW tenant and region. Confirm that the key can read agents, targets and teams. Learn the existing agents and targets before you create anything. **Done when:** tenant and region are known and the counts are plausible.

**RBAC for this step.**

| Who | Needs | Evidence |
|---|---|---|
| Security operator | Any role that can read agents and targets. SecOps or a custom role for the later steps. | **Observed in SAW UI** (roles) |
| Dev Team | Not involved | n/a |

A read call cannot prove write permission: the first create call in S2 shows it.

**Prerequisites.** A SAW user with the SecOps role (or a custom equivalent), a SAW API key in a secret manager, the expected tenant name `<EXPECTED_ORG>`.

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    participant SEC as "Security operator"
    participant CH as "Channel: MCP, cURL or web UI"
    participant SAW as "SAW Control Plane"
    SEC->>CH: "Read-only prompt, call or page visit"
    CH->>SAW: "GET user, teams, agents, targets"
    SAW-->>CH: "Names and counts"
    CH-->>SEC: "Report: tenant, team names, counts only"
    SEC->>SEC: "Counts plausible? If all zero, stop"
```

### Option 1: AI Agent Prompts (SAW MCP)

```text
MODE: READ_ONLY
STEPS: 1. probely_get_user  2. probely_list_teams  3. probely_list_scanning_agents  4. probely_list_targets
OUTPUT: team names, and only the COUNTS of agents and targets
ON ERROR: if every count is 0, say "this may be the wrong tenant or key". See the common table.
NEVER: create, update or delete anything.
```

Ready-to-use form:

> Using only the SAW MCP, read-only: call `probely_get_user` and `probely_list_teams`, then `probely_list_scanning_agents` and `probely_list_targets`. Report the team names and only the counts of agents and targets. If every count is 0, say that this may be the wrong tenant or key. Do not create, update or delete anything. On any error, apply the rules: 401 means report "API key rejected" and stop, 403 means report the permission denied and stop, 5xx means retry the same read once.

| Expected tool output (shape, **To validate in pilot**) | Meaning | Next action |
|---|---|---|
| A user record, a list of teams each with `id` and `name`, and paginated lists with non-zero counts | Right tenant, key works | Continue to S2 |
| Teams listed, agents 0, targets 0 | New tenant, or wrong key scope | Confirm with the tenant administrator before S2 |
| Everything 0 and no teams | Likely wrong tenant or key | Stop |
| 401 | Key rejected | Check the key. Do not loop. |

### Option 2: REST API Calls (cURL)

Request.

```bash
# Call 1: status code only. GET is read-only and safe to repeat.
#   -sS                                    silent (no progress bar) but still print errors
#   -o /dev/null                           discard the body
#   -w 'HTTP %{http_code}\n'               print only the HTTP status. Check: 200.
#   -H "Authorization: JWT <SAW_API_KEY>"  the SAW API key (JWT scheme). NOT the agent token. 401 = missing, expired or revoked.
#   -H "Accept: application/json"          ask for JSON (optional)
#   "<SAW_BASE_URL>/scanning-agents/"      region base plus route. Keep the trailing slash.
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/"

# Call 2: count the agents. | jq '{agents: .count}' keeps only the count. Check: plausible for this tenant, not 0 everywhere.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" | jq '{agents: .count}'
# Call 3: count the targets. Same headers, route /targets/. Check: not 0 if the tenant already has targets.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/targets/" | jq '{targets: .count}'
```

| Parameter | Where | Meaning |
|---|---|---|
| `Authorization: JWT <SAW_API_KEY>` | header | The key |
| `Accept: application/json` | header | Optional |

Sample response (illustrative):

```json
{ "agents": 3 }
{ "targets": 12 }
```

| Status | Meaning | Action |
|---|---|---|
| 200 | Key valid for the tenant | Continue |
| 401 | Missing or invalid key | Check the key. Do not loop. |
| 403 | Key valid, permission missing (**Source-reviewed** for writes on a wrong tenant) | Check the tenant and the user's role (SecOps) |
| Counts 0 and 0 | Likely wrong tenant or key | Stop |
| 404 | Wrong route or base URL | Check `<SAW_BASE_URL>` and the trailing slash |
| 429 | Rate limited (`<SAW_RATE_LIMIT>`) | Back off (2 s, 4 s, 8 s), at most 3 attempts |
| 5xx, timeout | Transient | Retry the same GET up to 3 times with backoff |

**Idempotency and retry.** All three calls are `GET`: safe to repeat. Rate limit: `<SAW_RATE_LIMIT>`.

### Option 3: SAW Web UI (Claude in Chrome)

1. Open the SAW web UI and sign in as a named person. Pass MFA yourself.
2. Compare the organization name with `<EXPECTED_ORG>`.
3. Open the **Settings** menu at the bottom of the left navigation. Confirm **Scanning Agents**, **Teams**, **Roles** and **Audit Log** are listed (**Observed in SAW UI**).
4. Open **Scanning Agents** (URL path `/scanning-agents/`) and note the number of rows ("Showing: 1-1 of 1" style text).

Click path: **Settings** (bottom of the left navigation).

![Settings menu expanded in SAW: Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log and Labels.](./images/23-settings-menu.jpg)

*Figure 3. Settings menu (generic screen, already redacted). Observed in SAW UI.*

> Screenshot not yet captured: Settings > API Keys page (where the key for Option 2 is created).

Prompt (read-only):

> Open Snyk API & Web in Chrome. Tell me which organization and tenant I am signed into, and whether "Scanning Agents" appears in the Settings menu. This is read-only: do not click Add, Save, Generate or Delete, and do not change any setting. Take one screenshot of the open Settings menu with the computer tool (action screenshot, save_to_disk true) and tell me the saved file path, so that I can redact the tenant name before storing it.

| Checkpoint | Verify | If it fails |
|---|---|---|
| Sign-in | Page shows the dashboard, not a login or MFA page | Stop. The human signs in. |
| Tenant | Organization name equals `<EXPECTED_ORG>` | Stop and report |
| Menu | The text "Scanning Agents" is present under Settings | The role lacks Scanning Agent Management. Ask the tenant administrator for SecOps or a custom role. |
| Fallback | Claude cannot find the Settings menu | Use REST (Option 2) for the same read |

---

## S2. Objective & Governance Model: create the agent, restricted to the owning teams, and store the token

**Objectives.** Create one agent per network segment x environment tier. Restrict it to the teams that own targets there. Generate the token once and store it only in Key Vault. **Done when:** `<AGENT_ID>` is recorded in the agent register and the secret `<SECRET_NAME>` exists in `<KEY_VAULT_NAME>`.

**RBAC for this step.**

| Who | Needs | Evidence |
|---|---|---|
| Security operator | SAW: Scanning Agent Management (in SecOps). Azure: `Key Vault Secrets Officer` on the vault. | **Observed in SAW UI** / **To validate in pilot** |
| Dev Team | Nothing. The Developer role has no Scanning Agent Management and never sees the token. | **Observed in SAW UI** |

Whether SAW lets the API key create agents is test P13. If REST returns 403, use the UI.

**Prerequisites.** S1 done. The Key Vault exists (S3 Step B). The owning team IDs are known. No agent of the same name or segment and tier exists (duplicate check below). A secure terminal on a workstation signed in to `az`.

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant SEC as "Security operator"
    participant SAW as "SAW Control Plane"
    participant KV as "Key Vault"
    SEC->>SAW: "List agents, duplicate check"
    SAW-->>SEC: "No agent with this name"
    SEC->>SAW: "Create agent: name and teams"
    SAW-->>SEC: "Agent id, no token field"
    SEC->>SAW: "Generate token, exactly once"
    SAW-->>SEC: "Token returned once"
    SEC->>KV: "Secret set through a pipe or secure prompt"
    SEC->>SEC: "Record agent id and teams in the register"
```

### Option 1: AI Agent Prompts (SAW MCP)

The reviewed MCP server can only **list and get** scanning agents. It has **no tool to create an agent, set its `teams`, generate a token, update an agent or delete an agent** (**Source-reviewed**). A prompt that asks for these must stop and hand over to REST or the web UI. In planning notes write `<MCP_TOOL_NAME>` for any tool you expect a later MCP version to add, and confirm it first.

Duplicate-check template:

```text
MODE: READ_ONLY
PARAMETERS: <AGENT_NAME>, <SEGMENT>, <ENV_TIER>
STEPS: probely_list_scanning_agents
OUTPUT: id, name, online, agent version. State whether <AGENT_NAME> or any agent for this segment and tier exists.
ON ERROR: common table. If the tool for creating an agent is requested, say that none exists.
NEVER: create, update or delete anything.
```

Ready-to-use form:

> List all SAW scanning agents with `probely_list_scanning_agents`. Show only id, name, online and agent version. Tell me whether an agent named `<AGENT_NAME>` or one for this network segment and tier already exists. Read-only: do not create, update or delete anything. If I later ask you to create the agent or to generate a token, say that the SAW MCP has no such tool and point me to the REST or web UI steps.

| Expected tool output | Meaning | Next action |
|---|---|---|
| List without a matching name | No duplicate | Create the agent with Option 2 or 3 |
| A row with the same name or the same segment and tier | Duplicate or reuse candidate | Decide first whether to reuse it. Do not create a second. |
| Tool-not-found for create or generate | Expected | Use Option 2 or 3 |

### Option 2: REST API Calls (cURL)

**Step 1. List agents (duplicate check).**

```bash
# GET /scanning-agents/ : read-only list. Check: no row has <AGENT_NAME> or the same segment and tier.
#   -sS, -H "Authorization: JWT <SAW_API_KEY>", -H "Accept: application/json"   as in S1
#   | jq '.results[] | {id, name, online}'   one small object per agent: never print more fields than you need
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" | jq '.results[] | {id, name, online}'
```

Sample (illustrative):

```json
{ "id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true }
```

Do not continue if an agent with your name or for your segment and tier exists.

| Status | Action |
|---|---|
| 200 | Read the rows. Stop if a duplicate exists. |
| 401, 403 | Key invalid or no permission. Check key and role (SecOps). |
| 404 | Check `<SAW_BASE_URL>` and the trailing slash |
| 429, 5xx | Back off, retry the same `GET`, at most 3 attempts |

**Idempotency and retry.** `GET`: safe to repeat. Run it again before every create.

**Step 2. Create the agent, restricted to teams.**

```bash
# POST /scanning-agents/ : creates one agent. NOT idempotent: a resend can create a duplicate.
#   -X POST                              create
#   -H "Authorization: JWT <SAW_API_KEY>"  SAW API key. Needs Scanning Agent Management (SecOps).
#   -H "Content-Type: application/json"  the body below is JSON
#   -H "Accept: application/json"        JSON response
#   -w '\nHTTP %{http_code}\n'           print the status code after the body. Check: 201 expected.
#   -d '{...}'  payload fields:
#       "name"   agent name fc-<ENV_TIER>-<SEGMENT>-<NN> (Documented)
#       "teams"  teams allowed to use the agent. Exact value shape (IDs or objects): confirm in the API reference.
#   Check: the response has an id and your teams, and NO token field (the token comes from Step 3).
curl -sS -X POST "<SAW_BASE_URL>/scanning-agents/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -w '\nHTTP %{http_code}\n' \
  -d '{"name":"<AGENT_NAME>","teams":["<TEAM_ID>"]}'
```

| Parameter | Type | Meaning | Evidence |
|---|---|---|---|
| `name` | string | Agent name, `fc-<ENV_TIER>-<SEGMENT>-<NN>` | **Documented** |
| `teams` | list | Teams allowed to use the agent. The exact value shape (IDs or objects) is in the API reference: confirm it. | **Documented** field; shape **To validate in pilot** |

Sample response (illustrative, shape to confirm). The response schema has **no token field**:

```json
{ "id": "<AGENT_ID>", "name": "<AGENT_NAME>", "teams": ["<TEAM_ID>"], "online": false }
```

| Status | Meaning | Action |
|---|---|---|
| 201 expected (**To validate in pilot**) | Created | Record `<AGENT_ID>` |
| 400 | Invalid body, for example the wrong `teams` shape | Read the error body. Fix and resend once. |
| 401, 403 | Key invalid, or no permission to create agents (P13) | Use the web UI path (Option 3) |
| 404 | Wrong base URL | Check `<SAW_BASE_URL>` |
| 429 | Rate limited | Back off, then **list first**, then resend |
| 5xx, timeout | Unknown whether the agent was created | **Do not resend.** Run Step 1 first. Resend only if no agent with that name exists. |

**Idempotency and retry.** `POST` is not idempotent. A resend can create a duplicate agent. After any timeout or 5xx, list before you retry.

**Step 3. Generate the token and store it in Key Vault.**

```bash
# Run on a workstation signed in to az with Key Vault Secrets Officer on the vault. The token is never in a variable or on screen.
set -o pipefail            # if any stage of the pipe fails, the whole command fails
# POST /scanning-agents/<AGENT_ID>/generate/ : creates the token. Shown ONCE. Documented response shape: {"token": "<TOKEN>"}
#   -sS, -X POST, -H ...   as before (no body needed, so no Content-Type)
# | jq -er '.token | select(. != null)'   -e: fail if there is no token. -r: raw string. Prints nothing else.
# | tr -d '\n'                              no trailing newline in the secret
# | az keyvault secret set ...              --vault-name / --name: where the secret lives
#                                           --file /dev/stdin: read the value from the pipe, never from an argument
#                                           --encoding utf-8, >/dev/null: print nothing
# && echo ...                               success marker. Check: "token stored in Key Vault" is the only output.
curl -sS -X POST "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/generate/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  | jq -er '.token | select(. != null)' \
  | tr -d '\n' \
  | az keyvault secret set --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> \
      --file /dev/stdin --encoding utf-8 >/dev/null \
  && echo "token stored in Key Vault"
```

The token goes from `curl` to `jq` to `az`. It is never in a variable, an argument or the terminal. Run it on a workstation signed in to `az` with `Key Vault Secrets Officer` on the vault.

| Item | Detail |
|---|---|
| Documented response shape | `{"token": "<TOKEN>"}` (never print it) |
| Success marker | `token stored in Key Vault`. Nothing else is printed. |
| Failure | The `echo` does not run. Repeat the `curl` without the pipe only on a trusted terminal and only to read the error body. Never repeat it if the body could contain a token. |
| `az keyvault secret set --file /dev/stdin` refuses the pipe | **To validate in pilot**. Run the generate call on the VM and pipe into the root-only file instead. |
| Status | 200 or 201 expected (**To validate in pilot**): check the success marker. 400: request refused, read the error on a trusted terminal without the pipe. 401 or 403: no permission (P13), use the web UI. 404: `<AGENT_ID>` unknown. 429, 5xx, timeout: unknown whether a token was issued, do not call again on a live agent. |

**Idempotency and retry.** Calling `generate` twice on a live agent has an **undocumented** effect on the first token (P11). Call it once per agent. If it fails after a possible success, do not call it again on a live agent: treat the agent as unknown, create a new one, and delete the old agent last.

### Option 3: SAW Web UI (Claude in Chrome)

**Observed in SAW UI.** Settings, **Scanning Agents** (`/scanning-agents/`). Button **Add agent**. Dialog **Add Scanning Agent**: text "To add a Scanning Agent, name it and generate it here.", **Name** (required), checkbox **Restrict scanning agent's scope to selected teams** with a help icon, a team **Select** control, **Cancel** and **Generate** (disabled until a name is entered).

![Scanning agents page with the Add Scanning Agent dialog open: a required Name field, the checkbox "Restrict scanning agent's scope to selected teams", a team Select drop-down, and the Cancel and Generate buttons.](./images/01-add-scanning-agent-dialog.jpg)

*Figure 4. Add Scanning Agent dialog (generic screen, already redacted). Observed in SAW UI.*

![Scanning Agents list: columns Status, Name, Last seen, Scope and Targets, the Add agent button, and the Status and Team filters.](./images/09-scanning-agents-list.jpg)

*Figure 5. Settings > Scanning Agents list (generic screen, already redacted). Observed in SAW UI. Click path: Settings > Scanning Agents > Add agent.*

Manual steps:

1. Open **Settings**, then **Scanning Agents**. Check that no row already has `<AGENT_NAME>` (use the search field and the Status and Team filters).
2. Click **Add agent**.
3. Enter `<AGENT_NAME>` in **Name**.
4. Tick **Restrict scanning agent's scope to selected teams**. In the **Select** control pick the owning teams.
5. **Human checkpoint (you, not Claude).** Open a secure prompt on a workstation signed in to `az`:

```bash
read -rs -p 'Agent token: ' TOK_IN; echo
printf '%s' "$TOK_IN" | az keyvault secret set --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> \
  --file /dev/stdin --encoding utf-8 >/dev/null
unset TOK_IN
```

6. Click **Generate** yourself. Copy the token. Paste it at the prompt. Press Enter. Close the pop-up. The token is not shown again. **Documented**
7. The new row shows a disconnected status until the VM starts (S3). Open its detail page and note Agent ID.

Prompt 1, before Generate:

> In Snyk API & Web, open Settings, then Scanning Agents, and first tell me whether an agent named `<AGENT_NAME>` already exists. If it does not, click "Add agent" and enter the name `<AGENT_NAME>` in the Name field. Tick "Restrict scanning agent's scope to selected teams" and show me the team options in the Select control. Leave the choice to me. **Stop before Generate. Do not click Generate.** Do not read, copy, screenshot or repeat any token at any time. After you stop, tell me you are waiting.

Prompt 2, after the human closed the pop-up:

> I stored the token myself and closed the pop-up. From the Scanning agents list only, tell me the agent's name, ID and status. Do not open any pop-up that shows a token, and do not take a screenshot before the pop-up is closed.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Duplicate check | The Scanning agents list has no row with `<AGENT_NAME>` | If one exists, stop and report the row's status. Do not create a second. |
| Dialog | The **Add Scanning Agent** dialog is open with the **Name** field | If it does not open, take a screenshot of the list page only (no token is possible there) and report. Fall back to REST (Option 2). |
| Name | The field value equals `<AGENT_NAME>` and **Generate** is enabled | Correct it once, then stop |
| Team restriction | The checkbox is ticked and the selected teams equal the approved list | If no team control appears, report it. Use REST `PATCH` later (S5.1). |
| Stop | The **Generate** button is visible and unclicked | If Claude clicked it, stop. Treat the token as exposed to the session. Rotate. |
| Row present | A row with `<AGENT_NAME>` exists | If missing, report. Do not click **Add agent** again before the human checks. |
| Status | Disconnected until the VM starts | Normal at this point |
| Secret stored | The human runs `az keyvault secret show --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> --query id -o tsv` (prints the secret's ID, not its value) | Repeat the human step. Delete the half-created agent last, per Section 4.7. |

---

## S3. Objective & Governance Model: provision the VM and start the agent container (VM-local)

**Objectives.** Build one Azure Linux VM from the golden configuration, give its managed identity read access to exactly one Key Vault secret, and start one agent container in kernel mode. **Done when:** the container is up, `Determined run mode: kernel` is in the log, and no failure line appears.

**RBAC for this step.**

| Who | Needs |
|---|---|
| Cloud engineer | Contributor on the resource group, plus a role-assignment right |
| Network engineer | Azure Firewall policy contributor |
| Security operator | `Key Vault Secrets Officer` on the vault |
| VM administrator | `Virtual Machine Administrator Login` |
| VM managed identity | `Key Vault Secrets User` on one secret |
| Dev Team | Nothing. No VM login, no `docker` group membership. |

**Prerequisites.** Prerequisites 1 to 4, 7 and 8 from Section 1.5. For Step E: S2 done, so the secret exists. Admin workstation with Azure CLI and `jq`. **To validate in pilot**

**Order across channels.** Steps A to D run before S2 (they need no agent). Step E needs the token from S2. Then verify online in S4.

### Detailed System & Sequence Visuals

```mermaid
flowchart TD
    A["Step A: az vm create<br/>private, Trusted Launch, managed identity"] --> B["Step B: Entra login, Key Vault"]
    B --> C["Step C: Egress FQDN rules, DNS proxy, inspection bypass"]
    C --> D["Step D: Kernel WireGuard check, Docker, directories"]
    D --> S2X["S2 delivers the token to Key Vault"]
    S2X --> E["Step E: Secrets User on one secret, token file 0600"]
    E --> F["Compose file, pull, up -d"]
    F --> G{"Marker lines OK after 4 minutes?"}
    G -->|"yes"| H["S4: verify online in SAW"]
    G -->|"no"| I["Troubleshooting table, recreate container"]
    I --> G
```

The network and boundary view is in Section 2.2, and the lifecycle in Section 2.6.

### VM-local implementation (identical for all three channels; commands appear once)

Run Azure CLI commands on an admin workstation. Run VM commands on the VM. Confirm flags with `az vm create -h` first. **To validate in pilot**

#### S3.1 Provision the VM and Key Vault (Step A and B)

```bash
az vm image list --publisher Canonical --offer ubuntu-24_04-lts --sku server --all -o table
az vm list-skus --location <REGION> --size Standard_D2s_v5 -o table

az vm create \
  --resource-group <RESOURCE_GROUP> --name <VM_NAME> --location <REGION> \
  --image Canonical:ubuntu-24_04-lts:server:latest \
  --size Standard_D2s_v5 \
  --vnet-name <VNET> --subnet <SUBNET> \
  --public-ip-address "" --nsg "" \
  --assign-identity \
  --admin-username <ADMIN_USER> --authentication-type ssh --ssh-key-values <SSH_PUBLIC_KEY_PATH> \
  --security-type TrustedLaunch --enable-secure-boot true --enable-vtpm true \
  --storage-sku StandardSSD_LRS --os-disk-size-gb 30 \
  --encryption-at-host true      # needs the EncryptionAtHost feature. Drop if policy forbids it.

az vm extension set --publisher Microsoft.Azure.ActiveDirectory --name AADSSHLoginForLinux \
  --resource-group <RESOURCE_GROUP> --vm-name <VM_NAME>
az role assignment create --role "Virtual Machine Administrator Login" \
  --assignee <ADMIN_GROUP_OBJECT_ID> \
  --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>"
# Connect through Azure Bastion, or a private route:   az ssh vm -n <VM_NAME> -g <RESOURCE_GROUP>

az keyvault create --name <KEY_VAULT_NAME> --resource-group <RESOURCE_GROUP> --location <REGION> \
  --enable-rbac-authorization true --enable-purge-protection true
```

Rules:

- Keep Secure Boot on. Never install out-of-tree WireGuard modules (DKMS): Secure Boot would block them. **Documented** (Microsoft)
- No public IP. Attach an NSG to the agent subnet with an explicit inbound deny from any source (for example priority 4000), because the default rules allow VNet-internal inbound traffic. Allow SSH only from the Bastion subnet or an admin range. **Documented** (Microsoft)
- No auto-shutdown on production agents: a scheduled scan cannot run while the VM is off.
- B-series v2 sizes lose CPU when credits run out during long scans. Use one only after measuring (P20).
- Never pass the token through `--custom-data`, extension settings or `az vm run-command` text. Azure stores those with the VM resource or in command history.
- Reach Key Vault with a Private Endpoint, or allow `<KEY_VAULT_NAME>.vault.azure.net` on TCP 443.
- Tags: `service=saw-farcaster`, `owner=<SECURITY_TEAM_ID>`, `env=<ENV_TIER>`, `segment=<SEGMENT>`, `cost-center=<COST_CENTER>` (Azure Policy if tags are enforced).
- IaC placeholders: `<IAC_TOOL>`, `<IAC_REPO>`, `<IAC_MODULE_PATH>`, with inputs `<SEGMENT>`, `<ENV_TIER>`, `<REGION>`, `<SUBNET_ID>`, `<KEY_VAULT_NAME>`, `<SECRET_NAME>`, `<PINNED_TAG>`. The module never takes the token as an input. Create the agent outside the IaC run. No module code is given here because none has been run.

**Done when:** the VM runs with no public IP, you can sign in through Bastion or a private path, and the Key Vault exists.

#### S3.2 Open egress (Step C, network team, outbound only)

| Purpose | Destination hostname | Protocol and port |
|---|---|---|
| Agent configuration | `api.eu.probely.com`, `api.us.probely.com`, `api.au.probely.com` (or only your region, with `FARCASTER_API_URL` set) | TCP 443 |
| Tunnel, preferred | EU `hub.farcaster.probely.com`, US `hub.farcaster.us.probely.com`, AU `hub.farcaster.au.probely.com` | **UDP 443** |
| Tunnel, fallback | The same hub hostname | TCP 443 |
| Internal name resolution | Your internal resolvers | TCP and UDP 53 |
| Image pull | `auth.docker.io`, `registry.docker.io`, `registry-1.docker.io`, plus download hosts (or an internal mirror) | TCP 443 |
| Packages | `download.docker.com`, your OS mirrors, `packages.microsoft.com` | TCP 443 |
| Key Vault and Entra login | `<KEY_VAULT_NAME>.vault.azure.net` (or a Private Endpoint), `login.microsoftonline.com` | TCP 443 |
| Scan traffic | The approved `<TARGET_CIDR>` of the teams on this agent | Their ports |

1. Create **network rules with FQDN destinations** (TCP and UDP) in Azure Firewall. Turn **DNS proxy** on, set the VM to use the firewall as DNS, and forward to `<INTERNAL_DNS_IP>`. **Documented** (Microsoft); forwarding design **To validate in pilot**.
2. **No application rules for the hub.** The UDP tunnel and TCP fallback are not TLS, so there is no server name to match. **Source-reviewed**
3. Write hub names in full. No wildcard. There is no `hub.farcaster.eu.probely.com`. **Documented**
4. Exempt the API and hub hostnames from TLS inspection and from application-identification rules (for example "HTTPS only on TCP 443" or QUIC rules). **Documented**
5. Add a route from the agent subnet (`0.0.0.0/0`) to the firewall.
6. If the firewall cannot use hostnames for UDP, the hub addresses checked on 8 December 2026 were EU `54.247.135.113`, US `44.212.186.140`, AU `54.253.10.194`. Addresses can change: prefer hostnames.
7. Without UDP 443, scans work but large ones can slow down or fail. The agent detail page in the web UI shows a banner for this case (see S4).

Checks from the VM:

```bash
getent hosts api.<REGION>.probely.com <HUB_HOSTNAME>
# curl -sS -o /dev/null -w '%{http_code}\n' https://api.<REGION>.probely.com/
#   -sS silent but print errors. -o /dev/null drops the body. -w prints only the HTTP status.
#   Check: ANY HTTP code (200, 401, 404 ...) proves TCP 443 and TLS work. A timeout or curl (6), (7), (35), (60) error means egress, DNS or CA.
#   The call is read-only and safe to repeat. A 429 or 5xx still proves reachability.
curl -sS -o /dev/null -w '%{http_code}\n' https://api.<REGION>.probely.com/
```

UDP 443 cannot be tested reliably with `nc`. S4 shows "Connected over UDP" when it works.

#### S3.3 Kernel WireGuard check, Docker, directories (Step D)

```bash
uname -r
mokutil --sb-state
uname -r && sudo modprobe wireguard && sudo ip link add wg-check type wireguard && sudo ip link del wg-check && echo "kernel WireGuard OK"
echo wireguard | sudo tee /etc/modules-load.d/wireguard.conf >/dev/null
```

Expected: the last check line prints `kernel WireGuard OK`. If `modprobe` fails, try `sudo apt-get install -y linux-modules-extra-$(uname -r)` once, then repeat and record the result. If it still fails, or `NET_ADMIN` is not approved, use userspace mode on purpose: set `RUN_MODE=--user` and remove `cap_add`. Do not install `wireguard-dkms`.

Docker Engine and Compose from Docker's official apt repository (**Documented**, Docker). The VM needs egress to `download.docker.com`:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl jq
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker version --format '{{.Server.Version}}'
docker compose version
```

Install the Azure CLI on the VM following Microsoft's "Install the Azure CLI on Linux (apt)" instructions, then check with `az version >/dev/null && echo "az installed"`.

Directories and the empty root-only token file:

```bash
sudo install -d -m 0750 -o root -g root /etc/farcaster /opt/farcaster
sudo install -m 0600 -o root -g root /dev/null /etc/farcaster/agent.env
sudo stat -c '%U:%G %a' /etc/farcaster/agent.env      # expect root:root 600
```

Documented resource minimum for one agent: 1 CPU, 512 MB RAM, 1 GB storage. Treat the `docker` group as root-equivalent: Dev Teams get no VM login and no group membership.

#### S3.4 Create the agent and the token

Do S2 now (Option 2 or 3). The token ends up only in Key Vault.

#### S3.5 Grant the VM identity one secret and write the token file (Step E)

```bash
VM_PRINCIPAL_ID=$(az vm show -g <RESOURCE_GROUP> -n <VM_NAME> --query identity.principalId -o tsv)
KV_ID=$(az keyvault show --name <KEY_VAULT_NAME> --query id -o tsv)
az role assignment create --role "Key Vault Secrets User" \
  --assignee-object-id "$VM_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --scope "$KV_ID/secrets/<SECRET_NAME>"
```

On the VM:

```bash
set -o pipefail
az login --identity >/dev/null          # the VM's managed identity. No secret needed.
{ printf 'FARCASTER_AGENT_TOKEN='; az keyvault secret show \
    --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> --query value -o tsv; } \
  | sudo tee /etc/farcaster/agent.env >/dev/null
sudo chmod 0600 /etc/farcaster/agent.env && sudo chown root:root /etc/farcaster/agent.env

sudo stat -c '%U:%G %a %s bytes' /etc/farcaster/agent.env             # expect root:root 600, size above 0
sudo grep -c '^FARCASTER_AGENT_TOKEN=.\+' /etc/farcaster/agent.env    # expect 1 (a count only)
```

If `az` fails, the file holds only the prefix and the count check returns 0. For a pilot you may instead type the token on the VM with `read -rs`:

```bash
read -rs -p 'Agent token: ' TOK_IN; echo
printf 'FARCASTER_AGENT_TOKEN=%s\n' "$TOK_IN" | sudo tee /etc/farcaster/agent.env >/dev/null
unset TOK_IN
```

A SAW API key in this file fails at start with `invalid base58 digit`. The log line after that error can show one character of the bad value: never paste logs into chat. Put only the secret in this file. Non-secret settings go in the compose file.

#### S3.6 Compose file

`/opt/farcaster/compose.yaml`:

```yaml
name: farcaster
services:
  agent:
    image: probely/farcaster-onprem-agent:<PINNED_TAG>@sha256:<PINNED_DIGEST>
    container_name: probely-agent
    restart: unless-stopped         # the agent exits on a lost tunnel and relies on this to reconnect
    stop_grace_period: 1s
    cap_add:
      - NET_ADMIN                   # kernel mode only. Remove it and set RUN_MODE=--user for userspace mode
    tmpfs:
      - /run                        # the decrypted agent configuration lives only here, in memory
    env_file:
      - /etc/farcaster/agent.env    # FARCASTER_AGENT_TOKEN only
    environment:
      FARCASTER_TRANSPORT: auto     # default. Use tcp only as a fallback
      # FARCASTER_API_URL: https://api.<REGION>.probely.com   # optional: skip the EU-first API lookup
      # HTTP_PROXY: <PROXY_URL>      # optional. localhost proxies are rejected
      # RUN_MODE: --user             # only if you chose userspace mode
    # dns: [<INTERNAL_DNS_IP>]       # optional: use if internal names do not resolve inside the container
```

Rules: no `privileged`, no `network_mode: host`, no `devices: /dev/net/tun`, no published ports (host networking would apply the agent's "drop all" rules to the VM and can cut off SSH). No `latest` and no `v2`. Record the digest with `sudo docker pull probely/farcaster-onprem-agent:<PINNED_TAG>` (prints a `Digest:` line). Whether `v3.0.N` tags are immutable is not documented. Never add `FARCASTER_DEBUG_LEVEL`: levels above 0 can print proxy credentials. If you use a proxy, kernel-mode scan traffic also goes to it unless the target is in `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` or `169.254.0.0/16`.

```bash
sudo docker compose -f /opt/farcaster/compose.yaml config --quiet
```

#### S3.7 Start

```bash
sudo docker compose -f /opt/farcaster/compose.yaml pull
sudo docker compose -f /opt/farcaster/compose.yaml up -d
# Behind TLS inspection, add:  -f /opt/farcaster/compose.corp-ca.yaml  (see S3.9)
sudo docker ps --filter name=probely-agent --format '{{.Names}} {{.Status}}'
```

`up -d` and `docker ps --format` do not print environment values. `Restarting` means a crash loop: see S3.8. Allow at least 4 minutes: the UDP wait alone can take 90 seconds and the WebSocket attempt starts about 3.5 minutes after launch.

#### S3.8 Token-safe verification and troubleshooting

```bash
for i in $(seq 1 30); do
  if sudo docker logs probely-agent 2>&1 | grep -qE '^Running\.\.\.|Agent successfully started'; then
    echo "UP marker seen"; break
  fi
  sleep 10
done
sudo docker logs probely-agent 2>&1 | grep -m1 -F 'Determined run mode'
sudo docker logs probely-agent 2>&1 | grep -E 'Connecting to Probely \(via|fallback mode|WireGuard handshake successful'
sudo docker logs probely-agent 2>&1 | grep -E 'Could not (start|configure|connect|establish)|connection failed|Agent failed|x509|Error downloading agent config'
```

| Observation | Meaning | Action | Evidence |
|---|---|---|---|
| `Running...` marker | Kernel mode is up | Continue | **Source-reviewed** |
| `Agent successfully started` | Userspace mode is up | Continue | **Source-reviewed** |
| `Determined run mode: kernel` | Intended | Record it | **Source-reviewed** |
| `Determined run mode: user` | Fell back from kernel mode | Check `modprobe wireguard` and `NET_ADMIN`. Check this line after every start and kernel update. | **Source-reviewed** |
| `x509: certificate signed by unknown authority` | TLS inspection and no CA | S3.9 | **Source-reviewed** |
| `Error downloading agent config: invalid base58 digit` | Wrong credential (API key) in the env file | Replace with the agent token. Do not paste that line anywhere. | **Source-reviewed** |
| Container `Restarting` | Crash loop | Read the failure lines above. Never `docker inspect`. | **Documented** |
| No marker after 4 minutes | Egress, token or time | Check S3.2, then the SAW state (S4) | **Documented** |

**Transport.** Stay on `auto`. Set `FARCASTER_TRANSPORT: tcp` only if `auto` stays Disconnected after 5 minutes and UDP is blocked, then recreate:

```bash
sudo docker compose -f /opt/farcaster/compose.yaml up -d --force-recreate
```

`tcp` is not TLS, so TLS inspection breaks it. Return to `auto` once UDP 443 is open. `docker restart` does not re-read the env file: after any token change, recreate the container. **Documented**

> **Commands never to run.** Each can print the token or the API key.
>
> | Do not run | Safe alternative |
> |---|---|
> | `docker inspect probely-agent` | `docker ps --format '{{.Names}} {{.Status}}'` |
> | `docker compose config` without `--quiet` | `docker compose config --quiet` |
> | `docker exec probely-agent env`, `printenv`, `cat /proc/1/environ` | Fixed-string log checks above |
> | `env`, `printenv`, `set`, `echo "$TOKEN"` | `unset` the variable right after use |
> | `ps eww`, `ps auxe`, `cat /proc/<pid>/environ` | `docker ps` |
> | `cat`, `less` or `grep` without `-c` on `/etc/farcaster/agent.env` | `stat -c` and `grep -c` |
> | Token or key typed as a command argument | `read -rs` or a pipe |
> | `FARCASTER_DEBUG_LEVEL=1` or higher, then unfiltered `docker logs` | Level 0 and filtered checks |
> | `bash -x` or `set -x` around token commands | Run plainly |
> | Token in `--custom-data`, extension settings or `az vm run-command` | Key Vault with managed identity |
> | `--network host`, `privileged: true` | Default bridge, `NET_ADMIN` only |
> | `rm -rf` on any agent, compose or token directory | Never run. Use `docker compose down` and the decommission steps. |
> | Pasting terminal output or screenshots into chat before checking them | Paste marker lines only |
>
> If an AI coding assistant runs the VM steps, add deny rules first for `docker inspect`, `docker compose config`, `env`, `printenv`, `history` and reads of `/etc/farcaster/`. Check the syntax against your assistant's permissions documentation. **To validate in pilot**

#### S3.9 Corporate CA and TLS inspection (only if inspection stays on)

The recommended design exempts the SAW API and hub hosts from TLS inspection. If you keep inspection:

```bash
openssl s_client -connect api.<REGION>.probely.com:443 -servername api.<REGION>.probely.com </dev/null 2>/dev/null | openssl x509 -noout -issuer
```

A public issuer means no interception: skip the rest. If the issuer is your CA:

```bash
sudo install -m 0644 <CORP_CA_PEM_PATH> /usr/local/share/ca-certificates/corp-root.crt
sudo update-ca-certificates                     # combined bundle: /etc/ssl/certs/ca-certificates.crt
```

`/opt/farcaster/compose.corp-ca.yaml`:

```yaml
services:
  agent:
    environment:
      FARCASTER_CUSTOM_CA: /etc/farcaster/corp-ca.pem
      SSL_CERT_FILE: /etc/farcaster/combined-ca.pem
    volumes:
      - <CORP_CA_PEM_PATH>:/etc/farcaster/corp-ca.pem:ro
      - <COMBINED_CA_BUNDLE_PATH>:/etc/farcaster/combined-ca.pem:ro
```

| Variable | Read by | Value |
|---|---|---|
| `FARCASTER_CUSTOM_CA` | Userspace agent only | Your corporate root PEM |
| `SSL_CERT_FILE` | Kernel-mode configuration download | A **combined** bundle (public roots plus your root), because it replaces the default file |

Whether `SSL_CERT_FILE` is the supported route in kernel mode: confirm with your Snyk team. The UDP tunnel and TCP fallback are not TLS and must bypass inspection. Only the WebSocket transport (userspace) can pass inspection, and only with your CA (test P6). On the workstation, the REST client and MCP server must also trust the CA (`SSL_CERT_FILE` combined bundle, or `NODE_EXTRA_CA_CERTS` for Node-based servers). Which variable the MCP server honors: **To validate in pilot**.

### Option 1: AI Agent Prompts (SAW MCP)

The SAW MCP has no VM, Azure or Docker tool, so it does not perform this step. Use the S3 commands above. If an AI assistant helps with the VM, use a prompt that keeps it away from secrets:

```text
MODE: READ_ONLY
PARAMETERS: the marker lines I paste, and nothing else
STEPS: classify each line against the table in S3.8
OUTPUT: for each line, the meaning and the next check
ON ERROR: if I paste anything that looks like a token or key, stop and tell me to rotate it
NEVER: ask me to run docker inspect, env, printenv, or to print /etc/farcaster/agent.env
```

> Help me read the container log of `probely-agent`. I will paste only the marker lines that match `Running...`, `Agent successfully started`, `Determined run mode`, `Connecting to Probely`, `fallback mode`, `WireGuard handshake successful` or a failure pattern. Tell me what each line means and what to check next. Never ask me to run `docker inspect`, `env`, `printenv` or to print `/etc/farcaster/agent.env`. If I paste anything that looks like a token or key, tell me to rotate it and stop.

Expected assistant output: a short table of the pasted lines with a meaning and a next check, never a request for raw logs.

### Option 2: REST API Calls (cURL)

No SAW REST call provisions a VM ("SAW cannot provision VMs"). The Azure CLI and shell commands above are the complete implementation, and they are the same for all channels. The only SAW-side check follows in S4. There are no HTTP status codes for this step. Retry rules: `az vm create` and `az keyvault create` are safe to rerun with the same names only after you check with `az vm show` and `az keyvault show` that the resource does not exist or is unchanged. Never rerun `docker compose up -d` with a changed token without `--force-recreate`.

### Option 3: SAW Web UI (Claude in Chrome)

No SAW web UI screen provisions a VM. The only UI evidence for this step is the agent row on the **Scanning agents** page: its Status changes from disconnected to a connected status (for example "Connected over TCP (UDP recommended)") within about 4 minutes of `docker compose up -d`. **Observed in SAW UI**

Click path: **Settings > Scanning Agents** (the list in Figure 5).

![Scanning Agents list with the Status and Last seen columns, where the new agent row changes from disconnected to connected.](./images/09-scanning-agents-list.jpg)

*Figure 6. Same Scanning Agents list, used here to watch the Status of the new row (generic screen, already redacted). Observed in SAW UI.*

> In Snyk API & Web, open Settings, then Scanning Agents. Report only the Status text and the Last seen value of the row named `<AGENT_NAME>`. Read-only: do not click any button. Take one screenshot of the list with the computer tool (action screenshot, save_to_disk true) and give me the saved path so that I can redact it.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Row present | The row `<AGENT_NAME>` exists | Return to S2 |
| Status changes | Status leaves "disconnected" within 5 minutes of start | Use the S3.8 table on the VM. Do not click Generate again. |
| Dialog guard | No token pop-up is open | Human closes it |

---

## S4. Objective & Governance Model: verify the agent is online

**Objectives.** Confirm the agent connected. Record UDP or TCP fallback, handshake time and version. Detect version drift against the register. **Done when:** `online: true`, `fallback` recorded, `agent_version` equals `<PINNED_TAG>`, and `<AGENT_ID>`, tag and digest are in the agent register.

**RBAC for this step.**

| Who | Needs |
|---|---|
| Security operator | Read access to scanning agents (Scanning Agent Management in SecOps) |
| Dev Team | Reads the agent state before starting a scan, as far as the Developer role and the team restriction let it see the agent. **To validate in pilot** |

**Prerequisites.** S2 and S3 done. At least 4 minutes since `docker compose up -d`.

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    participant SEC as "Security operator"
    participant SAW as "SAW Control Plane"
    participant VM as "Farcaster VM"
    VM->>SAW: "Tunnel up, handshake"
    SEC->>SAW: "Read agent: online, fallback, version"
    SAW-->>SEC: "State"
    SEC->>SEC: "Compare version with the register"
```

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected: Disconnected
    Disconnected --> ConnectedTcp : "tunnel up on TCP fallback"
    Disconnected --> ConnectedUdp : "tunnel up on UDP 443"
    ConnectedTcp: Connected over TCP, UDP recommended
    ConnectedUdp: Connected over UDP
    ConnectedTcp --> ConnectedUdp : "UDP 443 opened, agent restarted"
    ConnectedUdp --> Disconnected : "handshake stale"
    ConnectedTcp --> Disconnected : "handshake stale"
```

### Option 1: AI Agent Prompts (SAW MCP)

```text
MODE: READ_ONLY
PARAMETERS: <AGENT_ID>, <PINNED_TAG>
STEPS: probely_get_scanning_agent
OUTPUT: online, fallback, latest_handshake, agent_version, agent_os only. Say UDP or TCP fallback. Say whether agent_version equals <PINNED_TAG>.
ON ERROR: if online is false, say so. Do not change anything. Apply the common-table rule for 404.
```

> With the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>`. Report only `online`, `fallback`, `latest_handshake`, `agent_version` and `agent_os`. Tell me whether it is on UDP or on the TCP fallback and whether `agent_version` equals `<PINNED_TAG>`. If it is not online, say so and do not change anything. If the call fails, retry the read once, then report the error.

| Expected tool output | Meaning | Next action |
|---|---|---|
| `online: true`, `fallback: false` | Connected over UDP. Preferred. **Documented** | Record version and handshake. Continue. |
| `online: true`, `fallback: true` | Connected over TCP. Scans work but TCP inside TCP is slower. **Documented** | Ask the network team to open UDP 443, then restart the agent |
| `online: false` | Disconnected. **Documented** | Check token file, egress and CA on the VM (S3.8) |
| `agent_version` differs from `<PINNED_TAG>` | Drift | Reconcile with the agent register |
| 404 | Unknown agent ID | Check `<AGENT_ID>`. Do not create a replacement. |

### Option 2: REST API Calls (cURL)

```bash
# Poll until online. GET is read-only: safe to repeat. At most 30 x 10 s = 5 minutes.
#   for i in $(seq 1 30)                     30 attempts
#   -sS -H "Authorization: JWT ..." -H "Accept: application/json"   as in S1
#   "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/"   one agent. Check: <AGENT_ID> is the ID from S2.
#   | jq -e '.online == true' >/dev/null     exit status 0 only if online is true
#   && { echo "online"; break; }             stop at the first success
#   sleep 10                                  wait between attempts (this is the backoff for a slow start)
for i in $(seq 1 30); do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
    "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
    | jq -e '.online == true' >/dev/null && { echo "online"; break; }
  sleep 10
done
# Read the record once and keep only the fields you record in the agent register.
#   Check: online true; fallback false = UDP, true = TCP fallback; agent_version equals <PINNED_TAG>.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, name, online, fallback, latest_handshake, agent_version, agent_os}'
```

Sample (illustrative):

```json
{
  "id": "<AGENT_ID>",
  "name": "<AGENT_NAME>",
  "online": true,
  "fallback": false,
  "latest_handshake": "<ISO_8601_TIMESTAMP>",
  "agent_version": "<PINNED_TAG>",
  "agent_os": "<OS_STRING>"
}
```

Other documented fields: `traffic_24h`, `rx_bytes`, `tx_bytes`. Connection history: `GET <SAW_BASE_URL>/scanning-agents/<AGENT_ID>/connection-stability/` (**Documented**, response shape **To validate in pilot**).

| Status | Meaning | Action |
|---|---|---|
| 200 | Agent record returned | Read the fields |
| 401, 403 | Key or permission | Check the key and role |
| 404 | Unknown ID | Check `<AGENT_ID>` |
| 429 | Rate limited | Wait longer between polls (back off) |
| 5xx, timeout | Transient | Retry with backoff, at most 3 attempts |

**Idempotency and retry.** `GET` is safe to repeat. Allow at least 4 minutes after the start before declaring failure.

### Option 3: SAW Web UI (Claude in Chrome)

**Observed in SAW UI.** The Scanning agents list shows Status text such as "Connected over TCP (UDP recommended)". The agent detail page shows:

| Element | Content |
|---|---|
| Buttons | **Delete agent**, **Edit agent** |
| Fields | Status, Last seen, Traffic (last 24h), Version (for example `3.0.78 (linux/arm64)`), Agent ID, Created, Creator |
| Section | **Connection stability**: availability percentage, disconnections, longest, most recent |
| Banner (when on TCP) | Allow outbound UDP port 443 to `hub.farcaster.probely.com` and restart the agent. Link **Network requirements**. |

Manual steps:

1. Open **Settings**, **Scanning Agents**, then click `<AGENT_NAME>`.
2. Read Status, Version and the banner. Do not click **Delete agent** or **Edit agent**.
3. Open **Connection stability** and note the availability percentage after a day of operation.
4. Record Agent ID, Version and the status text in the agent register.

Click path: **Settings > Scanning Agents > `<AGENT_NAME>`**.

![Scanning agent detail page: Delete agent and Edit agent buttons, a TCP banner about allowing outbound UDP 443 to hub.farcaster.probely.com, and the fields Status, Last seen, Traffic, Version, Agent ID, Created, Creator and the Connection stability section.](./images/07-agent-detail.jpg)

*Figure 7. Agent detail page (generic screen, already redacted: agent ID and creator are generic examples). Observed in SAW UI.*

Prompt (read-only):

> In Snyk API & Web, open Settings, then Scanning Agents, and the details page of `<AGENT_NAME>`. Report only the connection status text (Connected over UDP, Connected over TCP, or Disconnected), the Version, the Last seen value, the Connection stability availability percentage, and any banner text. Read-only: do not click Delete agent, Edit agent or any other button. If a token pop-up or regenerate dialog appears, stop and tell me. Then take one screenshot with the computer tool (action screenshot, save_to_disk true) and give me the saved path so that I can redact the agent name and IDs.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Details page | The title shows `<AGENT_NAME>` | Navigate back to the list and open it once |
| Status text | One of: connected over UDP, connected over TCP (UDP recommended), disconnected | If different, report the text only |
| Version | Equals `<PINNED_TAG>` | Report drift |
| TCP banner | Present only on TCP | Ask the network team to open UDP 443 to `hub.farcaster.probely.com` |
| Dialog guard | If a token pop-up or regenerate dialog appears, stop and tell the human | Human closes it |
| After 5 minutes, Disconnected | Do not click anything | Go to the VM troubleshooting table (S3.8) or use REST |

---

## S5. Objective & Governance Model: onboard a Dev Team onto the agent

**Objectives.** Give a Dev Team a bounded path to scan its internal targets through the agent: Security opens the network, restricts the agent to the team and tests reachability, and the Dev Team registers its target, assigns the agent, uploads the schema, runs a first approved scan and proves coverage. **Done when:** the target shows `<AGENT_ID>`, the agent is online, the first approved scan is `completed`, every expected route has a 2xx row in the endpoint coverage evidence (endpoints CSV by REST, or the scan's Coverage tab in the UI), and Security recorded the target in the target register.

**RBAC for this step.**

| Sub-step | Security Team | Dev Team |
|---|---|---|
| Create the Dev Team and add users | Team Management, User Management, Role Assignment (SecOps) | none |
| Open network rules, test reachability | Owns (Azure) | Requests |
| Add the team to the agent restriction (S5.1) | Scanning Agent Management (SecOps) | none |
| Register target, assign agent, label (S5.2) | Option B or C: does it. Option A: sets policy. | Option A: Create Target in the custom role |
| Upload schema, configure identity | none | Change Target Settings (Developer) |
| Approve and start the first scan (S5.3) | Approves production scans | Start Scan (Developer), named approver |
| Coverage review | Audits | Produces |

The Developer role has Change Target Settings and Start Scan but not Create Target (**Observed in SAW UI**). See the decision in Section 1.4.2.

**Prerequisites.** S4 done. The Dev Team exists under Settings, Teams. The intake request is complete: target hostnames, CIDRs, ports, environment tier, named approver and team slug. A non-production scanning identity exists. Outbound NSG and firewall rules, internal DNS and a reachability test are done (below). The Dev Team's role option (A, B or C) is recorded.

![Teams page in SAW with the Add team button at the top right and a search field. The page is empty in this generic capture.](./images/05-teams-page.jpg)

*Figure 8. Settings > Teams page (generic screen, already redacted). Observed in SAW UI. In a tenant with teams, the columns are Team, Users, API keys, Targets and Target quota, so per-team target quotas exist. Create the Dev Team here with Add team if it does not exist.*

> Screenshot not yet captured: Settings > Teams > Add team dialog.

**Security-side network steps (run by Security, because the Dev Team has no VM access).**

1. Open outbound NSG or firewall rules plus internal DNS for the team ranges. **To validate in pilot**
2. Test reachability from a throwaway container on the agent's Docker network:

```bash
# docker run --rm                   start a throwaway container and remove it afterwards
# --network <AGENT_NETWORK_NAME>    the agent's Docker network, so the test sees what the agent sees
# <CURL_IMAGE>                      an approved image that contains curl
# curl -sS -o /dev/null -w '%{http_code}\n' <INTERNAL_URL>
#     -sS silent but print errors. -o /dev/null drops the body. -w prints only the HTTP status.
docker run --rm --network <AGENT_NETWORK_NAME> <CURL_IMAGE> \
  curl -sS -o /dev/null -w '%{http_code}\n' <INTERNAL_URL>
```

Expected output (illustrative): `401` or `200`. Status handling: `200`, `401`, `403` mean the application answered, which is fine. `429` or `5xx` is the application's answer: reachability is proven. A timeout, `curl: (6)` name error or `curl: (7)` connection error means fix DNS, routing or NSG first. The test is read-only and safe to repeat. The target owners must allow the VM's private IP as the source.

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant DEV as "Dev Team"
    participant SEC as "Security Team"
    participant SAW as "SAW Control Plane"
    participant VM as "Farcaster VM"
    participant APP as "Dev Team target"
    DEV->>SEC: "Intake request"
    SEC->>VM: "Network rules and reachability test"
    VM->>APP: "HTTP check, 401 or 403 is fine"
    SEC->>SAW: "S5.1 Add team to agent restriction"
    DEV->>SAW: "S5.2 Register target, assign agent, upload schema"
    DEV->>DEV: "Named approver says yes"
    DEV->>SAW: "S5.3 Start first scan"
    SAW->>VM: "Scan job over the tunnel"
    VM->>APP: "Scan traffic"
    DEV->>SAW: "Endpoints CSV, gate on 2xx rows"
    SEC->>SAW: "List agent targets, update target register"
```

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested: Intake request received
    Requested --> NetworkOpen : "rules, DNS and reachability test pass"
    NetworkOpen: Network open for the team ranges
    NetworkOpen --> TeamRestricted : "team added to agent restriction"
    TeamRestricted: Team may use the agent
    TeamRestricted --> TargetAssigned : "target registered, agent assigned, schema uploaded"
    TargetAssigned: Target assigned to agent
    TargetAssigned --> ScanApproved : "named approver says yes"
    ScanApproved: First scan approved
    ScanApproved --> Covered : "scan completed, 2xx rows for all expected routes"
    Covered: Onboarded, recorded in target register
    TargetAssigned --> NetworkOpen : "reachability fails, fix rules"
    Covered --> [*]
    Requested --> Rejected : "request refused by Security"
    Rejected --> [*]
```

### S5.1 Restrict or extend the agent's teams (Security)

#### Option 1: AI Agent Prompts (SAW MCP)

No MCP tool changes an agent's `teams`. Use the MCP to read, then use Option 2 or 3.

```text
MODE: READ_ONLY
PARAMETERS: <TEAM_NAME>, <AGENT_ID>
STEPS: 1. probely_list_teams (or probely_get_team when you have the ID)  2. probely_get_scanning_agent
OUTPUT: the team ID for <TEAM_NAME>. The teams listed on the agent, if the field is returned.
ON ERROR: if the agent record has no teams field, say so. Do not infer it. If asked to change the restriction, say no MCP tool exists.
NEVER: change the restriction.
```

> With the SAW MCP, read-only: call `probely_list_teams` (or `probely_get_team` when I give you the ID) and tell me the ID of team `<TEAM_NAME>`. Then call `probely_get_scanning_agent` for `<AGENT_ID>` and tell me which teams it lists, if the field is returned. If the agent record has no teams field, say so and do not infer it. Do not change anything.

| Expected tool output | Meaning | Next action |
|---|---|---|
| Team record with `id` and `name` | Team ID found | Use it in Option 2 |
| Agent record with a teams field | Current restriction known | Compare with the approved list |
| Agent record without a teams field | The MCP does not expose it | Read it in the UI (agent Scope column) |

#### Option 2: REST API Calls (cURL)

```bash
# PATCH /scanning-agents/<AGENT_ID>/ : partial update of one agent.
#   -X PATCH                                update only the fields in the body
#   -H "Authorization: JWT <SAW_API_KEY>"   SAW API key. Needs Scanning Agent Management (SecOps).
#   -H "Content-Type: application/json"     the body is JSON
#   -H "Accept: application/json"           JSON response
#   -w '\nHTTP %{http_code}\n'              print the status code after the body. Check: 200 expected.
#   -d '{"teams":[...]}'  payload field "teams": the FULL list of team IDs that may use the agent.
#       Send every team you want to keep, because an update may replace the old list.
#   | jq '{id, name, teams}'                Check: teams equals your approved list.
curl -sS -X PATCH "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -w '\nHTTP %{http_code}\n' \
  -d '{"teams":["<TEAM_ID_1>","<TEAM_ID_2>"]}' | jq '{id, name, teams}'

# Read back and compare. GET is read-only: safe to repeat. Check: teams is exactly the approved list.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" | jq '{id, name, teams}'
```

Team IDs: `probely_list_teams`, or `<SAW_BASE_URL>/<TEAMS_ENDPOINT>` (route not in the reviewed sources: substitute your value). `GET`, `PUT`, `PATCH` and `DELETE` on `/scanning-agents/{id}/` are **Documented**. Whether `PATCH` updates `teams` is **To validate in pilot** (T-RBAC-1). Send the full list you want, because an update may replace the old list.

Sample response (illustrative):

```json
{ "id": "<AGENT_ID>", "name": "<AGENT_NAME>", "teams": ["<TEAM_ID_1>", "<TEAM_ID_2>"] }
```

| Status | Meaning | Action |
|---|---|---|
| 200 expected | Updated | Read back and compare |
| 400 | Wrong shape | Fix the body, resend once |
| 401, 403 | No permission | Check the Security user's role (SecOps) |
| 404 | Agent ID unknown | Check `<AGENT_ID>` |
| 429 | Rate limited | Back off, at most 3 attempts |
| 5xx, timeout | Unknown result | `GET` the agent, then resend only if the teams are unchanged |

**Idempotency and retry.** Sending the same full list again leaves the same state (expected, **To validate in pilot**). It is safe to retry after a re-read. If `PATCH` refuses, use Option 3 or recreate the agent.

#### Option 3: SAW Web UI (Claude in Chrome)

**Observed in SAW UI:** the agent detail page has an **Edit agent** button, and the **Edit scanning agent** dialog has **Name**, the checkbox **Restrict scanning agent's scope to selected teams**, **Cancel** and **Save**. That the checkbox exposes a team selector, as the Add Scanning Agent dialog does, is **To validate in pilot**. The Scanning agents list has a **Team** filter and a **Scope** column that show the result.

1. Open **Settings**, **Scanning Agents**, click `<AGENT_NAME>`, then **Edit agent**.
2. Tick or adjust **Restrict scanning agent's scope to selected teams** and select the full approved team list. Save only after a colleague confirms the list.
3. Return to the **Scanning agents** list. The **Scope** column shows the teams. Filter by **Team** to check.

Click path: **Settings > Scanning Agents > `<AGENT_NAME>` > Edit agent**, then back to **Settings > Scanning Agents** to read the **Scope** column (Figure 5).

![Edit scanning agent dialog: Name field, the checkbox "Restrict scanning agent's scope to selected teams", and the Cancel and Save buttons.](./images/08-edit-scanning-agent.jpg)

*Figure 9. Edit scanning agent dialog (generic screen, already redacted). Observed in SAW UI.*

**What to verify.** The dialog has **Name**, the restriction checkbox, **Cancel** and **Save**. After Save, the **Scope** column of the list shows the approved teams. **If the screen differs.** No team selector after ticking the checkbox: record it, then use REST `PATCH` (T-RBAC-1) or recreate the agent.

> In Snyk API & Web, open Settings, then Scanning Agents, then the details page of `<AGENT_NAME>`, then click Edit agent. Show me where the team restriction is set and its current value. Stop before any Save button and ask me to confirm the team list `<TEAM_NAME>`. Do not click Generate, Regenerate or Delete agent. Never read any token. Take one screenshot of the open dialog with the computer tool (action screenshot, save_to_disk true) and give me the saved path.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Control found | A team restriction control exists on Edit agent | If it exists only at creation, record that, and use REST `PATCH` (T-RBAC-1) or recreate the agent |
| Current value | Shown and reported | |
| After save | Re-open the page. The Scope column equals the approved list. | If not, repeat once, then escalate |

### S5.2 Dev Team registers its target and assigns the agent

Needs a role that can create targets (Section 1.4.2), or Security does this sub-step from the request.

#### Option 1: AI Agent Prompts (SAW MCP)

```text
MODE: PROPOSE_THEN_WAIT_FOR_YES
PARAMETERS: <TARGET_NAME>, <INTERNAL_URL>, team-<TEAM_SLUG>, <AGENT_ID>
STEPS: 1. show the planned probely_create_web_target call with skip_reachability_check true, the label, and the scanning agent
       2. wait for my yes
       3. apply it
       4. probely_get_target and confirm the agent id matches
OUTPUT: the top-level target ID (not site.id), site.verified, and the agent id
ON ERROR: common table. If the label does not exist, show me the probely_create_label call and wait for my yes.
NEVER: start a scan.
```

> Using only the SAW MCP, create a web target named `<TARGET_NAME>` with URL `<INTERNAL_URL>`, `skip_reachability_check: true`, label `team-<TEAM_SLUG>`, and scanning agent `<AGENT_ID>`. Show me the planned call first and wait for my yes. If the label does not exist, show me the `probely_create_label` call and wait for my yes. After applying, call `probely_get_target` and confirm that the agent id matches. Do not start a scan. Return the top-level target ID, not `site.id`. On any error, report it and do not retry the write.

API target, then check the schema:

```text
MODE: PROPOSE_THEN_WAIT_FOR_YES
PARAMETERS: <TARGET_NAME>, <INTERNAL_URL>, <SCHEMA_FILE_PATH>, <AGENT_ID>
STEPS: 1. show the planned probely_create_api_target_from_openapi (or _from_postman) call. Wait for yes.
       2. apply it once
       3. probely_get_target and report whether site.api_scan_settings.api_schema_file is null
OUTPUT: target ID, whether api_schema_file is null
ON ERROR: if api_schema_file is null, STOP and tell me to upload the file by REST or UI. Do not retry the create call.
NEVER: start a scan.
```

The MCP **does not store the collection** (Source-reviewed), so a null `api_schema_file` is the expected result. Upload it in Option 2 or 3.

> Assign scanning agent `<AGENT_ID>` to target `<TARGET_ID>` with `probely_update_target`. Show me the planned change and wait for my yes before applying it. Then confirm with `probely_get_target` that the agent id matches. Do not start a scan. On any error, report it and do not retry the write.

| Expected tool output | Meaning | Next action |
|---|---|---|
| Target with top-level `id`, `site.url`, `scanning_agent.id` equal to `<AGENT_ID>` | Registered and assigned | Upload the schema (API targets) |
| `site.verified` false | Domain not verified. Only Lightning scans on web targets until verified. | Domain verification by REST or UI (no MCP tool) |
| `api_schema_file` null | Expected for MCP-created API targets | Upload by REST or UI |
| 403 | Role cannot create targets | Option B or C, or the custom role (Section 1.4.2) |

Whether team restriction blocks assignment by a user outside the team: **To validate in pilot** (T-RBAC-1).

#### Option 2: REST API Calls (cURL)

**Register the target.**

```bash
# POST /targets/ : creates one target. NOT idempotent: with duplicate_check=false a resend creates a duplicate.
#   Query parameters (Documented / Source-reviewed):
#     skip_reachability_check=true   SAW cannot resolve private hosts, so skip its public reachability probe
#     skip_redirect_check=true       skip the redirect probe, as in the source examples
#     duplicate_check=false          do not reject a same-URL target (so YOU must list first)
#   -H "Authorization: JWT <SAW_API_KEY>"  needs Create Target (SecOps, or a custom role: Section 1.4.2)
#   -H "Content-Type: application/json", -H "Accept: application/json"
#   -w '\nHTTP %{http_code}\n'   print the status code after the body. Check: 201 expected.
#   -d payload fields:
#     "type": "api"                  API target. Use "single" for an internal web app and omit api_scan_settings.
#     "scanning_agent": {"id": ...}  the agent from S2 (the agent must list the team: S5.1)
#     "site": {"name", "url"}        display name and the private URL the agent can reach
#     "site.api_scan_settings.api_schema_type"   "openapi" or "postman" (the UI also offers GraphQL and Bruno: confirm the API value)
#   Check: the response id is the TOP-LEVEL id (use it as <TARGET_ID>, not site.id); scanning_agent.id equals <AGENT_ID>.
curl -sS -X POST \
  "<SAW_BASE_URL>/targets/?skip_reachability_check=true&skip_redirect_check=true&duplicate_check=false" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -w '\nHTTP %{http_code}\n' \
  -d '{
    "type": "api",
    "scanning_agent": {"id": "<AGENT_ID>"},
    "site": {
      "name": "<TARGET_NAME>",
      "url": "<INTERNAL_URL>",
      "api_scan_settings": {"api_schema_type": "openapi"}
    }
  }'
```

| Parameter | Meaning | Evidence |
|---|---|---|
| `skip_reachability_check=true` | Private hosts cannot be resolved by SAW | **Documented** |
| `skip_redirect_check=true`, `duplicate_check=false` | As used in the source examples | **Source-reviewed** |
| `type` | `api` for an API target. Use `single` for an internal web app and omit `api_scan_settings`. | **Source-reviewed** |
| `scanning_agent.id` | The agent for this team | **Source-reviewed** |
| `site.api_scan_settings.api_schema_type` | `postman` or `openapi` | **Source-reviewed** |

Sample response (illustrative):

```json
{
  "id": "<TARGET_ID>",
  "site": { "id": "<SITE_ID>", "name": "<TARGET_NAME>", "url": "<INTERNAL_URL>", "verified": true },
  "scanning_agent": { "id": "<AGENT_ID>", "online": true }
}
```

Use the top-level `id` as `<TARGET_ID>`, never `site.id`. If `site.verified` is `false`, only Lightning scans are allowed on web targets until you verify through `POST /targets/{id}/verify/` (**Documented**).

| Status | Meaning | Action |
|---|---|---|
| 201 expected | Created | Record `<TARGET_ID>` |
| 400 | Invalid body | Read the error body and fix |
| 401, 403 | Key invalid or no permission (Create Target) | Check key and role |
| 404 | Unknown agent or wrong route | Check `<AGENT_ID>` and the base URL |
| 429 | Rate limited | Back off, **list targets first**, then resend |
| 5xx, timeout | Unknown | List targets, then retry only if the target does not exist |

**Idempotency and retry.** `POST` creates. With `duplicate_check=false` a resend creates a duplicate target. Always list targets first after an error.

**Label the target.** Route not in the reviewed sources: `<SAW_BASE_URL>/<LABEL_ENDPOINT>`. Substitute the label route from your API reference, or apply `team-<TEAM_SLUG>` in the UI (Settings, Labels, or the Targets list), or by MCP when creating the target.

**Upload the schema.**

```bash
# POST /targets/<TARGET_ID>/upload_api_schema_file/ : stores the schema file on the target.
#   -F "file=@<SCHEMA_FILE_PATH>;type=application/json"
#        -F: multipart form field named "file". @path: send that local file. ;type=: MIME type of the file.
#        Keep the file private: a Postman copy can hold test-user login values.
#   -H "Authorization: JWT <SAW_API_KEY>"  SAW API key (no Content-Type: curl sets the multipart boundary itself)
#   -w '\nHTTP %{http_code}\n'             status code after the body. Check: 201 expected.
#   | jq ...   Check: schema_file is NOT null and method is "file".
curl -sS -X POST "<SAW_BASE_URL>/targets/<TARGET_ID>/upload_api_schema_file/" \
  -H "Authorization: JWT <SAW_API_KEY>" \
  -F "file=@<SCHEMA_FILE_PATH>;type=application/json" -w '\nHTTP %{http_code}\n' \
  | jq '{id, schema_file: .site.api_scan_settings.api_schema_file, method: .site.api_scan_settings.api_schema_method}'
```

Expected: HTTP 201 and `schema_file` not null with `method` equal to `file`. Only routes in the schema are scanned. Upload again, before every scan, whenever the API changes. Keep the file with restricted permissions: a Postman copy can hold test-user login values. Re-upload replaces the schema and is safe to repeat. **Documented** endpoint; upload behaviour **To validate in pilot**.

Sample response (illustrative): `{ "id": "<TARGET_ID>", "schema_file": "<SCHEMA_FILE_NAME>", "method": "file" }`

| Status | Meaning | Action |
|---|---|---|
| 200 or 201 expected | Stored | Check `schema_file` is not null |
| 400 | File rejected (wrong format or empty) | Validate the file locally, resend once |
| 401, 403 | Key or permission (Change Target Settings) | Check key and role |
| 404 | Unknown `<TARGET_ID>` | Use the top-level ID, not `site.id` |
| 413 | File too large (**To validate in pilot**) | Trim the schema |
| 429, 5xx, timeout | Transient | Back off, retry at most 3 times |

**Assign or change the agent.**

```bash
# PATCH /targets/<TARGET_ID>/ : partial update.
#   -X PATCH, -H "Authorization: JWT ...", -H "Content-Type: application/json" (needed for the JSON body), -H "Accept: application/json"
#   -d '{"scanning_agent": {"id": ...}}'   payload field: the agent to use. The same body always gives the same result.
#   | jq ...   Check: agent equals <AGENT_ID> and online is true.
curl -sS -X PATCH "<SAW_BASE_URL>/targets/<TARGET_ID>/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"scanning_agent": {"id": "<AGENT_ID>"}}' \
  | jq '{id, agent: .scanning_agent.id, online: .scanning_agent.online}'
```

Idempotent in effect: the same body gives the same agent. **Source-reviewed**. Safe to retry after a re-read.

Sample response (illustrative): `{ "id": "<TARGET_ID>", "agent": "<AGENT_ID>", "online": true }`

| Status | Meaning | Action |
|---|---|---|
| 200 | Updated | Continue |
| 400 | Agent not allowed for this team, or bad body | Ask Security to run S5.1. Whether team restriction blocks the assignment: **To validate in pilot** (T-RBAC-1). |
| 401, 403 | Key or permission | Check key and role |
| 404 | Unknown target or agent | Check the IDs |
| 429, 5xx | Transient | Back off, re-read the target, resend only if unchanged |

#### Option 3: SAW Web UI (Claude in Chrome)

**Observed in SAW UI.** The **Targets** page has an **Add** button, the filters Risk, Type, Tech, Verified, Scanning agent, Team, Label and Scan status, the bulk actions **Delete target**, **Assign scanning agent** and **Change access scope**, and a per-row gear (target settings) and **Scan** button. The **ADD TARGET** panel has Name, URL, a **Web app / API** choice, Labels, Access Scope and **Scanning Agent**, with **Cancel**, **Add** and **Add & Configure**. For **API**, the **API Type** list offers OpenAPI, Postman Collection, GraphQL and Bruno Collection. A Postman collection comes from a **URL** (the note says "The schema will be retrieved before each scan") or from a **File** upload (**Import Postman Collection file**). The Scanning Agent can be set **at creation** (pencil next to **Scanning Agent**, default NO AGENT) or **later** in Target settings > Scanner > SCANNING AGENT (Agent name selector, **Unlink**, **Save**).

Click path: **Targets > Add**.

![Targets list: the Add button, filters, the bulk actions Delete target, Assign scanning agent and Change access scope, and per-row gear and Scan buttons.](./images/06-targets-list.jpg)

*Figure 10. Targets list (generic screen, already redacted). Observed in SAW UI.*

![ADD TARGET panel: Name, URL, the Web app or API choice, Labels, Access Scope, Scanning Agent, and the buttons Cancel, Add and Add and Configure.](./images/10-add-target-panel.jpg)

*Figure 11. ADD TARGET panel (generic screen, already redacted). Observed in SAW UI.*

![API Type selector in the ADD TARGET panel.](./images/11-add-target-api-type.jpg)

*Figure 12. API target: API Type selector. Observed in SAW UI.*

![API Type options: OpenAPI, Postman Collection, GraphQL and Bruno Collection.](./images/12-add-target-api-type-options.jpg)

*Figure 13. API Type options: OpenAPI, Postman Collection, GraphQL, Bruno Collection. Observed in SAW UI.*

![Postman Collection source: URL or File choice with an API URL field and the note that the schema will be retrieved before each scan.](./images/13-add-target-postman-url.jpg)

*Figure 14. Postman Collection by URL: "The schema will be retrieved before each scan". Observed in SAW UI.*

![Postman Collection by File: a file chooser, the Import Postman Collection file control and the agent search pop-up.](./images/15-add-target-postman-file.jpg)

*Figure 15. Postman Collection by File upload. Observed in SAW UI.*

![Target metadata in the ADD TARGET panel: Labels, Access Scope and Scanning Agent with NO AGENT and a pencil icon.](./images/14-add-target-metadata-agent.jpg)

*Figure 16. Labels, Access Scope and Scanning Agent (pencil, NO AGENT) at target creation. Observed in SAW UI.*

![Target settings, Scanner tab, API Scanning Settings: Postman Collection URL or File, Download schema file, Postman Environment Values, and the Reject list.](./images/17-target-settings-scanner-api.jpg)

*Figure 17. Target settings > Scanner > API Scanning Settings (generic screen, already redacted). Observed in SAW UI.*

![Target settings, Scanner tab, Scanning Agent section: the Agent name selector, Unlink and Save buttons, and the blackout period setting.](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Target settings > Scanner > SCANNING AGENT (Agent name, Unlink, Save). Observed in SAW UI.*

Manual steps:

1. Go to **Targets**, click **Add**. Choose **Web app** or **API**.
2. Enter `<TARGET_NAME>` and `<INTERNAL_URL>`. For **API**, choose the **API Type**. For Postman, pick **URL** (retrieved before each scan) or **File** and choose `<SCHEMA_FILE_PATH>` yourself in the file picker.
3. If a "Domain could not be resolved" warning appears for a private host, show it to Security. After the yes, choose **Add anyway**.
4. Click the pencil next to **Scanning Agent** and select `<AGENT_NAME>`. Apply the label `team-<TEAM_SLUG>` in **Labels** (or later in Settings > **Labels**). To change many existing targets, tick them in the list and use the bulk action **Assign scanning agent**. Use **Change access scope** only as agreed with Security.
5. Click **Add**, or **Add & Configure** to open the target settings at once.
6. To attach or change the agent later, or to replace the schema: open the target's gear, the **Scanner** tab, then **SCANNING AGENT** (Agent name, **Unlink**, **Save**) and **API Scanning Settings** (Figures 17 and 18). Never click **Unlink** without a written yes.
7. Filter the Targets list by **Scanning agent** to confirm the assignment.

> Screenshot not yet captured: domain verification screen (shown when `site.verified` is false).

> Open Snyk API & Web in Chrome and tell me which organization I am signed into. Do not change anything yet. Then go to Targets and report which filters and bulk actions are shown. Read-only.

> Go to Targets, click Add, choose the type, enter the name `<TARGET_NAME>` and the URL `<INTERNAL_URL>`. If a "Domain could not be resolved" warning appears, show it to me and wait. After I say yes, choose "Add anyway". Select the scanning agent `<AGENT_NAME>` with the pencil next to Scanning Agent. Stop before the final confirmation button and ask me. Do not start a scan. Never read or repeat any token or password field.

> Open the target settings (gear) for `<TARGET_NAME>`, then the Scanner tab, then API Scanning Settings. Tell me whether a schema file is attached and what its file name is, and which scanning agent is selected in the SCANNING AGENT section. If no schema is attached, stop at the upload control. I will choose `<SCHEMA_FILE_PATH>` in the file picker myself. Do not click Save until I say yes.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Warning | The "Domain could not be resolved" message appears for a private host | If no warning appears, the name resolved publicly. Stop and ask whether the URL is right. |
| Agent list | `<AGENT_NAME>` is selectable | If absent, the team may not be in the agent restriction. Ask Security to run S5.1. |
| Add button missing | The **Add** button is absent or refuses | The role lacks Create Target. Use option B or C (Section 1.4.2). |
| Final stop | The confirm button is visible and unclicked | |
| After approval | The target row appears with its name and agent | If missing, report. Do not retry. |
| Panel | The API Scanning Settings section is visible | Web targets have no such panel. Say so. |
| Attached | A file name is shown after the human's upload | If still empty, use REST (Option 2) |
| Save | Clicked only after the human's yes | |

### S5.3 Verify the onboarding and the coverage

The first scan needs a named approver's written "yes". A scan sends real `POST` and `DELETE` traffic. Use a non-production scanning identity. Production scans need written approval from Security and the application owner.

#### Option 1: AI Agent Prompts (SAW MCP)

> Check that agent `<AGENT_ID>` is online and that target `<TARGET_ID>` has a schema attached. Then ask me in one line for confirmation to start an `api_normal` scan. Do not call `probely_start_scan` until I answer yes. Never print any token. If the start call fails, report the error text and do not retry.

> With `probely_get_scan`, report the status of scan `<SCAN_ID>` on target `<TARGET_ID>` and the counts by severity. Read-only.

Scan states: `queued`, `started`, `finishing_up`, `under_review`, `completed`. Findings are provisional while the scan is `under_review`. To stop a scan, ask for `probely_stop_scan` (keep results) or `probely_cancel_scan` (cancel), and confirm first. **Source-reviewed**

Read findings:

> With `probely_list_findings`, list findings for target `<TARGET_ID>`: severity, title, HTTP method and URL. For the top three, call `probely_get_finding` and summarize evidence and remediation. Read-only. Say clearly that a route without findings is **not** proof that it was scanned, and that coverage must be checked with the endpoint list (REST or UI), because the MCP cannot fetch it.

| Expected tool output | Meaning | Next action |
|---|---|---|
| Scan record with status `queued` or `started` | Scan accepted | Poll with `probely_get_scan` |
| Start refused, error text hidden (`'str' object has no attribute 'update'`) | Known MCP bug, usually a missing schema | Check the schema, repeat the start through REST |
| Status `completed`, severity counts | Done | Verify coverage by REST or UI (no MCP tool) |

#### Option 2: REST API Calls (cURL)

```bash
# Call 1. Targets using this agent (Security audit). GET: read-only, safe to repeat.
#   -sS, -H "Authorization: JWT ...", -H "Accept: application/json"   as in S1
#   | jq .    print the whole (small) list. Check: the new target is in it.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq .

# Call 2. Start the scan. Run only after the approver said yes. Starts a REAL scan (POST and DELETE traffic). NOT idempotent.
#   -X POST, -H "Authorization: JWT ...", -H "Content-Type: application/json", -H "Accept: application/json"
#   -w '\nHTTP %{http_code}\n'            status code after the body
#   -d '{"scan_profile": "api_normal"}'   payload field "scan_profile": api_normal or api_full for API targets, lightning for web targets
#   | jq '{id, status}'                   Check: id is <SCAN_ID>. Record it. status is queued or started.
curl -sS -X POST "<SAW_BASE_URL>/targets/<TARGET_ID>/scan_now/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -w '\nHTTP %{http_code}\n' \
  -d '{"scan_profile": "api_normal"}' | jq '{id, status}'

# Call 3. Poll (read-only). GET: safe to repeat. States: queued, started, finishing_up, under_review, completed.
#   | jq ...   keep the status, timestamps and severity counts only. Findings are provisional until completed.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/" \
  | jq '{id, status, started, completed, duration, lows, mediums, highs, criticals}'

# Call 4. Coverage: every expected METHOD path row must be present with a 2xx status. GET: safe to repeat.
#   -o scan-endpoints.csv   save the body (CSV) to a file instead of the terminal. No Accept header needed.
#   head -n 5               read the header first: the column layout is To validate in pilot.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/endpoints/" -o scan-endpoints.csv
head -n 5 scan-endpoints.csv        # read the header: confirm which column holds method, URL and status
```

Sample scan response (illustrative):

```json
{ "id": "<SCAN_ID>", "status": "queued" }
```

Sample poll response (illustrative): `{ "id": "<SCAN_ID>", "status": "completed", "started": "<ISO_8601_TIMESTAMP>", "completed": "<ISO_8601_TIMESTAMP>", "duration": "<SECONDS>", "lows": 0, "mediums": 0, "highs": 0, "criticals": 0 }`. Sample targets-of-agent response: `{ "count": 1, "results": [ { "id": "<TARGET_ID>", "site": { "name": "<TARGET_NAME>" } } ] }`. Sample CSV (columns **To validate in pilot**): `method,url,status` then `GET,<INTERNAL_URL>/<ROUTE>,200`.

| Status | Meaning | Action |
|---|---|---|
| 200 or 201 expected for `scan_now` | Scan accepted | Record `<SCAN_ID>` |
| 400 "Set the API schema before starting a scan" | No schema | Upload the schema (S5.2), then start once |
| 401, 403 | Key or permission (Start Scan) | Check key and role |
| 404 | Unknown target, or (Calls 3 and 4) unknown scan or scan not finished | Check the IDs. Poll Call 3 before Call 4. |
| 429 | Rate limited, or scan limit reached | Back off. Do not loop. |
| 5xx, timeout | Unknown whether a scan started | **Do not resend `scan_now`.** List the target's scans first. |

Status handling for the read calls (1, 3, 4): 200 read the body; 401 or 403 check key and role; 404 check the IDs; 429 or 5xx back off and retry the same `GET`, at most 3 attempts (poll a running scan every 30 to 60 s).

**Idempotency and retry.** Calls 1, 3 and 4 are `GET`: safe to repeat (archive the CSV with the CI run). Call 2 is a `POST` that starts a new scan on every call: never resend it without listing the scans.

API targets use `api_normal` or `api_full`. `lightning` is for web targets. The column layout of the CSV is **To validate in pilot**. Acceptance: every expected `METHOD path` row is present with a 2xx status. If a row is missing, check in this order: (1) the route is in the uploaded schema, (2) the app serves the route in the deployed version, (3) the target URL works from the agent's network, (4) authentication succeeded (a `401` on every row means the scanning identity did not log in).

**Inventory reconciliation (detection control, Security).**

```bash
# GET /scanning-agents/ : read-only inventory of all agents in the tenant. Safe to repeat.
#   | jq -r '.results[] | [...] | @tsv'   -r: raw text. One tab-separated line per agent: id, name, online, agent_version.
#   | sort > agents-live.tsv              stable order, saved to a file you diff against the register.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" | jq -r '.results[] | [.id, .name, .online, .agent_version] | @tsv' \
  | sort > agents-live.tsv
# Compare agents-live.tsv with the agent register. Any unregistered agent, version drift or offline agent opens a ticket.
```

Sample line (illustrative): `<AGENT_ID>	<AGENT_NAME>	true	<PINNED_TAG>`. Status: 200 compare with the register; 401 or 403 check key and role; 404 check the base URL; 429 or 5xx back off, retry at most 3 times. Idempotency: `GET`, safe to run on any schedule. Run it on a schedule. Decision: cadence `<INVENTORY_INTERVAL>`.

#### Option 3: SAW Web UI (Claude in Chrome)

**Observed in SAW UI.** The target settings page has the tabs Authentication, Encryption, Scanner, Profile, Reports, Technologies and Integrations, and the buttons **Scan activity**, **Configuration console** and **Scan** (with a dropdown). The scan panel has an **Overview** tab (risk, status, duration, runtime, initiator, "7 URL(s) crawled", "Review the coverage here", Reports), a **Coverage** tab and a **Findings** tab. The Coverage tab is the **UI evidence for the endpoint-coverage gate**, equivalent to the endpoints CSV in REST: it shows "Crawling ended", the number of endpoints requested, the **Discovered** count split into **Accepted** and **Rejected** (limits, dedup, out of scope, errors), the response-code mix (for example 2XX 100%) and a **Crawl health** indicator.

Click path: **Targets > gear (target settings) > Scan activity**, then click a scan.

![Target settings page: tabs Authentication, Encryption, Scanner, Profile, Reports, Technologies and Integrations, the buttons Scan activity, Configuration console and Scan, and the Token authentication, Collection-defined Login, Browser Login and Logout Detection options.](./images/16-target-settings-authentication.jpg)

*Figure 19. Target settings page: Scan activity, Configuration console and Scan buttons (generic screen, already redacted). Observed in SAW UI.*

![Scan activity: the list of scans of the target.](./images/19-scans-list.jpg)

*Figure 20. Scan activity list. Observed in SAW UI.*

![Scan panel, Overview tab: risk, status, duration, runtime, initiator, 7 URL(s) crawled, a link "Review the coverage here" and Reports.](./images/20-scan-overview.jpg)

*Figure 21. Scan panel, Overview tab. Observed in SAW UI.*

![Scan panel, Coverage tab: Crawling ended, endpoints requested, Discovered split into Accepted and Rejected by limits, dedup, out of scope and errors, response codes 2XX 100 percent, and Crawl health.](./images/21-scan-coverage.jpg)

*Figure 22. Scan panel, Coverage tab: the UI coverage evidence. Observed in SAW UI.*

![Scan panel, Findings tab: the list of findings of the scan.](./images/22-scan-findings.jpg)

*Figure 23. Scan panel, Findings tab. Observed in SAW UI.*

1. In **Targets**, find `<TARGET_NAME>` and check its agent (Scanning agent filter or column).
2. Click the row's **Scan** button (or **Scan** on the target settings page), choose the profile "API Normal" (API target), and **stop before Start**. Ask the approver. Click Start only after the explicit yes.
3. Open **Scan activity** and click the scan. On the **Overview** tab read the status, then click "Review the coverage here" or open the **Coverage** tab.
4. For each expected route prefix, confirm the endpoints were requested and the response-code mix shows 2XX (no unexpected 4XX or 5XX), and that **Rejected** is small and explained. Open the **Findings** tab only after coverage is confirmed.
5. Security: open **Settings**, **Audit Log**, and export the CSV (the UI offers CSV export only) for the window of the onboarding as evidence (Section 4.6).

> Screenshot not yet captured: Scan button dropdown (profile choice, for example API Normal, before Start).

> Screenshot not yet captured: left navigation Findings page (all targets).

> Open target `<TARGET_NAME>`. Confirm that the assigned agent shows as connected. Click the Scan button, select the profile "API Normal", and **stop before clicking Start**. Ask me to confirm. Do not click Start without my explicit yes.

> Open scan `<SCAN_ID>` for `<TARGET_NAME>`, then its Coverage tab. Report whether crawling ended, the endpoints requested, the Discovered, Accepted and Rejected counts and the response-code mix. Show the scanned endpoints. For each of these route prefixes, say whether at least one row exists and its HTTP status: `<ROUTE_PREFIX_1>`, `<ROUTE_PREFIX_2>`. Report only paths and statuses. Do not open, read or repeat any token or Authorization value. Take one screenshot with the computer tool (action screenshot, save_to_disk true) and give me the saved path.

| Checkpoint | Verify | Fallback |
|---|---|---|
| Agent badge | Connected | If Disconnected, stop. Do not start. |
| Profile | "API Normal" selected for an API target | |
| Start | Clicked only after the approver's explicit yes | |
| Status | Reports queued, started, finishing up, under review or completed | Findings are provisional until completed |
| Coverage | Coverage tab: crawling ended, endpoints requested match the schema, Accepted is not zero, 2XX share as expected. Every expected route prefix has a row with 2xx. | If not, follow the order in Option 2, or use the endpoints CSV (REST Call 4) as the gate. If there is no Coverage tab, use the CSV. |
| Scan button missing | The role lacks Start Scan | Check the role (Developer has Start Scan) |

## Acceptance checklist for a deployment set

| # | Step | Done when |
|---|---|---|
| 1 | S1 Validate tenant and key | Tenant and region known |
| 2 | S3 VM and Key Vault | VM running, Trusted Launch, no public IP, NSG denies inbound, Entra login works |
| 3 | S3 Kernel and Docker | `kernel WireGuard OK` or userspace recorded as a decision. Docker prints versions. |
| 4 | S3 Egress | Names resolve, API answers, UDP and TCP 443 rules and inspection bypass recorded |
| 5 | S2 Agent and token | `<AGENT_ID>` recorded. Token only in Key Vault and the env file. |
| 6 | S3 Token file | `root:root 600`, size above 0, `grep -c` prints 1, identity has one-secret read |
| 7 | S3 Compose | `config --quiet` passes. Tag and digest recorded. No forbidden settings. |
| 8 | S3 Start and logs | Up marker, intended run mode, no failure line |
| 9 | S4 Online | `online: true`, `fallback` recorded, version equals `<PINNED_TAG>` |
| 10 | S5.1 Team restriction | Agent shows the approved teams (Scope column) |
| 11 | S5 Dev Team onboarded | Target registered with the agent, schema attached, label applied, first approved scan completed, coverage evidence (endpoints CSV, or the scan's Coverage tab) shows 2xx rows |
| 12 | Registers | Agent register and target register updated |

---

# 4. Implementation & Architectural Considerations

## 4.1 Tenancy decision matrix

| Criterion | **A. One shared agent per segment, restricted to teams** | **B. One agent and VM per Dev Team** | **C. One agent per environment tier** |
|---|---|---|---|
| Network isolation | Only what the segment's NSG and firewall give. Every team on the agent reaches every target the agent reaches. | Real only if each team's VM has its own subnet with outbound rules limited to that team's CIDRs | Separates production from non-production |
| Blast radius of a stolen token | The whole segment | One team's ranges, if the subnet is separate | One tier of a segment |
| Cost | Lowest | Highest | Medium |
| Operations load | Low per agent. An upgrade or rotation hits every team on it. | High: N upgrades and N rotations | Medium |
| Scaling limit | Shared capacity. Concurrency not documented. | Capacity per team | Capacity per tier |
| Source support | **Documented** ("one agent per isolated network segment, restricted to teams") | Not in sources | Not in sources. Non-production by default is **Documented**. |

**Default (Decision):** A combined with C. One agent and VM per **network segment x environment tier**, restricted to the owning teams. Start with non-production. Add a production agent only after written approval. Escalate to B for regulated or separately accredited zones, or when scan load crowds others out.

## 4.2 Security hardening checklist

| # | Control | Check | Evidence |
|---|---|---|---|
| H1 | Token only in Key Vault and a root `0600` file | `stat`, `grep -c` | **To validate in pilot** |
| H2 | Managed identity has `Key Vault Secrets User` on one secret only | `az role assignment list` for the secret scope | **To validate in pilot** |
| H3 | Key Vault with RBAC and purge protection, optional Private Endpoint | `az keyvault show` | **Documented** (Microsoft) |
| H4 | No public IP, NSG explicit inbound deny, Bastion or private admin path | NSG and NIC review | **Documented** (Microsoft) |
| H5 | Trusted Launch with Secure Boot and vTPM. No DKMS modules. | `mokutil --sb-state` | **Documented** (Microsoft) |
| H6 | Container: `NET_ADMIN` only, `tmpfs /run`, bridge network, no `privileged`, no host network, no `/dev/net/tun`, no ports | Compare with the compose template | **Documented** / **Source-reviewed** |
| H7 | Image pinned by tag and digest, monthly review, canary order | Change record | **Documented** / Decision |
| H8 | `FARCASTER_DEBUG_LEVEL` stays 0 | Compose file review | **Source-reviewed** |
| H9 | Outbound allow only approved target CIDRs. Deny the rest before `AllowInternetOutBound`. | NSG rules | **To validate in pilot** |
| H10 | Block Azure platform addresses `169.254.169.254` and `168.63.129.16` from the container (host rule) | Test P17 | **To validate in pilot** |
| H11 | Firewall FQDN network rules, DNS proxy on, inspection bypass for SAW hosts | Firewall policy export | **Documented** / **Source-reviewed** |
| H12 | Dev Teams have no VM login and no `docker` group membership | Entra role assignments | **To validate in pilot** |
| H13 | Scanning identities are non-production and least privilege, kept in the SAW credential store (Settings, Credentials) as `credentials://<CRED_ID>` | Target review | **Source-reviewed** / **Observed in SAW UI** (menu) |
| H14 | SAW API keys are stored in a secret manager, never on a VM, with rotation `<KEY_ROTATION_INTERVAL>` (Settings, API Keys; the Teams page also has an API keys column per team) | Key inventory | Decision / **Observed in SAW UI** (menu and column) |
| H15 | Dev Team users hold Developer or the agreed custom role, not Admin or Owner. Only Security holds Scanning Agent Management and Role Assignment. | Settings, Users and Roles review | **Observed in SAW UI** (permissions) |
| H16 | The Security Team uses SecOps or a custom role, and only the tenant administrators use Owner and Admin | Roles review | **Observed in SAW UI** |

## 4.3 Multi-tenant isolation between Dev Teams

| Layer | Isolation mechanism | Strength | Evidence |
|---|---|---|---|
| Azure network | Separate subnet and outbound NSG rules per isolation group (Option B) | Strong | **To validate in pilot** |
| Azure network, shared agent | One subnet for the segment. Outbound rules are the union of the teams' CIDRs. | Weak between teams on the same agent | **To validate in pilot** |
| SAW agent access | Team restriction on the agent (Scope column) | Limits who may use the agent in SAW. Does not limit destinations. | **Documented** (field) / **To validate in pilot** (effect) |
| SAW data | Team scoping of targets, scans and findings. The Targets page has Team filter and the bulk action Change access scope. | Not described in the sources | **Observed in SAW UI** (controls); effect **To validate in pilot** |
| SAW roles | Developer built-in or a custom role, scoped to the team | Limits what users may change. Does not limit network reach. | **Observed in SAW UI** (permissions); scoping **To validate in pilot** |
| SAW API keys | Key scoping to a team | Not described in the sources | **To validate in pilot** |
| Labels | `team-<TEAM_SLUG>` on every target | Reporting aid, not a control | **Source-reviewed** |
| Target registers | Security reviews `GET /scanning-agents/{id}/targets/` against approved CIDRs | Detective | **Documented** endpoint / Decision (cadence) |
| Target owners | Allow only the VM private IP as the source, and ask for application-level authentication | Strong on the target side | **To validate in pilot** |

**Decision rule.** If two teams must not be able to reach each other's targets, they must not share an agent. A team restriction alone is not a control for that.

## 4.4 Scaling

| Item | Position | Evidence |
|---|---|---|
| Replicas | One container per token, one per VM. No documented HA pattern. | **Documented**; HA **To validate in pilot** with your Snyk team |
| Minimum resources | 1 CPU, 512 MB RAM, 1 GB storage | **Documented** |
| Concurrent scans per agent | `<MAX_CONCURRENT_SCANS_PER_AGENT>`, not in sources. Measure in the pilot (P20). | **To validate in pilot** |
| Scan duration | `<EXPECTED_SCAN_DURATION>`, not in sources | **To validate in pilot** |
| TCP fallback | TCP inside TCP slows large scans | **Documented** |
| Burstable VMs | CPU credits can run out during long scans. Alert on credits. | **Documented** (Microsoft) |

When to add a VM (thresholds are placeholders, Decision):

1. A new segment or tier: always a new agent and VM.
2. A team needs isolation: Option B.
3. Peak CPU or memory during scans stays above `<CPU_THRESHOLD>`: resize first, then split the teams across two agents in separate subnets.
4. Scan wait regularly misses `<SCAN_WAIT_SLA>`, or teams fight over maintenance windows: split the agent.

Never run a second container with the same token.

## 4.5 Cost and resource quotas

| Control | Action | Evidence |
|---|---|---|
| Azure quota check | `az vm list-skus` and regional vCPU quota before every build | **Documented** (Microsoft) |
| Cost model | Grows with the number of VMs (compute, disk, log ingestion). Firewall and Key Vault are shared. Write `<COST_PER_VM_MONTH>`, quote no prices. | Decision |
| Allocation | `cost-center` tag, per segment and tier | Decision |
| Right-sizing | After the P20 measurements | **To validate in pilot** |
| Auto-shutdown | Only on pilot or throwaway VMs | **Documented** |
| Idle agents | Decommission agents with no linked targets for `<IDLE_DAYS>` | Decision |
| Logs | Docker `json-file` with `max-size` and `max-file`. Bounded retention `<LOG_RETENTION>`. | **To validate in pilot** |
| Per-team target quota | The Teams page has a **Target quota** column (with Users, API keys and Targets). Set a quota per Dev Team so one team cannot register unlimited targets. | **Observed in SAW UI** |
| SAW licence limits (targets, scans, agents) | `<SAW_LICENCE_LIMITS>` | **To validate in pilot** with your Snyk team |

## 4.6 Audit logging and evidence

![Audit log page: filters Users (All users), Start date and End date with hour and minute drop-downs, a note that dates and times are in UTC, and an Export button that produces a CSV report.](./images/02-audit-log-export.jpg)

*Figure 24. Settings > Audit Log page (generic screen, already redacted). Observed in SAW UI. Select Users, Start date and End date (UTC), then click Export to get a CSV report. The UI offers CSV export only. No audit-log API is known.*

| Evidence | Source | Owner | Evidence label |
|---|---|---|---|
| Agent state: `online`, `fallback`, `latest_handshake`, `agent_version`, `agent_os`, `traffic_24h`, `rx_bytes`, `tx_bytes`; connection stability | SAW REST, MCP get, UI detail page | Security | **Documented** / **Observed in SAW UI** |
| Targets per agent | `GET /scanning-agents/{id}/targets/` | Security | **Documented** |
| Scan record: status, profile, severity counts | SAW REST, MCP, UI | Dev Team, audited by Security | **Documented** / **Source-reviewed** |
| Coverage: endpoints CSV archived with the CI run | `GET /targets/{id}/scans/{scan_id}/endpoints/` | Dev Team, sampled by Security | **Documented**; columns **To validate in pilot** |
| SAW user-action audit log (who created, changed or deleted agents, targets, scans) | Settings, Audit Log, CSV export (Users, Start date, End date in UTC, Export). No API known: `<SAW_BASE_URL>/<AUDIT_LOG_ENDPOINT>` if your tenant documents one. | Security (needs the Audit Log permission, held by SecOps) | **Observed in SAW UI** |
| Firewall flows to API and hub | Azure Firewall logs | Security, network | **Documented** (Microsoft) |
| VM and container logs (mode line, markers, failure lines) | Azure Monitor Agent with a data collection rule | Security | **To validate in pilot** |
| Key Vault secret access, role assignments, VM changes | Azure diagnostic and activity logs | Security | **To validate in pilot** |
| Change records: tag, digest, previous tag, rotation date, who confirmed online | Change ticket | Security | Decision |

**Audit-log routine (manual, because the UI exports CSV only).** Export the CSV on a schedule `<AUDIT_EXPORT_INTERVAL>` for all users, store it in the evidence archive with the export date, and review agent, target and role changes against the agent and target registers. Because the export is manual, treat the Azure activity log and the scheduled `GET /scanning-agents/` reconciliation (S5.3, Option 2) as the automated controls.

Click path: **Settings > Audit Log**, set Users, Start date and End date (UTC), click **Export**. The audit log is a CSV export only.

> Screenshot not yet captured: the downloaded audit-log CSV opened in a viewer (columns only, optional evidence of the export format; redact all user data).

**Never log the token.** Run `grep -c -F -f <TOKEN_FILE_PATH>` against container and shipped logs. It prints a count, and the count must be 0. Never run `docker inspect`, plain `docker compose config`, `env`, `printenv` or reads of `/proc/<pid>/environ`. Never raise the debug level. If the token appears anywhere, rotate it. Do not try to prove it did not leak.

## 4.7 Failure recovery

| Failure | Response | Evidence |
|---|---|---|
| Container crash or lost tunnel | `restart: unless-stopped`, and the kernel watchdog restarts after about 190 s without a handshake | **Source-reviewed** |
| VM reboot or Azure maintenance | Docker enabled at boot, the WireGuard module persisted, run mode re-checked | **To validate in pilot** (P14, P15) |
| VM lost | Rebuild from IaC and reuse the **same** Key Vault token so the agent ID and target links stay. Never run old and new VMs at the same time. | **To validate in pilot** (T-DR-1) |
| Region or segment outage | Optional cold standby: a separate agent with its own token in a peer region or segment, plus a scripted bulk re-link. A documented HA pattern does not exist. | Decision; HA **To validate in pilot** |
| Token compromise | Recreate rotation, below | **To validate in pilot** |
| SAW hub or API unavailable | Nothing to fix on the VM. Check status and wait. | Decision (process) |
| Wrong credential in env file | Replace and recreate the container | **Source-reviewed** |
| Failed onboarding of a team | Remove the team from the restriction, close the NSG rule, unassign the agent from the target | Decision |

**Token rotation (recreate pattern).** Create a new agent, start it, confirm it online. Bulk re-link targets with `GET /scanning-agents/{id}/targets/` then `PATCH /targets/{id}/` (or the UI bulk action **Assign scanning agent**). Run a smoke scan. Delete the old agent **last** (the UI has **Delete agent** on the detail page). Disable the old Key Vault secret version. Regenerating a token on the same agent is only for after P11 has passed, because the effect on the old token is not documented. Re-linking another team's targets needs a Security key with that permission (**To validate in pilot**). Cadence `<ROTATION_INTERVAL>` and immediately after any exposure.

**Decommission.** List linked targets and notify owners. Re-link or unlink every target and pause schedules. Stop and remove the container with `docker compose down` (no recursive deletes, and never `rm -rf`). Delete the agent in SAW last (effect: P12). Disable the Key Vault secret. Close the firewall rules and delete the VM through IaC. Keep logs for `<LOG_RETENTION>`.

**Upgrade and rollback.** Review monthly against the public release notes. Order: pilot agent, non-production, production. Announce the window, because scans fail while the agent restarts. Steps: pull, check the digest, recreate, wait 4 minutes, confirm `online: true` and the expected `agent_version`. Rollback: set the previous tag and digest back. The agent ID and token should not change. **To validate in pilot** (P16)

## 4.8 Decision list and open items

| # | Decision | Recommendation | Owner |
|---|---|---|---|
| CD1 | Tenancy model | A plus C, with B as an exception | Security leadership |
| CD2 | First-wave segments and tiers | One non-production segment for the pilot | Security, cloud |
| CD3 | RBAC split and SAW role mapping | Security: SecOps or a custom role. Dev Teams: Developer plus team scoping (Section 1.4) | Security, SAW tenant admin |
| CD3a | How Dev Teams register targets (Developer lacks Create Target) | B or C in the pilot, A after T-RBAC-1 and T-RBAC-2 pass (Section 1.4.2) | Security leadership, SAW tenant admin |
| CD4 | Production scanning policy | Non-production by default. Production needs written approval from Security and the application owner. | Security leadership |
| CD5 | Egress control and TLS-inspection bypass | Azure Firewall FQDN network rules, bypass inspection | Network |
| CD6 | Kernel or userspace mode | Kernel, with an explicit userspace fallback | Security |
| CD7 | Image policy | Pin tag plus digest, monthly review, canary order | Security |
| CD8 | Token rotation interval and pattern | `<ROTATION_INTERVAL>`, recreate pattern | Security |
| CD9 | IaC tool and repository | `<IAC_TOOL>`, `<IAC_REPO>` | Platform |
| CD10 | Naming and tags | Section 1.5 | Security |
| CD11 | Scaling thresholds | `<CPU_THRESHOLD>`, `<SCAN_WAIT_SLA>`, set after P20 | Security |
| CD12 | Log sink and retention | `<LOG_SINK>`, `<LOG_RETENTION>`, `<AUDIT_EXPORT_INTERVAL>` | Security |
| CD13 | Disaster recovery posture | Rebuild from IaC. Cold standby optional. | Security |
| CD14 | Agent-creation control | Keep Scanning Agent Management with SecOps only. Detect any other creation by inventory reconciliation. | Security, SAW admin |
| CD15 | Per-team target quota | Set a Target quota for each Dev Team (Teams page) | Security |

**Items that must stay placeholders until confirmed in your tenant:** the exact permission that `POST /scanning-agents/` and `.../generate/` need (P13); API-key scoping to a team; effect of team restriction (T-RBAC-1, T-RBAC-2); `PATCH` of `teams` and the Edit agent team control; the `teams` value shape; whether Developer can assign an agent; concurrent scans per agent, throughput and licence limits; any audit-log API (`<AUDIT_LOG_ENDPOINT>`); any HA pattern, two agents on one VM, token reuse on a rebuilt VM (T-DR-1); the effect of regenerating a token (P11) and deleting an agent (P12); supported Linux distributions and kernel-mode guidance; tag immutability; the endpoints CSV layout; the label and teams routes (`<LABEL_ENDPOINT>`, `<TEAMS_ENDPOINT>`); SAW rate limits; IaC module code; costs. **Do not invent** a SAW VM-provisioning or fleet endpoint, a console "regenerate token" button, or MCP tools for agent create, delete or generate, schema upload, coverage, domain verification or audit log.

---

Back to the short version: [saw-farcaster-deployment-tldr.md](saw-farcaster-deployment-tldr.md).
