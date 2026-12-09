# Objective

The Central Security Team runs Snyk API & Web (SAW) Farcaster scanning-agent VMs on Linux in Azure as shared scanning infrastructure for **all** Development Teams. This card covers **Day-2 management, auditing and lifecycle** of that fleet. It is the short, action-oriented companion to [saw-farcaster-operation-reference.md](./saw-farcaster-operation-reference.md).

> **Validate in a pilot first.** Linux and Azure commands and every Claude in Chrome prompt in this file are **To validate in pilot**. None has been run in your environment. Replace every angle-bracket placeholder with your own value (`<SAW_BASE_URL>` is your tenant's SAW API base URL, `<SAW_CONSOLE_URL>` is the web console address, `<SAW_API_KEY>` is a Security Team API key). Where this file shows `[UI ...]` or `<...PATH...>`, the sources do not name the exact route or control, so substitute your own value.

**Evidence labels (word for word):** **Documented** (public SAW docs, API reference, agent repository, Microsoft docs), **Source-reviewed** (read in public code: agent v3.0.79, SAW MCP server 1.3.0; not run on Linux), **Observed in SAW UI** (seen live in a SAW tenant; usable as exact selectors), **To validate in pilot** (proposal, not yet run).

## Operations covered

| ID | Operation | Result you can show an auditor |
|---|---|---|
| O1 | Fleet health check | Exceptions list: `online`, `fallback`, `agent_version` |
| O2 | Onboard or offboard a Dev Team | Register updated, team added to or removed from the agent |
| O3 | Coverage evidence | Endpoints CSV with a 2xx row per expected route |
| O4 | Image upgrade and rollback | Change record: tag, digest, previous tag; agent ID unchanged |
| O5 | Token rotation | New agent online, targets re-linked, old agent deleted last |
| O6 | Audit and reconciliation | Agent register matches SAW; audit log CSV exported |
| O7 | Incident and token-leak response | Rotation started on suspicion; incident record |
| O8 | Decommission and disaster recovery (DR) | Targets moved, agent deleted last; VM rebuilt from IaC |

## Rules that never change

1. The agent token lives only on the VM (read from Key Vault). SAW API keys live only on workstations or CI, never on the VM. Mixing them fails with `invalid base58 digit`. **Documented**
2. SAW cannot build or manage VMs. VMs change only through Azure CLI or infrastructure as code (IaC). SAW has only **agent**, **target**, **team** and **scan** objects. **Documented**
3. The network, not SAW, is the security boundary. Restricting an agent to teams controls who may use it in SAW; it does not limit what the agent can reach. **To validate in pilot**
4. One container per agent token, one agent per VM. **Documented** (single replica) and a customer decision.
5. A human approves each scan start. Zero findings is not coverage; the endpoints CSV is. **Documented**
6. If a token may have been exposed, rotate it. Do not try to prove the leak did not happen.

## Cadence

| Cadence | Task | Operation | Channel | Output to record |
|---|---|---|---|---|
| Daily | Fleet health: `online`, `fallback`, `latest_handshake`, `agent_version` | O1 | MCP, REST or UI | Exceptions list |
| Daily | Alert triage: `online` false more than 5 minutes pages; `fallback` true is reviewed within a day | O1 | Alerting plus any channel | Ticket per alert |
| Weekly | Reconcile `GET /scanning-agents/` against the agent register | O6 | REST or MCP | Reconciliation note |
| Weekly | Targets per agent against the approved-target register | O6 | REST | Unapproved targets list |
| Weekly | Coverage sample: one recent scan per team | O3 | REST or UI | Evidence archive entry |
| Monthly | Image release review, then upgrade in order: pilot, non-production, production | O4 | Azure CLI plus VM-local commands | Change record |
| Monthly | Audit log export for the month | O6 | UI (CSV export) | Archived CSV |
| Monthly | Quota and capacity review (CPU peaks, scan wait, vCPU quota, per-team target quota on the Teams page) | O6 | Azure plus UI | Capacity note |
| Every `<ROTATION_INTERVAL>` and after any exposure | Token rotation, recreate pattern | O5, O7 | REST or UI | Rotation record |
| On request | Dev Team onboarding or offboarding | O2 | REST, UI | Register update |
| On request | Decommission, DR rebuild | O8 | REST, UI, Azure CLI or IaC | Change record |

---

# Architecture & Workflow Visual

Four actors. The Security Team manages the agent object and the VM. The Dev Teams use the agent for their own targets. The VM dials out to the SAW control plane; nothing connects in to it.

```mermaid
sequenceDiagram
    autonumber
    participant ST as Security Team
    participant CP as SAW Control Plane
    participant VM as Farcaster VM
    participant DT as Dev Teams

    Note over ST,DT: Set up and onboard
    ST->>CP: Create agent, restrict to teams, generate token once
    ST->>VM: Store token in Key Vault, start the pinned image
    VM->>CP: Outbound tunnel, handshake
    DT->>CP: Register targets, assign permitted agent
    Note over ST,DT: Daily and weekly operation
    ST->>CP: Read agent health, targets per agent, audit log
    CP-->>ST: online, fallback, version, targets
    DT->>CP: Start approved scans
    CP->>VM: Scan traffic through the tunnel
    VM->>DT: Targets are reached from the agent network
    DT-->>ST: Endpoints CSV as coverage evidence
    Note over ST,DT: Monthly lifecycle
    ST->>DT: Announce maintenance window
    ST->>VM: Upgrade or roll back the pinned image
    ST->>CP: Rotate token by recreate, re-link targets, delete old agent last
    ST->>DT: Report new agent ID and capacity review
```

---

# Step by Step Implementation User Guide (3 Execution Channels)

Pick one channel per task.

| Channel | Use it for | Gap |
|---|---|---|
| Option 1: AI Agent Prompts (SAW MCP) | Interactive read-only checks and reports | MCP 1.3.0 has **no tool** to create, generate, delete or change the teams of an agent, no endpoints-CSV tool, no audit-log tool, no domain-verification tool. **Source-reviewed** |
| Option 2: REST API Calls (cURL) | Automation, rotation, bulk re-link, reconciliation. Every command below carries `#` comments, an illustrative sample response, status codes with actions, and idempotency and retry notes | Create-agent and generate calls are **Documented** but not yet run (pilot test P13) |
| Option 3: SAW Web UI | When neither MCP nor an API key is available; the audit log CSV export | UI facts below are **Observed in SAW UI**; anything marked `[UI ...]` is a placeholder |

**Role fit (Observed in SAW UI).** The built-in **SecOps** role covers everything except billing, including Scanning Agent Management, Audit Log, and Role, Team and User Management. Use it, or a custom role with the same rights, for the Security Team. The built-in **Developer** role can Start Scan, Change Target Settings, Change Finding State, View Target and Domain Management. It has **no** Create Target, **no** Scanning Agent Management and **no** Audit Log. See the decision in O2.

**REST setup (once per shell, on a workstation or CI runner, never on the VM).** The examples below show `-H "Authorization: JWT <SAW_API_KEY>"` so each command is self-describing. In practice keep the key out of command lines:

```bash
umask 077
read -rs -p 'SAW API key: ' SAW_KEY_IN; echo
printf 'Authorization: JWT %s\n' "$SAW_KEY_IN" > "$HOME/.saw-auth-header"
unset SAW_KEY_IN
# then add -H "@$HOME/.saw-auth-header" in place of the Authorization header (curl 7.55 or later)
```

**Claude in Chrome rules for every UI prompt.** Start read-only. Stop before any Generate, Save, Delete agent, Delete target or Export confirmation and wait for my written "yes". Never read, copy, screenshot or repeat a token, password, API key or `Authorization` value. If the tenant name is not `<TENANT_NAME>`, stop.

**How these screenshots were captured, and how to refresh them.** Every image under `./images/` was captured live from a SAW tenant with Claude in Chrome and is already redacted (generic example names, IDs and emails). Any refreshed capture must be redacted the same way (tenant, user names and emails, agent names and IDs, target names and hostnames) before it is stored or shared, and never taken while a token pop-up is open. A screen with no image carries a visible line `> Screenshot not yet captured: <screen>`. Refresh prompt (read-only):

> "Confirm the tenant is `<TENANT_NAME>`. Navigate to `<SCREEN>`. Click only navigation and tabs. Take one screenshot with save_to_disk to `<CAPTURE_FILE_NAME>`. Redact tenant name, user names and emails, agent names and IDs, target names and hostnames before saving. Report only what the screen shows. Do not open any pop-up that shows a token."

## O1. Objective: fleet health check

### Objective

Confirm every agent is `online: true`, `fallback: false` and on the pinned `agent_version`. Surface exceptions first.

### Workflow

```mermaid
flowchart TD
    A["Start daily check"] --> B["List all agents"]
    B --> C{"online is false?"}
    C -->|"yes"| D["Page: run VM-local status check"]
    C -->|"no"| E{"fallback is true?"}
    E -->|"yes"| F["Warn: ask network team to allow UDP 443 to the hub"]
    E -->|"no"| G{"agent_version equals pinned version?"}
    G -->|"no"| H["Warn: version drift, plan O4"]
    G -->|"yes"| I["Healthy: record in exceptions list"]
```

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: call `probely_list_scanning_agents`. For every agent report only id, name, `online`, `fallback`, `latest_handshake` and `agent_version`. List first any agent with `online` false, then any with `fallback` true, then any whose `agent_version` is not `<PINNED_VERSION>`. End with counts. If a call errors, quote the error and stop. Do not create, update or delete anything. Never print any token."

> "Using only the SAW MCP, read-only: for scanning agent `<AGENT_ID>` call `probely_get_scanning_agent` and `probely_list_targets`. Report `online` and `latest_handshake`, and list the targets that use this agent with name, ID and label. Flag labels that do not start with `team-`."

Connection stability has no MCP tool: use REST or the UI.

### Option 2: REST API Calls (cURL)

**Call 1. List all agents (read-only).**

```bash
# -sS                                  : silent mode, but still print errors
# -H "Authorization: JWT <SAW_API_KEY>": Security Team API key (SecOps role). In practice use the header file from the REST setup. A wrong key gives 401, a wrong role gives 403
# -H "Accept: application/json"        : ask for JSON
# URL <SAW_BASE_URL>/scanning-agents/  : lists every agent in the tenant (no payload on a GET)
# jq filter                            : keep health fields. Check online == true, fallback == false, agent_version == <PINNED_VERSION>, latest_handshake recent
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" \
  | jq '.results[] | {id, name, online, fallback, latest_handshake, agent_version, agent_os, traffic_24h}'
```

*Sample response (illustrative shape, placeholders only):* `{"count": 1, "results": [{"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true, "fallback": false, "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<VERSION>", "agent_os": "<OS>", "traffic_24h": "<NUMBER>"}]}`. A `count` of 0 usually means the wrong tenant or key.

**Status codes (action):** `200` read the fields; `401` key missing or invalid, replace it; `403` role lacks Scanning Agent Management or wrong tenant, use a SecOps key; `404` wrong path or tenant URL; `429` wait and retry with back-off 5, 15, 45 s; `5xx` transient, retry up to three times, then escalate. **Idempotency and retry:** a read, safe to repeat, creates nothing. Page only when `online` stays false for more than 5 minutes, not on one failed call.

**Call 2. One agent.**

```bash
# GET <SAW_BASE_URL>/scanning-agents/<AGENT_ID>/ : one agent. <AGENT_ID> comes from Call 1 or the register
# jq filter                                      : same health fields. Check that the id equals <AGENT_ID>
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, name, online, fallback, latest_handshake, agent_version}'
```

*Sample response (illustrative shape):* `{"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true, "fallback": false, "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<VERSION>"}`.

**Status codes (action):** `200` evaluate; `401` replace key; `403` use SecOps key; `404` wrong ID or agent already deleted, re-list; `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat with back-off.

**Call 3. Connection stability.**

```bash
# GET .../connection-stability/ : the console's Connection stability section (availability, disconnections, longest, most recent). Route Source-reviewed
# Body shape is not in the sources: read the real body once and note the field names (To validate in pilot)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/connection-stability/"
```

*Sample response (illustrative only, mirrors the UI fields, To validate in pilot):* `{"availability": "<PERCENT>", "disconnections": "<NUMBER>", "longest": "<DURATION>", "most_recent": "<ISO_TIMESTAMP>"}`.

**Status codes (action):** `200` record the figures; `401` replace key; `403` use SecOps key; `404` wrong ID, or the route is absent in your tenant, use the UI; `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat.

### Option 3: SAW Web UI

1. Sign in to `<SAW_CONSOLE_URL>`. Open the **Settings** menu. **Observed in SAW UI**
2. Choose **Scanning Agents** (route `/scanning-agents/`).
3. Read the columns **Status**, **Name**, **Last seen**, **Scope** and **Targets**. Use the **Status** and **Team** filters to narrow the list. A healthy row reads **Connected over UDP**; **Connected over TCP (UDP recommended)** means `fallback` is true.
4. Click an agent name. Read **Status**, **Last seen**, **Traffic (last 24h)**, **Version**, **Agent ID**, **Created**, **Creator** and **Connection stability** (availability, disconnections, longest, most recent, date range). Do not click **Delete agent** or **Edit agent**.
5. On TCP a banner says to allow outbound UDP 443 to `hub.farcaster.probely.com` and restart the agent; the **Network requirements** link lists the egress.

![Settings menu listing Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log and Labels](./images/23-settings-menu.jpg)

*Figure 23. Settings menu. Scanning Agents, Teams, Roles and Audit Log are the entries this guide uses (Observed in SAW UI).*

![Scanning Agents list with columns Status, Name, Last seen, Scope and Targets, an Add agent button and Status and Team filters](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list, the daily health view (Observed in SAW UI).*

![Agent details page with Delete agent and Edit agent buttons, a TCP banner about UDP 443 to hub.farcaster.probely.com, Status, Last seen, Traffic last 24h, Version, Agent ID, Created, Creator and Connection stability](./images/07-agent-detail.jpg)

*Figure 07. Agent details: TCP banner, version, Agent ID and Connection stability (Observed in SAW UI).*

**What to verify:** tenant name matches; Status reads Connected over UDP; Version equals `<PINNED_VERSION>`; Agent ID equals `<AGENT_ID>`. **Fallback:** if the list does not load, reload once, then use Option 2.

**Claude in Chrome prompt (read-only):**

> "In Snyk API & Web, confirm the tenant is `<TENANT_NAME>`. Open Settings, then Scanning Agents. Wait for the list to load. For each agent report only Name, Status text and Last seen. Open `<AGENT_NAME>` and report Status, Version and the Connection stability availability figure. Click only navigation links. Do not open any pop-up that shows a token."

**VM-local commands** are collected once in the section "VM-local commands (token-safe)" below.

## O2. Objective: onboard or offboard a Dev Team

### Objective

Give a Dev Team access to an existing agent (onboard) or remove that access cleanly (offboard), without widening network reach beyond the team's approved CIDRs.

### Workflow

```mermaid
flowchart TD
    A["Dev Team request: hostnames, CIDRs, ports, tier, approver"] --> B["Security maps request to an agent"]
    B --> C["Security opens outbound rules and DNS"]
    C --> D["Security adds team to the agent scope"]
    D --> E["Security tests reachability from agent network"]
    E --> F["Dev Team registers target, assigns agent, labels team"]
    F --> G["First approved scan and endpoints CSV"]
    G --> H["Security updates registers"]
    H --> I["Offboard reverses: move targets, remove team, close rules"]
```

**Decision to take first (Developer role cannot create targets).** The built-in Developer role has no Create Target. Choose one: (a) Security registers targets on behalf of a team (SecOps), then the Dev Team edits and scans them; (b) a custom role (Roles, **Custom** tab) that adds Create Target to Developer; (c) give the Dev Team lead SecOps for target creation only if your tenant allows it. Recommended default: (b), reviewed by Security. **Customer decision**

### Option 1: AI Agent Prompts (SAW MCP)

No MCP tool changes which teams an agent allows. The MCP checks the result.

> "Using only the SAW MCP, read-only: call `probely_list_teams` and report team names and IDs. Then call `probely_list_targets` and list targets whose scanning agent is `<AGENT_ID>` with name, ID and label. Flag any target whose label is not `team-<TEAM_SLUG>` for its owning team. Do not change anything."

> "Using only the SAW MCP, read-only: call `probely_get_target` for `<TARGET_ID>`. Report URL, label, and scanning agent ID and name. Say whether the host is in this approved list: `<APPROVED_HOSTS_OR_CIDRS>`. If the agent is not `<AGENT_ID>` or the host is not listed, say so first."

For offboarding, the same list prompt must return zero targets with `team-<TEAM_SLUG>` on `<AGENT_ID>`.

### Option 2: REST API Calls (cURL)

**Call 1. Set the team list on the agent (Security).**

```bash
# -X PATCH                                   : partial update of one agent
# -H "Authorization: JWT <SAW_API_KEY>"      : SecOps key. A Developer key returns 403
# -H "Content-Type: application/json"        : the body is JSON
# URL .../scanning-agents/<AGENT_ID>/        : the agent whose scope changes
# -d '{"teams": [...]}'                      : the FULL intended team list. Onboard: existing IDs plus the new <TEAM_ID_2>. Offboard: send the list without the team. Confirm the exact shape in the API reference
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X PATCH "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  -d '{"teams": ["<TEAM_ID_1>", "<TEAM_ID_2>"]}'
```

*Sample response (`200`, illustrative shape, To validate in pilot):* `{"id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "teams": [{"id": "<TEAM_ID_1>"}, {"id": "<TEAM_ID_2>"}]}`.

**Status codes (action):** `200` re-read the agent and confirm the list; `400` payload shape wrong, fix it, or `teams` is not updatable, use the UI; `401` replace key; `403` role lacks Scanning Agent Management, use a SecOps key, or use the UI; `404` wrong agent ID; `429` back off 5, 15, 45 s; `5xx` re-read first, then retry once. **Idempotency and retry:** the same full list converges, so repeating is safe; never send a partial list because it replaces the set. Whether `PATCH` can update `teams` is **To validate in pilot** (T-RBAC-1).

**Call 2. Confirm what the agent serves.**

```bash
# GET .../scanning-agents/<AGENT_ID>/targets/ : targets linked to this agent
# jq filter                                    : print IDs. Offboarding gate: no target of the leaving team may remain
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq '.results[] | {id}'
```

*Sample response (illustrative shape):* `{"count": 1, "results": [{"id": "<TARGET_ID>"}]}`.

**Status codes (action):** `200` compare with the target register; `401` replace key; `403` use a SecOps key; `404` wrong agent ID; `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat.

**Call 3. Dev Team side: register a target, then assign the agent (reference).**

```bash
# POST /targets/ with query flags : skip_reachability_check and skip_redirect_check avoid probing from the SAW cloud (an internal host is unreachable there). duplicate_check=false allows a repeat URL
# -d site.name and site.url       : placeholder body, confirm the exact schema in the API reference (To validate in pilot)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X POST "<SAW_BASE_URL>/targets/?skip_reachability_check=true&skip_redirect_check=true&duplicate_check=false" \
  -d '{"site": {"name": "<TARGET_NAME>", "url": "<TARGET_URL>"}}'

# PATCH /targets/<TARGET_ID>/ : link the target to the permitted agent
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X PATCH "<SAW_BASE_URL>/targets/<TARGET_ID>/" \
  -d '{"scanning_agent": {"id": "<AGENT_ID>"}}'
```

*Sample responses (illustrative shape):* POST `201` `{"id": "<TARGET_ID>", "site": {"name": "<TARGET_NAME>", "url": "<TARGET_URL>"}}`; PATCH `200` `{"id": "<TARGET_ID>", "scanning_agent": {"id": "<AGENT_ID>"}}`.

**Status codes (action):** `201` created, note the ID; `200` updated, re-read; `400` validation error, fix the body; `401` replace key; `403` expected for a Developer key on create (no Create Target), use the custom role or Security; `404` wrong ID; `429` back off; `5xx` list targets before retrying a POST. **Idempotency and retry:** POST is **not** idempotent and `duplicate_check=false` means a blind retry creates a duplicate target, so list by URL first. PATCH with the same payload converges. The teams-listing path is not in the sources: use `<SAW_BASE_URL>/<TEAMS_PATH>`.

### Option 3: SAW Web UI

1. **Settings**, then **Teams**. The page lists **Team**, **Users**, **API keys**, **Targets** and **Target quota**. Create or check the team and its per-team target quota. **Observed in SAW UI**
2. **Settings**, then **Users**: add the Dev Team members with the **Developer** role (or your custom role from the decision above). Check roles under **Settings**, then **Roles** (built-in and **Custom** tabs).
3. **Settings**, then **Scanning Agents**: open the agent, click **Edit agent**, tick **Restrict scanning agent's scope to selected teams** and add or remove the team. Click **Save** only after approval. Offboarding removes the team here.
4. **Targets**: Dev Team registers with **Add**, then selects the **Scanning Agent**. For many existing targets select rows and use the bulk action **Assign scanning agent**, or **Change access scope**.
5. Per target (re-link or offboard): per-row gear, **Scanner** tab, **SCANNING AGENT** section: pick the **Agent name**, or click **Unlink**, then **Save**.

![Teams page listing Team, Users, API keys, Targets and Target quota columns](./images/05-teams-page.jpg)

*Figure 05. Teams page. Check the Target quota column when onboarding (Observed in SAW UI).*

![Built-in roles tab showing Admin, Billing, Developer, Owner and SecOps](./images/04-roles-built-in-admin.jpg)

*Figure 04. Built-in roles. Developer lacks Create Target and Scanning Agent Management (Observed in SAW UI).*

![Roles page with the Custom tab selected](./images/03-roles-custom-tab.jpg)

*Figure 03. Custom roles tab, where a Developer-plus-Create-Target role is defined (Observed in SAW UI).*

![Edit scanning agent page with Name, a restrict-to-teams checkbox, Cancel and Save](./images/08-edit-scanning-agent.jpg)

*Figure 08. Edit scanning agent: the team scope control (Observed in SAW UI).*

![Targets list with filters Scanning agent, Team, Label and Scan status, bulk actions Delete target, Assign scanning agent and Change access scope, and per-row gear and Scan buttons](./images/06-targets-list.jpg)

*Figure 06. Targets list with filters and bulk actions (Observed in SAW UI).*

![Add target panel with Name, URL and Web app or API choice](./images/10-add-target-panel.jpg)

*Figure 10. Add target panel, first fields (Observed in SAW UI).*

![Add target panel with the API Type selector](./images/11-add-target-api-type.jpg)

*Figure 11. Add target panel: API Type selector (Observed in SAW UI).*

![API Type options OpenAPI, Postman Collection, GraphQL and Bruno Collection](./images/12-add-target-api-type-options.jpg)

*Figure 12. API Type options (Observed in SAW UI).*

![Add target panel with a Postman collection URL field](./images/13-add-target-postman-url.jpg)

*Figure 13. Postman collection by URL (Observed in SAW UI).*

![Add target panel with a Postman collection file upload](./images/15-add-target-postman-file.jpg)

*Figure 15. Postman collection by file (Observed in SAW UI).*

![Add target panel lower section with Labels, Access Scope and Scanning Agent](./images/14-add-target-metadata-agent.jpg)

*Figure 14. Add target panel: label the target team-TEAM_SLUG and pick the permitted agent (Observed in SAW UI).*

![Target settings Scanner tab, SCANNING AGENT section with Agent name selector, Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target SCANNING AGENT section, used to re-link or unlink one target (Observed in SAW UI).*

> Screenshot not yet captured: Add team dialog
>
> Screenshot not yet captured: Add role dialog (custom role)
>
> Screenshot not yet captured: API Keys page (check for unexpected per-team keys)
>
> Screenshot not yet captured: Domain verification (Dev Team side)

**What to verify:** team list before and after differs by exactly one team; Agent ID unchanged; the Targets filter on the agent shows no target of an offboarded team. **Fallback:** if no scope control is visible, report the visible controls and stop; use Option 2.

**Claude in Chrome prompt:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, then Scanning Agents, then `<AGENT_NAME>`, then Edit agent. Report the current team scope. Add `<TEAM_NAME>` (offboarding: remove it). **Stop before saving** and ask me to confirm. After my yes, reload the details page and confirm exactly one team changed. Do not start a scan."

## O3. Objective: coverage evidence

### Objective

Prove, per team, that a recent scan actually reached the expected routes. A route with no row in the endpoints CSV is not covered, even with zero findings.

### Workflow

```mermaid
flowchart TD
    A["Pick latest completed scan for a team"] --> B["Download endpoints CSV"]
    B --> C["Read the header first"]
    C --> D{"2xx row for each expected route?"}
    D -->|"yes"| E["Archive CSV as evidence"]
    D -->|"no"| F["Check schema, application, target URL, authentication"]
    F --> G["Dev Team fixes, new approved scan"]
    G --> B
```

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: for target `<TARGET_ID>` call `probely_list_scans`, pick the latest scan with status `completed`, and call `probely_get_scan`. Report profile, start and end times and counts by severity. State clearly that zero findings is not proof of coverage and that the MCP has no endpoints-CSV tool, so I must use REST or the UI."

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>` and `probely_get_target` for `<TARGET_ID>`. Say READY if the agent is online, the target uses this agent and the API schema is attached; otherwise say NOT READY with the reason. Do not call `probely_start_scan`."

### Option 2: REST API Calls (cURL)

**Call 1. Scan status (read-only).**

```bash
# GET .../targets/<TARGET_ID>/scans/<SCAN_ID>/ : one scan of one target. Both IDs come from the Scans list
# jq filter                                     : check status == "completed" and the start and end times before reading the CSV
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/" \
  | jq '{id, status, started, completed, lows, mediums, highs, criticals}'
```

*Sample response (illustrative shape):* `{"id": "<SCAN_ID>", "status": "completed", "started": "<ISO_TIMESTAMP>", "completed": "<ISO_TIMESTAMP>", "lows": 0, "mediums": 0, "highs": 0, "criticals": 0}`.

**Status codes (action):** `200` continue only if completed; `401` replace key; `403` role or tenant, check both; `404` wrong scan or target ID; `429` back off 5, 15, 45 s; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat.

**Call 2. Coverage evidence: the endpoints CSV.**

```bash
# -o scan-endpoints.csv : write the body to a file (an evidence artifact), do not print it
# GET .../endpoints/    : one row per endpoint the scan requested, with its response status
curl -sS -H "Authorization: JWT <SAW_API_KEY>" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/endpoints/" -o scan-endpoints.csv
# Read the header first. Column layout is To validate in pilot. Then check one 2xx row per expected route
head -n 5 scan-endpoints.csv
```

*Sample response (`200`, `text/csv`, illustrative):* `<HEADER_ROW>` then one line per endpoint, for example `<METHOD>,<URL>,<STATUS>` (real columns are **To validate in pilot**).

**Status codes (action):** `200` check the header, then each route for a 2xx row; `401` replace key; `403` role or tenant; `404` wrong scan or target ID, or the scan is not finished; `429` back off; `5xx` retry. A route with no 2xx row is not covered: check schema, application, URL, authentication. **Idempotency and retry:** a read, safe to repeat; never start a new scan only to refresh evidence.

### Option 3: SAW Web UI

1. **Targets** in the left navigation. Use the filters (Scanning agent, Team, Label, Scan status), open the target's per-row gear for settings. **Observed in SAW UI**
2. Readiness check: target settings, **Scanner** tab, **API Scanning Settings**: confirm the API schema is attached (**Download schema file** is offered).
3. Open **Scans**, then the scan. The **Overview** shows duration, runtime, initiator, URLs crawled and **Reports**.
4. Open the **Coverage** tab: crawl status (ended), endpoints requested, discovered, accepted and rejected counts, response-code mix (for example 2XX 100%) and crawl health. This is the **UI evidence for the coverage gate**.
5. Open the findings tab and compare findings with coverage: zero findings alone is not proof.

![Targets list with scan filters, bulk actions and per-row gear and Scan buttons](./images/06-targets-list.jpg)

*Figure 06. Targets list: open a target, or click Scan (human gate) (Observed in SAW UI).*

![Target settings page with tabs, Scan activity, Configuration console and Scan buttons](./images/16-target-settings-authentication.jpg)

*Figure 16. Target settings tabs (Observed in SAW UI).*

![Target settings Scanner tab with API Scanning Settings and Download schema file](./images/17-target-settings-scanner-api.jpg)

*Figure 17. Scanner tab: confirm the API schema is attached before a scan (Observed in SAW UI).*

![Scans list showing recent scans and their status](./images/19-scans-list.jpg)

*Figure 19. Scans list: pick the latest completed scan per team (Observed in SAW UI).*

![Scan panel Overview tab with duration, runtime, initiator, URLs crawled and Reports](./images/20-scan-overview.jpg)

*Figure 20. Scan Overview (Observed in SAW UI).*

![Scan panel Coverage tab with crawl ended, endpoints requested, discovered, accepted and rejected counts, response-code mix 2XX 100 percent and crawl health](./images/21-scan-coverage.jpg)

*Figure 21. Coverage tab: the UI evidence for the coverage gate (Observed in SAW UI).*

![Scan panel findings tab listing findings by severity](./images/22-scan-findings.jpg)

*Figure 22. Scan findings. Read them next to the Coverage tab, never instead of it (Observed in SAW UI).*

> Screenshot not yet captured: Scan dropdown (profile choice on the Scan button)
>
> Screenshot not yet captured: Findings page (global list)

**What to verify:** crawl ended, response-code mix shows 2XX, endpoints requested covers each expected route prefix. **Fallback:** if the Coverage tab is absent or a route is missing, use Option 2 and the endpoints CSV.

**Claude in Chrome prompt (read-only):**

> "Open scan `<SCAN_ID>` for `<TARGET_NAME>`, then the Coverage tab. Report crawl status, endpoints requested, discovered, accepted and rejected counts, and the response-code mix. For each of `<ROUTE_PREFIX_1>`, `<ROUTE_PREFIX_2>` say whether it appears. Report only paths and counts. Do not start or stop any scan."

## O4. Objective: image upgrade and rollback

### Objective

Move an agent to a reviewed, pinned image (tag plus digest) without changing its agent ID, and roll back with one edit if it fails.

### Workflow

```mermaid
flowchart TD
    A["Review release notes, pick tag and digest"] --> B["Record previous tag and digest"]
    B --> C["Announce window to teams on the agent"]
    C --> D["Pull image, compare digest"]
    D --> E["Recreate container"]
    E --> F{"online true, version as expected, same agent ID?"}
    F -->|"yes"| G["Update change record and register"]
    F -->|"no"| H["Rollback to previous tag and digest"]
    H --> I["Confirm online, open support case with token-free logs"]
```

Upgrade order: pilot agent, then non-production agents, then production agents. The upgrade itself is VM-local (see "VM-local commands (token-safe)"). SAW offers no VM or fleet API.

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>`. Print PASS or FAIL for each: `online` is true; `agent_version` equals `<EXPECTED_VERSION>`; the agent ID equals `<AGENT_ID>`; `latest_handshake` is newer than `<UPGRADE_TIME>`. If `online` is false, print FAIL and stop. Do not start a scan."

### Option 2: REST API Calls (cURL)

**Call 1. Verify the agent after an upgrade or rollback.**

```bash
# GET .../scanning-agents/<AGENT_ID>/ : read the agent after the VM recreated the container
# jq filter                            : PASS needs online == true, agent_version == <EXPECTED_VERSION>, id == <AGENT_ID>, latest_handshake newer than <UPGRADE_TIME>
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, online, fallback, latest_handshake, agent_version}'
```

*Sample response (illustrative shape):* `{"id": "<AGENT_ID>", "online": true, "fallback": false, "latest_handshake": "<ISO_TIMESTAMP>", "agent_version": "<EXPECTED_VERSION>"}`.

**Status codes (action):** `200` evaluate PASS or FAIL; `401` replace key; `403` use a SecOps key; `404` the ID changed or the agent was deleted, treat as a rotation (O5); `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat. A failed check means rollback, not repeated upgrade attempts.

**Call 2. Wait for the agent to return (up to 5 minutes).**

```bash
# seq 1 30 and sleep 10  : 30 tries, 10 s apart = 5 minutes. A start needs up to 4 minutes before it can be judged
# jq -e '.online == true': exit code 0 only when online is true, so the loop stops on success
for i in $(seq 1 30); do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
    | jq -e '.online == true' >/dev/null && { echo online; break; }
  sleep 10
done
```

*Sample output:* `online` once the agent is back; no output after 5 minutes means it did not return.

**Status codes (action):** `200` each poll; `401` or `403` stops the loop in effect, fix the key or role; `404` wrong ID; `429` the fixed 10 s sleep is the back-off, lengthen it; `5xx` the loop retries by design. **Idempotency and retry:** read-only, safe to repeat. After 5 minutes without `online`, use the VM-local checks, then roll back.

### Option 3: SAW Web UI

1. **Settings**, then **Scanning Agents**, then open the agent. **Observed in SAW UI**
2. Read **Status**, **Version**, **Last seen** and **Agent ID**. Confirm Status is Connected, Version equals the expected version and Agent ID is unchanged.
3. Read **Connection stability**: a disconnection is expected only at the restart time.
4. If Status is Disconnected, wait 2 minutes, reload once, and re-read.

![Agent details page showing Status, Last seen, Traffic last 24h, Version, Agent ID and Connection stability](./images/07-agent-detail.jpg)

*Figure 07. Agent details after the upgrade: Version, Status and Agent ID (Observed in SAW UI).*

**What to verify:** Version equals expected; Agent ID unchanged; Status Connected. **Fallback:** on a mismatch roll back and compare through Option 2.

**Claude in Chrome prompt (read-only):**

> "Open Settings, Scanning Agents, then `<AGENT_NAME>`. Report Status, Version and Agent ID. Verify the Agent ID equals `<AGENT_ID>`. Click only navigation. If Status is Disconnected, wait 2 minutes, reload once and report again."

## O5. Objective: token rotation

### Objective

Replace an agent token without an unplanned outage, using the **recreate** pattern: new agent first, re-link targets, delete the old agent last. Regenerating a token on the same agent is not used until pilot test P11 passes.

### Workflow

```mermaid
sequenceDiagram
    autonumber
    participant ST as Security Team
    participant CP as SAW Control Plane
    participant VM as Farcaster VM
    participant DT as Dev Teams
    ST->>CP: Create new agent and generate token once
    ST->>VM: Store token in Key Vault, start new agent
    VM->>CP: Tunnel up, new agent online
    ST->>CP: Re-link each target to the new agent
    ST->>DT: Announce new agent ID
    DT->>CP: One small approved smoke scan per target
    ST->>CP: Delete old agent last
    ST->>VM: Stop old container, disable old secret version
```

### Option 1: AI Agent Prompts (SAW MCP)

No MCP tool creates an agent or generates a token. The MCP supports the inventory and the re-link only.

> "Using only the SAW MCP, read-only: call `probely_list_targets` and list every target using scanning agent `<OLD_AGENT_ID>` with name, ID and label. Give me the total. Do not change anything."

> "With `probely_get_target` show me the scanning agent on target `<TARGET_ID>`. If it is not `<NEW_AGENT_ID>`, show me the planned `probely_update_target` change and wait for my yes before applying it. Then confirm with `probely_get_target`. If the update errors, quote the error and stop. Do not start a scan."

### Option 2: REST API Calls (cURL)

**Call 1. Create the new agent (Documented, not yet run, P13).**

```bash
# First: GET /scanning-agents/ and look for <NEW_AGENT_NAME>. A repeat POST can create a second agent
# -X POST                               : create
# -H "Authorization: JWT <SAW_API_KEY>" : SecOps key
# -H "Content-Type: application/json"   : the body is JSON
# -d name                               : required, fc-<ENV_TIER>-<SEGMENT>-<NN>
# -d teams                              : optional team restriction, array of team IDs (confirm the shape)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
  -X POST "<SAW_BASE_URL>/scanning-agents/" \
  -d '{"name": "<NEW_AGENT_NAME>", "teams": ["<TEAM_ID>"]}'
```

*Sample response (`201`, illustrative shape, no token field):* `{"id": "<NEW_AGENT_ID>", "name": "<NEW_AGENT_NAME>", "online": false}`.

**Status codes (action):** `201` (or `200`) note `<NEW_AGENT_ID>`; `400` bad name or teams, fix the body; `401` replace key; `403` role lacks Scanning Agent Management, use a SecOps user; `404` wrong base URL; `429` back off; `5xx` list agents before any retry. **Idempotency and retry:** **not idempotent**. On a timeout, list agents and look for the name before retrying. Never blind-retry.

**Call 2. Generate the token into a root-only file (never print it).**

```bash
# -X POST .../generate/         : returns the token ONCE, as {"token": "<TOKEN>"} (Documented)
# jq -er '.token | select(. != null)': print only the token field, and fail (exit 1) if it is missing
# > <TOKEN_FILE_PATH>           : straight into a file, never to the terminal or a log
# umask 077 + chmod 600         : only the owner can read the file
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -X POST "<SAW_BASE_URL>/scanning-agents/<NEW_AGENT_ID>/generate/" \
  | jq -er '.token | select(. != null)' > <TOKEN_FILE_PATH>
chmod 600 <TOKEN_FILE_PATH>
test -s <TOKEN_FILE_PATH> && echo "token file not empty"   # check size only, never cat the file
```

*Sample response body (Documented shape, the only place a token appears):* `{"token": "<TOKEN>"}`.

**Status codes (action):** `200` file written, move it into Key Vault, delete the local file by its exact name; `401` replace key; `403` role lacks permission; `404` wrong agent ID; `429` or `5xx` do **not** loop: check `test -s`, and if the response was lost treat the token as unknown and ask the ticket owner. **Idempotency and retry:** **not idempotent**. A second call may issue another token and the effect on the first is undocumented (P11). Never retry automatically.

**Call 3. List the old agent's targets, then bulk re-link.**

```bash
# GET .../scanning-agents/<OLD_AGENT_ID>/targets/ : every target still on the old agent. jq -r prints bare IDs
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<OLD_AGENT_ID>/targets/" \
  | jq -r '.results[].id' > targets-to-relink.txt
# PATCH /targets/$TID/ with scanning_agent.id : point one target at the NEW agent. Run only after the new agent is online
while read -r TID; do
  curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" \
    -X PATCH "<SAW_BASE_URL>/targets/$TID/" \
    -d '{"scanning_agent": {"id": "<NEW_AGENT_ID>"}}' | jq '{id, agent: .scanning_agent.id}'
done < targets-to-relink.txt
```

*Sample response (`200`, illustrative):* `{"id": "<TARGET_ID>", "agent": "<NEW_AGENT_ID>"}`.

**Status codes (action):** `200` agent equals the new ID; `400` bad payload; `401` replace key; `403` key lacks permission on that target, note it and continue; `404` target gone; `429` back off and re-run the failed ID; `5xx` re-run the failed ID. **Idempotency and retry:** the same payload converges, so a failed target can be repeated. Afterwards the old agent's target list must be empty.

**Call 4. Delete the old agent last.**

```bash
# -o /dev/null -w '%{http_code}\n' : discard the body, print only the status code
# -X DELETE                        : irreversible. Run only after smoke scans are completed and the old container is stopped
curl -sS -o /dev/null -w '%{http_code}\n' -H "Authorization: JWT <SAW_API_KEY>" \
  -X DELETE "<SAW_BASE_URL>/scanning-agents/<OLD_AGENT_ID>/"
```

*Sample output:* `204` (no body).

**Status codes (action):** `204` deleted, disable the old Key Vault secret version; `401` replace key; `403` use a SecOps key; `404` already deleted or wrong ID, confirm with a GET; `429` back off; `5xx` GET first, repeat only if the agent still exists. **Idempotency and retry:** a repeat may return `404`, meaning gone. The effect on linked targets, schedules and running scans is undocumented (P12): empty the target list first.

Move the token file into Key Vault with your approved process, then remove the local file by its exact name.

### Option 3: SAW Web UI

1. **Settings**, **Scanning Agents**, **Add agent**. The dialog has **Name**, the checkbox **Restrict scanning agent's scope to selected teams**, a team **Select**, **Cancel** and **Generate**. Enter the new name and choose the teams. **Observed in SAW UI**
2. **Human checkpoint (you, not Claude):** click **Generate**, copy the token straight into the secret store, close the pop-up. The token is shown once.
3. Back on the **Scanning Agents** list, wait until the new agent reads Connected and Last seen updates.
4. **Targets**: filter **Scanning agent** to the old agent, select all rows and use the bulk action **Assign scanning agent**. For a single target use the per-row gear, **Scanner** tab, **SCANNING AGENT** section: choose the new **Agent name** and click **Save**.
5. Re-apply the filter on the old agent: it must be empty. Run one approved smoke scan per target.
6. Open the old agent and use **Delete agent** last, only when its target list is empty. Stop before the confirmation click.

![Add Scanning Agent dialog with Name, team restriction checkbox, team Select, Cancel and Generate](./images/01-add-scanning-agent-dialog.jpg)

*Figure 01. Add Scanning Agent dialog: the recreate step of rotation (Observed in SAW UI).*

![Scanning Agents list showing the new agent row with Status and Last seen](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list: confirm the new agent is Connected (Observed in SAW UI).*

![Targets list filtered by Scanning agent with the bulk action Assign scanning agent](./images/06-targets-list.jpg)

*Figure 06. Targets list: filter by the old agent, then use Assign scanning agent (Observed in SAW UI).*

![Target settings SCANNING AGENT section with Agent name, Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target re-link: choose the new Agent name and Save (Observed in SAW UI).*

![Old agent details page with Delete agent and Edit agent buttons](./images/07-agent-detail.jpg)

*Figure 07. Old agent details: Delete agent comes last (Observed in SAW UI).*

> Screenshot not yet captured: delete confirmation dialog (Delete agent)
>
> Screenshot not yet captured: token pop-up after Generate (never captured, by design)

**What to verify:** new agent Connected; old agent has zero targets before delete; smoke scans completed. **Fallback:** if a bulk action is greyed out the role lacks the permission, escalate to a SecOps user or use the REST loop.

**Claude in Chrome prompt (stops before Generate):**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, Scanning Agents and tell me whether an agent named `<NEW_AGENT_NAME>` exists. If not, click Add agent, enter the name, and show me the team options. **Stop before Generate. Do not click Generate.** Do not read, copy or screenshot any token. Tell me you are waiting."

> "I stored the token myself and closed the pop-up. From the Scanning Agents list only, report the new agent's Name, Status and Agent ID. Open no pop-up that shows a token."

## O6. Objective: audit and reconciliation

### Objective

Find unregistered agents, version drift, unapproved targets and unexpected teams, and keep a monthly export of the SAW user-action audit log.

### Workflow

```mermaid
flowchart TD
    A["Weekly: list agents in SAW"] --> B["Compare with agent register"]
    B --> C{"Unknown, missing or drifted agent?"}
    C -->|"yes"| D["Open incident candidate: find creator and targets"]
    C -->|"no"| E["List targets per agent"]
    E --> F{"Host outside approved targets?"}
    F -->|"yes"| G["Ask owner, unlink or approve"]
    F -->|"no"| H["Monthly: export audit log CSV and archive"]
```

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: call `probely_list_scanning_agents` and compare with this register: `<PASTE_REGISTER_ROWS: agent ID, name, segment, tier, expected version>`. Report agents in SAW but not in the register, register rows not in SAW, name mismatches and `agent_version` drift. Then call `probely_list_targets` and report counts by agent and any target without a `team-` label. Counts first. Do not change anything."

There is no MCP tool for the audit log. Use the UI export below.

### Option 2: REST API Calls (cURL)

**Call 1. List agents and compare with the register.**

```bash
# register.csv lines: <AGENT_ID>,<NAME>,<SEGMENT>,<TIER>,<EXPECTED_VERSION>
# GET /scanning-agents/ : the live fleet. jq @csv writes id, name, version, online per row. sort makes comm work
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/" \
  | jq -r '.results[] | [.id, .name, .agent_version, (.online|tostring)] | @csv' | sort > saw-agents.csv
# cut and sort the ID column of each file, then comm -13 (only in SAW) and comm -23 (only in the register)
cut -d',' -f1 register.csv | sort > register-ids.txt
cut -d',' -f1 saw-agents.csv | tr -d '"' | sort > saw-ids.txt
echo "In SAW, not in register:"; comm -13 register-ids.txt saw-ids.txt
echo "In register, not in SAW:"; comm -23 register-ids.txt saw-ids.txt
```

*Sample response of the underlying GET (`200`, illustrative shape):* `{"count": 1, "results": [{"id": "<AGENT_ID>", "name": "<NAME>", "agent_version": "<VERSION>", "online": true}]}`. *Sample output:* `In SAW, not in register:` then `<UNKNOWN_AGENT_ID>`.

**Status codes (action):** `200` compare; `401` replace key, and do not compare an empty file; `403` use a SecOps key; `404` wrong URL; `429` back off 5, 15, 45 s; `5xx` retry, never reconcile from a partial result. **Idempotency and retry:** read-only, safe to repeat. An unknown ID is an incident candidate: find its **Creator** in the UI.

**Call 2. Audit log by API (placeholder only).**

```bash
# No audit endpoint is known. Only if your tenant provides one, substitute your value. Otherwise use the UI CSV export
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/<AUDIT_LOG_API_IF_AVAILABLE>"
```

*Sample response:* none documented. **Status codes (action):** `200` archive the body with the date range; `401` replace key; `403` role lacks the Audit Log permission, use SecOps; `404` no such route in your tenant, **use the UI CSV export (Option 3)**; `429` back off; `5xx` retry. **Idempotency and retry:** a read, safe to repeat.

### Option 3: SAW Web UI

1. **Settings**, then **Audit Log** (SecOps role or equivalent; Developer has no Audit Log). The page has **Users**, **Start date**, **End date** (UTC) and **Export**. **Observed in SAW UI**
2. Choose the month, click **Export**, archive the CSV as `audit-<YYYY-MM>.csv` with the reconciliation note. The audit log is a **CSV export only**.
3. **Settings**, **Scanning Agents**: filter by **Status** and **Team**, read **Scope** and **Targets**, compare with the register.
4. **Settings**, **Teams**: compare **Targets** with **Target quota**.

![Audit log page with Users, Start date, End date in UTC and Export to CSV](./images/02-audit-log-export.jpg)

*Figure 02. Audit log export. The CSV export is the only known audit channel (Observed in SAW UI).*

![Scanning Agents list with Status and Team filters, Scope and Targets columns](./images/09-scanning-agents-list.jpg)

*Figure 09. Scanning Agents list, compared with the agent register (Observed in SAW UI).*

![Teams page with Targets and Target quota columns](./images/05-teams-page.jpg)

*Figure 05. Teams page: targets against quota (Observed in SAW UI).*

> Screenshot not yet captured: API Keys page (check per-team keys for unexpected entries)

**What to verify:** the date range in the export equals the requested range; the agent list equals the register or differences are listed. **Fallback:** if Audit Log or Export is missing, the role lacks the permission, use a SecOps user.

**Claude in Chrome prompt:**

> "Confirm the tenant is `<TENANT_NAME>`. Open Settings, then Audit Log. Set Start date `<START_DATE>` and End date `<END_DATE>` (UTC). Leave Users empty. **Stop before clicking Export** and ask me to confirm. After my yes, click Export and report only the file name. Do not open the file."

## O7. Objective: incident and token-leak response

### Objective

Contain a possible agent-token exposure fast. Rotate; do not try to prove the leak did not happen.

### Workflow

```mermaid
flowchart TD
    A["Suspected exposure"] --> B["Declare emergency change, name owner"]
    B --> C["Rotate with recreate pattern (O5)"]
    C --> D["Remove leaking artifact, stop log forwarding"]
    D --> E["Review agent traffic and audit log in exposure window"]
    E --> F["Review Key Vault and VM activity in Azure"]
    F --> G{"SAW API key also exposed?"}
    G -->|"yes"| H["Rotate the API key through your key process"]
    G -->|"no"| I["Record incident and times"]
    H --> I
```

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>` and report `online`, `fallback`, `latest_handshake`, `agent_version` and any traffic fields. I am reviewing the window `<START>` to `<END>`. Say plainly that you cannot tell me who used the token. Do not change anything."

Rotation itself cannot use MCP (no create or delete tool): follow O5 Option 2 or 3.

### Option 2: REST API Calls (cURL)

Run the O5 Option 2 sequence (create, generate to a file, re-link, delete last), with its status codes and retry rules. Evidence read:

```bash
# GET .../scanning-agents/<AGENT_ID>/ : the exposed agent. latest_handshake, traffic_24h, rx_bytes and tx_bytes show activity in the window <START> to <END>
# This read cannot tell who used the token. It only shows unexpected online states or traffic (To validate in pilot as a detection method)
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  | jq '{id, online, latest_handshake, traffic_24h, rx_bytes, tx_bytes}'
```

*Sample response (`200`, illustrative shape):* `{"id": "<AGENT_ID>", "online": true, "latest_handshake": "<ISO_TIMESTAMP>", "traffic_24h": "<NUMBER>", "rx_bytes": "<NUMBER>", "tx_bytes": "<NUMBER>"}`.

**Status codes (action):** `200` record the values with the time; `401` replace key; `403` use a SecOps key; `404` the agent was already deleted, use the audit log CSV; `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat. Do not delay rotation to finish the evidence read.

### Option 3: SAW Web UI

1. Follow O5 Option 3 (stop before Generate; the human clicks it).
2. Open the old agent details page: record **Last seen**, **Traffic (last 24h)** and the **Connection stability** date range for the exposure window. **Observed in SAW UI**
3. **Settings**, then **Audit Log**: export the exposure window (**Start date** and **End date** in UTC, **Export**), as in O6.
4. If the SAW API key was also exposed, replace it from the **API Keys** page through your key process.
5. Take no screenshot while a token pop-up is open.

![Agent details page with Last seen, Traffic last 24h and Connection stability](./images/07-agent-detail.jpg)

*Figure 07. Exposed agent details: Last seen, traffic and Connection stability for the window (Observed in SAW UI).*

![Audit log page with date range and Export](./images/02-audit-log-export.jpg)

*Figure 02. Audit log export for the exposure window (Observed in SAW UI).*

> Screenshot not yet captured: API Keys page (rotate a SAW API key)

**What to verify:** new agent Connected; old agent target list empty; old agent deleted; audit CSV archived. **Fallback:** if Delete agent fails, leave the old container stopped and the old secret disabled, and escalate with the ticket.

**Claude in Chrome prompt:** reuse the O5 prompts and add: "Do not open any page that shows a token, and take no screenshot while one is open."

## O8. Objective: decommission and disaster recovery (DR)

### Objective

Retire an agent without orphaning targets, and rebuild a lost VM from IaC with the same Key Vault token so the agent ID and target links stay the same.

### Workflow

```mermaid
flowchart TD
    A["Decommission request"] --> B["List targets on the agent, notify owners"]
    B --> C["Re-link or unlink every target"]
    C --> D{"Target list empty?"}
    D -->|"no"| C
    D -->|"yes"| E["Stop and remove container"]
    E --> F["Delete agent in SAW last"]
    F --> G["Disable Key Vault secret, close firewall rules, delete VM through IaC"]
    G --> H["Keep logs for retention period"]
    I["VM lost"] --> J["Rebuild from IaC, same token, one VM only"]
    J --> K["Confirm online and same agent ID"]
```

### Option 1: AI Agent Prompts (SAW MCP)

> "Using only the SAW MCP, read-only: call `probely_list_targets` and report every target whose scanning agent is `<AGENT_ID>`. The answer must be zero before deletion. Also report `online`. There is no MCP tool to delete an agent; I will use REST or the UI."

> DR check: "Using only the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>` and tell me whether `online` is true and the agent ID is unchanged after the rebuild. Do not change anything."

### Option 2: REST API Calls (cURL)

**Call 1. Pre-check: the target list must be empty.**

```bash
# GET .../scanning-agents/<AGENT_ID>/targets/ : targets still linked
# jq '.results | length'                       : prints the number. Must be 0 before deleting
curl -sS -H "Authorization: JWT <SAW_API_KEY>" "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq '.results | length'
```

*Sample output:* `0`. (Underlying body, illustrative: `{"count": 0, "results": []}`.)

**Status codes (action):** `200` continue only on `0`, otherwise re-link (O5 Call 3); `401` replace key; `403` use a SecOps key; `404` the agent is already gone; `429` back off; `5xx` retry. **Idempotency and retry:** read-only, safe to repeat.

**Call 2. Delete the agent last.**

```bash
# -o /dev/null -w '%{http_code}\n' : print only the status code
# -X DELETE                        : irreversible. Stop and remove the container first
curl -sS -o /dev/null -w '%{http_code}\n' -H "Authorization: JWT <SAW_API_KEY>" \
  -X DELETE "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/"
```

*Sample output:* `204`.

**Status codes (action):** `204` deleted, disable the Key Vault secret; `401` replace key; `403` use a SecOps key; `404` already deleted or wrong ID, confirm with a GET; `429` back off; `5xx` GET first, repeat only if the agent exists. **Idempotency and retry:** a repeat may return `404`. Effects on targets, schedules and running scans are undocumented (P12). After a DR rebuild use the wait-for-online loop in O4.

### Option 3: SAW Web UI

1. **Targets**: filter **Scanning agent** to the agent being retired. Use the bulk action **Assign scanning agent** to move targets, or open each target (gear, **Scanner** tab, **SCANNING AGENT**) and click **Unlink**, then **Save**. Re-filter: zero rows. **Observed in SAW UI**
2. **Settings**, **Scanning Agents**: confirm the **Targets** count for the agent is 0.
3. Open the agent and click **Delete agent**. Stop before the confirmation click and wait for approval.
4. After a DR rebuild: the row returns to Connected with a fresh **Last seen** and the same **Agent ID**.

![Targets list filtered by Scanning agent with bulk actions Assign scanning agent and Delete target](./images/06-targets-list.jpg)

*Figure 06. Targets list: empty the agent before deleting it (Observed in SAW UI).*

![Target settings SCANNING AGENT section with Unlink and Save](./images/18-target-settings-scanning-agent.jpg)

*Figure 18. Per-target Unlink (Observed in SAW UI).*

![Agent details page with the Delete agent and Edit agent buttons](./images/07-agent-detail.jpg)

*Figure 07. Agent details: Delete agent is the last step (Observed in SAW UI).*

> Screenshot not yet captured: delete confirmation dialog (Delete agent)

**What to verify:** zero linked targets before delete; after DR, same Agent ID and Connected. **Fallback:** if the Agent ID changed after a rebuild, treat it as a rotation and run the O5 re-link.

**Claude in Chrome prompt:**

> "Open `<OLD_AGENT_NAME>` under Settings, Scanning Agents. Report how many targets are linked. If any, stop. Otherwise move to Delete agent and **stop before the confirmation click**. Wait for my explicit yes."

---

## VM-local commands (token-safe)

Run these on the VM through your approved access path (`<AZURE_ACCESS_METHOD>`, for example Bastion with Entra login). They print no environment and no container configuration. **To validate in pilot** on Linux; Azure commands are also **To validate in pilot**.

```bash
# Is the container running, restarting or exited?
docker ps -a --filter name=<CONTAINER_NAME> --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'

# Run mode and ready marker (bounded, fixed patterns)
docker logs --tail 200 <CONTAINER_NAME> 2>&1 | grep -E 'Determined run mode|Transport:|Running\.\.\.|Agent successfully started|fallback mode|Could not|Connection to Probely seems down'

# Upgrade: pull, compare digest, recreate, verify
docker pull probely/farcaster-onprem-agent:<PINNED_TAG>
docker image inspect --format '{{index .RepoDigests 0}}' probely/farcaster-onprem-agent:<PINNED_TAG>
docker compose -f <COMPOSE_FILE_PATH> up -d
docker ps --filter name=<CONTAINER_NAME> --format '{{.Image}}\t{{.Status}}'

# Rollback: set the image back to <PREVIOUS_TAG>@sha256:<PREVIOUS_DIGEST> in the compose file, then
docker compose -f <COMPOSE_FILE_PATH> up -d

# Stop and remove the container (decommission; container only)
docker stop <CONTAINER_NAME>
docker rm <CONTAINER_NAME>

# Leak check: prints a count only. Expect 0. Non-zero means rotate.
docker logs <CONTAINER_NAME> 2>&1 | grep -c -F -f <TOKEN_FILE_PATH>
```

> **Note.** Wait at least 4 minutes after a start before judging failure. After an upgrade or rollback expect `online: true`, the expected `agent_version` and the same agent ID. Never run `docker inspect` on the container, plain `docker compose config`, `env`, `printenv`, `docker exec ... env`, `ps eww` or reads of `/proc/<pid>/environ`. Keep `FARCASTER_DEBUG_LEVEL` at 0. After any token change, recreate the container (`up -d --force-recreate`). Recursive deletes such as `rm -rf` on agent, compose or token directories are prohibited and never run. The full never-run list is in the reference file.

---

# Further Reading

For the governance model, RBAC boundaries, detailed diagrams, parameterized prompt templates with error handling, full request and response examples, HTTP status and retry notes, the troubleshooting table, never-run commands and the decision matrix, read [saw-farcaster-operation-reference.md](./saw-farcaster-operation-reference.md).
