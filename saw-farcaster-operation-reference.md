# Objective & Governance Model

This reference describes how the Central Security Team manages, audits and runs the lifecycle of Snyk API & Web (SAW) Farcaster scanning-agent VMs on Linux in Azure, which it provides as shared scanning infrastructure to **all** Development Teams. The short action card is [saw-farcaster-operation-tldr.md](./saw-farcaster-operation-tldr.md). Read this file for detail: governance, diagrams, parameterized prompts with error handling, full request and response examples, troubleshooting and architectural decisions.

> **Pilot validation notice.** Linux and Azure commands and every Claude in Chrome prompt in this file are **To validate in pilot**. None has been run in your environment. Substitute your values for every angle-bracket placeholder: `<SAW_BASE_URL>` is your tenant's SAW API base URL, `<SAW_CONSOLE_URL>` is the web console address, `<SAW_API_KEY>` is a Security Team API key. Where the sources name no route or control, this file shows a `<PLACEHOLDER>` or `[UI ...]` marker: substitute your own value and confirm it in your tenant.

## Evidence labels

| Label | Meaning |
|---|---|
| **Documented** | Stated in public SAW documentation, the public agent repository, the public API reference or Microsoft documentation. |
| **Source-reviewed** | Read in public source code (agent v3.0.79, SAW MCP server 1.3.0). Not run on Linux. |
| **Observed in SAW UI** | Seen live in a SAW tenant with Claude in Chrome. The label text, menu names and fields can be used as exact selectors. |
| **To validate in pilot** | A recommendation, inference or proposed command not yet run in your environment. |
| **Customer decision** | A design choice this file proposes. The sources do not settle it, so you must confirm it. |

## Operational objectives

| ID | Objective | Success measure |
|---|---|---|
| O1 | Fleet health check | Every agent `online: true`, `fallback: false`, `agent_version` equal to the pinned tag |
| O2 | Dev Team onboarding and offboarding | Each team's targets are in the target register, labelled `team-<TEAM_SLUG>`, assigned to a permitted agent; offboarded teams leave no linked targets |
| O3 | Coverage evidence | Each team has a recent scan whose endpoints CSV shows a 2xx row per expected route |
| O4 | Image upgrade and rollback | Pinned tag plus digest recorded; agent ID unchanged; rollback is one edit |
| O5 | Token rotation | Rotation within `<ROTATION_INTERVAL>`; old agent deleted last; old secret version disabled |
| O6 | Audit and reconciliation | Weekly agent and target reconciliation; monthly audit-log CSV archived; no unregistered agent |
| O7 | Incident and token-leak response | Rotation started on suspicion, without trying to prove the leak did not happen |
| O8 | Decommission and DR | Targets re-linked before deletion; a lost VM can be rebuilt from IaC with the same token |

## Principles that never change

1. **Two planes, two credentials.** The agent token lives only on the VM, read from Key Vault. SAW API keys live only on workstations or in CI, never on the VM. If the API key is put where the agent token belongs, the agent fails with `invalid base58 digit`. **Documented** / **Source-reviewed**
2. **SAW cannot provision VMs.** No SAW API builds or manages VMs. VMs are built and changed only with Azure CLI or infrastructure as code (IaC). The SAW side has agent, target, team and scan objects only. A VM or fleet endpoint is not in the sources and must not be invented.
3. **The network is the security boundary, not SAW.** A Farcaster agent forwards scan traffic to whatever its container network can reach. Restricting an agent to teams is an access control inside SAW, not network isolation. **To validate in pilot**
4. **One container per agent token, one agent per VM.** **Documented** (single replica) / **Customer decision**. Never run a second container with the same token.
5. **A human approves each scan start.** Coverage is proven with the endpoints CSV, never with "zero findings". **Documented**

## RBAC boundaries: Security Team versus Development Team

The Security Team owns everything that can widen what a scan can reach: the VM, the network, the image, the agent object and its token, and which teams may use each agent. The Development Teams own everything about their own applications: targets, schemas, authentication, scans, findings and coverage evidence. **Customer decision**

**Why the split fits the tools.** The agent token is shown once at creation. The MCP server has no tool to create agents, generate tokens or delete agents, but it covers the target, scan and finding workflow (**Source-reviewed**). Security therefore uses the UI or REST for the agent lifecycle, and Dev Teams use MCP, REST or the UI for their own work.

### Built-in roles (Observed in SAW UI)

| Built-in role | What the Roles page shows | Use in this model |
|---|---|---|
| **SecOps** | Everything except billing, including Scanning Agent Management, Audit Log, Role Management, Team Management, User Management, Create Target and Delete Target | Security Team operators |
| **Developer** | Start Scan, Change Target Settings, Change Finding State, View Target, Domain Management. **No** Create Target, **no** Scanning Agent Management, **no** Audit Log | Dev Team members |
| **Admin**, **Owner** | Tenant administration (Owner is the tenant owner) | Break-glass and tenant administrators only |
| **Billing** | Billing only | Finance, not part of this model |

The Roles page also has a **Custom** tab for custom roles.

![Built-in roles tab listing Admin, Billing, Developer, Owner and SecOps](./images/04-roles-built-in-admin.jpg)

*Figure 1. Built-in roles (Observed in SAW UI).*

![Roles page with the Custom tab selected](./images/03-roles-custom-tab.jpg)

*Figure 2. Custom roles tab (Observed in SAW UI). A custom role can add Create Target to a Developer-like role.*

> **Decision: Developer cannot create targets.** The Developer role has no Create Target, which conflicts with Dev Teams "registering their own internal targets". Options: (A) Security registers each target on behalf of a team using SecOps, and the Dev Team then edits settings, assigns the agent and scans; (B) a custom role that equals Developer plus Create Target, assigned to Dev Team leads; (C) give team leads SecOps. A is the safest and slowest; B is the recommended default because it keeps Scanning Agent Management and Audit Log with Security; C is not recommended because SecOps also manages agents, roles and users. **Customer decision**

### Responsibility matrix

| Activity | Security Team | Dev Team | SAW object or Azure resource | Channels | Evidence |
|---|---|---|---|---|---|
| Resource group, VNet, subnet, NSG, route to firewall | Owns | Requests access for its target ranges | Azure | Azure CLI or IaC only | **Documented** (Microsoft) |
| Egress rules (API and hub hostnames, UDP and TCP 443), TLS-inspection bypass | Owns, with the network team | none | Azure Firewall | Azure CLI or IaC | **Documented** |
| Outbound rules to each team's target CIDR | Owns, approves each request | Requests (CIDR, ports, DNS names) | Azure | Azure CLI or IaC | **To validate in pilot** |
| Image approval (`<PINNED_TAG>` plus `<PINNED_DIGEST>`), monthly review | Owns | Is told about maintenance windows | Container image | n/a | **Documented** (registry); policy is a **Customer decision** |
| VM build, patching, reboot windows, Docker, compose template | Owns | No VM login, no `docker` group | Azure VM | Azure CLI, IaC | **To validate in pilot** |
| Create the agent, read its token once, store it in Key Vault | Owns (SecOps role; Key Vault Secrets Officer) | Never sees the token; **no** Scanning Agent Management | Agent, Key Vault secret | MCP: no tool. REST: documented, not yet run (P13). UI: **Observed in SAW UI** | **Documented** / **Source-reviewed** |
| Restrict the agent to teams | Owns | Asks for its team to be added | Agent scope | MCP: no tool. REST `POST` and `PATCH /scanning-agents/` take `teams`. UI: checkbox "Restrict scanning agent's scope to selected teams" and **Edit agent** | **Documented**; `PATCH` updating `teams` is **To validate in pilot** |
| Agent health | Owns monitoring and alerts | Reads before starting a scan | Agent record | MCP get and list, REST, UI | **Documented** / **Source-reviewed** |
| Rotate token, upgrade, roll back, decommission | Owns | Accepts or performs a bulk re-link | Agent, targets | MCP: no tool. REST and UI | **Documented** endpoints; effects **To validate in pilot** (P11, P12) |
| Teams, users, roles | Owns (SecOps, Admin or Owner) | none | Teams, users, roles | UI (Settings: Users, Roles, Teams), REST. MCP: list and get teams, get user | **Observed in SAW UI** |
| Per-team target quota | Sets on the Teams page | Works within it | Team | UI | **Observed in SAW UI** |
| Register an internal target | Sets policy, keeps the approved-target register | Owns once permitted (see the Create Target decision) | Target | MCP, REST, UI | **Documented** / **Source-reviewed** |
| Assign the agent to a target | Checks it against the register | Owns, for agents its team may use | Target `scanning_agent.id` | MCP `probely_update_target`, REST `PATCH /targets/{id}/`, UI bulk action **Assign scanning agent** | **Source-reviewed**; whether team restriction blocks assignment by others is **To validate in pilot** |
| Label a target with the owning team | Sets the convention | Applies it | Target label | MCP, REST, UI | **Source-reviewed** |
| Schema, authentication, domain verification | none (sets no-production-identity policy) | Owns (Developer has Domain Management and Change Target Settings) | Target | REST, UI. MCP unreliable for schema upload; no MCP tool for verification | **Documented** / **Source-reviewed** |
| Approve a scan start | Approves production scans in writing | A named approver approves non-production scans | Scan | n/a (process) | **Documented** (human gate); approver is a **Customer decision** |
| Start, stop a scan | May stop any scan in an emergency (SecOps) | Owns for its targets (Developer can Start Scan) | Scan | MCP, REST, UI | **Documented** / **Source-reviewed** |
| Triage findings | Oversees risk acceptance | Owns (Developer can Change Finding State) | Finding | MCP, REST, UI | **Observed in SAW UI** |
| Coverage evidence (endpoints CSV) | Audits it | Produces it, gates CI on it | Scan endpoints | REST, UI. MCP: no tool | **Documented** |
| Audit log | Owns (Audit Log permission) | none (Developer has no Audit Log) | Audit log | UI CSV export only | **Observed in SAW UI** |

Never claim that an API key can be limited to one team: the sources do not say so. Treat API-key scoping as a placeholder to verify in your tenant. If Dev Team users cannot be stopped from creating agents in your tenant, the control is detection: the weekly inventory in O6. With the roles above, Developer lacks Scanning Agent Management, which removes the main path.

```mermaid
flowchart LR
    subgraph SEC["Central Security Team (SecOps)"]
        S1["Azure IaC: VNet, subnet, NSG, firewall rules, VM build"]
        S2["Image approval: pinned tag plus digest"]
        S3["SAW agent object: create, team scope, rotate, delete"]
        S4["Key Vault: agent token custody"]
        S5["Fleet monitoring, audit log export"]
    end
    subgraph DEV["Development Team (Developer or custom role)"]
        D1["Register target"]
        D2["Assign permitted agent, label target with team"]
        D3["Upload schema, configure test identity"]
        D4["Approve and start scan"]
        D5["Triage findings, endpoints CSV coverage gate"]
    end
    S1 --> VM["Farcaster VM"]
    S3 --> AG["SAW agent"]
    S5 -. "read only" .-> AG
    VM -. "outbound tunnel" .-> AG
    D1 --> TG["SAW targets, scans, findings"]
    D2 --> TG
    D3 --> TG
    D4 --> TG
    D5 --> TG
    TG -. "scanning_agent.id" .-> AG
```

### What restriction to teams does and does not give

| Claim | Status |
|---|---|
| An agent can be created with an optional team restriction. The UI dialog has the checkbox "Restrict scanning agent's scope to selected teams" and a team select. `POST /scanning-agents/` takes `teams` | **Documented** / **Observed in SAW UI** |
| Restriction limits which teams can assign the agent to their targets | **To validate in pilot** (T-RBAC-1: a user outside the team tries to assign the agent) |
| Restriction hides other teams' targets, scans or findings from each other | Not in sources. Verify in your tenant |
| Restriction applies the same way across UI, REST with a team member's key, and MCP | **To validate in pilot** (T-RBAC-2) |
| Restriction limits which hosts or IP ranges the agent will scan | **No.** Destinations come from the target URL and the agent's network reach. Control them with NSG and firewall rules |
| Restriction protects Azure platform addresses (`169.254.169.254`, `168.63.129.16`) | **No.** Use pilot test P17 and a host rule (for example in the `DOCKER-USER` chain). **To validate in pilot** |

## Change management

| Change class | Examples | Approval | Window and notice | Evidence to record |
|---|---|---|---|---|
| Standard | Add a team to an agent; register a target in the register; read-only audits | Security on-call, per the request form | None | Register update |
| Normal | Image upgrade or rollback; token rotation; firewall rule for a new CIDR; resize | Change ticket approved by `<CHANGE_APPROVER>` | Announce the window to every team on the agent. Scans through an agent fail while it restarts | Tag, digest, previous tag, rotation date, who confirmed the agent online |
| Emergency | Token-leak rotation; stop a scan against a wrong host; stop a VM | Security on-call, ticket raised after | Notify teams as soon as possible | Incident record: time of exposure, time the old token was retired |
| Production scanning | Any scan on a production tier | Written approval from Security and the application owner (**Customer decision**) | Agreed window | Approval attached to the scan record |

Upgrade order: pilot agent, then non-production agents, then production agents. **Customer decision**

## Prerequisites

| Prerequisite | Detail |
|---|---|
| Agent register | List mapping agent ID, name, VM, segment, tier, teams, tag and digest. **Customer decision** |
| Target register | Approved target CIDRs and owners per agent. **Customer decision** |
| SAW access for Security | SecOps role (or equivalent custom role) and an API key held on a workstation or in CI, never on a VM |
| SAW access for Dev Teams | Developer role or a custom role (see the Create Target decision) |
| Key Vault roles | Security holds Key Vault Secrets Officer; each VM's managed identity holds Secrets User on one secret only. Role names **To validate in pilot** |
| VM access | Azure Bastion with Entra login (`<AZURE_ACCESS_METHOD>`). Dev Teams have no VM access |
| Operator tools | `curl` 7.55 or later, `jq`, Azure CLI, optionally the SAW MCP server (reviewed version 1.3.0) and Claude in Chrome |
| Naming and tags | Agent `fc-<ENV_TIER>-<SEGMENT>-<NN>`; VM `vm-saw-fc-<ENV_TIER>-<SEGMENT>-<NN>`; secret `saw-fc-<ENV_TIER>-<SEGMENT>-<NN>-token`; label `team-<TEAM_SLUG>`. **Customer decision** |
| Azure tags | `service=saw-farcaster`, `owner=<SECURITY_TEAM_ID>`, `env=<ENV_TIER>`, `segment=<SEGMENT>`, `saw-agent-id=<AGENT_ID>`, `image-tag=<PINNED_TAG>`, `cost-center=<COST_CENTER>`. The token must never appear in a name, tag or label |
| Tenancy | Default: one agent and VM per network segment and environment tier, restricted to the owning teams. Escalate to a dedicated agent, VM and subnet for isolation. **Customer decision** |

---

# Detailed System & Sequence Visuals

## Component interactions

```mermaid
flowchart TB
    subgraph OPS["Security operator workstation or CI"]
        MCP["SAW MCP server: list and get agents, targets, scans"]
        REST["REST client: cURL with SAW API key"]
        CHR["Claude in Chrome: browser session"]
    end
    subgraph SAWP["SAW control plane"]
        API["SAW API"]
        UI["SAW web console"]
        HUB["Regional hub: tunnel endpoint"]
        OBJ["Objects: agents, targets, teams, scans, findings, audit log"]
    end
    subgraph AZ["Azure: private subnet, no public IP"]
        VM["Farcaster VM: Docker, one agent container"]
        KV[("Key Vault: one secret per agent")]
        FW["Azure Firewall: hostname network rules"]
        LOG["Azure Monitor Agent: data collection rule"]
    end
    DEVS["Development Teams: MCP, REST or UI"]
    TGT["Internal targets: approved CIDRs only"]
    MCP --> API
    REST --> API
    CHR --> UI
    UI --> API
    API --> OBJ
    DEVS --> API
    KV -. "managed identity reads one secret" .-> VM
    VM --> FW
    FW -. "UDP and TCP 443 outbound" .-> HUB
    FW -. "HTTPS to regional API hosts" .-> API
    HUB --> OBJ
    VM --> TGT
    VM --> LOG
```

