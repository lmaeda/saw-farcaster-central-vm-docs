# SAW Farcaster Deployment TL;DR: Provision a VM, Register the Agent, Onboard a Dev Team

> **Validation notice.** Every Linux and Azure (`az`) command, every `curl` call against SAW and every Claude in Chrome prompt in this file is **To validate in pilot**. They were prepared from public documentation, source review and a few live observations of the SAW web UI. Nobody has run the Linux steps. Run the whole flow once on a non-production VM with a throwaway agent before you use it for real.
>
> **Evidence labels:** **Documented** (public SAW documentation, the public agent repository, the public API reference, Microsoft or Docker documentation) / **Source-reviewed** (read in public source code: agent v3.0.79 and SAW MCP server 1.3.0, not run on Linux) / **Observed in SAW UI** (seen live in a SAW tenant with Claude in Chrome, usable as exact labels and selectors) / **To validate in pilot** (a recommendation or inference not yet run in your environment).
>
> **Substitute your environment values.** Every `<PLACEHOLDER>` is yours to fill. Route names that are not in the sources (for example the label route, the teams route and any audit-log route) appear as `<SAW_BASE_URL>/<ROUTE_PLACEHOLDER>`. Replace them with the values from your tenant's API reference.
>
> **Screenshot note.** The screenshots in this file are **real, already redacted** captures of generic SAW screens, taken live with Claude in Chrome (tenant names, agent ID and e-mail were replaced with generic examples). Any refreshed capture you take in a customer tenant must be redacted again (tenant and organization names, agent names, IDs, user names and e-mail addresses) before it is stored or shared. A screen that has no image yet is shown as a single line `> Screenshot not yet captured: <screen>`. No image was invented for it. How the images were captured and how to refresh them: see the note at the start of Section 3.

---

# 1. Objective

## 1.1 Goal

The Central Security Team provisions, governs and maintains Snyk API & Web (SAW) Farcaster scanning-agent VMs on Linux in Azure, and offers them as standard scanning environments to **all** Development Teams. One **deployment set** is three things done in order:

1. **Provision** the Azure Linux VM and start the agent container.
2. **Register** the agent in SAW, restricted to the teams that may use it.
3. **Onboard** a Dev Team onto the agent, so the team registers its own internal targets and scans them. Dev Teams never hold a VM login or an agent token.

## 1.2 Scope

| In scope | Out of scope (see the reference or the operation documents) |
|---|---|
| One agent plus one VM per **network segment x environment tier** (default tenancy) | Day-2 operations: upgrades, token rotation, decommission |
| Azure VM, Key Vault, egress, Docker, compose file | Findings triage and reporting |
| SAW agent creation, team restriction, health check | Scaling, quota and cost design (reference, Section 4) |
| Dev Team onboarding: target registration, agent assignment, coverage check | Writing IaC modules (placeholders only) |

## 1.3 Rules that never change

| # | Rule | Evidence |
|---|---|---|
| 1 | Two credentials, two places. The **agent token** lives only on the VM (read from Key Vault). The **SAW API key** lives only on workstations or CI, never on the VM. Swapping them fails with `invalid base58 digit`. | **Documented** / **Source-reviewed** |
| 2 | SAW cannot build VMs. VMs are built only with Azure CLI or infrastructure as code (IaC). SAW holds only agent, target, team and scan objects. | **Documented** |
| 3 | The network is the security boundary. Restricting an agent to teams controls who may use it in SAW. It does not limit what the agent can reach. | **To validate in pilot** |
| 4 | One container per agent token, one agent per VM. Never run a second container with the same token. | **Documented** (one replica) / decision for the customer to confirm |
| 5 | A human approves every scan start. Coverage is proven with the endpoints CSV (REST) or the scan's Coverage tab (UI), not with "zero findings". | **Documented** |
| 6 | Nobody reads, prints, screenshots or pastes a token. | **Documented** |

## 1.4 Who may do what in SAW (roles seen in the tenant)

**Observed in SAW UI** (Settings, Roles, Built-In tab; screenshot below). Click path: **Settings > Roles**. The built-in roles are Admin (all actions), Billing, Developer, Owner (all actions, cannot be reassigned) and SecOps (Admin minus billing). Custom roles can be added on the Custom tab.

| Side | Role to use | Why |
|---|---|---|
| Central Security Team | **SecOps** (built-in) or a **custom role** with the same permissions you need | SecOps includes Scanning Agent Management, Create Target, Delete Target, Role Assignment, Team Management, User Management, Audit Log, Domain Management and Start Scan. **Observed in SAW UI** |
| Dev Teams | **Developer** (built-in), plus team scoping | Developer has Change Finding, Change Finding State, Change Risk, Change Target Settings, Correlation Viewer, Domain Management, Start Re-test, Start Scan and View Target. It has **no Create Target** and **no Scanning Agent Management**. **Observed in SAW UI** |

> **Decision to take before onboarding the first team.** Developer cannot create targets. Pick one of these, and record it in the agent register:
>
> | Option | How it works | Trade-off |
> |---|---|---|
> | A. Custom role "Developer plus Create Target" | Add a custom role on the Custom tab with the Developer permissions and Create Target. Assign it to the team's members. | Dev Teams stay self-service. Whether team scoping limits what the role can create: **To validate in pilot**. |
> | B. Request process | The Dev Team sends the target request. A Security user (SecOps) registers the target and assigns the agent. | Strongest control, slower, load on Security. |
> | C. Built-in Developer only | Dev Teams only edit and scan targets that Security created. | Same as B for registration. |
>
> Recommended starting point: **B or C for the pilot, A once pilot test T-RBAC-1 passes.** Whether Developer can assign a scanning agent (it holds Change Target Settings): **To validate in pilot**.

![Settings, Roles page, Built-In tab: the Admin role listed with its permissions, including Scanning Agent Management, Create Target, Role Assignment, Team Management and Audit Log. Other built-in roles are listed below it.](./images/04-roles-built-in-admin.jpg)

*Figure 1. Roles page, Built-In tab (generic screen, already redacted). Observed in SAW UI. The Admin role lists all permissions; the SecOps and Developer rows are further down the same page.*

> Screenshot not yet captured: Settings > Roles > Custom tab > Add role dialog (needed for option A above).

## 1.5 Which channel can do which step

| Step | Option 1: AI agent via SAW MCP | Option 2: REST via cURL | Option 3: SAW web UI |
|---|---|---|---|
| S1 Validate tenant and key | Yes: `probely_get_user`, `probely_list_teams`, `probely_list_scanning_agents`, `probely_list_targets` | Yes | Yes, read-only |
| S2 Create agent, restrict to teams, token | **No MCP tool** (list and get only) | `POST /scanning-agents/`, `POST /scanning-agents/{id}/generate/` (**Documented**, not yet run) | Yes: Add agent dialog. A human clicks Generate. **Observed in SAW UI** |
| S3 Provision VM, start container | Not applicable (VM-local) | Not applicable (VM-local, Azure CLI) | Not applicable (VM-local) |
| S4 Verify online | Yes: `probely_get_scanning_agent` | Yes | Yes, read-only (agent detail page) |
| S5 Onboard a Dev Team | Read teams and agent. Register target and assign agent: yes. Change agent `teams`: **no MCP tool** | Yes (`PATCH` of `teams`: **To validate in pilot**) | Yes (Edit agent, Targets, target settings) |

---

# 2. Architecture & Workflow Visual

```mermaid
sequenceDiagram
    autonumber
    participant SEC as "Security Team"
    participant SAW as "SAW Control Plane"
    participant VM as "Farcaster VM in Azure"
    participant DEV as "Dev Teams"

    SEC->>SAW: "S1 Validate tenant and API key, read only"
    SEC->>SAW: "S2 Create agent restricted to owning teams"
    SAW-->>SEC: "Token shown once, stored in Key Vault"
    SEC->>VM: "S3 Provision VM, read token from Key Vault, start container"
    VM->>SAW: "Outbound tunnel on UDP 443, TCP 443 fallback"
    SEC->>SAW: "S4 Verify online true, record fallback and version"
    DEV->>SEC: "S5 Request access: hostnames, CIDRs, ports, tier, approver"
    SEC->>SAW: "Add the team to the agent restriction"
    DEV->>SAW: "Register target, assign agent, upload schema"
    DEV->>SAW: "Approved first scan"
    SAW->>VM: "Scan traffic through the tunnel"
    VM-->>DEV: "Internal targets reached, results appear in SAW"
    SEC->>SAW: "Audit coverage with the endpoints CSV"
```

| Actor | Owns |
|---|---|
| **Security Team** | VM, network rules, image, agent object and token, team restriction, health monitoring |
| **SAW Control Plane** | Agent, target, team and scan objects. No VM management. |
| **Farcaster VM** | One agent container, outbound tunnel only, no inbound ports |
| **Dev Teams** | Their own targets, schemas, test identities, scans, findings |

---


# 3. Step by Step Implementation User Guide (3 Execution Channels)

Each step has an **Objective**, a small diagram and three channels: **Option 1** AI agent prompts (SAW MCP), **Option 2** REST API calls (cURL), **Option 3** SAW web UI. The VM-local step (S3) is the same for all channels and its commands appear once. Step S5 is split into three sub-steps (S5.1, S5.2, S5.3), each with its own three options.

**Set up the REST shell once** (Option 2). The key is read once, written to a `0600` header file and never appears in the process list or shell history. Examples below still show `Authorization: JWT <SAW_API_KEY>` for clarity. **To validate in pilot**

```bash
umask 077                                                   # new files get mode 0600: only you can read the header file
read -rs -p 'SAW API key: ' SAW_KEY_IN; echo                # -s: no echo, -r: raw. The key is typed, never on the command line
printf 'Authorization: JWT %s\n' "$SAW_KEY_IN" > "$HOME/.saw-auth-header"   # header file in the form curl expects
unset SAW_KEY_IN                                            # drop the variable at once
# Use it as:  curl -sS -H "@$HOME/.saw-auth-header" -H "Accept: application/json" "<SAW_BASE_URL>/scanning-agents/"   (curl 7.55 or later)
# Finished: shred -u "$HOME/.saw-auth-header"   (best effort; revoking the key is the real protection)
```

Replace `<SAW_BASE_URL>` with your tenant's API base (for example `https://api.<REGION>.probely.com`).

**Reading the REST blocks.** Every cURL command below is followed by four things: a sample response (illustrative shape: field names come from the sources, values are placeholders, unless marked **Documented**), the HTTP status codes to expect with an action for each, and idempotency and retry notes. Only the routes, the field names `name` and `teams`, the token response `{"token": "<TOKEN>"}` and `DELETE` returning 204 are in the reviewed sources. All other status codes are **To validate in pilot**. Rate limit: `<SAW_RATE_LIMIT>` (not in the sources: confirm for your tenant). For 429 and 5xx wait with exponential backoff (for example 2 s, 4 s, 8 s) and stop after 3 attempts. A `GET` is always safe to repeat. A `POST` that creates is not.

**Safety rules for every channel.** Start read-only. Stop before any Save, Start Scan, Generate, Delete or Unlink and wait for a written "yes". Never read, copy, screenshot or repeat a token, password, API key or `Authorization` value. Paste only marker lines from logs into chat or tickets.

### How these screenshots were captured and how to refresh them

The images in `images/` are **real, already redacted** captures of generic SAW screens (tenant names, agent ID and e-mail were replaced with generic examples). They were taken live with Claude in Chrome. **Any refreshed capture must be redacted again** (tenant and organization names, agent names, IDs, user names, e-mail addresses, target names and URLs) before it is stored or shared. To refresh one, use this read-only prompt (**To validate in pilot**):

> Open Snyk API & Web in Chrome. Navigate to `<SCREEN>` using only the visible menu path I give you (for example Settings, then Scanning Agents). Read-only: do not click Add, Save, Generate, Scan, Start, Delete or Unlink, and do not open any pop-up that shows a token. Take one screenshot with the computer tool (action screenshot, save_to_disk true) and tell me the saved file path so that I can redact the tenant name, agent names, IDs, user names and e-mail addresses before I store the image.

Screens with no image yet are shown as a single line `> Screenshot not yet captured: <screen>`, so gaps stay explicit. No image was invented for them.

---

## S1. Validate the tenant and the API key

### Objective

Confirm that you are in the right SAW tenant and that your key can read agents and targets, before you change anything. **Done when:** the tenant and region are known and the counts of agents and targets make sense for this tenant.

```mermaid
flowchart TD
    A["Security operator"] --> B["Read user, teams, agents, targets"]
    B --> C{"Counts look right for this tenant?"}
    C -->|"yes"| D["Continue to S2"]
    C -->|"all counts are 0"| E["Stop: possible wrong tenant or key"]
```

### Option 1: AI Agent Prompts (SAW MCP)

> Using only the SAW MCP, read-only: call `probely_get_user` and `probely_list_teams`, then `probely_list_scanning_agents` and `probely_list_targets`. Report the team names and only the counts of agents and targets. If every count is 0, say that this may be the wrong tenant or key. Do not create, update or delete anything.

### Option 2: REST API Calls (cURL)

```bash
# Call 1: count the agents. GET is read-only and safe to repeat.
#   -sS                                    silent (no progress bar) but still print errors
#   -H "Authorization: JWT <SAW_API_KEY>"  the SAW API key in the JWT scheme. NOT the agent token.
#                                          Check: a 401 here means the key is missing, expired or revoked.
#   -H "Accept: application/json"          ask for a JSON body (optional)
#   "<SAW_BASE_URL>/scanning-agents/"      region base plus route. Keep the trailing slash.
#   | jq '{agents: .count}'                keep only the count. Check: plausible for this tenant, not 0 everywhere.
#   To see the HTTP code instead of the body, add:  -o /dev/null -w 'HTTP %{http_code}\n'
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" | jq '{agents: .count}'

# Call 2: count the targets. Same headers. The route is /targets/. Check: not 0 if the tenant already has targets.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/targets/" | jq '{targets: .count}'
```

Sample response (illustrative):

```json
{ "agents": 3 }
{ "targets": 12 }
```

| Status | Meaning | Action |
|---|---|---|
| 200 | Key valid for the tenant | Continue. Counts 0 and 0 usually mean the wrong tenant or key: stop. |
| 401 | Missing or invalid key | Check the key. Do not loop. |
| 403 | Key valid, permission missing (write calls then also fail, **Source-reviewed**) | Check the tenant and the user's role (SecOps) |
| 404 | Wrong route or base URL | Check `<SAW_BASE_URL>` and the trailing slash |
| 429 | Rate limited | Back off (2 s, 4 s, 8 s), at most 3 attempts |
| 5xx, timeout | Transient | Retry the same `GET` with backoff, at most 3 attempts |

**Idempotency and retry.** Both calls are `GET`: safe to repeat at any time.

### Option 3: SAW Web UI

**Observed in SAW UI.** The left navigation shows Dashboard, Discovery, Targets, Findings and Scans. The **Settings** menu at the bottom lists Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log and Labels.

1. Sign in as a named person (not a shared account). Pass MFA yourself.
2. Check that the tenant and organization name match `<EXPECTED_ORG>`.
3. Click **Settings** at the bottom of the left navigation. Confirm that **Scanning Agents** and **Teams** are in the list.

![Settings menu expanded in SAW: Users, API Keys, Credentials, Roles, Teams, Authentication, Scan Settings, Integrations, Scanning Agents, Scan Profiles, Audit Log and Labels.](./images/23-settings-menu.jpg)

*Figure 2. Settings menu (generic screen, already redacted). Observed in SAW UI.*

**Verify.** Both **Scanning Agents** and **Teams** appear. **If the screen differs.** If Scanning Agents is missing, your role lacks Scanning Agent Management: use SecOps or a custom role. If the menu is laid out differently after a SAW release, use the visible text and fall back to REST (Option 2) for the same read.

> Screenshot not yet captured: Settings > API Keys page (where the key for Option 2 is created).

Stop if a login or MFA page appears. Never type credentials for the human.

---

## S2. Create the agent, restricted to the owning teams, and store the token

### Objective

Create one agent per network segment and environment tier, restricted to the teams that own targets there, and put its token into Key Vault. The token is shown only once. **Done when:** you hold `<AGENT_ID>`, and the token exists only in Key Vault (and later the `0600` file on the VM).

Agent name: `fc-<ENV_TIER>-<SEGMENT>-<NN>`. List first to avoid a duplicate.

```mermaid
sequenceDiagram
    participant SEC as "Security operator"
    participant SAW as "SAW Control Plane"
    participant KV as "Key Vault"
    SEC->>SAW: "List agents: does the name exist?"
    SEC->>SAW: "Create agent with name and teams"
    SAW-->>SEC: "Agent id, no token yet"
    SEC->>SAW: "Generate token, once"
    SAW-->>SEC: "Token shown once"
    SEC->>KV: "Store token, never displayed"
```

### Option 1: AI Agent Prompts (SAW MCP)

The MCP server has **no tool to create an agent, set `teams` or generate a token** (**Source-reviewed**, MCP 1.3.0). Use it only for the duplicate check, then continue with Option 2 or 3.

> List all SAW scanning agents with `probely_list_scanning_agents`. Show only id, name, online and agent version. Tell me whether an agent named `<AGENT_NAME>` or one for this network segment and tier already exists. Read-only: do not create, update or delete anything.

### Option 2: REST API Calls (cURL)

**Call 1. List first (duplicate check).**

```bash
# GET /scanning-agents/ : read-only list. Check: no row has <AGENT_NAME> or the same segment and tier.
#   -sS                  silent, but print errors
#   -H "Authorization: JWT <SAW_API_KEY>"   the SAW API key (not the agent token)
#   -H "Accept: application/json"           JSON body
#   | jq '.results[] | {id, name, online}'  one small object per agent. Never print more fields than you need.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/" | jq '.results[] | {id, name, online}'
```