## Network and security boundaries

```mermaid
flowchart LR
    subgraph INTERNET["Internet and SAW cloud"]
        APIH["API hosts: api.eu, api.us, api.au"]
        HUBH["Regional hub hosts"]
        REG["Registry hosts"]
    end
    subgraph HUBVNET["Azure hub network"]
        AFW["Azure Firewall: DNS proxy on, TLS inspection bypassed for SAW hosts"]
    end
    subgraph SPOKE["Spoke VNet: agent subnet per segment and tier"]
        NSG["NSG: explicit deny inbound, outbound only to approved CIDRs and firewall"]
        VMX["Farcaster VM: no public IP, bridge network, no host networking"]
    end
    subgraph APPNET["Application networks"]
        TEAMA["Team 1 approved CIDRs"]
        TEAMB["Team 2 approved CIDRs"]
        BLK["Not approved: other ranges, Azure platform addresses"]
    end
    VMX --> NSG
    NSG --> AFW
    AFW -. "443 outbound only" .-> APIH
    AFW -. "UDP 443, TCP 443" .-> HUBH
    AFW -. "pull" .-> REG
    NSG --> TEAMA
    NSG --> TEAMB
    NSG -. "deny" .-> BLK
```

Boundary rules (all **To validate in pilot** unless labelled): no inbound traffic, with an explicit deny rule because the default `AllowVNetInBound` would otherwise admit VNet traffic (**Documented**, Microsoft); outbound only to approved target CIDRs and the firewall path; deny the rest before the default `AllowInternetOutBound`; hostname network rules at the firewall for the API and hub hosts, including `hub.farcaster.probely.com` for the tunnel (**Documented** / **Observed in SAW UI** banner); TLS inspection bypassed for those hosts; target owners allow the VM's private IP as the source.

## Agent state transitions (online, fallback, offline)

```mermaid
stateDiagram-v2
    state "Starting (wait up to 4 minutes)" as Starting
    state "Online over UDP (online true, fallback false)" as OnlineUDP
    state "Online over TCP (online true, fallback true)" as OnlineTCP
    state "Offline (online false)" as Offline
    state "Crash loop (container restarting)" as Crash
    state "Stopped by operator" as Stopped
    [*] --> Starting: container created
    Starting --> OnlineUDP: UDP 443 reachable
    Starting --> OnlineTCP: UDP blocked, TCP fallback
    Starting --> Offline: no handshake after 4 minutes
    OnlineUDP --> OnlineTCP: UDP path lost
    OnlineTCP --> OnlineUDP: UDP path restored after restart
    OnlineUDP --> Offline: handshake older than 190 s, watchdog exits 1
    OnlineTCP --> Offline: handshake lost
    Offline --> Starting: restart policy unless-stopped
    Offline --> Crash: repeated start failures
    Crash --> Starting: root cause fixed, recreate
    OnlineUDP --> Stopped: docker stop
    OnlineTCP --> Stopped: docker stop
    Stopped --> Starting: docker start
    Offline --> [*]: agent deleted in SAW
```

The console shows **Connected over UDP**, **Connected over TCP (UDP recommended)** and Disconnected. "Connected over UDP" means the agent "has worked within the last 180 seconds". **Documented**. The 190-second watchdog and exit-1 restart are **Source-reviewed**. The TCP banner text and the **Network requirements** link are **Observed in SAW UI**.

## Token rotation sequence (recreate pattern)

```mermaid
sequenceDiagram
    autonumber
    participant Op as Security operator
    participant SAW as SAW (REST or UI)
    participant KV as Key Vault
    participant VM as New agent VM or container
    participant Old as Old agent
    participant DT as Dev Teams
    Op->>SAW: Create new agent (POST /scanning-agents/ or UI Add agent)
    Op->>SAW: Generate token (POST .../generate/ or UI Generate, shown once)
    SAW-->>Op: Token (never printed, never pasted into chat)
    Op->>KV: Store as new secret version
    KV-->>VM: Managed identity reads the secret into a 0600 file
    VM->>SAW: Fetch configuration, open tunnel
    Op->>SAW: Confirm new agent online and fallback false
    Op->>SAW: GET old agent targets
    loop Each linked target
        Op->>SAW: PATCH target scanning_agent to new agent ID
    end
    Op->>DT: Announce the new agent ID
    DT->>SAW: One small approved smoke scan per target
    SAW-->>Op: Scan reaches completed
    Op->>Old: Stop the old container
    Op->>SAW: DELETE old agent (last)
    Op->>KV: Disable the old secret version
```

## Upgrade and rollback flow

```mermaid
flowchart TD
    S["New tag reviewed against release notes"] --> R["Record current tag and digest as the previous version"]
    R --> N["Announce window to teams on this agent"]
    N --> P["docker pull new tag: running container is not changed"]
    P --> D{"Digest equals the approved digest?"}
    D -->|"no"| STOP["Stop: do not deploy. Raise with Snyk"]
    D -->|"yes"| W{"A scan is running on this agent?"}
    W -->|"yes"| X["Wait, or stop the scan in SAW first"]
    W -->|"no"| U
    X --> U["Edit image tag and digest in compose, docker compose up -d recreates the container"]
    U --> V["Wait up to 4 minutes, read run mode and ready marker"]
    V --> O{"online true, agent_version as expected, agent ID unchanged?"}
    O -->|"yes"| OK["Record new tag and digest in change record, update the agent register"]
    O -->|"no"| RB["Rollback: set previous tag and digest, docker compose up -d"]
    RB --> V2["Confirm online true"]
    V2 --> SU["Open a support case with token-free logs"]
```

## Onboarding and offboarding sequence

```mermaid
sequenceDiagram
    autonumber
    participant DT as Dev Team
    participant ST as Security Team
    participant NET as Azure network
    participant SAW as SAW
    DT->>ST: Request: hostnames, CIDRs, ports, tier, named approver
    ST->>ST: Map to an existing agent, or decide to build one
    ST->>NET: Open outbound rules and internal DNS for target ranges
    ST->>SAW: Add the team to the agent scope
    ST->>NET: Test reachability from a throwaway container on the agent network
    ST-->>DT: Agent name and ID, label team-TEAM_SLUG
    DT->>SAW: Register target, assign agent, label
    DT->>SAW: Upload schema, configure non-production identity
    DT->>SAW: First approved api_normal scan
    DT->>ST: Endpoints CSV evidence
    ST->>ST: Record the target in the register
    Note over DT,ST: Offboarding reverses this: DT unlinks or moves targets, ST removes the team, closes rules, updates the register
```

## Troubleshooting decision tree

```mermaid
flowchart TD
    A["Agent not online in SAW"] --> B{"Container up? docker ps -a"}
    B -->|"Exited or Restarting"| C{"Last log line?"}
    C -->|"invalid base58 digit"| C1["API key put where the agent token belongs. Use the agent token"]
    C -->|"x509 unknown authority"| C2["TLS inspection on the config download. Bypass inspection, or set SSL_CERT_FILE and FARCASTER_CUSTOM_CA"]
    C -->|"Unknown FARCASTER_TRANSPORT"| C3["Typo in the value. Use auto, udp, tcp or ws"]
    C -->|"HTTP_PROXY cannot be set to localhost"| C4["Loopback proxy rejected. Use a non-loopback address"]
    C -->|"Connection to Probely seems down"| D
    B -->|"Up"| D{"Mode marker seen?"}
    D -->|"kernel: Running... / user: Agent successfully started"| E{"online false in SAW?"}
    D -->|"neither after 4 minutes"| F["Egress problem or mode fallback: see the troubleshooting table"]
    E -->|"yes, handshake stale"| F
    E -->|"yes, handshake recent"| I["Check region: API host and token region, set FARCASTER_API_URL"]
    E -->|"no, online true"| H{"fallback true?"}
    H -->|"yes"| J["UDP 443 blocked: tunnel on TCP. Ask the network team to allow UDP 443 to the hub"]
    H -->|"no"| K["Agent healthy. If scans fail, check target reachability, assignment, schema, authentication"]
```

---

# Step by Step Comprehensive Implementation User Guide (3 Execution Channels)

## Shared setup for all operations

| Channel | Use it for | Known gaps |
|---|---|---|
| **Option 1: AI agent prompts (SAW MCP)** | Interactive, read-only inventory, health and coverage-adjacent reports | **No MCP tool exists** for creating an agent, generating a token, deleting an agent, changing agent teams, reading connection stability, fetching the endpoints CSV, reading the audit log, or domain verification. MCP 1.3.0 reads agents with `probely_list_scanning_agents` and `probely_get_scanning_agent` only. `probely_get_target_settings` returns 404 (use `probely_get_target`). A refused scan start can crash with `'str' object has no attribute 'update'`. **Source-reviewed** |
| **Option 2: REST API (cURL)** | Automation, rotation, bulk re-link, reconciliation | Create-agent and generate are **Documented** but never run; permissions unknown (P13). The teams-listing path and an audit-log path are not in the sources: use `<SAW_BASE_URL>/<TEAMS_PATH>` and `<SAW_BASE_URL>/<AUDIT_LOG_API_IF_AVAILABLE>` as placeholders |
| **Option 3: SAW Web UI (Claude in Chrome)** | When neither MCP nor an API key is available; audit-log CSV export | Menu names and fields marked **Observed in SAW UI** are exact. Controls marked `[UI ...]` are placeholders |

**REST setup (once per shell, on a workstation or CI runner, never on the VM):**

```bash
umask 077
read -rs -p 'SAW API key: ' SAW_KEY_IN; echo
printf 'Authorization: JWT %s\n' "$SAW_KEY_IN" > "$HOME/.saw-auth-header"
unset SAW_KEY_IN

SAW_BASE_URL="<SAW_BASE_URL>"   # substitute your tenant API base
CURL_CA=()                      # only behind TLS inspection: CURL_CA=(--cacert <COMBINED_CA_BUNDLE_PATH>)
saw() { curl -sS "${CURL_CA[@]}" -H "@$HOME/.saw-auth-header" "$@"; }   # curl 7.55 or later

# Key and tenant check (read-only). Counts of 0 for both usually mean the wrong tenant or key.
saw "$SAW_BASE_URL/scanning-agents/" | jq '{agents: .count}'
saw "$SAW_BASE_URL/targets/"         | jq '{targets: .count}'
```

Every example below shows `-H "Authorization: JWT <SAW_API_KEY>"` so each command is self-describing. In practice use the `saw` function so the key never appears on a command line, and revoke the key when finished.

**Claude in Chrome safety rules (every session):**

- Start read-only. Report what you see before changing anything.
- Stop before Generate, Save, Delete agent, Delete target, Assign scanning agent, Change access scope, Export and Start Scan, and wait for my written "yes".
- Never read, copy, screenshot or repeat a token, password, API key or `Authorization` value. If a pop-up shows one, I close it myself.
- If the tenant, organization or page title is not the one I named, stop.

**Session-state and fallback notes (Claude in Chrome):**

| Consideration | Handling |
|---|---|
| Session expiry | If a login page appears mid-task, stop. Do not enter credentials. The human signs in, then the prompt resumes from the last verified page |
| Wrong tenant | Verify the tenant name in the page chrome before step 1. Stop on mismatch |
| Multiple tabs | Use one tab for SAW. Do not keep a token pop-up open in any tab |
| Page not fully loaded | Wait until the list shows rows or an empty-state message. Do not act on a partial list |
| Screenshots | No screenshot while a token pop-up is open. Use save_to_disk, and redact tenant, agent and target names, IDs and hostnames before storing |
| Destructive controls | Always stop before the confirmation click, even if the prompt seems to authorise it |
| Stale view | After any change, reload and verify instead of trusting the previous view |
| UI and REST disagree | Trust neither. Re-read both after 2 minutes |

**How these screenshots were captured, and how to refresh them.** Every image under `./images/` was captured live from a SAW tenant with Claude in Chrome and is already redacted (generic example names, IDs and emails). Any refreshed capture must be redacted the same way (tenant name, user names and emails, agent names and IDs, target names and hostnames) before it is stored or shared, and never taken while a token pop-up is open. A screen with no image carries a visible line `> Screenshot not yet captured: <screen>`, so gaps are explicit. Refresh prompt (read-only):

> "Confirm the tenant is `<TENANT_NAME>`. Navigate to `<SCREEN>`. Do not click anything except navigation and tabs. Take one screenshot with save_to_disk to `<CAPTURE_FILE_NAME>`. Redact tenant name, user names and emails, agent names and IDs, target names and hostnames before saving or sharing. Report only what the screen shows. Do not open any pop-up that shows a token."

**HTTP status codes (all REST examples):**

| Status | Meaning in this guide | Action | Source |
|---|---|---|---|
| `200` | Successful read or update | Check the fields, re-read after a write | **Documented** |
| `201` | Created (for example a new agent or target) | Record the new ID | **Documented** |
| `204` | Successful `DELETE /scanning-agents/{id}/`, no body | Disable the secret, update registers | **Documented** |
| `400` | Validation error, for example `Set the API schema before starting a scan` or `Scan profile 'lightning' not allowed on 'api' targets` | Fix the body or profile; do not retry unchanged | **Documented** / **Source-reviewed** |
| `401` | Missing or invalid key. Exact body **To validate in pilot** | Replace the key; do not loop | **To validate in pilot** |
| `403` | Read-only key, key for the wrong tenant, or the role lacks the permission (for example Developer on agent management) | Use a key and role with the permission for the right tenant, or use the UI | **Source-reviewed** / **Observed in SAW UI** |
| `404` | Wrong ID, deprecated route, or an already deleted object | Re-check the ID; after a DELETE it can mean already gone | **Source-reviewed** |
| `429` or `5xx` | Not described in the sources. Treat as transient | Back off 5 s, 15 s, 45 s; retry reads; for a write, read the state first | Verify in your tenant |

**Idempotency and retry rules (Customer decision, To validate in pilot):**

| Call | Safe to repeat? | Rule |
|---|---|---|
| `GET` anything | Yes | Retry with back-off (5 s, 15 s, 45 s) |
| `PATCH /targets/{id}/` with `scanning_agent` | Yes, same payload | Re-read the target after a retry and confirm one result |
| `PATCH /scanning-agents/{id}/` with `teams` | Same payload converges | Send the full intended list, then re-read |
| `POST /scanning-agents/` | **No.** Each call may create another agent | `GET /scanning-agents/` and look for the name first. Never blind-retry |
| `POST /scanning-agents/{id}/generate/` | **No.** A second call may produce another token; old-token behaviour is undocumented (P11) | Never retry automatically. If the response is lost, treat the first token as unknown and decide with the ticket owner |
| `DELETE /scanning-agents/{id}/` | Not assumed | A repeat may return `404`. Confirm with a `GET` |
| `POST /targets/{id}/scan_now/` | **No.** Each call starts a scan | Human gate each time |
| `POST /targets/` | **No.** With `duplicate_check=false` a repeat creates a duplicate target | Search by URL first |

---

## O1. Objective & Governance Model: fleet health check

**Objective.** Confirm every agent is `online: true`, `fallback: false` and on the pinned version, daily. **Owner:** Security (SecOps). **Dev Teams** read agent status before starting a scan. **Change class:** standard (read-only).

| Console (Observed in SAW UI) | API | Meaning |
|---|---|---|
| Connected over UDP | `online: true`, `fallback: false` | Preferred state |
| Connected over TCP (UDP recommended) | `online: true`, `fallback: true` | Scans run but may be slower. Allow UDP 443 to `hub.farcaster.probely.com` and restart the agent |
| Disconnected | `online: false` | Check token, egress, certificates (troubleshooting table) |

**Alert rules (starting points, not Snyk guidance, tune in the pilot):**

| Signal | Rule | Severity |
|---|---|---|
| `online` false | More than 5 minutes | Page |
| Container down, or more than 3 restarts in 15 minutes | Any | Page |
| `fallback` true | Any | Warning, review within a day |
| Run mode differs from intent | Any | Warning |
| `agent_version` differs from the pinned tag | Any | Warning |
| Scheduled scan fails to start | Any | Check the agent first |

The image has **no Docker health check**, so `docker ps` never shows `(healthy)`. Monitor from the SAW side. **Source-reviewed**

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant Op as Security operator
    participant CP as SAW Control Plane
    participant VM as Farcaster VM
    participant Al as Alerting
    Op->>CP: List agents (MCP, REST or UI)
    CP-->>Op: online, fallback, latest_handshake, agent_version
    alt online is false for more than 5 minutes
        Al->>Op: Page
        Op->>VM: Token-safe status check via Bastion
        VM-->>Op: Container status and marker lines only
    else fallback is true
        Op->>Op: Ticket: ask network team for UDP 443 to the hub
    else version differs from pinned tag
        Op->>Op: Plan upgrade (O4)
    end
    Op->>Op: Record exceptions list
```

### Option 1: Advanced parameterized MCP prompt templates

**Template M1: fleet health (parameters `<PINNED_VERSION>`, optional `<AGENT_NAME_PREFIX>`)**

> "Using only the SAW MCP, read-only, call `probely_list_scanning_agents`. Return a table with id, name, `online`, `fallback`, `latest_handshake` and `agent_version`. Sort so that `online` false comes first, then `fallback` true, then any `agent_version` other than `<PINNED_VERSION>`. If `<AGENT_NAME_PREFIX>` is given, include only agents whose name starts with it. End with counts: total, online, offline, on TCP fallback, off-version. Never print a token. If a tool call errors, quote the error verbatim and stop; retry a read at most once; never retry a write. If the list is empty, say this may be the wrong tenant or a key without read access and do not conclude the fleet is empty."

*Expected tool output (Source-reviewed, illustrative shape with placeholders):*

```json
{
  "count": 2,
  "results": [
    {"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true, "fallback": false,
     "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<VERSION>", "agent_os": "<OS>"}
  ]
}
```

**Template M2: single agent drill-down**

> "Using `probely_get_scanning_agent`, read agent `<AGENT_ID>` and report only `online`, `fallback`, `latest_handshake`, `agent_version`, `agent_os`. Say first whether it is online and whether it is on UDP or TCP fallback. If `online` is false, list the next checks in this order: container status on the VM, ready marker, token, egress. If the tool returns a not-found error, say the ID may be wrong or already deleted and stop. Do not change anything."

**Template M3: connection stability.** No MCP tool exists for `GET /scanning-agents/{id}/connection-stability/`. Use REST or the UI. **Source-reviewed**

### Option 2: Full REST API calls (cURL)

**Request 1: list agents (read-only).** Parameters: none required. Pagination parameters are not described in the sources; if `count` exceeds the page size, follow the pagination links your tenant returns.

```bash
# -sS                                   : silent mode, but still print errors
# -H "Authorization: JWT <SAW_API_KEY>" : Security Team API key (SecOps role). In practice use the header file or the saw function from the REST setup so the key never shows on a command line
# -H "Accept: application/json"         : ask for JSON
# URL <SAW_BASE_URL>/scanning-agents/   : lists every agent in the tenant. A GET has no payload
# What to check in the answer           : online == true, fallback == false, agent_version == <PINNED_VERSION>, latest_handshake recent. count 0 usually means the wrong tenant or key
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/"
```

**Sample response (`200`, illustrative shape, placeholders only):**

```json
{
  "count": 1,
  "results": [
    {
      "id": "<AGENT_ID>",
      "name": "fc-np-<SEGMENT>-01",
      "online": true,
      "fallback": false,
      "latest_handshake": "<ISO_TIMESTAMP>",
      "agent_version": "<VERSION>",
      "agent_os": "<OS>",
      "traffic_24h": "<NUMBER>",
      "rx_bytes": "<NUMBER>",
      "tx_bytes": "<NUMBER>"
    }
  ]
}
```

**Status codes and actions:**

- `200`: read the fields and write the exceptions list.
- `401`: key missing or invalid. Replace the key; do not loop.
- `403`: the role lacks Scanning Agent Management, or the key belongs to another tenant. Use a SecOps key for the right tenant.
- `404`: wrong base URL or deprecated route. Re-check `<SAW_BASE_URL>`.
- `429`: rate limited (not described in the sources). Back off 5 s, 15 s, 45 s, then stop and report.
- `5xx`: transient. Retry up to three times, then escalate. Do not page on one failed call.

**Idempotency and retry:** a read, creates nothing, safe to repeat. Page only when `online` has been false for more than 5 minutes.

**Request 2: one agent.**

```bash
# GET .../scanning-agents/<AGENT_ID>/ : one agent. <AGENT_ID> comes from Request 1 or the agent register
# jq filter                           : keeps the health fields. Check that .id equals <AGENT_ID>
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, name, online, fallback, latest_handshake, agent_version, agent_os, traffic_24h}'
```

**Sample response (`200`, illustrative shape):**

```json
{"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true, "fallback": false,
 "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<VERSION>", "agent_os": "<OS>", "traffic_24h": "<NUMBER>"}
```

**Status codes and actions:** `200` evaluate; `401` replace the key; `403` use a SecOps key for the right tenant; `404` wrong ID or agent already deleted, re-list with Request 1; `429` back off 5, 15, 45 s; `5xx` retry up to three times, then escalate. **Idempotency and retry:** a read, safe to repeat with back-off.

**Request 3: connection stability.**

```bash
# GET .../connection-stability/ : same data as the console's Connection stability section. The route is Source-reviewed
# The body shape is not in the sources (To validate in pilot): read one real body and record the field names
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/connection-stability/"
```

**Sample response (`200`, illustrative only, mirrors the console fields, To validate in pilot):**

```json
{"availability": "<PERCENT>", "disconnections": "<NUMBER>", "longest": "<DURATION>", "most_recent": "<ISO_TIMESTAMP>"}
```

**Status codes and actions:** `200` record the figures with the date range; `401` replace the key; `403` use a SecOps key; `404` wrong ID, or the route is absent in your tenant, so use the UI; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

**Wait-for-online loop (up to 5 minutes)**

```bash
# seq 1 30 with sleep 10   : 30 tries 10 s apart, 5 minutes. A start can take up to 4 minutes before it is judged
# jq -e '.online == true'  : exit code 0 only when online is true, so the loop ends on success
for i in $(seq 1 30); do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
    | jq -e '.online == true' >/dev/null && { echo online; break; }
  sleep 10
done
```

**Sample output:** `online`. No output after 5 minutes means the agent did not return. **Status codes and actions:** `200` each poll; `401` or `403` fix the key or role (the loop would otherwise spin silently); `404` wrong ID; `429` lengthen the sleep; `5xx` the loop retries by design. **Idempotency and retry:** reads, safe to repeat. After 5 minutes without `online`, run the VM-side checks below.

### Option 3: SAW Web UI

1. Sign in at `<SAW_CONSOLE_URL>`. Confirm the tenant name. Open the **Settings** menu. **Observed in SAW UI**
2. Choose **Scanning Agents** (route `/scanning-agents/`). Wait for rows. The page has an **Add agent** button, **Status** and **Team** filters, and columns **Status**, **Name**, **Last seen**, **Scope**, **Targets**. Filter Status to the non-healthy states first.
3. Click an agent name. Record **Status**, **Last seen**, **Traffic (last 24h)**, **Version**, **Agent ID**, **Created**, **Creator** and the **Connection stability** section (availability, disconnections, longest, most recent, date range). The buttons **Delete agent** and **Edit agent** are visible: do not click them for a health check.
4. On a TCP agent, read the banner: allow outbound UDP 443 to `hub.farcaster.probely.com` and restart the agent. The **Network requirements** link opens the egress list.

![Settings menu listing Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log and Labels](./images/23-settings-menu.jpg)

*Figure 23. Settings menu. Scanning Agents, Teams, Roles and Audit Log are the entries this guide uses (Observed in SAW UI).*

![Scanning Agents list with columns Status, Name, Last seen, Scope and Targets, an Add agent button and Status and Team filters](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list, the daily health view (Observed in SAW UI).*

![Agent details page with Delete agent and Edit agent buttons, a TCP banner about UDP 443 to hub.farcaster.probely.com, Status, Last seen, Traffic last 24h, Version, Agent ID, Created, Creator and Connection stability availability, disconnections, longest and most recent](./images/07-agent-detail.jpg)

*Figure 07. Agent details: TCP banner, version, Agent ID and Connection stability (Observed in SAW UI).*

**Verification checkpoints:** (1) the tenant name matches; (2) the agent ID on the page equals `<AGENT_ID>`; (3) the status text is one of the three labels above. If a label differs, report the exact text and stop.

**Claude in Chrome prompt:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, then Scanning Agents. Wait until rows or an empty-state message show. For each agent report only Name, Status text and Last seen. Then open `<AGENT_NAME>` and report Status, Version, Traffic (last 24h) and the Connection stability availability. Click only navigation links. If a login page appears, stop."

**Fallback:** if the list does not load, reload once, then switch to REST. **Session state:** see the shared notes.

**VM-side checks (token-safe, To validate in pilot).** Run through Bastion. They print no environment and no container configuration.

```bash
docker ps -a --filter name=<CONTAINER_NAME> --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker logs --tail 200 <CONTAINER_NAME> 2>&1 | grep -E 'Determined run mode|Transport:|Running\.\.\.|Agent successfully started|fallback mode|Could not|Connection to Probely seems down'
docker logs --since 30m --tail 300 <CONTAINER_NAME> 2>&1 | tail -n 50
```

| What you see | Meaning | Evidence |
|---|---|---|
| `Determined run mode: kernel` then `Running...` | Healthy kernel mode | **Source-reviewed** |
| `Determined run mode: user` then `Agent successfully started` | Healthy userspace mode. Check that it was intended | **Source-reviewed** |
| `Could not start the kernel agent! Falling back to userspace mode...` | Kernel path failed, container now in userspace | **Source-reviewed** |
| `WARNING: connected to Probely in fallback mode!` | Tunnel on TCP | **Source-reviewed** |
| `Connection to Probely seems down. Attempting to reconnect...` then a restart | Kernel watchdog tripped (handshake older than 190 s). Check egress and clock | **Source-reviewed** |
| `Restarting (1)` repeatedly | Crash loop. Read the last 50 lines and use the troubleshooting table | **To validate in pilot** |

Wait at least 4 minutes after a start before judging failure: the UDP wait alone is up to 90 seconds, and the WebSocket attempt starts about 3.5 minutes after launch. **Documented**

Azure-side inventory of the fleet (**To validate in pilot**):

```bash
az vm list --resource-group <RESOURCE_GROUP> \
  --query "[?tags.service=='saw-farcaster'].{name:name, env:tags.env, segment:tags.segment, agent:tags.\"saw-agent-id\", image:tags.\"image-tag\"}" \
  -o table
```

---

## O2. Objective & Governance Model: onboard or offboard a Dev Team

**Objective.** Give a Dev Team access to an existing agent (or remove it) without widening network reach beyond the team's approved CIDRs. **Owner:** Security for network, agent scope and registers; the Dev Team for targets. **Change class:** standard, except new firewall rules (normal). **Prerequisite decision:** who creates targets (Developer has no Create Target; see the decision in the governance section).

**Security steps (onboarding):**

1. Receive the request: hostnames, CIDRs, ports, environment tier, named approver.
2. Map it to an existing agent (segment and tier) or decide to build one (new segment or tier, or isolation).
3. Open outbound NSG or firewall rules and internal DNS for the ranges (Azure CLI or IaC, **To validate in pilot**).
4. Create the team under **Settings**, **Teams** if needed, set its **Target quota**, and add its users with the Developer or custom role.
5. Add the team to the agent scope (UI **Edit agent**, or REST `PATCH` after T-RBAC-1 passes).
6. Test reachability from a throwaway container on the agent's Docker network (Security runs it; Dev Teams have no VM access):

```bash
# Prints only the HTTP status code. Use an image your registry policy allows.
docker run --rm --network <AGENT_NETWORK_NAME> <CURL_IMAGE> curl -sS -o /dev/null -w '%{http_code}\n' <INTERNAL_URL>
```

   A `401` or `403` is fine (the application answered). A timeout or name error means fix DNS, routing or NSG first.
7. Tell the Dev Team the agent name and ID and the label `team-<TEAM_SLUG>`.
8. The Dev Team registers the target, assigns the agent, labels it, uploads the schema, configures a non-production identity and runs a first approved `api_normal` scan. Security samples the endpoints CSV (O3) and records the target in the register.

**Offboarding:** (1) the Dev Team unlinks or moves its targets and pauses schedules that use the agent; (2) Security lists the agent's targets and confirms none belong to the team; (3) Security removes the team from the agent scope; (4) Security closes the outbound rules and DNS entries opened for the team; (5) Security updates both registers and reviews the team's users and API keys on the Teams page.

### Detailed System & Sequence Visuals

```mermaid
flowchart TD
    A["Request received"] --> B{"Existing agent for segment and tier?"}
    B -->|"yes"| C["Open outbound rules for approved CIDRs"]
    B -->|"no"| B2["Build new agent and VM (deployment guide)"]
    B2 --> C
    C --> D["Create or check team, set Target quota"]
    D --> E["Add team to agent scope"]
    E --> F["Reachability test from agent network"]
    F --> G{"HTTP answer received?"}
    G -->|"no"| G2["Fix DNS, routing or NSG"]
    G2 --> F
    G -->|"yes"| H["Dev Team registers target and assigns agent"]
    H --> I["First approved scan and endpoints CSV"]
    I --> J["Update target and agent registers"]
    J --> K["Offboard: unlink targets, remove team, close rules"]