Sample response (illustrative): `{ "id": "<AGENT_ID>", "name": "fc-np-<SEGMENT>-01", "online": true }`

| Status | Action |
|---|---|
| 200 | Read the rows. Stop if a duplicate exists. |
| 401, 403 | Key invalid, or no permission. Check key and role (SecOps). |
| 404 | Check `<SAW_BASE_URL>` and the trailing slash |
| 429, 5xx | Back off, retry the same `GET`, at most 3 attempts |

**Idempotency and retry.** `GET`: safe to repeat. Run it again before every create.

**Call 2. Create the agent, restricted to the owning teams.**

```bash
# POST /scanning-agents/ : creates one agent. NOT idempotent: a resend can create a duplicate.
#   -X POST                     create
#   -H "Authorization: JWT ..." SAW API key
#   -H "Content-Type: application/json"   the body below is JSON
#   -H "Accept: application/json"         JSON response
#   -w '\nHTTP %{http_code}\n'            print the status code after the body. Check: 201 expected.
#   -d '{...}'  payload fields:
#       "name"   agent name fc-<ENV_TIER>-<SEGMENT>-<NN> (Documented)
#       "teams"  teams allowed to use the agent. Exact value shape (IDs or objects): confirm in the API reference.
#   Check: the response has an id and your teams, and NO token field (the token comes from Call 3).
curl -sS -X POST "<SAW_BASE_URL>/scanning-agents/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -w '\nHTTP %{http_code}\n' \
  -d '{"name":"<AGENT_NAME>","teams":["<TEAM_ID>"]}'
```

Sample response (illustrative, shape to confirm): `{ "id": "<AGENT_ID>", "name": "<AGENT_NAME>", "teams": ["<TEAM_ID>"], "online": false }`

| Status | Meaning | Action |
|---|---|---|
| 201 expected (200 possible) | Created | Record `<AGENT_ID>` |
| 400 | Invalid body, for example the wrong `teams` shape | Read the error body, fix, resend once |
| 401, 403 | Key invalid, or no permission to create agents (pilot test P13) | Use Option 3 |
| 404 | Wrong base URL | Check `<SAW_BASE_URL>` |
| 429 | Rate limited | Back off, then **list first**, then resend |
| 5xx, timeout | Unknown whether the agent was created | **Do not resend.** Run Call 1. Resend only if no agent with that name exists. |

**Idempotency and retry.** `POST` is not idempotent. After any timeout or 5xx, list agents before you retry.

**Call 3. Create the token and send it straight to Key Vault.**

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

Sample response (**Documented** shape, never print it): `{ "token": "<TOKEN>" }`. Only the success marker appears on screen.

| Status | Meaning | Action |
|---|---|---|
| 200 or 201 expected | Token returned and piped on | Check the success marker |
| 400 | Request refused | Read the error on a trusted terminal without the pipe. Never print a body that could hold a token. |
| 401, 403 | No permission to generate (P13) | Use Option 3 (a human clicks Generate) |
| 404 | `<AGENT_ID>` unknown | Check the ID. Do not create a replacement yet. |
| 429, 5xx, timeout | Unknown whether a token was issued | **Do not call it again on a live agent.** Treat the agent as unknown, create a new one, delete the old agent last. |
| `az` refuses the pipe | Not a SAW status | Run the call on the VM and pipe into the root-only file instead |

**Idempotency and retry.** Call `generate` **once** per agent: calling it twice on a live agent has an undocumented effect on the first token (pilot test P11). Not safe to retry blindly.

### Option 3: SAW Web UI

**Observed in SAW UI.** Settings, **Scanning Agents** (URL path `/scanning-agents/`). The page has an **Add agent** button, the filters **Status** and **Team**, and the columns Status, Name, Last seen, Scope and Targets. A status such as "Connected over TCP (UDP recommended)" can appear. The **Add Scanning Agent** dialog has a **Name** field (required), the checkbox **Restrict scanning agent's scope to selected teams**, a team **Select** control, **Cancel** and **Generate**.

Click path: **Settings > Scanning Agents > Add agent**.

![Scanning Agents list: columns Status, Name, Last seen, Scope and Targets, the Add agent button, and the Status and Team filters.](./images/09-scanning-agents-list.jpg)

*Figure 3. Settings > Scanning Agents list (generic screen, already redacted). Observed in SAW UI.*

![Scanning agents page with the Add Scanning Agent dialog open: a required Name field, the checkbox "Restrict scanning agent's scope to selected teams", a team Select drop-down, and the Cancel and Generate buttons.](./images/01-add-scanning-agent-dialog.jpg)

*Figure 4. Add Scanning Agent dialog (generic screen, already redacted). Observed in SAW UI.*

1. Open **Settings**, then **Scanning Agents**. Check that no row already has `<AGENT_NAME>`.
2. Click **Add agent**. Enter `<AGENT_NAME>` in **Name**.
3. Tick **Restrict scanning agent's scope to selected teams** and pick the owning teams in the **Select** control.
4. **Human checkpoint (you, not Claude).** Open a secure prompt first, then click **Generate** yourself, copy the token into the prompt only and close the pop-up:

```bash
# Workstation signed in to az: store the token you just copied. It is never echoed.
read -rs -p 'Agent token: ' TOK_IN; echo     # -s: hidden input. Paste the token here only.
printf '%s' "$TOK_IN" | az keyvault secret set --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> \
  --file /dev/stdin --encoding utf-8 >/dev/null     # value comes from the pipe, not from an argument
unset TOK_IN                                          # drop the variable at once
```

5. The row now shows the agent as disconnected until the VM starts (S3). Note `<AGENT_ID>` from the agent detail page.

**Verify.** The dialog shows Name, the team checkbox and **Generate** (disabled until a name is entered). After Generate, a new row with `<AGENT_NAME>` and the team list in **Scope** exists. **If the screen differs.** No team control in the dialog: report it, create the agent without the restriction only if Security agrees, then restrict it in S5.1 (REST `PATCH` or Edit agent). Dialog does not open: use REST (Option 2).

Claude in Chrome prompt for steps 1 to 3 (**To validate in pilot**):

> In Snyk API & Web, open Settings, then Scanning Agents, and first tell me whether an agent named `<AGENT_NAME>` already exists. If it does not, click "Add agent", enter the name `<AGENT_NAME>` in the Name field, and tick "Restrict scanning agent's scope to selected teams". Show me the team options and leave the choice to me. **Stop before Generate. Do not click Generate.** Do not read, copy, screenshot or repeat any token at any time. Tell me you are waiting.

Prompt after you close the pop-up:

> I stored the token myself and closed the pop-up. From the Scanning agents list only, tell me the agent's name, ID and status. Do not open any pop-up that shows a token, and do not take a screenshot before the pop-up is closed.

---

## S3. Provision the VM and start the agent container (VM-local, identical for all channels)

### Objective

Build the Azure VM from the fleet golden configuration, give it read access to exactly one Key Vault secret, and start one agent container in kernel mode. **Done when:** the container is up, the log shows `Determined run mode: kernel` and no failure line. This step has no SAW call, so the three channels do not differ: run the commands below once.

**Order.** Steps A to D can run before S2. Step E needs the agent and token from S2. Run Azure CLI commands on an admin workstation and VM commands on the VM. Confirm flags with `az vm create -h` first. Never pass the token through `--custom-data`, extension settings or `az vm run-command` text.

```mermaid
flowchart TD
    A["A: az vm create, private, Trusted Launch"] --> B["B: Entra login and Key Vault"]
    B --> C["C: Egress rules by the network team"]
    C --> D["D: Kernel WireGuard check, Docker"]
    D --> E["E: Key Vault grant, token file, compose, start"]
    E --> F["Token-safe log check"]
```

**Step A. Check availability, then create the VM.**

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
  --encryption-at-host true      # drop this line if your policy forbids it
```

Apply the tag set `service=saw-farcaster`, `owner=<SECURITY_TEAM_ID>`, `env=<ENV_TIER>`, `segment=<SEGMENT>`, `cost-center=<COST_CENTER>` (use Azure Policy if tags are enforced). Attach an NSG to the subnet with an explicit inbound deny from any source (for example priority 4000), because the default rules allow VNet traffic. Do not enable auto-shutdown on production agents.

**Step B. Entra login and Key Vault.**

```bash
az vm extension set --publisher Microsoft.Azure.ActiveDirectory --name AADSSHLoginForLinux \
  --resource-group <RESOURCE_GROUP> --vm-name <VM_NAME>
az role assignment create --role "Virtual Machine Administrator Login" \
  --assignee <ADMIN_GROUP_OBJECT_ID> \
  --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>"

az keyvault create --name <KEY_VAULT_NAME> --resource-group <RESOURCE_GROUP> --location <REGION> \
  --enable-rbac-authorization true --enable-purge-protection true
```

**Step C. Egress (network team, outbound only, no inbound rules).** Create Azure Firewall **network rules with FQDN destinations**, DNS proxy on, forwarding to `<INTERNAL_DNS_IP>`. Do not use application rules for the hub. Exempt these hosts from TLS inspection. **Documented** (rules) / **To validate in pilot** (design)

| Purpose | Destination | Port |
|---|---|---|
| Agent configuration | `api.<REGION>.probely.com` (EU, US, AU variants) | TCP 443 |
| Tunnel, preferred | Your regional hub: `hub.farcaster.probely.com` (EU), `hub.farcaster.us.probely.com` (US), `hub.farcaster.au.probely.com` (AU) | **UDP 443** |
| Tunnel, fallback | Same hub hostname | TCP 443 |
| Internal names | `<INTERNAL_DNS_IP>` | TCP and UDP 53 |
| Image pull | `auth.docker.io`, `registry.docker.io`, `registry-1.docker.io` (or an internal mirror) | TCP 443 |
| Packages and identity | `download.docker.com`, your OS mirrors, `packages.microsoft.com`, `<KEY_VAULT_NAME>.vault.azure.net`, `login.microsoftonline.com` | TCP 443 |
| Scan traffic | The approved `<TARGET_CIDR>` of the teams on this agent | Their ports |

Without UDP 443 the tunnel runs TCP inside TCP and large scans can slow down or fail. The web UI shows this as the banner on the agent detail page (see S4).

**Step D. On the VM: kernel WireGuard check, Docker, directories.**

```bash
uname -r && sudo modprobe wireguard && sudo ip link add wg-check type wireguard \
  && sudo ip link del wg-check && echo "kernel WireGuard OK"
echo wireguard | sudo tee /etc/modules-load.d/wireguard.conf >/dev/null
# If modprobe fails: sudo apt-get install -y linux-modules-extra-$(uname -r), retry once.
# Still failing, or NET_ADMIN not approved: userspace mode (RUN_MODE=--user, no cap_add). Never install wireguard-dkms.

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
docker compose version

# Install the Azure CLI on the VM per Microsoft's apt instructions for Ubuntu, then:
sudo install -d -m 0750 -o root -g root /etc/farcaster /opt/farcaster
sudo install -m 0600 -o root -g root /dev/null /etc/farcaster/agent.env
```

**Step E. After S2 (agent and token exist): Key Vault grant, token file, compose file, start.**

```bash
# Workstation: let the VM identity read ONE secret only
VM_PRINCIPAL_ID=$(az vm show -g <RESOURCE_GROUP> -n <VM_NAME> --query identity.principalId -o tsv)
KV_ID=$(az keyvault show --name <KEY_VAULT_NAME> --query id -o tsv)
az role assignment create --role "Key Vault Secrets User" \
  --assignee-object-id "$VM_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --scope "$KV_ID/secrets/<SECRET_NAME>"

# VM: fetch the token into the root-only file, never to the screen
set -o pipefail
az login --identity >/dev/null
{ printf 'FARCASTER_AGENT_TOKEN='; az keyvault secret show \
    --vault-name <KEY_VAULT_NAME> --name <SECRET_NAME> --query value -o tsv; } \
  | sudo tee /etc/farcaster/agent.env >/dev/null
sudo chmod 0600 /etc/farcaster/agent.env && sudo chown root:root /etc/farcaster/agent.env
sudo stat -c '%U:%G %a %s bytes' /etc/farcaster/agent.env          # expect root:root 600, size above 0
sudo grep -c '^FARCASTER_AGENT_TOKEN=.\+' /etc/farcaster/agent.env # expect 1
```

`/opt/farcaster/compose.yaml` (the fleet template):

```yaml
name: farcaster
services:
  agent:
    image: probely/farcaster-onprem-agent:<PINNED_TAG>@sha256:<PINNED_DIGEST>
    container_name: probely-agent
    restart: unless-stopped
    stop_grace_period: 1s
    cap_add:
      - NET_ADMIN                   # kernel mode only. Remove it and set RUN_MODE=--user for userspace mode
    tmpfs:
      - /run
    env_file:
      - /etc/farcaster/agent.env    # FARCASTER_AGENT_TOKEN only
    environment:
      FARCASTER_TRANSPORT: auto
      # FARCASTER_API_URL: https://api.<REGION>.probely.com
      # RUN_MODE: --user
    # dns: [<INTERNAL_DNS_IP>]
```

Never use `latest`, `v2` or the floating `v3` tag. Never add `privileged`, `network_mode: host`, `/dev/net/tun` or published ports. Never set `FARCASTER_DEBUG_LEVEL`. Behind TLS inspection that stays on, add the corporate CA override described in the reference (Section 3, S3).

```bash
sudo docker compose -f /opt/farcaster/compose.yaml config --quiet
sudo docker compose -f /opt/farcaster/compose.yaml pull
sudo docker compose -f /opt/farcaster/compose.yaml up -d
sudo docker ps --filter name=probely-agent --format '{{.Names}} {{.Status}}'
# Wait at least 4 minutes before judging a start. Token-safe verification:
for i in $(seq 1 30); do
  sudo docker logs probely-agent 2>&1 | grep -qE '^Running\.\.\.|Agent successfully started' && { echo "UP marker seen"; break; }
  sleep 10
done
sudo docker logs probely-agent 2>&1 | grep -m1 -F 'Determined run mode'       # expect: kernel
sudo docker logs probely-agent 2>&1 | grep -E 'Connecting to Probely \(via|fallback mode|WireGuard handshake successful'
sudo docker logs probely-agent 2>&1 | grep -E 'Could not (start|configure|connect|establish)|connection failed|Agent failed|x509|Error downloading agent config'
```

> **Never run:** `docker inspect probely-agent`, `docker compose config` without `--quiet`, `env`, `printenv`, `cat /proc/<pid>/environ`, `cat` or `grep` without `-c` on `/etc/farcaster/agent.env`, `bash -x` around token commands. If a token appears anywhere it should not, rotate it. Do not try to prove it did not leak. `docker restart` does not re-read the env file: after any token change, recreate with `up -d --force-recreate`.

### Option 1: AI Agent Prompts (SAW MCP)

The SAW MCP has no VM or Azure tool, so it does not run this step. If you use an AI assistant for the VM, keep it away from secrets:

> Help me read the container log of `probely-agent`. I will paste only the marker lines that match `Running...`, `Agent successfully started`, `Determined run mode`, `Connecting to Probely`, `fallback mode`, `WireGuard handshake successful` or a failure pattern. Tell me what each line means and what to check next. Never ask me to run `docker inspect`, `env`, `printenv` or to print `/etc/farcaster/agent.env`.

### Option 2: REST API Calls (cURL)

SAW has no call for this step ("SAW cannot provision VMs"). The Azure CLI and shell commands above are the whole implementation, so there are no SAW HTTP status codes and no SAW retry rules for this step. `az vm create` and `az keyvault create` may be rerun with the same names only after `az vm show` or `az keyvault show` confirms the resource does not exist or is unchanged. Never rerun `docker compose up -d` with a changed token without `--force-recreate`. The only SAW-side check is S4.

### Option 3: SAW Web UI

No SAW web UI screen provisions a VM. After the container starts, open **Settings > Scanning Agents** (same screen as Figure 3). The Status of the new row changes from disconnected to a connected status within about 4 minutes. **Observed in SAW UI**

**Verify.** The row `<AGENT_NAME>` exists and Status leaves "disconnected" within 5 minutes. **If the screen differs.** Status stays disconnected: do not click Generate again, use the token-safe log checks above. Confirm the details in S4.


---

## S4. Verify the agent is online

### Objective

Confirm that the agent connected, record whether it uses UDP or the TCP fallback, and record its version. **Done when:** `online: true`, `fallback` recorded, `agent_version` equals `<PINNED_TAG>`. Record `<AGENT_ID>`, tag and digest in the agent register.

| State | Meaning | Next action |
|---|---|---|
| `online: true`, `fallback: false` ("Connected over UDP") | Preferred | Continue |
| `online: true`, `fallback: true` ("Connected over TCP (UDP recommended)") | Works, slower for large scans | Ask the network team to open UDP 443 to the hub, then restart the agent |
| `online: false` (Disconnected) after 5 minutes | Failed | Check token file, egress and CA on the VM |

```mermaid
flowchart TD
    A["Read agent status"] --> B{"online?"}
    B -->|"true, fallback false"| C["Record UDP, version, handshake"]
    B -->|"true, fallback true"| D["Ask network team for UDP 443"]
    B -->|"false"| E["Check token file, egress, CA on the VM"]
    C --> F["Update agent register"]
    D --> F
```

### Option 1: AI Agent Prompts (SAW MCP)

> With the SAW MCP, read-only: call `probely_get_scanning_agent` for `<AGENT_ID>`. Report only `online`, `fallback`, `latest_handshake`, `agent_version` and `agent_os`. Tell me whether it is on UDP or on the TCP fallback. If it is not online, say so and do not change anything.

### Option 2: REST API Calls (cURL)

```bash
# Poll until online. GET is read-only: safe to repeat. At most 30 x 10 s = 5 minutes.
#   for i in $(seq 1 30)                      30 attempts
#   -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json"   as in S1
#   "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/"   one agent. Check: <AGENT_ID> is the ID from S2.
#   | jq -e '.online == true' >/dev/null      exit status 0 only if online is true
#   && { echo "online"; break; }              stop at the first success
#   sleep 10                                   wait between attempts (this is the backoff for a slow start)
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