```

### Option 1: Advanced parameterized MCP prompt templates

No MCP tool changes which teams an agent allows, and none creates users or targets for a team beyond the Dev Team's own workflow. Use MCP for verification.

**Template M4: who is on this agent (parameters `<AGENT_ID>`, `<TEAM_SLUG>`)**

> "Using only the SAW MCP, read-only: call `probely_list_teams` and report team names and IDs. Then call `probely_list_targets` and list the targets whose scanning agent is `<AGENT_ID>` with name, ID and label. Flag targets whose label is not `team-<TEAM_SLUG>` for any team. If `probely_list_teams` returns an authorization error, say the key lacks team read access and stop. Do not change anything."

*Expected tool output:* a team list and a target list including the `scanning_agent` information. **Source-reviewed**

**Template M5: review a Dev Team's new target against the register**

> "Using only the SAW MCP, read-only: call `probely_get_target` for `<TARGET_ID>`. Report type, URL, label, and scanning agent ID and name. Say whether the host in the URL appears in this approved list: `<APPROVED_HOSTS_OR_CIDRS>`. If the agent is not `<AGENT_ID>`, or the host is not on the list, say so first. On a not-found error, quote it and stop. Do not change anything."

**Template M5b: offboarding gate**

> "Using only the SAW MCP, read-only: list targets with `probely_list_targets` and report any whose label is `team-<TEAM_SLUG>` and whose scanning agent is `<AGENT_ID>`. The answer must be zero before offboarding continues."

### Option 2: Full REST API calls (cURL)

**Request 1: set the full team list on the agent (Security).**

```bash
# -X PATCH                                  : partial update of one agent
# -H "Authorization: JWT <SAW_API_KEY>"     : SecOps key. A Developer key returns 403 (no Scanning Agent Management)
# -H "Content-Type: application/json"       : the body is JSON
# URL .../scanning-agents/<AGENT_ID>/       : the agent whose scope changes
# -d '{"teams": [...]}'                     : the FULL intended list of team IDs. Onboard: current IDs plus <TEAM_ID_2>. Offboard: the list without the leaving team. Confirm the exact shape in the API reference
# What to check afterwards                  : re-read the agent and confirm exactly one team differs
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X PATCH "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  -d '{"teams": ["<TEAM_ID_1>", "<TEAM_ID_2>"]}'
```

**Sample response (`200`, illustrative shape, To validate in pilot):**

```json
{"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "teams": [{"id": "<TEAM_ID_1>"}, {"id": "<TEAM_ID_2>"}]}
```

**Status codes and actions:**

- `200`: re-read with Request 2 and confirm the list.
- `400`: payload shape wrong, or `teams` is not updatable in your tenant. Fix the body, or use the UI.
- `401`: replace the key.
- `403`: the role lacks Scanning Agent Management. Use a SecOps key, or the UI.
- `404`: wrong agent ID.
- `429`: back off 5 s, 15 s, 45 s.
- `5xx`: re-read the agent first, then retry once.

**Idempotency and retry:** the same full list converges, so repeating is safe. Never send a partial list: it replaces the set. Whether `PATCH` can update `teams` is **To validate in pilot** (T-RBAC-1).

**Request 2: confirm what the agent serves; read one target.**

```bash
# GET .../scanning-agents/<AGENT_ID>/targets/ : targets linked to this agent. Offboarding gate: none of the leaving team's targets may remain
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq '.results[] | {id}'

# GET .../targets/<TARGET_ID>/ : one target. Check .site.url against the approved list and the agent ID against <AGENT_ID>
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/targets/<TARGET_ID>/" \
  | jq '{id, agent: .scanning_agent.id, url: .site.url, name: .site.name}'
```

**Sample responses (`200`, illustrative shape):** first `{"count": 1, "results": [{"id": "<TARGET_ID>"}]}`; second `{"id": "<TARGET_ID>", "agent": "<AGENT_ID>", "url": "<TARGET_URL>", "name": "<TARGET_NAME>"}`.

**Status codes and actions:** `200` compare with the target register; `401` replace the key; `403` use a SecOps key; `404` wrong agent or target ID; `429` back off; `5xx` retry. **Idempotency and retry:** reads, safe to repeat.

**Request 3: list teams (placeholder path).**

```bash
# The teams-listing path is not in the sources: substitute your value for <TEAMS_PATH> and confirm it in your tenant
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/<TEAMS_PATH>"
```

**Sample response:** none documented (shape **To validate in pilot**). **Status codes and actions:** `200` note the team IDs for `teams`; `401` replace the key; `403` use a SecOps key; `404` the placeholder path is wrong or absent, use the Teams page; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

**Request 4: Dev Team side (reference): register a target, then assign the agent.**

```bash
# Query flags: skip_reachability_check and skip_redirect_check stop SAW probing an internal host from the cloud, where it is unreachable
#              duplicate_check=false lets the same URL be registered again
# -d site.name and site.url: placeholder body, confirm the exact schema in the API reference (To validate in pilot)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X POST "<SAW_BASE_URL>/targets/?skip_reachability_check=true&skip_redirect_check=true&duplicate_check=false" \
  -d '{"site": {"name": "<TARGET_NAME>", "url": "<TARGET_URL>"}}'

# PATCH /targets/<TARGET_ID>/ : link the new target to the permitted agent
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X PATCH "<SAW_BASE_URL>/targets/<TARGET_ID>/" \
  -d '{"scanning_agent": {"id": "<AGENT_ID>"}}'
```

**Sample responses (illustrative shape):** POST `201` `{"id": "<TARGET_ID>", "site": {"name": "<TARGET_NAME>", "url": "<TARGET_URL>"}}`; PATCH `200` `{"id": "<TARGET_ID>", "scanning_agent": {"id": "<AGENT_ID>"}}`. **Documented** / **Source-reviewed** routes.

**Status codes and actions:** `201` created, note the ID; `200` updated, re-read the target; `400` validation error, fix the body; `401` replace the key; `403` expected for a Developer-role key on create (no Create Target): use the custom role or have Security create it; `404` wrong ID; `429` back off; `5xx` list targets by URL before retrying a POST. **Idempotency and retry:** POST is **not** idempotent, and with `duplicate_check=false` a blind retry creates a duplicate target, so search first. PATCH with the same payload converges.

### Option 3: SAW Web UI

1. **Settings**, **Teams**. The page lists **Team**, **Users**, **API keys**, **Targets** and **Target quota**. Create the team if needed and check its quota against the number of targets it will register. **Observed in SAW UI**
2. **Settings**, **Users**: add each Dev Team member to the team. **Settings**, **Roles**: confirm the member has Developer (**Built-in** tab) or the custom role chosen in the Create Target decision (**Custom** tab).
3. **Settings**, **Scanning Agents**, open the agent, click **Edit agent**, tick **Restrict scanning agent's scope to selected teams**, add the team, stop before **Save**, confirm, save. Offboarding removes the team here.
4. Dev Team side: **Targets**, **Add**. In the panel enter **Name** and **URL**, choose **Web app** or **API** (for an API choose the **API Type**: OpenAPI, Postman Collection, GraphQL or Bruno Collection; for Postman choose **URL** or **File**), set **Labels** (`team-<TEAM_SLUG>`), **Access Scope** and **Scanning Agent**.
5. Many existing targets can be moved in bulk: select rows, then **Assign scanning agent** (or **Change access scope**). The filters **Scanning agent**, **Team**, **Label** and **Scan status** show what is on the agent. The per-row gear opens target settings; **Scan** starts a scan (human gate).
6. Per target (re-link, or unlink at offboarding): gear, **Scanner** tab, **SCANNING AGENT** section: select the **Agent name** or click **Unlink**, then **Save**.

![Teams page with columns Team, Users, API keys, Targets and Target quota](./images/05-teams-page.jpg)

*Figure 05. Teams page. Per-team target quotas apply to onboarding (Observed in SAW UI).*

![Built-in roles tab with Admin, Billing, Developer, Owner and SecOps](./images/04-roles-built-in-admin.jpg)

*Figure 04. Built-in roles, used to choose the right role for each member (Observed in SAW UI).*

![Roles page with the Custom tab selected](./images/03-roles-custom-tab.jpg)

*Figure 03. Custom roles tab. A custom role can add Create Target to a Developer-like role (Observed in SAW UI).*

![Edit scanning agent page with Name, a restrict-to-teams checkbox, Cancel and Save](./images/08-edit-scanning-agent.jpg)

*Figure 08. Edit scanning agent: the team scope control (Name, restrict-to-teams checkbox, Cancel, Save) (Observed in SAW UI).*

![Targets list with filters Scanning agent, Team, Label and Scan status, bulk actions Delete target, Assign scanning agent and Change access scope, and per-row gear and Scan](./images/06-targets-list.jpg)

*Figure 06. Targets list filtered by agent, showing the bulk actions (Observed in SAW UI).*

![Add target panel with Name, URL and the Web app or API choice](./images/10-add-target-panel.jpg)

*Figure 10. Add target panel: Name, URL and target type (Observed in SAW UI).*

![Add target panel with the API Type selector](./images/11-add-target-api-type.jpg)

*Figure 11. Add target panel: API Type selector (Observed in SAW UI).*

![API Type options OpenAPI, Postman Collection, GraphQL and Bruno Collection](./images/12-add-target-api-type-options.jpg)

*Figure 12. API Type options (Observed in SAW UI).*

![Add target panel with a Postman collection URL field](./images/13-add-target-postman-url.jpg)

*Figure 13. Postman collection by URL (Observed in SAW UI).*

![Add target panel with a Postman collection file upload](./images/15-add-target-postman-file.jpg)

*Figure 15. Postman collection by file (Observed in SAW UI).*

![Add target panel lower section with Labels, Access Scope and Scanning Agent](./images/14-add-target-metadata-agent.jpg)

*Figure 14. Labels, Access Scope and Scanning Agent: label the target team-TEAM_SLUG and pick the permitted agent (Observed in SAW UI).*

![Target settings Scanner tab, SCANNING AGENT section with Agent name selector, Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target SCANNING AGENT section for re-linking or unlinking (Observed in SAW UI).*

> Screenshot not yet captured: Add team dialog
>
> Screenshot not yet captured: Add role dialog (custom role)
>
> Screenshot not yet captured: API Keys page (per-team keys)
>
> Screenshot not yet captured: Domain verification (Dev Team side)

**Claude in Chrome prompt:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, Scanning Agents, the details page of `<AGENT_NAME>`, then Edit agent. Report the current team scope. Add `<TEAM_NAME>` (offboarding: remove it). **Stop before saving** and ask me to confirm. After my yes, reload the details page and confirm the team list before equals the list after plus (or minus) exactly one team and the Agent ID is unchanged. Do not start a scan."

**Checkpoints:** team list before and after differ by exactly one team; Agent ID unchanged. **Fallback:** if no scope control is visible, report the visible controls and stop (the scope may be settable only at creation in your tenant).

---

## O3. Objective & Governance Model: coverage evidence

**Objective.** Prove with the endpoints CSV that a recent scan reached the expected routes for each team. **Owner:** the Dev Team produces it; Security samples and audits it weekly. **Change class:** standard (read-only).

**Gate before any scan starts (a human confirms each):** agent `online: true`; schema attached (API targets); authentication uses the non-production scanning identity; the target owner approved the time window and the target is not production unless production scanning is agreed in writing; a named approver said yes for this target and profile.

> **Zero findings is not proof of coverage.** A route that was never reached has no findings either. If a row is missing, check in order: (1) the route is in the uploaded schema; (2) the application serves it; (3) the target URL works from the agent's network; (4) authentication succeeded (a `401` on every row means the scanning identity did not log in).

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant DT as Dev Team
    participant CP as SAW Control Plane
    participant VM as Farcaster VM
    participant ST as Security Team
    DT->>CP: Start approved scan (human gate)
    CP->>VM: Scan traffic through the tunnel
    VM-->>CP: Responses from the target
    CP-->>DT: Scan status queued, started, finishing_up, under_review, completed
    DT->>CP: GET endpoints CSV for the scan
    DT->>DT: Check 2xx row per expected route, archive with CI run
    ST->>CP: Sample endpoints CSV for one scan per team
    ST->>ST: Record evidence entry
```

### Option 1: Advanced parameterized MCP prompt templates

**Template M6: readiness check (does not start a scan; parameters `<AGENT_ID>`, `<TARGET_ID>`)**

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>` and `probely_get_target` for `<TARGET_ID>`. Report agent `online` and `fallback`, the target's agent ID, and whether `site.api_scan_settings.api_schema_file` is null. If the agent is offline, the agent ID differs, or the schema is null, say NOT READY with the reason. Otherwise say READY and wait. Do not call `probely_start_scan`. If a call errors, quote it and stop."

**Template M7: coverage sample support**

> "Using only the SAW MCP, read-only: for target `<TARGET_ID>`, call `probely_list_scans`, select the latest scan with status `completed`, and call `probely_get_scan`. Report profile, start and end times and counts by severity. Then say clearly that the endpoints CSV is needed to prove coverage and that the MCP cannot fetch it, and give me the REST call to run."

*Expected tool output:* scan status (one of `queued`, `started`, `finishing_up`, `under_review`, `completed`) and severity counts. **Source-reviewed**. Findings are provisional while the scan is `under_review`.

*Error handling:* "If a scan start is ever refused, the MCP may crash with `'str' object has no attribute 'update'`. That hides the real error (often a missing schema). Stop and tell me to use REST."

**Where no MCP tool exists:** the endpoints CSV. Use REST or the UI.

### Option 2: Full REST API calls (cURL)

**Request 1: scan status (read-only).**

```bash
# GET .../targets/<TARGET_ID>/scans/<SCAN_ID>/ : one scan of one target. Both IDs come from the Scans list or MCP probely_list_scans
# jq filter                                     : check status == "completed" before reading the CSV; note start, end and duration
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/" \
  | jq '{id, status, started, completed, duration, lows, mediums, highs, criticals}'
```

**Sample response (`200`, illustrative shape):**

```json
{"id": "<SCAN_ID>", "status": "completed", "started": "<ISO_TIMESTAMP>", "completed": "<ISO_TIMESTAMP>",
 "duration": "<SECONDS>", "lows": 0, "mediums": 0, "highs": 0, "criticals": 0}
```

**Status codes and actions:** `200` continue only if completed (statuses: queued, started, finishing_up, under_review, completed); `401` replace the key; `403` role or tenant, check both; `404` wrong scan or target ID; `429` back off 5, 15, 45 s; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

**Request 2: coverage evidence, the endpoints CSV.**

```bash
# -o scan-endpoints.csv : save the body as an evidence file instead of printing it
# GET .../endpoints/    : one row per endpoint the scan requested, with its response status
# head -n 5             : read the header first. Column layout is To validate in pilot
curl -sS -H "Authorization: JWT <SAW_API_KEY>" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/endpoints/" -o scan-endpoints.csv
head -n 5 scan-endpoints.csv
```

**Sample response (`200`, `text/csv`, illustrative):** `<HEADER_ROW>` then one line per endpoint, for example `<METHOD>,<URL>,<STATUS>`. The real columns are **To validate in pilot**.

**Status codes and actions:** `200` check the header, then every expected route for a 2xx row; `401` replace the key; `403` role or tenant; `404` wrong scan or target ID, or the scan is not finished; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat. Never call `scan_now` to "refresh" evidence.

*Coverage check pattern (`<URL_COL>` and `<STATUS_COL>` are 1-based column numbers you read from the header):*

```bash
# awk -F',' : split on commas. $u ~ r matches the route, $s ~ /^2/ matches a 2xx status. A count of 0 means coverage is not proven
while read -r route; do
  hits=$(awk -F',' -v r="$route" -v u=<URL_COL> -v s=<STATUS_COL> '$u ~ r && $s ~ /^2/ {c++} END {print c+0}' scan-endpoints.csv)
  echo "$route: $hits row(s) with 2xx"
done < <ROUTE_LIST_FILE>
```

This is a local file check, with no API call: it is safe to repeat.

**Request 3: findings (read-only).**

```bash
# GET .../targets/<TARGET_ID>/findings/ : findings of the target. jq keeps title, severity, state, method and url
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/targets/<TARGET_ID>/findings/" \
  | jq '.results[] | {id, title: .definition.name, severity, state, method, url}'
```

**Sample response (illustrative shape):** `{"count": 1, "results": [{"id": "<FINDING_ID>", "definition": {"name": "<TITLE>"}, "severity": "<LEVEL>", "state": "<STATE>", "method": "<METHOD>", "url": "<URL>"}]}`. **Status codes and actions:** `200` read, findings are provisional while the scan is `under_review`; `401` replace the key; `403` role or tenant; `404` wrong target ID; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

**Request 4: start a scan (Dev Team, human gate only).**

```bash
# -X POST .../scan_now/                : starts a real scan. Run only after the named approver said yes for this target and profile
# -d '{"scan_profile": "api_normal"}'  : api_normal or api_full for API targets. lightning is for web targets only
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X POST "<SAW_BASE_URL>/targets/<TARGET_ID>/scan_now/" -d '{"scan_profile": "api_normal"}' | jq '{id}'
```

**Sample response (illustrative shape):** `{"id": "<SCAN_ID>"}`. **Status codes and actions:** `200` or `201` note the scan ID and watch the status; `400` for example `Set the API schema before starting a scan` or `Scan profile 'lightning' not allowed on 'api' targets`, fix the schema or profile; `401` replace the key; `403` the role lacks Start Scan; `404` wrong target ID; `429` back off, do not resend; `5xx` list scans first to see whether one started. **Idempotency and retry:** **not idempotent**: each call starts a scan. Never retry blindly; human gate each time.

### Option 3: SAW Web UI

1. **Targets** in the left navigation (**Observed in SAW UI**). Use the filters **Risk**, **Type**, **Tech**, **Verified**, **Scanning agent**, **Team**, **Label** and **Scan status** to find one target per team.
2. Readiness: open the target's settings (per-row gear). On the **Scanner** tab, **API Scanning Settings** shows the API schema and **Download schema file**. Confirm the schema is attached before any scan.
3. Open **Scans** in the left navigation and select the scan. Its **Overview** shows duration, runtime, initiator, URLs crawled and **Reports**. Confirm the status is completed.
4. Open the **Coverage** tab: crawl status (ended), endpoints requested, discovered, accepted and rejected counts, the response-code mix (for example 2XX 100%) and crawl health. This is the **UI evidence for the coverage gate**. Check that every expected route prefix is among the requested endpoints and that the mix is 2XX. Where the UI also offers a CSV download, store it with the evidence entry (**To validate in pilot**).
5. Open the scan's findings tab and read the findings next to the coverage figures, never instead of them.
6. Dev Team start-scan checkpoint: per-row **Scan** on the Targets list, select the profile (API Normal for API targets), **stop before confirming** and wait for the named approver.

![Targets list showing the filters and the per-row gear and Scan buttons](./images/06-targets-list.jpg)

*Figure 06. Targets list with filters and the per-row gear and Scan buttons (Observed in SAW UI).*

![Target settings page with tabs, Scan activity, Configuration console and Scan buttons](./images/16-target-settings-authentication.jpg)

*Figure 16. Target settings tabs: Scan activity, Configuration console and the Scan buttons (Observed in SAW UI).*

![Target settings Scanner tab with API Scanning Settings and Download schema file](./images/17-target-settings-scanner-api.jpg)

*Figure 17. Scanner tab: API Scanning Settings and Download schema file (Observed in SAW UI).*

![Scans list showing recent scans and their status](./images/19-scans-list.jpg)

*Figure 19. Scans list (Observed in SAW UI).*

![Scan panel Overview tab with duration, runtime, initiator, URLs crawled and Reports](./images/20-scan-overview.jpg)

*Figure 20. Scan Overview: duration, runtime, initiator, URLs crawled and Reports (Observed in SAW UI).*

![Scan panel Coverage tab with crawl ended, endpoints requested, discovered, accepted and rejected counts, response-code mix 2XX 100 percent and crawl health](./images/21-scan-coverage.jpg)

*Figure 21. Coverage tab: crawl ended, endpoints requested, discovered, accepted and rejected, response-code mix 2XX 100%, crawl health. The UI evidence for the coverage gate (Observed in SAW UI).*

![Scan panel findings tab listing findings with severity](./images/22-scan-findings.jpg)

*Figure 22. Scan findings (Observed in SAW UI).*

> Screenshot not yet captured: Scan dropdown (profile choice on the Scan button)
>
> Screenshot not yet captured: Findings page (global list)
>
> Screenshot not yet captured: Domain verification (Dev Team side)

**Claude in Chrome prompt:**

> "Open scan `<SCAN_ID>` for `<TARGET_NAME>`, then the Coverage tab. Report crawl status, endpoints requested, discovered, accepted and rejected counts and the response-code mix. For each of `<ROUTE_PREFIX_1>`, `<ROUTE_PREFIX_2>`, `<ROUTE_PREFIX_3>` say whether it appears among the endpoints and its HTTP status. Report only paths and counts. Do not open or repeat any token. Do not start or stop any scan."

**Checkpoints:** the scan header shows `<SCAN_ID>` and status completed; crawl ended; every prefix has a 2xx row, otherwise report the missing prefix. **Fallback:** if the Coverage tab is absent or the list is paged, page until the last row and state the row count, then use Option 2 and the endpoints CSV.

---

## O4. Objective & Governance Model: image upgrade and rollback

**Objective.** Move an agent to a reviewed, pinned image without changing its agent ID, and roll back with one edit. **Owner:** Security. **Change class:** normal (change ticket, announced window). SAW offers no VM or fleet API; the VM steps use Azure access only.

**Policy (Customer decision, evidence as labelled):**

1. Pin an explicit reviewed tag (`<PINNED_TAG>`, for example `v3.0.N`). Never `latest` or `v2`, and never the floating `v3` in production. **Documented**
2. Record the image digest (`<PINNED_DIGEST>`) at approval, because tag immutability is not documented. **To validate in pilot**
3. Keep `<PREVIOUS_TAG>` and `<PREVIOUS_DIGEST>` in the change record so rollback is one edit.
4. Review releases monthly, and sooner for security fixes. **Documented**
5. Never use `docker compose pull && up -d` on a floating tag as an update routine.
6. Order: pilot agent, non-production agents, production agents. Announce the window: scans through the agent fail while it restarts.

### Detailed System & Sequence Visuals

See "Upgrade and rollback flow" in the visuals section. The interaction with SAW is:

```mermaid
sequenceDiagram
    autonumber
    participant Op as Security operator
    participant VM as Farcaster VM
    participant CP as SAW Control Plane
    participant DT as Dev Teams
    Op->>DT: Announce maintenance window
    Op->>VM: docker pull pinned tag, compare digest
    Op->>VM: docker compose up -d with new tag and digest
    VM->>CP: Reconnect with the same agent ID
    Op->>CP: Verify online, agent_version, agent ID, latest_handshake
    alt checks pass
        Op->>Op: Record tag, digest and previous tag
    else checks fail
        Op->>VM: Set previous tag and digest, docker compose up -d
        Op->>CP: Verify online again
    end
```

**VM-side steps (through Bastion; To validate in pilot, P16):**

```bash
# 1. Pull the pinned tag (does not change the running container)
docker pull probely/farcaster-onprem-agent:<PINNED_TAG>
# 2. Compare with the digest you approved (reads the IMAGE, which never holds the token)
docker image inspect --format '{{index .RepoDigests 0}}' probely/farcaster-onprem-agent:<PINNED_TAG>
# 3. Edit the image reference in <COMPOSE_FILE_PATH> to <PINNED_TAG>@sha256:<PINNED_DIGEST>, then recreate
docker compose -f <COMPOSE_FILE_PATH> up -d
# 4. Verify
docker ps --filter name=<CONTAINER_NAME> --format '{{.Image}}\t{{.Status}}'
docker logs --tail 100 <CONTAINER_NAME> 2>&1 | grep -E 'Starting Farcaster agent|Determined run mode|Running\.\.\.|Agent successfully started'
```

**Rollback:** set the image back to `<PREVIOUS_TAG>@sha256:<PREVIOUS_DIGEST>`, run `docker compose -f <COMPOSE_FILE_PATH> up -d`, repeat the verification. The agent ID and token should not change on an upgrade or rollback (P16). Downgrade compatibility across a minor version is not documented: ask your Snyk team first.

### Option 1: Advanced parameterized MCP prompt templates

**Template M8: post-upgrade verification (parameters `<AGENT_ID>`, `<EXPECTED_VERSION>`, `<UPGRADE_TIME>`)**

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>`. Report `online`, `fallback`, `latest_handshake`, `agent_version`, `agent_os`. Print PASS or FAIL for each: `agent_version` equals `<EXPECTED_VERSION>`; the agent ID equals `<AGENT_ID>`; `latest_handshake` is newer than `<UPGRADE_TIME>`. If `online` is false, print FAIL and stop; if it is within 4 minutes of the recreate, say to wait instead. If the call errors, quote the error and stop. Do not start a scan."

*Expected tool output:* one agent object. **Source-reviewed**

**Template M9: smoke-scan readiness** (the approver is present)

> "Check that agent `<AGENT_ID>` is online and that target `<TARGET_ID>` has a schema attached. Then ask me in one line to confirm starting an `api_normal` scan with `probely_start_scan`. Do not call it until I answer yes. Never print any token."

*Where no MCP tool exists:* the VM upgrade itself, and any VM action.

### Option 2: Full REST API calls (cURL)

**Request 1: verify the agent after an upgrade or rollback.**

```bash
# GET .../scanning-agents/<AGENT_ID>/ : read the agent after the VM recreated the container
# jq filter                            : PASS needs online == true, agent_version == <EXPECTED_VERSION>, id == <AGENT_ID>, latest_handshake newer than <UPGRADE_TIME>
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, online, fallback, latest_handshake, agent_version}'
```

**Sample response (`200`, illustrative shape):**

```json
{"id": "<AGENT_ID>", "online": true, "fallback": false, "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<EXPECTED_VERSION>"}
```

**Status codes and actions:** `200` evaluate PASS or FAIL; `401` replace the key; `403` use a SecOps key; `404` the ID changed or the agent was deleted: treat as a rotation (O5); `429` back off 5, 15, 45 s; `5xx` retry. **Idempotency and retry:** a read, safe to repeat. A failed verification means rollback, not repeated upgrade attempts.

**Request 2: wait-for-online loop** (same loop and codes as O1, using `<AGENT_ID>`).

```bash
# seq 1 30 and sleep 10: 5 minutes. A start can take up to 4 minutes. jq -e exits 0 only when online is true
for i in $(seq 1 30); do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
    | jq -e '.online == true' >/dev/null && { echo online; break; }
  sleep 10
done
```

**Sample output:** `online`. **Status codes and actions:** `200` per poll; `401` or `403` fix key or role; `404` wrong ID; `429` lengthen the sleep; `5xx` retried by the loop. **Idempotency and retry:** reads, safe to repeat. No `online` after 5 minutes: VM-side checks, then rollback.

### Option 3: SAW Web UI

1. **Settings**, **Scanning Agents**, open the agent. Read **Status**, **Version**, **Last seen**, **Agent ID**. **Observed in SAW UI**
2. Confirm Version equals `<EXPECTED_VERSION>` and Agent ID is unchanged. Open **Connection stability** and check there is a recent disconnection only at the restart time.
3. If Status is Disconnected, wait 2 minutes, reload once, and re-read.

![Agent details page showing Status, Last seen, Traffic last 24h, Version, Agent ID and Connection stability](./images/07-agent-detail.jpg)

*Figure 07. Agent details after the upgrade: Version, Status, Agent ID and Connection stability (Observed in SAW UI).*

**Claude in Chrome prompt (read-only):**

> "Open Settings, Scanning Agents, then `<AGENT_NAME>`. Report Status, Version and Agent ID. Verify the Agent ID equals `<AGENT_ID>`. Click only navigation. If Status is Disconnected, wait 2 minutes, reload once and report again."

**Checkpoints:** Version equals expected; Agent ID unchanged; Status Connected. **Fallback:** on a mismatch, roll back and compare via REST before concluding.

---

## O5. Objective & Governance Model: token rotation

**Objective.** Replace an agent token without an unplanned outage. **Owner:** Security (SecOps; Key Vault Secrets Officer). **Change class:** normal; emergency after exposure. **Cadence:** every `<ROTATION_INTERVAL>` (Customer decision), and immediately after any exposure.

| Question | Status |
|---|---|
| The token is shown once at creation | **Documented** |
| `POST /scanning-agents/{id}/generate/` exists and returns `{"token": "<TOKEN>"}` | **Documented** |
| Does `generate` invalidate the previous token at once? Does a running agent drop its tunnel? | **To validate in pilot** (P11) |
| Does the console have a "regenerate token" action? | Not observed on the Add dialog; the details page shows **Delete agent** and **Edit agent** only. Confirm in your tenant |
| What does `DELETE /scanning-agents/{id}/` do to linked targets, schedules and running scans? | **To validate in pilot** (P12) |
| Can agent and token be created through REST for production automation, with which permissions? | **To validate in pilot** (P13) |

Until the pilot answers these, do not assume zero downtime and do not assume the old token is dead. Use the **recreate** pattern.

**Procedure:**

1. Create the new agent (REST or UI). Copy the token once, directly into the secret store.
2. Store it in Key Vault as a new secret version. The VM reads it into a root-owned `0600` file. Never put it in custom data, extension settings or run-command text.
3. Start the new agent. Whether two agents may share a VM is not documented, so a second VM is cleaner. **To validate in pilot**
4. Confirm the new agent is online (`fallback: false`).
5. List the old agent's targets and re-link each one to the new agent ID.
6. Run one small approved scan per re-linked target and confirm `completed`.
7. Stop the old container. Delete the old agent last.
8. Disable the old Key Vault secret version and remove any old token file by its exact name.
9. Update the register and tags (`saw-agent-id`), and notify Dev Teams of the new agent ID.

Re-linking another team's targets needs a key or role with that permission (SecOps in the observed role model; confirm in your tenant).

### Detailed System & Sequence Visuals

See "Token rotation sequence" in the visuals section. The state of each object during rotation:

```mermaid
flowchart TD
    A["Before: targets on old agent, old agent online"] --> B["New agent created, token stored, new agent online"]
    B --> C["Targets re-linked one by one to new agent"]
    C --> D{"Old agent target list empty?"}
    D -->|"no"| C
    D -->|"yes"| E["Smoke scan per target reaches completed"]
    E --> F["Old container stopped"]
    F --> G["Old agent deleted last"]
    G --> H["Old secret version disabled, register updated"]
```

### Option 1: Advanced parameterized MCP prompt templates

No MCP tool exists to create an agent or generate a token. The MCP supports confirmation, inventory and re-link only. **Source-reviewed**

**Template M10: pre-rotation inventory (parameter `<OLD_AGENT_ID>`)**

> "Using only the SAW MCP, read-only: call `probely_list_targets` and list every target using scanning agent `<OLD_AGENT_ID>` with name, ID and label. Also call `probely_get_scanning_agent` for `<OLD_AGENT_ID>` and report `online` and `latest_handshake`. Give me the total. If a call errors, quote it and stop. Do not change anything."

**Template M11: re-link one target (ask-before-change; parameters `<TARGET_ID>`, `<NEW_AGENT_ID>`)**

> "With `probely_get_target`, show me the scanning agent on target `<TARGET_ID>`. If it is not `<NEW_AGENT_ID>`, show me the planned `probely_update_target` change and wait for my yes before applying it. Then confirm with `probely_get_target`. Do not start a scan. If the update returns an error, quote it and stop; do not retry more than once."

*Expected tool output:* the target object with `scanning_agent.id` equal to the new ID after the update. **Source-reviewed**

### Option 2: Full REST API calls (cURL)

**Step 1: create the new agent** (Documented, not yet run, **To validate in pilot**, P13)

```bash
# First run GET /scanning-agents/ and look for <NEW_AGENT_NAME>: a repeat POST can create a second agent
# -X POST                                : create
# -H "Authorization: JWT <SAW_API_KEY>"  : SecOps key (Scanning Agent Management)
# -H "Content-Type: application/json"    : the body is JSON
# -d name                                : required, fc-<ENV_TIER>-<SEGMENT>-<NN>
# -d teams                               : optional restriction, array of team IDs (confirm the exact shape)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X POST "<SAW_BASE_URL>/scanning-agents/" \
  -d '{"name": "<NEW_AGENT_NAME>", "teams": ["<TEAM_ID>"]}'
```

The response has **no token field**. **Sample response (`201`, illustrative shape):**

```json
{"id": "<NEW_AGENT_ID>", "name": "<NEW_AGENT_NAME>", "online": false}
```

**Status codes and actions:**

- `201` (or `200`): note `<NEW_AGENT_ID>` in the change record.
- `400`: bad name or `teams` shape. Fix the body.
- `401`: replace the key.
- `403`: the role lacks Scanning Agent Management. Use a SecOps user or the UI.
- `404`: wrong base URL.
- `429`: back off 5 s, 15 s, 45 s, but list agents before any retry.
- `5xx`: list agents and look for the name before any retry.

**Idempotency and retry:** **not idempotent**. If the call times out, run `GET /scanning-agents/` and look for `<NEW_AGENT_NAME>` before retrying. Never blind-retry.

**Step 2: generate the token and store it without printing it**

```bash
# -X POST .../generate/                         : returns the token ONCE as {"token": "<TOKEN>"} (Documented)
# jq -er '.token | select(. != null)'           : print only the token, exit 1 if it is missing
# > <TOKEN_FILE_PATH> then chmod 600            : straight into a file only the owner can read. Never to the terminal or a log
# test -s                                       : checks the file is not empty, without printing it
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -X POST "<SAW_BASE_URL>/scanning-agents/<NEW_AGENT_ID>/generate/" \
  | jq -er '.token | select(. != null)' > <TOKEN_FILE_PATH>
chmod 600 <TOKEN_FILE_PATH>
test -s <TOKEN_FILE_PATH> && echo "token file not empty"
```

**Sample response body (Documented shape, the only place a token appears; never print or log it):**

```json
{"token": "<TOKEN>"}
```

**Status codes and actions:** `200` file written: transfer it into Key Vault with your approved process, then remove the local copy by its exact name; `401` replace the key; `403` the role lacks permission; `404` wrong agent ID; `429` or `5xx` do **not** loop: check `test -s <TOKEN_FILE_PATH>`, and if the response was lost treat the token as unknown and decide with the ticket owner. **Idempotency and retry:** **not idempotent**. A second call may produce another token, and the effect on the first is undocumented (P11). Never retry automatically.

**Step 3: confirm online** with the wait-for-online loop in O1, using `<NEW_AGENT_ID>` (same status codes and retry rules).

**Step 4: list and bulk re-link**

```bash
# GET .../scanning-agents/<OLD_AGENT_ID>/targets/ : every target still on the old agent. jq -r prints bare IDs
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<OLD_AGENT_ID>/targets/" \
  | jq -r '.results[].id' > targets-to-relink.txt

# PATCH /targets/$TID/ with scanning_agent.id : point one target at the NEW agent. Run only after the new agent is online
while read -r TID; do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
    -X PATCH "<SAW_BASE_URL>/targets/$TID/" \
    -d '{"scanning_agent": {"id": "<NEW_AGENT_ID>"}}' \
    | jq '{id, agent: .scanning_agent.id, online: .scanning_agent.online}'
done < targets-to-relink.txt
```

**Sample responses (`200`, illustrative):** the list is `{"count": 1, "results": [{"id": "<TARGET_ID>"}]}`; each PATCH returns `{"id": "<TARGET_ID>", "agent": "<NEW_AGENT_ID>", "online": true}`.

**Status codes and actions:** `200` agent equals the new ID and `online` is true; `400` bad payload; `401` replace the key; `403` the key lacks permission for that target: note the ID, continue, then escalate; `404` the target is gone, drop it from the list; `429` back off and re-run the failed IDs; `5xx` re-run the failed IDs. **Idempotency and retry:** the same payload converges, so a failed target can be repeated. After the loop, list the old agent's targets again: `.results | length` must be `0`.

**Step 5: smoke scan per target** (human gate): see O3.

**Step 6: delete the old agent last**

```bash
# -o /dev/null -w '%{http_code}\n' : discard the body, print only the status code
# -X DELETE                        : irreversible. Run only after the smoke scans are completed, the target list is empty and the old container is stopped
curl -sS -o /dev/null -w '%{http_code}\n' -H "Authorization: JWT <SAW_API_KEY>" \
  -X DELETE "<SAW_BASE_URL>/scanning-agents/<OLD_AGENT_ID>/"        # 204 expected
```

**Sample output:** `204` (no body). **Status codes and actions:** `204` deleted: disable the old Key Vault secret version; `401` replace the key; `403` use a SecOps key; `404` already deleted or wrong ID, confirm with a GET; `429` back off; `5xx` GET first and repeat only if the agent still exists. **Idempotency and retry:** a repeat may return `404`, meaning already gone. The effect on linked targets, schedules and running scans is undocumented (P12), so the target list must be empty first.

### Option 3: SAW Web UI

1. **Settings**, **Scanning Agents**, **Add agent**. The dialog shows **Name**, the checkbox **Restrict scanning agent's scope to selected teams**, a team **Select**, **Cancel** and **Generate**. Enter the new name; tick the checkbox and choose the teams that currently use the old agent. **Observed in SAW UI**
2. **Human checkpoint (you, not Claude):** click **Generate**, copy the token directly into the secret store, close the pop-up. The token is not shown again.
3. Back on **Settings**, **Scanning Agents**, confirm the new agent reaches Connected (**Last seen** updates).
4. **Targets**: filter **Scanning agent** to the old agent, select all rows, choose the bulk action **Assign scanning agent**, pick the new agent, stop before confirming, then confirm. Or, one target at a time: gear, **Scanner** tab, **SCANNING AGENT** section, choose the new **Agent name**, **Save**.
5. Re-filter by the old agent: the result must be empty. Run smoke scans.
6. Open the old agent and click **Delete agent** last, only when its target count is zero. Stop before the confirmation click.

![Add Scanning Agent dialog with Name, team restriction checkbox, team Select, Cancel and Generate](./images/01-add-scanning-agent-dialog.jpg)

*Figure 01. Add Scanning Agent dialog. This is the recreate step of rotation (Observed in SAW UI).*

![Scanning Agents list showing the new agent with Status and Last seen](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list: confirm the new agent is Connected (Observed in SAW UI).*

![Targets list filtered by Scanning agent with the bulk action Assign scanning agent](./images/06-targets-list.jpg)

*Figure 06. Targets list: filter by the old agent, then Assign scanning agent (Observed in SAW UI).*

![Target settings SCANNING AGENT section with Agent name selector, Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target re-link: choose the new Agent name, then Save (Observed in SAW UI).*

![Old agent details page with the Delete agent and Edit agent buttons](./images/07-agent-detail.jpg)

*Figure 07. Old agent details: Delete agent comes last (Observed in SAW UI).*

> Screenshot not yet captured: delete confirmation dialog (Delete agent)
>
> Screenshot not yet captured: token pop-up after Generate (by design, never captured)

**Claude in Chrome prompts:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, Scanning Agents and tell me whether an agent named `<NEW_AGENT_NAME>` exists. If not, click Add agent and enter the name. If the team restriction checkbox is shown, show me the options and leave the choice to me. **Stop before Generate. Do not click Generate.** Do not read, copy, screenshot or repeat any token. Tell me you are waiting."

> "I stored the token myself and closed the pop-up. From the Scanning Agents list only, tell me the new agent's Name, Status and Agent ID. Do not open any pop-up that shows a token, and take no screenshot before the pop-up is closed."

> "Open Targets. Filter Scanning agent to `<OLD_AGENT_NAME>`. Report the number of rows. Select all, open the bulk action Assign scanning agent, choose `<NEW_AGENT_NAME>`, **stop before confirming** and ask me. After my yes and the confirmation, re-apply the filter and confirm zero rows remain."

> "Open the details page of `<OLD_AGENT_NAME>`. Report how many targets are linked. If any are linked, stop. Otherwise move to Delete agent and **stop before the confirmation click**. Wait for my explicit yes. If a pop-up shows a token, do not read, screenshot or repeat it."

**Fallback:** if a bulk action is greyed out, the role lacks the permission: stop and escalate to a SecOps user, use the per-target SCANNING AGENT section, or use the REST loop.

---

## O6. Objective & Governance Model: audit and reconciliation

**Objective.** Find unregistered agents, drift, unapproved targets and unexpected teams; keep a monthly archive of the audit log. **Owner:** Security (SecOps holds the Audit Log permission; Developer does not). **Cadence:** weekly reconciliation, monthly audit-log export.

| Check | Source | Pass condition |
|---|---|---|
| Every agent in SAW is in the agent register | `GET /scanning-agents/` | No unknown ID or name |
| Every register row exists in SAW | Same | No missing agent |
| `agent_version` equals the pinned tag in the register | Same | No drift |
| Targets per agent are inside approved CIDRs and owners | `GET /scanning-agents/{id}/targets/`, `GET /targets/{id}/` | No unapproved host |
| Targets carry the `team-<TEAM_SLUG>` label | Same | No unlabelled target |
| VM tags match the register | `az vm list` | `saw-agent-id` and `image-tag` match |
| Teams on each agent are as approved | Agent object, UI Scope column | No unexpected team |
| Team target counts are within quota | UI Teams page | Targets at or below Target quota |
| Audit log exported and archived | UI Audit Log CSV | File archived with the month's date range |

**User-action audit log.** The UI offers a CSV export with **Users**, **Start date**, **End date** (UTC) and **Export**. **Observed in SAW UI.** No audit API is known: schedule a periodic manual or UI export, or use a placeholder `<SAW_BASE_URL>/<AUDIT_LOG_API_IF_AVAILABLE>` if your tenant provides one. Azure Activity Logs, Key Vault diagnostics and Azure Firewall flow logs are the audit trail on the Azure side (**To validate in pilot**).

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant ST as Security Team
    participant CP as SAW Control Plane
    participant REG as Registers
    participant AZ as Azure
    ST->>CP: List agents and targets per agent
    CP-->>ST: Agent and target data
    ST->>REG: Compare with agent and target registers
    ST->>AZ: az vm list, compare tags
    alt unknown or drifted agent
        ST->>ST: Open incident candidate, find creator and targets
    end
    ST->>CP: Monthly: export audit log CSV for the month
    ST->>REG: Archive reconciliation note and CSV
```

### Option 1: Advanced parameterized MCP prompt templates

**Template M12: register reconciliation (parameter `<PASTE_REGISTER_ROWS>`)**

> "Using only the SAW MCP, read-only: (1) call `probely_list_scanning_agents` and compare with this register: `<PASTE_REGISTER_ROWS: agent ID, name, segment, tier, expected version>`. List agents in SAW but not in the register, register rows not in SAW, name mismatches and `agent_version` drift. (2) Call `probely_list_targets`, group by scanning agent, and list name, ID and label. Flag any target without a `team-` label. Report counts first. If any call errors, quote it and stop. Do not change anything."

*Expected tool output:* list outputs; the assistant does the comparison, so re-check any surprising result with REST before acting. **Where no MCP tool exists:** the audit log (MCP 1.3.0 has none) and team scope per agent. **Source-reviewed**

**Template M13: scan load sample**

> "Using only the SAW MCP, read-only: for each target of agent `<AGENT_ID>` (from `probely_list_targets`), call `probely_list_scans` and count scans in status `queued` or `started`. Report counts per target and the total. Say plainly that concurrency limits per agent are not documented, so this is a sample, not a capacity measurement."

### Option 2: Full REST API calls (cURL)

**Request 1: list agents and compare with the register.**

```bash
# register.csv lines: <AGENT_ID>,<NAME>,<SEGMENT>,<TIER>,<EXPECTED_VERSION>
# GET /scanning-agents/ : the live fleet. jq @csv writes id, name, version, online per row. sort makes comm work
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/" \
  | jq -r '.results[] | [.id, .name, .agent_version, (.online|tostring)] | @csv' | sort > saw-agents.csv

# comm -13 prints lines only in the second file (in SAW, not registered). comm -23 prints lines only in the first (registered, missing in SAW)
cut -d',' -f1 register.csv | sort > register-ids.txt
cut -d',' -f1 saw-agents.csv | tr -d '"' | sort > saw-ids.txt
echo "In SAW, not in register:";  comm -13 register-ids.txt saw-ids.txt
echo "In register, not in SAW:";  comm -23 register-ids.txt saw-ids.txt
```

**Sample response of the underlying GET (`200`, illustrative shape):** `{"count": 1, "results": [{"id": "<AGENT_ID>", "name": "<NAME>", "agent_version": "<VERSION>", "online": true}]}`. **Sample output (illustrative):**

```text
In SAW, not in register:
<UNKNOWN_AGENT_ID>
In register, not in SAW:
```

**Status codes and actions:** `200` compare; `401` replace the key, and do not compare an empty file; `403` use a SecOps key; `404` wrong URL; `429` back off 5, 15, 45 s; `5xx` retry, and never reconcile from a partial result. **Idempotency and retry:** a read, safe to repeat. An unknown agent is an incident candidate: find who created it (the **Creator** field on the details page), which targets use it, and whether a Dev Team user created it.

**Request 2: per-agent targets against the approved list.**

```bash
# For each agent in the register, list its target IDs, then read each target's URL host. Compare with <APPROVED_TARGET_REGISTER>
for AID in $(cut -d',' -f1 register.csv); do
  echo "agent $AID"
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/$AID/targets/" \
    | jq -r '.results[].id' | while read -r TID; do
      curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/targets/$TID/" | jq -r '[.id, .site.url] | @tsv'
    done
done
```

**Sample output (illustrative):** `agent <AGENT_ID>` then lines `<TARGET_ID>	<TARGET_URL>`. **Status codes and actions:** `200` compare hosts; `401` replace the key; `403` use a SecOps key; `404` an agent or target was deleted during the run, re-run; `429` back off and re-run the failed agent; `5xx` retry. **Idempotency and retry:** reads, safe to repeat.

**Request 3: audit log by API (placeholder only).**

```bash
# No audit endpoint is known. Use this only if your tenant provides one and substitute your value. Otherwise use the UI CSV export
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/<AUDIT_LOG_API_IF_AVAILABLE>"
```

**Sample response:** none documented. **Status codes and actions:** `200` archive the body with the date range; `401` replace the key; `403` the role lacks the Audit Log permission, use SecOps; `404` no such route in your tenant: **use the UI export in Option 3**; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

### Option 3: SAW Web UI

1. **Settings**, **Audit Log** (SecOps or higher). **Observed in SAW UI**
2. Set **Start date** and **End date** (UTC), optionally narrow **Users**, then click **Export** to download a CSV. The audit log is a **CSV export only**. Name the archive `audit-<YYYY-MM>.csv` in your evidence store.
3. **Settings**, **Scanning Agents**: filter **Status** and **Team**, read the **Scope** and **Targets** columns, and compare with the register.
4. **Settings**, **Teams**: compare **Targets** against **Target quota**, and check **API keys** per team for unexpected keys.

![Audit log page with Users, Start date, End date in UTC and Export to CSV](./images/02-audit-log-export.jpg)

*Figure 02. Audit log export. The CSV export is the only known audit channel (Observed in SAW UI).*

![Scanning Agents list with Status and Team filters and the Scope and Targets columns](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list, compared with the agent register (Observed in SAW UI).*

![Teams page with Targets and Target quota columns](./images/05-teams-page.jpg)

*Figure 05. Teams page: Targets against Target quota (Observed in SAW UI).*

> Screenshot not yet captured: API Keys page (per-team keys, unexpected entries)

**Claude in Chrome prompts:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, then Audit Log. Set Start date `<START_DATE>` and End date `<END_DATE>` (UTC). Leave Users empty. **Stop before clicking Export** and ask me to confirm. After my yes, click Export and report only the downloaded file name. Do not open or read the file in the chat."

> "Open Settings, Scanning Agents. For each row report Name, Status, Scope and Targets only. Compare with this register: `<PASTE_REGISTER_ROWS>` and list differences. Click only navigation."

**Checkpoints:** the date range in the export equals the requested range; the row count in the list equals the register count or differences are listed. **Fallback:** if the list is paged, visit every page and state the page count. If Audit Log or Export is missing, the role lacks the permission: use a SecOps user.

---

## O7. Objective & Governance Model: incident and token-leak response

**Objective.** Contain a possible agent-token exposure. **Rotate. Do not try to prove the leak did not happen.** A leak can be a pasted container inspection, a printed environment, a shared screen, a debug log, a shell-history line or a shipped log. **Owner:** Security on-call. **Change class:** emergency.

| Step | Action | Channel |
|---|---|---|
| 1 | Declare an emergency change. Name the incident owner | Process |
| 2 | Rotate with the recreate pattern (O5) | REST or UI. MCP cannot create or delete agents |
| 3 | Delete or redact the leaking artifact (chat message, ticket, log bundle, history file) where you can. Do not rely on that | Process |
| 4 | Stop forwarding any log stream that contained the token. Search the log index for the token's first 6 characters using a clean token file | Log platform |
| 5 | Review the agent record for unexpected `online` states or traffic in the exposure window (`latest_handshake`, `traffic_24h`; the UI shows Last seen, Traffic (last 24h) and the Connection stability date range). **To validate in pilot** as a detection method. Export the Audit Log CSV for the window (O6) | REST, UI |
| 6 | Review Azure diagnostic logs for Key Vault secret reads and VM changes (**To validate in pilot**) | Azure |
| 7 | If the SAW API key was also exposed, rotate it through your SAW key process. The agent token and the API key are separate credentials | SAW key process |
| 8 | Record the incident, the time the old token was retired and who confirmed the new agent online | Ticket |

### Detailed System & Sequence Visuals

```mermaid
sequenceDiagram
    autonumber
    participant Rep as Reporter
    participant ST as Security on-call
    participant CP as SAW Control Plane
    participant AZ as Azure logs
    participant DT as Dev Teams
    Rep->>ST: Possible token exposure
    ST->>ST: Declare emergency change, name owner
    ST->>CP: Rotate with recreate pattern (O5)
    ST->>CP: Read agent traffic and Last seen in exposure window
    ST->>CP: Export audit log for the window
    ST->>AZ: Review Key Vault reads and VM changes
    ST->>DT: Announce new agent ID
    ST->>ST: Record times and confirmer
```

### Option 1: Advanced parameterized MCP prompt templates

**Template M15: evidence read (parameters `<AGENT_ID>`, `<START>`, `<END>`)**

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>` and report `online`, `fallback`, `latest_handshake`, `agent_version` and any traffic fields. I am reviewing the exposure window `<START>` to `<END>`. Say plainly that you cannot tell me who used the token. If the call errors, quote it and stop. Do not change anything."

*Where no MCP tool exists:* creating or deleting the agent, generating a token, and reading the audit log. Use O5 and O6.

### Option 2: Full REST API calls (cURL)

Run the O5 Option 2 sequence (create, generate to a file, confirm online, bulk re-link, delete last), with the status codes and retry rules given there. Evidence read:

```bash
# GET .../scanning-agents/<AGENT_ID>/ : the exposed agent. latest_handshake, traffic_24h, rx_bytes and tx_bytes show activity in the window <START> to <END>
# This read cannot tell who used the token. It shows only unexpected online states or traffic (To validate in pilot as a detection method)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, online, latest_handshake, traffic_24h, rx_bytes, tx_bytes}'

# GET .../connection-stability/ : availability and disconnections for the window. Route Source-reviewed, body To validate in pilot
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/connection-stability/"
```

**Sample responses (`200`, illustrative shape):**

```json
{"id": "<AGENT_ID>", "online": true, "latest_handshake": "<ISO_TIMESTAMP>", "traffic_24h": "<NUMBER>", "rx_bytes": "<NUMBER>", "tx_bytes": "<NUMBER>"}
{"availability": "<PERCENT>", "disconnections": "<NUMBER>", "longest": "<DURATION>", "most_recent": "<ISO_TIMESTAMP>"}
```

**Status codes and actions:** `200` record the values with the time; `401` replace the key; `403` use a SecOps key; `404` the agent was already deleted, or the stability route is absent, use the audit log CSV and the UI; `429` back off 5, 15, 45 s; `5xx` retry. **Idempotency and retry:** reads, safe to repeat. Do not delay rotation to finish the evidence read.

**Leak check on the VM (prints a count only, expect 0; To validate in pilot):**

```bash
docker logs <CONTAINER_NAME> 2>&1 | grep -c -F -f <TOKEN_FILE_PATH>
```

A non-zero count means: rotate and stop forwarding those logs.

### Option 3: SAW Web UI

1. Follow O5 Option 3 (Add agent, **human checkpoint at Generate**, bulk **Assign scanning agent**, **Delete agent** last).
2. Open the old agent's details page: record **Last seen**, **Traffic (last 24h)** and the **Connection stability** date range for the exposure window. **Observed in SAW UI**
3. **Settings**, **Audit Log**: export the window (**Start date** and **End date** in UTC, **Export**) as in O6. The audit log is a CSV export only.
4. If the SAW API key was also exposed, replace it from the **API Keys** page through your key process.
5. Take no screenshot while a token pop-up is open.

![Agent details page with Last seen, Traffic last 24h and Connection stability](./images/07-agent-detail.jpg)

*Figure 07. Exposed agent details: Last seen, Traffic (last 24h) and Connection stability for the window (Observed in SAW UI).*

![Audit log page with Users, Start date, End date and Export](./images/02-audit-log-export.jpg)

*Figure 02. Audit log export for the exposure window (Observed in SAW UI).*

> Screenshot not yet captured: API Keys page (rotate a SAW API key)

**Claude in Chrome:** reuse the O5 prompts and add: "Do not open any page that shows a token, and do not take screenshots while one is open."

**Checkpoints:** new agent Connected; old agent target list empty; old agent deleted; audit CSV archived. **Fallback:** if Delete agent fails, leave the old container stopped and the old secret disabled, and escalate with the ticket.

---

## O8. Objective & Governance Model: decommission and disaster recovery

**Objective.** Retire an agent without orphaning targets, and rebuild a lost VM from IaC. **Owner:** Security. **Change class:** normal.

**Decommission steps:**

1. List the targets that use the agent and notify the owners (`GET /scanning-agents/<AGENT_ID>/targets/`, or the Targets list filtered by **Scanning agent**).
2. Re-link or unlink every target. Pause or move schedules that use the agent.
3. Stop and remove the container (container only, no recursive deletes):

```bash
docker stop <CONTAINER_NAME>
docker rm <CONTAINER_NAME>
```

4. Delete the agent in SAW last. Effects on targets, schedules and running scans are undocumented (P12). MCP has no delete tool.
5. Disable the Key Vault secret. Remove the token file from the VM by its exact name.
6. Close the firewall rules opened only for this VM. Delete the VM through IaC (`<IAC_REPO>`, `<IAC_MODULE_PATH>`).
7. Keep the logs for `<LOG_RETENTION>`. Update the register and Azure tags.

**DR (VM lost):** rebuild from IaC and reuse the **same** Key Vault token, so the agent ID and target links stay the same. Never run the old and new VMs at the same time. **To validate in pilot** (T-DR-1). For a region or segment outage, an optional cold standby is a separate agent with its own token plus a scripted bulk re-link (O5 Option 2 step 4). No supported HA pattern is documented. **Customer decision**

### Detailed System & Sequence Visuals

```mermaid
flowchart TD
    A["Decommission approved"] --> B["List targets on the agent"]
    B --> C["Notify owners, re-link or unlink targets"]
    C --> D{"Zero targets linked?"}
    D -->|"no"| C
    D -->|"yes"| E["docker stop and docker rm"]
    E --> F["Delete agent in SAW last"]
    F --> G["Disable Key Vault secret"]
    G --> H["Close firewall rules, delete VM through IaC"]
    H --> I["Keep logs for retention, update registers"]
    L["VM lost"] --> M["Confirm old VM is stopped"]
    M --> N["Rebuild from IaC with same Key Vault token"]
    N --> O{"online true and same agent ID?"}
    O -->|"yes"| P["Targets still linked, record change"]
    O -->|"no"| Q["Fallback: new agent, bulk re-link (O5)"]
```

### Option 1: Advanced parameterized MCP prompt templates

**Template M14: pre-delete check (parameter `<AGENT_ID>`)**

> "Using only the SAW MCP, read-only: list targets with `probely_list_targets` and report every target whose scanning agent is `<AGENT_ID>`. The answer must be zero. Also report agent `online`. If a call errors, quote it and stop. Do not change anything. There is no MCP tool to delete an agent. I will use REST or the UI."

**Template M16: post-rebuild check (parameters `<AGENT_ID>`, `<REBUILD_TIME>`)**

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>`. Print PASS or FAIL for each: `online` is true; the agent ID equals `<AGENT_ID>`; `latest_handshake` is newer than `<REBUILD_TIME>`. Then call `probely_list_targets` and report how many targets still use this agent. Do not start a scan."

### Option 2: Full REST API calls (cURL)

**Request 1: pre-check, must print 0.**

```bash
# GET .../scanning-agents/<AGENT_ID>/targets/ : targets still linked to the agent
# jq '.results | length'                       : prints the number. Delete only on 0
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq '.results | length'
```

**Sample output:** `0` (underlying body, illustrative: `{"count": 0, "results": []}`). **Status codes and actions:** `200` continue only on `0`, otherwise re-link (O5 step 4); `401` replace the key; `403` use a SecOps key; `404` the agent is already gone; `429` back off 5, 15, 45 s; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

**Request 2: delete the agent last.**

```bash
# -o /dev/null -w '%{http_code}\n' : discard the body, print only the status code
# -X DELETE                        : irreversible. Stop and remove the container first, and confirm Request 1 printed 0
curl -sS -o /dev/null -w '%{http_code}\n' -H "Authorization: JWT <SAW_API_KEY>" \
  -X DELETE "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/"
```

**Sample output:** `204` (no body). **Status codes and actions:** `204` deleted: disable the Key Vault secret and close the firewall rules; `401` replace the key; `403` use a SecOps key; `404` already deleted or wrong ID, confirm with a GET; `429` back off; `5xx` GET first, repeat only if the agent still exists. **Idempotency and retry:** a repeat may return `404`, meaning already deleted. Effects on targets, schedules and running scans are undocumented (P12). After a DR rebuild use the wait-for-online loop from O1.

### Option 3: SAW Web UI

1. **Targets**: filter **Scanning agent** to the agent being retired. Use the bulk action **Assign scanning agent** to move them, or open each target (gear, **Scanner** tab, **SCANNING AGENT**) and click **Unlink**, then **Save**. Re-filter: zero rows. **Observed in SAW UI**
2. **Settings**, **Scanning Agents**: confirm the **Targets** column for the agent is 0, then open the agent and click **Delete agent**. Stop before the confirmation click and wait for approval.
3. After a DR rebuild: the agent row returns to Connected with a fresh **Last seen** and the same **Agent ID**.

![Targets list filtered by Scanning agent with the bulk actions Delete target, Assign scanning agent and Change access scope](./images/06-targets-list.jpg)

*Figure 06. Targets list: empty the agent before deleting it (Observed in SAW UI).*

![Target settings SCANNING AGENT section with Agent name, Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target Unlink (Observed in SAW UI).*

![Agent details page showing the Delete agent and Edit agent buttons](./images/07-agent-detail.jpg)

*Figure 07. Agent details: Delete agent is the last step (Observed in SAW UI).*

> Screenshot not yet captured: delete confirmation dialog (Delete agent)

**Claude in Chrome prompt:** use the delete-agent prompt in O5. **Checkpoints:** zero linked targets before delete; after DR, same Agent ID and Connected. **Fallback:** if the agent ID changed after a rebuild, treat it as a rotation and run the O5 re-link.

---

## Troubleshooting: symptom, cause, fix

All Linux fixes are **To validate in pilot** unless stated. Use the decision tree in the visuals section first.

| # | Symptom | Likely cause | Fix |
|---|---|---|---|
| 1 | `Error downloading agent config: invalid base58 digit` | The SAW API key (or another string) was put in the agent token setting. The agent token is base58. **Source-reviewed** | Use the agent token created in the console. Never reuse the API key |
| 2 | `Could not start the kernel agent! Falling back to userspace mode...`, or `Determined run mode: user` when kernel was expected | `NET_ADMIN` missing, kernel without WireGuard, firewall tooling not usable in the container, or `FARCASTER_TRANSPORT=ws`. **Source-reviewed** | Add `cap_add: [NET_ADMIN]`. Check `uname -r`, load and persist the WireGuard module. If userspace is acceptable, set `RUN_MODE=--user` so the choice is explicit |
| 3 | No `Running...` line for several minutes in kernel mode | UDP wait up to 90 s, WebSocket attempt about 3.5 minutes after launch. **Documented** | Wait at least 4 minutes, then read the `Connecting to Probely` lines |
| 4 | Agent runs but never prints `Running...` | Userspace mode, where the marker is `Agent successfully started`. **Source-reviewed** | Monitor on either marker, or on `online: true` |
| 5 | Console shows **Connected over TCP (UDP recommended)** (`fallback: true`) | A firewall drops UDP 443 to the regional hub. HTTP proxies cannot carry UDP. **Documented** / **Observed in SAW UI** | Allow UDP 443 and TCP 443 to `hub.farcaster.probely.com` (or your regional hub) by hostname, then restart the agent. Interim: `FARCASTER_TRANSPORT=tcp` |
| 6 | WebSocket transport times out (`context deadline exceeded`) | TLS inspection without your CA, a proxy blocking the upgrade, or an unaccepted hub path | Test `FARCASTER_TRANSPORT=tcp` first. For WebSocket set `FARCASTER_CUSTOM_CA` and allow WebSocket on the proxy. Ask your Snyk team |
| 7 | `x509: certificate signed by unknown authority` on config download (kernel mode behind inspection) | Kernel mode reads `SSL_CERT_FILE`, not `FARCASTER_CUSTOM_CA`. **Source-reviewed** | Preferred: exempt the SAW hosts from inspection. Otherwise set `SSL_CERT_FILE` to a bundle of public roots plus your inspection root and `FARCASTER_CUSTOM_CA=<CORP_CA_PEM_PATH>` for userspace |
| 8 | Config downloads but the tunnel breaks behind inspection | UDP and TCP fallback are not TLS and do not survive inspection or application-identification rules. **Documented** | Bypass inspection and application identification for the API and hub hosts |
| 9 | `HTTP_PROXY cannot be set to localhost` and the container exits | A loopback proxy address is rejected. **Source-reviewed** | Use a non-loopback address the container can reach |
| 10 | Targets unreachable only when a proxy is set (kernel mode) | Scan traffic outside default private ranges is sent through the proxy. **Source-reviewed** | Keep targets in private ranges, use no proxy for the agent, or ask your Snyk team about the exempt list |
| 11 | VM loses connectivity or SSH after the agent starts | Host networking, with kernel mode applying drop rules to the host. **Source-reviewed** | Never use `network_mode: host`. Use the default bridge network. Recover from the serial console, stop the container, check the firewall policy |
| 12 | After a recreate: `Could not configure the agent`, or an empty `/run/farcaster` | `tmpfs: /run` is missing | Add `tmpfs: [/run]` to the compose file |
| 13 | Config download fails for a US or AU tenant behind a strict allow-list | The agent tries the EU API host first, then US, then AU, unless `FARCASTER_API_URL` is set. **Source-reviewed** | Allow all three API hosts, or allow only your region and set `FARCASTER_API_URL=<REGION_API_URL>` |
| 14 | A warning names the EU hub though the tenant is US or AU | The warning text always names the EU hub. **Source-reviewed** | Open the hub for your region |
| 15 | `docker pull` fails or stalls | Registry or download hosts are blocked | Allow the registry hosts and download hosts, or use an internal registry mirror |
| 16 | Agent online but the target scan fails or cannot start | Target not assigned, name does not resolve from the agent network, port blocked, or no schema on an API target | Check assignment (`GET /targets/<TARGET_ID>/`), test the URL from a container on the agent network, upload the schema |
| 17 | `403 Forbidden` on target create or update, or 0 agents and 0 targets listed | Read-only key, a key for the wrong tenant, or a role without the permission (Developer has no Create Target and no Scanning Agent Management) | Use a key and role with the permission for the right tenant (SecOps for agents), or the custom role from the Create Target decision |
| 18 | MCP scan start crashes with `'str' object has no attribute 'update'` | MCP 1.3.0 hides the real error, often "Set the API schema before starting a scan". **Source-reviewed** | Upload the schema (REST or UI), or start the scan with REST to see the real error |
| 19 | `400 Scan profile 'lightning' not allowed on 'api' targets` | `lightning` is for web targets only. **Documented** | Use `api_normal` or `api_full` |
| 20 | `probely_get_target_settings` returns 404 | The MCP calls a route that is not available. **Source-reviewed** | Use `probely_get_target` and read `site.api_scan_settings` |
| 21 | Zero findings on new routes, unsure they were tested | Zero findings is not coverage, and the MCP has no endpoint list | Fetch the endpoints CSV and check for a 2xx row per route |
| 22 | A readiness script waits for `Running...` and hangs | The agent fell back to userspace | Accept either marker, or check `online: true` |
| 23 | Container flaps with `Connection to Probely seems down` | Handshake older than about 190 s: intermittent egress or a wrong VM clock | Check UDP and TCP 443 to the hub and time sync (`timedatectl`). Read the preceding 100 log lines |
| 24 | Token appears in the process list or shell history | Token passed inline on a command line | Rotate (O5, O7). Use a root-owned `0600` file or a pipe from Key Vault |
| 25 | Every endpoints-CSV row is `401` | The scanning identity could not log in | Check authentication settings and that the test user is valid and not locked out |
| 26 | Dev Team cannot assign the agent to its target | Team not in the agent scope, or the user's role lacks Change Target Settings | Add the team (O2), check the role under Settings, Roles |
| 27 | Unknown agent appears in the Scanning Agents list or `GET /scanning-agents/` | An agent created outside the register | O6: use the Creator field and the Audit Log CSV to find who created it, check its targets, then register or remove it |
| 28 | Audit Log menu or Export is missing | The signed-in role lacks the Audit Log permission (Developer) | Use a SecOps user |

**Support case, collect only:** the `docker ps` status line, the last 200 log lines, the image tag and digest, and `uname -r`. Do not attach compose files, environment files or inspect output without redaction.

## Commands never to run

**Never run these on the VM, and never share their output.** Each can print the agent token or proxy credentials.

| Do not run | Why | Safe alternative |
|---|---|---|
| `docker inspect <CONTAINER_NAME>` (or `docker container inspect`) | Prints the container environment, including the token | `docker ps --format '{{.Names}} {{.Status}}'` |
| `docker compose config` (plain) | Expands environment values into the output | `docker compose config --quiet` |
| `docker exec <CONTAINER_NAME> env`, `printenv`, `env` in a shell that holds the token | Prints the token | Fixed-string log greps (O1) |
| `cat /proc/<pid>/environ`, `ps eww`, `ps auxe`, `cat /proc/<pid>/cmdline` | Show process environment or arguments | `docker ps` |
| `cat`, `less` or `grep` on the token file | Prints the token | `sudo stat -c '%U:%G %a %s' <ENV_FILE_PATH>` |
| `systemctl show <unit>` on a unit with an inline token | Prints `Environment=` | `systemctl is-active <unit>` |
| Typing the token as a command argument, then `history` | Lands in shell history and the process list | `read -rs`, or a pipe from Key Vault |
| `FARCASTER_DEBUG_LEVEL` above 0 in production | Diagnostics can include proxy credentials | Keep it at 0 |
| `bash -x` or `set -x` around token commands | Echoes expanded values | Run commands plainly |
| Pasting terminal output, compose files or screenshots into chat, a ticket or an AI prompt before checking | The token may be in them | Paste only the marker lines from O1 |
| `rm -rf` on any agent, compose or token directory. **Prohibited, never run.** | Risk of deleting more than intended | Remove the named files only, as in O8 |
| Starting a second container with the same token, or kernel mode with `network_mode: host` | Undefined behaviour, or loss of VM connectivity | One container per token, bridge network |
| Taking or sharing a Claude in Chrome screenshot while a token pop-up is open | The token is on screen | Close the pop-up first |

Anyone in the `docker` group can read container environments through the Docker socket. Treat that group as root-equivalent. **To validate in pilot**

**Safe patterns:** one root-owned `0600` token or env file, or a pipe from Key Vault. Never put the token in Azure custom data or extension settings. Bound logs with Docker `json-file` options (`max-size`, `max-file`). Read logs with `--tail 200` or `--since 30m` and filter with `grep -E`. After any change to the token or env file, recreate the container (`up -d --force-recreate`), because `docker restart` re-uses the environment it was created with.

## Open questions for your Snyk team

| Day-2 decision blocked | Question |
|---|---|
| Rotation and leak response | Does `generate` invalidate the old token at once? Does a running agent drop? Is there a console regenerate action, and which role may use it? |
| Decommission | What does `DELETE /scanning-agents/{id}/` do to linked targets, schedules and running scans? |
| Automation | Is `POST /scanning-agents/` plus `generate` supported for production automation, and with which permissions? |
| RBAC | Can an API key be scoped to a team? Does team restriction block assignment, and does it hide data between teams? Can `PATCH` update `teams`? Is a custom role with Create Target but without Scanning Agent Management supported? |
| Audit | Is there an audit-log API, or only the UI CSV export? What retention does the audit log have? |
| Capacity and HA | Concurrent scans per agent, expected duration, licence limits, a supported HA pattern, whether two agents may share a VM, whether a rebuilt VM may reuse a token |
| Pinning | Are `v3.0.N` tags immutable? Recommended pin level? Advisory channel? Is the `-modern` image recommended? |
| Modes and TLS | Kernel versus userspace recommendation, supported Linux distributions, whether `SSL_CERT_FILE` is the supported route in kernel mode |
| Monitoring | Is a Docker `HEALTHCHECK` planned, and is the local control socket supported for monitoring? |

---

# Implementation & Architectural Considerations

## Decision matrix

| Area | Decision | Recommended default | Alternative and when | Evidence | Owner |
|---|---|---|---|---|---|
| Tenancy | Shared versus dedicated agent | One agent and VM per network segment and environment tier, restricted to the owning teams | Dedicated agent, VM and subnet for regulated data or a separately accredited zone, or heavy scan load | Segment guidance **Documented**; tier split **Customer decision** | Security |
| Production scanning | Policy | Non-production by default; production only with written approval from Security and the application owner | A separate production agent per segment, added after approval | **Documented** (human gate); policy **Customer decision** | Security, application owner |
| Roles | Who creates targets | Custom role: Developer plus Create Target, for team leads | Security registers targets using SecOps (A); SecOps for leads (C, not recommended) | **Observed in SAW UI**; choice **Customer decision** | Security |
| Agent creation control | Who may create agents | Only SecOps (Developer lacks Scanning Agent Management) | Weekly inventory reconciliation detects exceptions | **Observed in SAW UI** | Security |
| Run mode | Kernel or userspace | Kernel mode (`NET_ADMIN`), mode line checked after every start | Userspace (`RUN_MODE=--user`) only when set on purpose | **Source-reviewed** | Security |
| Egress | Control | Azure Firewall hostname network rules, TLS inspection bypassed for SAW hosts | WebSocket transport with `FARCASTER_CUSTOM_CA` behind inspection | **Documented** / **Source-reviewed** | Security, network |
| Rotation | Pattern | Recreate (new agent, re-link, delete old last) at `<ROTATION_INTERVAL>` | Regenerate on the same agent ID only after P11 | **Documented** endpoints; effects **To validate in pilot** | Security |
| Image | Policy | Tag plus digest pinned, monthly review, canary order | Faster cadence for security fixes | **Documented** (registry); policy **Customer decision** | Security |
| Audit | Evidence | Monthly UI audit-log CSV export plus weekly API reconciliation | Audit API if your tenant provides one | **Observed in SAW UI** | Security |
| IaC | Tool | `<IAC_TOOL>` module in `<IAC_REPO>`; the module never takes the token as an input | Azure CLI scripts for the pilot only | **Customer decision** | Security |

## Security hardening checklist

Mark each box only after the item has been done on the real VM. All are **To validate in pilot** unless labelled.

**Runtime**
- [ ] Image pinned to `<PINNED_TAG>` with digest `<PINNED_DIGEST>` recorded. No `latest`, no floating `v3`. **Documented**
- [ ] Container uses a bridge network, `NET_ADMIN`, `tmpfs: /run`, `restart: unless-stopped`. No `network_mode: host`, no `privileged`, no `/dev/net/tun`, no published ports. **Source-reviewed**
- [ ] Run mode confirmed from the log and matches intent.
- [ ] One container per agent token. Agent restricted to the intended teams.
- [ ] Docker enabled at boot; reboot test passed (P14); kernel module persisted if kernel mode is intended (P15).
- [ ] Log rotation configured.

**Network**
- [ ] No public IP on the VM. NSG denies inbound with an explicit rule. **Documented** (Microsoft)
- [ ] Outbound allowed only to approved target CIDRs and the firewall path.
- [ ] Egress by hostname: all three regional API hosts (or `FARCASTER_API_URL` set), the regional hub host on UDP 443 and TCP 443, DNS, registry hosts.
- [ ] UDP 443 open so production does not rely on TCP fallback (`fallback: false` observed).
- [ ] TLS inspection bypassed for the SAW hosts.
- [ ] Azure platform addresses blocked from the container (P17).

**Secrets, identity and SAW access**
- [ ] Token only in Key Vault and a `0600` root-owned file. Managed identity has Secrets User on one secret only.
- [ ] `FARCASTER_DEBUG_LEVEL` is 0.
- [ ] Leak check on shipped logs returns 0.
- [ ] SAW API keys never on a VM. Keys for Security separate from keys for Dev Teams.
- [ ] Dev Teams have no VM login and no `docker` group membership.
- [ ] Dev Team members hold Developer or the approved custom role, not SecOps, Admin or Owner. **Observed in SAW UI**
- [ ] Audit Log permission limited to Security.

## Multi-tenant isolation between Dev Teams

| Control | Isolates what | Does not isolate | Evidence |
|---|---|---|---|
| Separate subnet and outbound rules per agent VM | Which network ranges a team's scans can reach | Anything between teams that share an agent | **To validate in pilot** |
| Agent team scope ("Restrict scanning agent's scope to selected teams") | Which teams may use the agent in SAW | Network reach. Hiding data between teams is not in sources | **Documented** / **Observed in SAW UI**; effect **To validate in pilot** |
| Target label `team-<TEAM_SLUG>` | Reporting and audit by owner | Access | **Source-reviewed** |
| Per-team target quota (Teams page) | Prevents one team from consuming the tenant's target allowance | Network reach | **Observed in SAW UI** |
| Role split (Developer versus SecOps) | Who can create or delete agents, read the audit log, manage users | Network reach | **Observed in SAW UI** |
| Separate Key Vault secret per agent | Token custody and blast radius of one compromise | Network reach | **Customer decision** |
| Separate agent per environment tier | Production versus non-production reach | Teams within a tier | **Customer decision** |
| Dedicated agent, VM and subnet | A team's reach and capacity | Costs more: one VM, secret, alert and upgrade per team | **Customer decision** |

A shared agent gives every team on it the same network reach. Isolation is real only where the subnet, NSG and firewall rules enforce it. Pilot tests T-RBAC-1 and T-RBAC-2 decide how far SAW restriction can be relied on.

## Scaling, cost and resource quotas

| Item | What the sources support | Placeholder or control |
|---|---|---|
| Minimum agent resources | 1 CPU, 512 MB RAM, 1 GB storage. **Documented** | n/a |
| Standard VM | `Standard_D2s_v5`, 30 GiB Standard SSD. Fit **To validate in pilot** (P20) | n/a |
| Concurrent scans per agent, throughput, scan duration | **Not in the sources** | `<MAX_CONCURRENT_SCANS_PER_AGENT>`, `<EXPECTED_SCAN_DURATION>`; measure in P20 |
| SAW licence limits (targets, scans, agents) | **Not in the sources** | Confirm in your tenant. Per-team target quotas are visible on the Teams page (**Observed in SAW UI**) |
| High availability | No documented pattern: one container per token | Cold standby is a customer decision |
| Azure vCPU quota and SKU availability | Check before each build. **Documented** (Microsoft) | `az vm list-usage`, `az vm list-skus` |
| Cost | Grows with VM count (compute, disk, log ingestion). Do not quote prices | `<COST_PER_VM_MONTH>`; allocate by tag (`cost-center`, `env`, `segment`) |
| Burstable VMs | B-series v2 lose CPU when credits run out during long scans. Use only after measuring and with a CPU-credit alert. **Documented** (Microsoft) | n/a |
| UDP 443 | Without it, the tunnel runs TCP inside TCP and large scans may slow or fail. **Documented** | Allow UDP 443 to the hub |
| Auto-shutdown | Only on pilot or throwaway VMs, never on production agents | n/a |
| Log cost | Docker log rotation; ship failure lines and markers only | `<LOG_SINK>` |

**When to add a VM (Customer decision, thresholds are placeholders):**

1. A new network segment or environment tier: always add a new agent and VM.
2. A team needs isolation: dedicated agent, VM and subnet.
3. Peak CPU or memory during scans stays above `<CPU_THRESHOLD>`: resize first, then split teams across two agents in separate subnets.
4. Scan wait times regularly miss `<SCAN_WAIT_SLA>`, or teams keep fighting over maintenance windows: split the agent.
5. An agent has had no linked targets for `<IDLE_DAYS>`: decommission it (O8).
6. A team approaches its Target quota: raise the quota on the Teams page or review stale targets.

Never run a second container with the same token.

```bash
# Azure side: quota and SKU checks (To validate in pilot)
az vm list-usage --location <REGION> -o table
az vm list-skus --location <REGION> --size Standard_D2s_v5 -o table
```

## Audit logging and evidence

| Evidence | Source | Who | Evidence label |
|---|---|---|---|
| Agent state (`online`, `fallback`, `latest_handshake`, `agent_version`, `agent_os`, `traffic_24h`, `rx_bytes`, `tx_bytes`; connection stability) | REST, MCP get, UI details page | Security | **Documented** / **Observed in SAW UI** |
| Targets per agent | `GET /scanning-agents/{id}/targets/`, UI Targets filter | Security | **Documented** |
| Scan records (status, profile, severity counts, reports) | REST, MCP, UI | Dev Team; Security audits | **Documented** / **Source-reviewed** |
| Coverage: endpoints CSV, archived with the CI run | `GET /targets/{id}/scans/{scan_id}/endpoints/` | Dev Team; Security samples | **Documented**; column layout **To validate in pilot** |
| SAW user-action audit log (who created, changed or deleted agents, targets, scans, users) | UI **Settings**, **Audit Log**, CSV export (Users, Start date, End date UTC). No audit API known: `<AUDIT_LOG_API_IF_AVAILABLE>` | Security | **Observed in SAW UI** |
| Firewall flows | Azure Firewall logs | Security, network | **Documented** (Microsoft) |
| VM and container logs (mode line, ready marker, failure lines only) | Azure Monitor Agent with a data collection rule (`<LOG_SINK>`) | Security | **To validate in pilot** |
| Key Vault access, role assignments, VM changes | Azure diagnostic and activity logs | Security | **To validate in pilot** |
| Change records (tag, digest, previous tag, rotation date, who confirmed online) | Change ticket | Security | **Customer decision** |

Retention: `<LOG_RETENTION>`. **Never log the token.** If it appears anywhere, rotate. Schedule the monthly UI audit-log export as a recurring task with a named owner; because the export is manual, record the date and file name in the evidence store.

## Failure recovery and disaster recovery

| Failure | Response | Evidence |
|---|---|---|
| Container crash or lost tunnel | `restart: unless-stopped` and the kernel watchdog (restarts after about 190 s without a handshake) | **Source-reviewed** |
| VM reboot or Azure maintenance | Docker enabled at boot, WireGuard module persisted, run mode re-checked | **To validate in pilot** (P14, P15) |
| VM lost | Rebuild from IaC and reuse the same Key Vault token, so the agent ID and target links stay the same. Never run old and new VMs at the same time | **To validate in pilot** (T-DR-1) |
| Region or segment outage | Optional cold standby: a separate agent with its own token in a peer region or segment, plus a scripted bulk re-link (O5). No documented HA pattern | **Customer decision** |
| Token compromise | Recreate rotation (O5, O7) | **To validate in pilot** |
| SAW hub or API unavailable | Nothing to fix on the VM. Check status and wait | **Customer decision** (process) |
| Bad upgrade | Rollback to the previous tag and digest (O4) | **To validate in pilot** (P16) |
| Accidental deletion of an agent in SAW | Create a new agent, store its token, start it, bulk re-link (O5). The old token cannot be reused | **To validate in pilot** (P12) |

## Pilot validation register

| ID | Item | Pass condition |
|---|---|---|
| P11 | Effect of `generate` on the old token and a running tunnel | Observed and written down for the tenant |
| P12 | Effect of `DELETE` on targets, schedules and running scans | Observed on a throwaway agent |
| P13 | `POST /scanning-agents/` and `generate` with a Security API key | Agent created, token stored without printing, permissions recorded |
| P14 | Reboot returns the agent to `online: true` unattended | Passed |
| P15 | Kernel module persistence | Module loaded after reboot, `Determined run mode: kernel` |
| P16 | Upgrade and rollback keep the agent ID and token | Both end with `online: true` and the expected `agent_version` |
| P17 | Container cannot reach Azure platform addresses | Host rule blocks them |
| P20 | VM size fit and scan capacity | CPU and memory peaks measured |
| T-RBAC-1 | Team restriction blocks assignment by users outside the team; `PATCH` can update `teams` | Both observed |
| T-RBAC-2 | Restriction behaves the same across UI, REST and MCP | Observed |
| T-DR-1 | Rebuilt VM reuses the token and the agent ID stays the same | Agent `online: true`, targets still linked |
| T-ROLE-1 | A custom role (Developer plus Create Target) can create targets and cannot manage agents or read the audit log | Observed |
| T-UI-1 | Every `Screenshot not yet captured` screen and every Claude in Chrome prompt in this file runs read-only and redacted | Captures saved, selectors confirmed |

Run each test on a disposable VM and a throwaway agent in a non-production team. Never test rotation or the host-network hazard on a production agent. Save token-free output with the date, kernel version, Docker version, image tag and digest. Re-run the register after any agent minor-version upgrade.

---

**End of reference.** Return to the action card: [saw-farcaster-operation-tldr.md](./saw-farcaster-operation-tldr.md).