Sample response (illustrative):

```json
{
  "id": "<AGENT_ID>", "name": "<AGENT_NAME>", "online": true, "fallback": false,
  "latest_handshake": "<ISO_8601_TIMESTAMP>", "agent_version": "<PINNED_TAG>", "agent_os": "<OS_STRING>"
}
```

| Status | Meaning | Action |
|---|---|---|
| 200 | Agent record returned | Read the fields. `online: false` after 5 minutes: check token file, egress and CA on the VM. |
| 401, 403 | Key or permission | Check the key and role |
| 404 | Unknown `<AGENT_ID>` | Check the ID. Do not create a replacement. |
| 429 | Rate limited | Wait longer between polls (back off) |
| 5xx, timeout | Transient | Retry with backoff, at most 3 attempts |

**Idempotency and retry.** `GET`: safe to repeat. Allow at least 4 minutes after the start before declaring failure.

### Option 3: SAW Web UI

**Observed in SAW UI.** On the **Scanning agents** list, the Status column shows text such as "Connected over TCP (UDP recommended)". Click the agent's name to open the detail page. It shows the buttons **Delete agent** and **Edit agent**, the fields Status, Last seen, Traffic (last 24h), Version (for example `3.0.78 (linux/arm64)`), Agent ID, Created and Creator, and the section **Connection stability** (availability percentage, disconnections, longest, most recent). When the agent runs on TCP, a banner tells you to allow outbound UDP port 443 to `hub.farcaster.probely.com` and restart the agent, with a **Network requirements** link.

Click path: **Settings > Scanning Agents > `<AGENT_NAME>`**.

![Scanning agent detail page: Delete agent and Edit agent buttons, a TCP banner about allowing outbound UDP 443 to hub.farcaster.probely.com, and the fields Status, Last seen, Traffic, Version, Agent ID, Created, Creator and the Connection stability section.](./images/07-agent-detail.jpg)

*Figure 5. Agent detail page (generic screen, already redacted: agent ID and creator are generic examples). Observed in SAW UI.*

1. Open **Settings**, **Scanning Agents**, then click `<AGENT_NAME>`.
2. Read Status, Version and the banner. Do not click Delete agent or Edit agent.
3. Write down Agent ID, Version and the status text in the agent register.

**Verify.** Status is "Connected over UDP" or "Connected over TCP (UDP recommended)", Version equals `<PINNED_TAG>`, and the TCP banner is present only on TCP. **If the screen differs.** Status "Disconnected" after 5 minutes: do not click anything, use the VM checks in S3 or the REST read above. A token pop-up or regenerate dialog: stop, a human closes it. Layout changed after a release: report the visible text and use REST.

Claude in Chrome prompt (read-only, **To validate in pilot**):

> In Snyk API & Web, open Settings, then Scanning Agents, then the details page of `<AGENT_NAME>`. Report only the connection status text, the Version, and any banner text. Read-only: do not click Delete agent, Edit agent or any other button. If a token pop-up appears, stop and tell me.

---

## S5. Onboard a Dev Team onto the agent

### Objective

Give one Dev Team a working, bounded path to scan its internal targets through the agent, with Security keeping the network rules and the registers. **Done when:** the target shows `<AGENT_ID>`, the agent is online, a first approved scan is `completed`, every expected route shows a 2xx row in the endpoint coverage evidence (endpoints CSV by REST, or the scan's Coverage tab in the UI), and Security recorded the target in the target register. S5 has three sub-steps (S5.1, S5.2, S5.3), each with Option 1, 2 and 3.

**Request intake.** The Dev Team sends target hostnames, CIDRs, ports, environment tier, a named approver and its team slug. Security then:

1. Maps the request to an existing agent (same segment and tier) or builds a new one (S2 to S4).
2. Opens outbound NSG and firewall rules plus internal DNS for the team ranges.
3. Adds the team to the agent restriction (S5.1).
4. Tests reachability from a throwaway container on the agent's Docker network (the Dev Team has no VM access):

```bash
# docker run --rm        start a throwaway container and remove it afterwards
# --network <AGENT_NETWORK_NAME>   the agent's Docker network, so the test sees what the agent sees
# <CURL_IMAGE>           an approved image that contains curl
# curl -sS -o /dev/null -w '%{http_code}\n' <INTERNAL_URL>
#     -o /dev/null   drop the body.  -w '%{http_code}\n'   print only the HTTP status.
docker run --rm --network <AGENT_NETWORK_NAME> <CURL_IMAGE> \
  curl -sS -o /dev/null -w '%{http_code}\n' <INTERNAL_URL>
```

Expected output (illustrative): `401` or `200`. Status handling: `200`, `401`, `403` mean the application answered, which is fine. A timeout, `curl: (6)` name error or `curl: (7)` connection error means fix DNS, routing or NSG first. `429` or `5xx` is the application's answer: reachability is proven, so retry the real scan later. The test is read-only and safe to repeat. The target owners must allow the VM's private IP as the source. **To validate in pilot**

```mermaid
sequenceDiagram
    participant DEV as "Dev Team"
    participant SEC as "Security Team"
    participant SAW as "SAW Control Plane"
    participant VM as "Farcaster VM"
    DEV->>SEC: "Request: hostnames, CIDRs, ports, tier, approver"
    SEC->>VM: "Open rules, test reachability"
    SEC->>SAW: "S5.1 Add team to agent restriction"
    DEV->>SAW: "S5.2 Register target, assign agent, upload schema"
    DEV->>SAW: "S5.3 Approved scan, then coverage evidence"
    SEC->>SAW: "Record target in the register"
```

![Teams page in SAW with the Add team button at the top right and a search field. The page is empty in this generic capture.](./images/05-teams-page.jpg)

*Figure 6. Settings > Teams page (generic screen, already redacted). Observed in SAW UI. In a tenant with teams, the columns are Team, Users, API keys, Targets and Target quota, so per-team target quotas exist. Create the Dev Team here first if it does not exist yet.*

> Screenshot not yet captured: Settings > Teams > Add team dialog.

---

## S5.1 Restrict or extend the agent's teams (Security)

### Objective

Make sure the Dev Team is in the agent's team restriction, so it may assign the agent to its targets. **Done when:** the agent's Scope shows the approved team list.

```mermaid
flowchart LR
    A["Read team IDs and current agent teams"] --> B["Send the full approved team list"]
    B --> C["Read back and compare"]
    C -->|"differs"| D["Use Edit agent in the UI"]
```

### Option 1: AI Agent Prompts (SAW MCP)

No MCP tool changes an agent's `teams`. Use the MCP to read, then use Option 2 or 3.

> With the SAW MCP, read-only: call `probely_list_teams` and tell me the ID of team `<TEAM_NAME>`. Then call `probely_get_scanning_agent` for `<AGENT_ID>` and tell me which teams it lists. Do not change anything.

### Option 2: REST API Calls (cURL)

```bash
# PATCH /scanning-agents/<AGENT_ID>/ : partial update of one agent.
#   -X PATCH                              update only the fields in the body
#   -H "Authorization: JWT <SAW_API_KEY>" SAW API key. Needs Scanning Agent Management (SecOps).
#   -H "Content-Type: application/json"   the body is JSON
#   -H "Accept: application/json"         JSON response
#   -d '{"teams":[...]}'  payload field "teams": the FULL list of team IDs that may use the agent.
#       Send every team you want to keep, because an update may replace the old list.
#       Team IDs: probely_list_teams, or <SAW_BASE_URL>/<TEAMS_ENDPOINT> (route not in the reviewed sources: substitute yours).
#   | jq '{id, name, teams}'               Check: teams equals your approved list.
curl -sS -X PATCH "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"teams":["<TEAM_ID_1>","<TEAM_ID_2>"]}' | jq '{id, name, teams}'
```

Sample response (illustrative): `{ "id": "<AGENT_ID>", "name": "<AGENT_NAME>", "teams": ["<TEAM_ID_1>", "<TEAM_ID_2>"] }`

| Status | Meaning | Action |
|---|---|---|
| 200 expected | Updated | Read the agent back (`GET /scanning-agents/<AGENT_ID>/`) and compare |
| 400 | Wrong `teams` shape, or `PATCH` refuses the field | Fix the body, resend once. Still refused: use Option 3. |
| 401, 403 | No permission | Check the Security user's role (SecOps) |
| 404 | Unknown `<AGENT_ID>` | Check the ID |
| 429 | Rate limited | Back off, at most 3 attempts |
| 5xx, timeout | Unknown result | `GET` the agent, then resend only if the teams are unchanged |

**Idempotency and retry.** Sending the same full list again should leave the same state (expected, **To validate in pilot**, test T-RBAC-1). Retry only after a re-read. Whether `PATCH` can update `teams` at all is **To validate in pilot**.

### Option 3: SAW Web UI

**Observed in SAW UI:** the agent detail page has an **Edit agent** button. The **Edit scanning agent** dialog has the fields **Name**, the checkbox **Restrict scanning agent's scope to selected teams**, **Cancel** and **Save**.

Click path: **Settings > Scanning Agents > `<AGENT_NAME>` > Edit agent**.

![Edit scanning agent dialog: Name field, the checkbox "Restrict scanning agent's scope to selected teams", and the Cancel and Save buttons.](./images/08-edit-scanning-agent.jpg)

*Figure 7. Edit scanning agent dialog (generic screen, already redacted). Observed in SAW UI.*

1. Open **Settings**, **Scanning Agents**, click `<AGENT_NAME>`, then **Edit agent**.
2. Tick or adjust **Restrict scanning agent's scope to selected teams** and select the full approved team list. Click **Save** only after a colleague confirms the list.
3. Reopen the Scanning Agents list (Figure 3). The **Scope** column must show the approved teams. Filter by **Team** to check.

**Verify.** The checkbox and the team selection are present, and Scope matches the approved list after Save. **If the screen differs.** No team selector after ticking the checkbox: record it, then use REST `PATCH` (T-RBAC-1) or recreate the agent. Scope unchanged after Save: repeat once, then escalate.

> In Snyk API & Web, open Settings, then Scanning Agents, then the details page of `<AGENT_NAME>`, then click Edit agent. Show me where the team restriction is set and its current value. Stop before any Save button and ask me to confirm the team list `<TEAM_NAME>`. Never read any token.

---

## S5.2 Dev Team registers its target and assigns the agent

### Objective

Register the internal target, attach the agent and the API schema. **Done when:** the target shows `<AGENT_ID>`, API targets show a schema file, and the label `team-<TEAM_SLUG>` is applied. Needs a role that can create targets (see the decision in Section 1.4), or Security does this step from the request.

```mermaid
flowchart TD
    A["Register target: name, URL, type"] --> B["Assign scanning agent"]
    B --> C{"API target?"}
    C -->|"yes"| D["Upload schema: Postman, OpenAPI, GraphQL or Bruno"]
    C -->|"no, web app"| E["Label the target"]
    D --> E
```

### Option 1: AI Agent Prompts (SAW MCP)

> Using only the SAW MCP, create a web target named `<TARGET_NAME>` with URL `<INTERNAL_URL>`, `skip_reachability_check: true`, label `team-<TEAM_SLUG>`, and scanning agent `<AGENT_ID>`. Show me the planned call first and wait for my yes. If the label does not exist, show me the `probely_create_label` call and wait for my yes. Do not start a scan. Return the top-level target ID, not `site.id`.

For an internal API, `probely_create_api_target_from_postman` and `probely_create_api_target_from_openapi` exist, but they **do not store the schema** (**Source-reviewed**). Upload it by REST or UI:

> Run `probely_get_target` for target `<TARGET_ID>`. Tell me whether `site.api_scan_settings.api_schema_file` is populated. Read-only. If it is null, tell me to upload the file by REST or the web UI.

> Assign scanning agent `<AGENT_ID>` to target `<TARGET_ID>` with `probely_update_target`. Show me the planned change and wait for my yes before applying it. Then confirm with `probely_get_target` that the agent id matches. Do not start a scan.

### Option 2: REST API Calls (cURL)

**Call 1. Register the target.**

```bash
# POST /targets/ : creates one target. NOT idempotent: with duplicate_check=false a resend creates a duplicate.
#   Query parameters (Documented / Source-reviewed):
#     skip_reachability_check=true   SAW cannot resolve private hosts, so skip its public reachability probe
#     skip_redirect_check=true       skip the redirect probe, as in the source examples
#     duplicate_check=false          do not reject a same-URL target (so YOU must list first)
#   -H "Authorization: JWT ..."      SAW API key. Needs Create Target (SecOps, or custom role: Section 1.4)
#   -H "Content-Type: application/json" / "Accept: application/json"
#   -d payload fields:
#     "type": "api"                  API target. Use "single" for an internal web app and omit api_scan_settings.
#     "scanning_agent": {"id": ...}  the agent from S2 (the agent must list the team: S5.1)
#     "site": {"name", "url"}        display name, and the private URL the agent can reach
#     "site.api_scan_settings.api_schema_type"   "openapi" or "postman" (the UI also offers GraphQL and Bruno: confirm the API value)
#   | jq ...   Check: target_id is the TOP-LEVEL id (use it as <TARGET_ID>, not site.id); agent equals <AGENT_ID>.
curl -sS -X POST \
  "<SAW_BASE_URL>/targets/?skip_reachability_check=true&skip_redirect_check=true&duplicate_check=false" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{
    "type": "api",
    "scanning_agent": {"id": "<AGENT_ID>"},
    "site": {
      "name": "<TARGET_NAME>",
      "url": "<INTERNAL_URL>",
      "api_scan_settings": {"api_schema_type": "openapi"}
    }
  }' | jq '{target_id: .id, site_id: .site.id, verified: .site.verified, agent: .scanning_agent.id}'
```

Sample response (illustrative): `{ "target_id": "<TARGET_ID>", "site_id": "<SITE_ID>", "verified": true, "agent": "<AGENT_ID>" }`

| Status | Meaning | Action |
|---|---|---|
| 201 expected | Created | Record `<TARGET_ID>`. If `verified` is false, only Lightning scans on web targets until domain verification. |
| 400 | Invalid body or parameter | Read the error body, fix, resend once |
| 401, 403 | Key invalid, or no Create Target permission | Check key and role (Section 1.4 option A, B or C) |
| 404 | Unknown agent or wrong route | Check `<AGENT_ID>` and the base URL |
| 429 | Rate limited | Back off, **list targets first**, then resend |
| 5xx, timeout | Unknown whether it was created | **Do not resend.** `GET <SAW_BASE_URL>/targets/` and look for `<TARGET_NAME>` first. |

**Idempotency and retry.** `POST` creates a new target on every call. After any error list the targets before you resend.

**Call 2. Upload the API schema (multipart).**

```bash
# POST /targets/<TARGET_ID>/upload_api_schema_file/ : stores the schema file on the target.
#   -F "file=@<SCHEMA_FILE_PATH>;type=application/json"
#        -F: multipart form field named "file". @path: send that local file. ;type=: MIME type of the file.
#        Keep the file private: a Postman copy can hold test-user login values.
#   -H "Authorization: JWT ..."   SAW API key (no Content-Type: curl sets the multipart boundary itself)
#   | jq ...   Check: schema_file is NOT null and method is "file".
curl -sS -X POST "<SAW_BASE_URL>/targets/<TARGET_ID>/upload_api_schema_file/" \
  -H "Authorization: JWT <SAW_API_KEY>" \
  -F "file=@<SCHEMA_FILE_PATH>;type=application/json" \
  | jq '{id, schema_file: .site.api_scan_settings.api_schema_file, method: .site.api_scan_settings.api_schema_method}'
```

Sample response (illustrative): `{ "id": "<TARGET_ID>", "schema_file": "<SCHEMA_FILE_NAME>", "method": "file" }`

| Status | Meaning | Action |
|---|---|---|
| 200 or 201 expected | Stored | Check `schema_file` is not null |
| 400 | File rejected (wrong format or empty) | Validate the file locally, resend once |
| 401, 403 | Key or permission (Change Target Settings) | Check key and role |
| 404 | Unknown `<TARGET_ID>` | Use the top-level ID, not `site.id` |
| 413 | File too large (**To validate in pilot**) | Trim the schema |
| 429, 5xx | Transient | Back off, retry at most 3 times |

**Idempotency and retry.** A re-upload replaces the schema: safe to repeat. Upload again before every scan if the API changed.

**Call 3. Assign or change the agent on an existing target.**

```bash
# PATCH /targets/<TARGET_ID>/ : partial update.
#   -X PATCH  and the headers as in Call 1 (Content-Type: application/json is required for the JSON body)
#   -d '{"scanning_agent": {"id": ...}}'   payload field: the agent to use. The same body always gives the same result.
#   | jq ...   Check: agent equals <AGENT_ID> and online is true.
curl -sS -X PATCH "<SAW_BASE_URL>/targets/<TARGET_ID>/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"scanning_agent": {"id": "<AGENT_ID>"}}' \
  | jq '{id, agent: .scanning_agent.id, online: .scanning_agent.online}'
```

Sample response (illustrative): `{ "id": "<TARGET_ID>", "agent": "<AGENT_ID>", "online": true }`

| Status | Meaning | Action |
|---|---|---|
| 200 | Updated | Continue |
| 400 | Agent not allowed for this team, or bad body | Ask Security to run S5.1. Whether team restriction blocks the assignment: **To validate in pilot** (T-RBAC-1). |
| 401, 403 | Key or permission | Check key and role |
| 404 | Unknown target or agent | Check the IDs |
| 429, 5xx | Transient | Back off, re-read the target, resend only if unchanged |

**Idempotency and retry.** Idempotent in effect: the same body gives the same agent. **Source-reviewed**. Safe to retry after a re-read.

Applying the `team-<TEAM_SLUG>` label by REST: `<SAW_BASE_URL>/<LABEL_ENDPOINT>` (not in the reviewed sources: substitute the route from your API reference, or use the Labels menu in the UI, or the MCP).

### Option 3: SAW Web UI

**Observed in SAW UI.** The **Targets** page has an **Add** button, the filters Risk, Type, Tech, Verified, Scanning agent, Team, Label and Scan status, the bulk actions **Delete target**, **Assign scanning agent** and **Change access scope**, and a per-row gear (target settings) and **Scan** button. The **ADD TARGET** panel has Name, URL, a **Web app / API** choice, Labels, Access Scope and **Scanning Agent**, with **Cancel**, **Add** and **Add & Configure**. For **API**, the **API Type** list offers OpenAPI, Postman Collection, GraphQL and Bruno Collection. A Postman collection comes from a **URL** (the note says the schema is retrieved before each scan) or from a **File** upload (**Import Postman Collection file**). The Scanning Agent can be set **at creation** (pencil next to **Scanning Agent**, default NO AGENT) or **later** in Target settings > Scanner > SCANNING AGENT (Agent name selector, **Unlink**, **Save**).

Click path: **Targets > Add**.

![Targets list: the Add button, filters, the bulk actions Delete target, Assign scanning agent and Change access scope, and per-row gear and Scan buttons.](./images/06-targets-list.jpg)

*Figure 8. Targets list (generic screen, already redacted). Observed in SAW UI.*

![ADD TARGET panel: Name, URL, the Web app or API choice, Labels, Access Scope, Scanning Agent, and the buttons Cancel, Add and Add and Configure.](./images/10-add-target-panel.jpg)

*Figure 9. ADD TARGET panel (generic screen, already redacted). Observed in SAW UI.*

![API Type selector in the ADD TARGET panel.](./images/11-add-target-api-type.jpg)

*Figure 10. API target: API Type selector. Observed in SAW UI.*

![API Type options: OpenAPI, Postman Collection, GraphQL and Bruno Collection.](./images/12-add-target-api-type-options.jpg)

*Figure 11. API Type options: OpenAPI, Postman Collection, GraphQL, Bruno Collection. Observed in SAW UI.*

![Postman Collection source: URL or File choice with an API URL field and the note that the schema will be retrieved before each scan.](./images/13-add-target-postman-url.jpg)

*Figure 12. Postman Collection by URL: "The schema will be retrieved before each scan". Observed in SAW UI.*

![Postman Collection by File: a file chooser, the Import Postman Collection file control and the agent search pop-up.](./images/15-add-target-postman-file.jpg)

*Figure 13. Postman Collection by File upload. Observed in SAW UI.*

![Target metadata in the ADD TARGET panel: Labels, Access Scope and Scanning Agent with NO AGENT and a pencil icon.](./images/14-add-target-metadata-agent.jpg)

*Figure 14. Labels, Access Scope and Scanning Agent (pencil, NO AGENT) at target creation. Observed in SAW UI.*

1. Go to **Targets**, click **Add**. Choose **Web app** or **API**.
2. Enter `<TARGET_NAME>` and `<INTERNAL_URL>`. For **API**, choose the **API Type**. For Postman, pick **URL** (retrieved before each scan) or **File** and choose `<SCHEMA_FILE_PATH>` yourself in the file picker.
3. If a "Domain could not be resolved" warning appears for a private host, confirm with Security, then choose **Add anyway**.
4. Click the pencil next to **Scanning Agent** and select `<AGENT_NAME>`. Apply the label `team-<TEAM_SLUG>` in **Labels**. To change many existing targets at once, tick them in the Targets list and use the bulk action **Assign scanning agent**.
5. Click **Add**, or **Add & Configure** to open the target settings at once.
6. To attach or change the agent later, or to replace the schema: open the target's gear, the **Scanner** tab, then **SCANNING AGENT** (Agent name, **Unlink**, **Save**) and **API Scanning Settings** (see Figures 15 and 16).

![Target settings, Scanner tab, API Scanning Settings: Postman Collection URL or File, Download schema file, Postman Environment Values, and the Reject list.](./images/17-target-settings-scanner-api.jpg)

*Figure 15. Target settings > Scanner > API Scanning Settings (generic screen, already redacted). Observed in SAW UI.*

![Target settings, Scanner tab, Scanning Agent section: the Agent name selector, Unlink and Save buttons, and the blackout period setting.](./images/18-target-settings-scanning-agent.jpg)

*Figure 16. Target settings > Scanner > SCANNING AGENT (Agent name, Unlink, Save). Observed in SAW UI.*

**Verify.** The target row appears with the right agent (filter **Scanning agent** in the Targets list), and the API Scanning Settings show the schema. **If the screen differs.** No `<AGENT_NAME>` in the agent list: the team is probably not in the agent restriction, ask Security to run S5.1. **Add** button missing or refused: the role lacks Create Target, use option B or C (Section 1.4). No API Scanning Settings panel: web targets have none, say so.

> Screenshot not yet captured: domain verification screen (shown when `site.verified` is false).

> Open Snyk API & Web in Chrome and tell me which organization I am signed into. Do not change anything yet. Then go to Targets and report which filters and bulk actions are shown. Read-only.

> Go to Targets, click Add, choose the type, enter the name `<TARGET_NAME>` and the URL `<INTERNAL_URL>`. If a "Domain could not be resolved" warning appears, show it to me and wait. After I say yes, choose "Add anyway". Select the scanning agent `<AGENT_NAME>` with the pencil next to Scanning Agent. Stop before the final confirmation button and ask me. Do not start a scan. Never read or repeat any token or password field.

> Open the target settings (gear) for `<TARGET_NAME>`, then the Scanner tab, then API Scanning Settings. Tell me whether a schema file is attached. If none is, stop at the upload control. I will choose `<SCHEMA_FILE_PATH>` in the file picker myself. Do not click Save until I say yes.

---

## S5.3 Verify the onboarding and coverage

### Objective

Run the first approved scan and prove coverage. **Done when:** the scan is `completed` and every expected route has a 2xx row in the coverage evidence. The first scan needs a named approver's written "yes". A scan sends real `POST` and `DELETE` traffic. Use a non-production scanning identity. Production scans need written approval from Security and the application owner.

```mermaid
flowchart TD
    A["Check agent online and schema attached"] --> B["Named approver says yes"]
    B --> C["Start scan"]
    C --> D["Poll until completed"]
    D --> E{"Every expected route has a 2xx row?"}
    E -->|"yes"| F["Record target in the register"]
    E -->|"no"| G["Check schema, route, network, authentication"]
```

### Option 1: AI Agent Prompts (SAW MCP)

> Check that agent `<AGENT_ID>` is online and that target `<TARGET_ID>` has a schema attached. Then ask me in one line for confirmation to start an `api_normal` scan. Do not call `probely_start_scan` until I answer yes. Never print any token.

> With `probely_get_scan`, report the status of scan `<SCAN_ID>` on target `<TARGET_ID>` and the counts by severity. Read-only.

Coverage has **no MCP tool**. Use Option 2 or 3 for the endpoint coverage evidence.

### Option 2: REST API Calls (cURL)

**Call 1. Targets using this agent (Security audit).**

```bash
# GET /scanning-agents/<AGENT_ID>/targets/ : read-only list of the targets assigned to this agent.
#   -sS, -H "Authorization: JWT ...", -H "Accept: application/json"   as in S1
#   | jq .    print the whole (small) list. Check: the new target is in it.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/scanning-agents/<AGENT_ID>/targets/" | jq .
```

Sample response (illustrative): `{ "count": 1, "results": [ { "id": "<TARGET_ID>", "site": { "name": "<TARGET_NAME>" } } ] }`

| Status | Action |
|---|---|
| 200 | Compare with the target register |
| 401, 403 | Check key and role |
| 404 | Unknown `<AGENT_ID>` |
| 429, 5xx | Back off, retry the `GET`, at most 3 attempts |

**Idempotency and retry.** `GET`: safe to repeat.

**Call 2. Start the scan (only after the approver said yes).**

```bash
# POST /targets/<TARGET_ID>/scan_now/ : starts a REAL scan (sends POST and DELETE traffic). NOT idempotent.
#   -X POST, -H "Authorization: JWT ...", -H "Content-Type: application/json", -H "Accept: application/json"
#   -d '{"scan_profile": "api_normal"}'   payload field "scan_profile": api_normal or api_full for API targets,
#                                         lightning for web targets (verified domain needed for the others).
#   | jq '{id, status}'   Check: id is <SCAN_ID>. Record it. status is queued or started.
curl -sS -X POST "<SAW_BASE_URL>/targets/<TARGET_ID>/scan_now/" \
  -H "Authorization: JWT <SAW_API_KEY>" -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"scan_profile": "api_normal"}' | jq '{id, status}'
```

Sample response (illustrative): `{ "id": "<SCAN_ID>", "status": "queued" }`

| Status | Meaning | Action |
|---|---|---|
| 200 or 201 expected | Scan accepted | Record `<SCAN_ID>` |
| 400 "Set the API schema before starting a scan" | No schema | Upload the schema (S5.2 Call 2), then start once |
| 401, 403 | Key or permission (Start Scan) | Check key and role |
| 404 | Unknown target | Check `<TARGET_ID>` |
| 429 | Rate limited, or scan limit reached | Back off. Do not loop. |
| 5xx, timeout | Unknown whether a scan started | **Do not resend `scan_now`.** List the target's scans first. |

**Idempotency and retry.** `POST` starts a new scan on every call. Never resend after a timeout without listing the scans.

**Call 3. Poll the scan (read-only).**

```bash
# GET /targets/<TARGET_ID>/scans/<SCAN_ID>/ : scan record.
#   States: queued, started, finishing_up, under_review, completed. Findings are provisional until completed.
#   | jq ...   keep the status, timestamps and severity counts only.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" -H "Accept: application/json" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/" \
  | jq '{id, status, started, completed, lows, mediums, highs, criticals}'
```

Sample response (illustrative): `{ "id": "<SCAN_ID>", "status": "completed", "started": "<ISO_8601_TIMESTAMP>", "completed": "<ISO_8601_TIMESTAMP>", "lows": 0, "mediums": 0, "highs": 0, "criticals": 0 }`

| Status | Action |
|---|---|
| 200 | Read `status`. Poll every 30 to 60 s until `completed`. |
| 401, 403 | Check key and role |
| 404 | Wrong `<SCAN_ID>` or `<TARGET_ID>` |
| 429, 5xx | Poll less often, retry with backoff |

**Idempotency and retry.** `GET`: safe to repeat.

**Call 4. Coverage: download the endpoints CSV.**

```bash
# GET /targets/<TARGET_ID>/scans/<SCAN_ID>/endpoints/ : the list of endpoints the scan requested, as CSV.
#   -o scan-endpoints.csv   save the body to a file instead of the terminal. No Accept header needed.
#   head -n 5               read the header first: the column layout is To validate in pilot.
#   Check: every expected "METHOD path" row is present with a 2xx status.
curl -sS -H "Authorization: JWT <SAW_API_KEY>" \
  "<SAW_BASE_URL>/targets/<TARGET_ID>/scans/<SCAN_ID>/endpoints/" -o scan-endpoints.csv
head -n 5 scan-endpoints.csv
```

Sample CSV (illustrative, columns **To validate in pilot**): `method,url,status` then `GET,<INTERNAL_URL>/<ROUTE>,200`

| Status | Action |
|---|---|
| 200 | Check the rows. A missing row: check, in order, the route is in the schema, the app serves it, the URL works from the agent's network, authentication succeeded (401 on every row means the scanning identity did not log in). |
| 401, 403 | Check key and role |
| 404 | Scan not finished or wrong IDs. Poll Call 3 first. |
| 429, 5xx | Back off, retry the `GET` at most 3 times |

**Idempotency and retry.** `GET`: safe to repeat. Archive the CSV with the CI run.

### Option 3: SAW Web UI

**Observed in SAW UI.** The target settings page has the tabs Authentication, Encryption, Scanner, Profile, Reports, Technologies and Integrations, and the buttons **Scan activity**, **Configuration console** and **Scan** (with a dropdown). The scan panel has an **Overview** tab (risk, status, duration, runtime, initiator, "7 URL(s) crawled", "Review the coverage here", Reports), a **Coverage** tab and a **Findings** tab. The Coverage tab is the **UI evidence for the endpoint-coverage gate**, equivalent to the endpoints CSV in REST: it shows "Crawling ended", the number of endpoints requested, the **Discovered** count split into **Accepted** and **Rejected** (limits, dedup, out of scope, errors), the response-code mix (for example 2XX 100%) and a **Crawl health** indicator.

Click path: **Targets > gear (target settings) > Scan activity**, then click a scan.

![Target settings page: tabs Authentication, Encryption, Scanner, Profile, Reports, Technologies and Integrations, the buttons Scan activity, Configuration console and Scan, and the Token authentication, Collection-defined Login, Browser Login and Logout Detection options.](./images/16-target-settings-authentication.jpg)

*Figure 17. Target settings page: Scan activity, Configuration console and Scan buttons (generic screen, already redacted). Observed in SAW UI.*

![Scan activity: the list of scans of the target.](./images/19-scans-list.jpg)

*Figure 18. Scan activity list. Observed in SAW UI.*

![Scan panel, Overview tab: risk, status, duration, runtime, initiator, 7 URL(s) crawled, a link "Review the coverage here" and Reports.](./images/20-scan-overview.jpg)

*Figure 19. Scan panel, Overview tab. Observed in SAW UI.*

![Scan panel, Coverage tab: Crawling ended, endpoints requested, Discovered split into Accepted and Rejected by limits, dedup, out of scope and errors, response codes 2XX 100 percent, and Crawl health.](./images/21-scan-coverage.jpg)

*Figure 20. Scan panel, Coverage tab: the UI coverage evidence. Observed in SAW UI.*

![Scan panel, Findings tab: the list of findings of the scan.](./images/22-scan-findings.jpg)

*Figure 21. Scan panel, Findings tab. Observed in SAW UI.*

1. In **Targets**, find `<TARGET_NAME>` and check its agent in the Scanning agent filter or column.
2. Click the row's **Scan** button (or **Scan** on the target settings page), choose the profile "API Normal" (API target), and **stop before Start**. Ask the approver. Click Start only after the explicit yes.
3. Open **Scan activity** and click the scan. On the **Overview** tab read the status, then click "Review the coverage here" or open the **Coverage** tab.
4. For each expected route prefix, confirm the endpoints were requested and the response-code mix shows 2XX (no unexpected 4XX or 5XX), and that **Rejected** is small and explained. Open the **Findings** tab only after coverage is confirmed.
5. Security: open **Settings > Audit Log** and export the CSV (CSV only) for the onboarding window as evidence.

Click path for step 5: **Settings > Audit Log**, then set Users, Start date and End date (UTC) and click **Export**.

![Audit Log page: the Users filter, Start date and End date with hour and minute drop-downs, a note that times are in UTC, and an Export button that produces a CSV report.](./images/02-audit-log-export.jpg)

*Figure 22. Settings > Audit Log (generic screen, already redacted). Observed in SAW UI. The audit log is a CSV export only: no audit-log API is known.*

**Verify.** Crawling ended, endpoints requested matches the schema, Accepted is not zero, and the 2XX share matches expectations. **If the screen differs.** No Coverage tab or no per-route list: use the endpoints CSV (REST Call 4) as the coverage gate. Agent shows Disconnected: stop, do not start the scan.

> Screenshot not yet captured: Scan button dropdown (profile choice, for example API Normal, before Start).

> Screenshot not yet captured: left navigation Findings page (all targets).

> Open target `<TARGET_NAME>`. Confirm that the assigned agent shows as connected. Click the Scan button, select the profile "API Normal", and **stop before clicking Start**. Ask me to confirm. Do not click Start without my explicit yes.

> Open scan `<SCAN_ID>` for `<TARGET_NAME>`, then its Coverage tab. Report only: whether crawling ended, the endpoints requested, the Discovered, Accepted and Rejected counts, and the response-code mix. For each of these route prefixes, say whether it was requested and its HTTP status: `<ROUTE_PREFIX_1>`, `<ROUTE_PREFIX_2>`. Do not open, read or repeat any token or Authorization value.

---

## Done checklist

| Check | Evidence without a token |
|---|---|
| VM private, Trusted Launch, NSG denies inbound | `az vm show` output, NSG rule list |
| Token only in Key Vault and a `0600` file | `stat` shows `root:root 600`, `grep -c` prints `1` |
| Image pinned by tag and digest | Change record |
| Container up in kernel mode | `Determined run mode: kernel` line |
| Agent online | `online: true`, `fallback` recorded, `agent_version` equals `<PINNED_TAG>` |
| Team restriction set | Agent list Scope column or details show the team list |
| Dev role decision recorded | Section 1.4 option A, B or C written in the agent register |
| Dev target registered and assigned | `GET /scanning-agents/<AGENT_ID>/targets/` lists it |
| Coverage proven | Endpoints CSV with 2xx rows for all expected routes, or the scan's Coverage tab (crawl ended, endpoints requested, 2XX mix) |

---

# 4. Further Reading

For the governance model, RBAC boundaries, network and lifecycle diagrams, parameterized MCP templates with error handling, full cURL examples with sample responses, status codes and retry notes, detailed Claude in Chrome workflows with verification checkpoints, and the architecture decision matrix, read [saw-farcaster-deployment-reference.md](saw-farcaster-deployment-reference.md).
