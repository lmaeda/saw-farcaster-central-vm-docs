# Snyk API & Web (SAW) Farcaster Agent — Shift-Left DAST Architecture Evaluation

> **Authoritative Grounding Notice:** All Snyk API & Web (SAW / Probely) product mechanics, constraints, and workflow recommendations in this document are strictly grounded in documentation retrieved from **AlphaPatch** (`docs.snyk.io`, `help.probely.com`, `updates.snyk.io`, Snyk FBK, Highspot Enablement, and internal Snyk records). Any product limit, sizing metric, or runtime behavior not explicitly documented in AlphaPatch is marked **"Not specified in AlphaPatch"** rather than estimated or inferred.

---

## 1. Executive Verdict

Registering *all* applications (internal and public/external) as Farcaster-routed targets is **not a recommended pattern**: while SAW allows assigning a Scanning Agent to any Web or API target, forcing internet-facing apps through an internal WireGuard tunnel introduces unnecessary hairpinning latency, TCP-over-TCP degradation risk, OpenAPI setup friction, and external perimeter blind spots without bypassing SAW's domain ownership verification requirement. Between the two proposed topologies, **neither pure extreme scales cleanly at enterprise scale**: per-team developer containers (Case 1) solve private/ephemeral reachability and isolate blast radius but create severe token/lifecycle sprawl and licensing friction under per-target-per-day billing, whereas a single centralized cloud VM (Case 2) minimizes ops overhead but becomes a single point of failure, a WireGuard/DNS contention bottleneck, and an over-privileged network pivot point. The recommended architecture is a **Hybrid Hub-and-Spoke model** that routes public targets directly from SAW SaaS Cloud, uses org/network-zone-scoped Farcaster agents for persistent private dev/QA environments, deploys ephemeral `farcasterd` sidecars selectively in CI/CD, and layers **Evo Continuous Offensive Security (COS) with Customer Gateway** on top for major releases and crown-jewel pre-production validation.

---

## 2. SAW Farcaster Architectural Mechanics (AlphaPatch Grounding)

Before evaluating target routing and topologies, the following AlphaPatch-verified mechanics govern how the Farcaster agent (`Probely/farcaster-onprem-agent`) operates:

* **Tunnel Protocol & Transport:** Establishes an outbound-only, end-to-end encrypted **WireGuard** tunnel from the customer network to the regional SAW Farcaster Hub (`hub.farcaster.<region>.probely.com:443`). No inbound network ports are opened on the agent, and Snyk cannot access the agent host.
* **Two-Stage Connectivity & Firewall Rules:**
  1. **Control / Config Fetch (HTTPS TCP/443):** Fetches agent configuration from `https://api.(au|eu|us).probely.com/scanning-agents/<UUID>/config-files/`. Because `api.probely.com` IPs are **not static**, egress rules typically require FQDN-based allowlisting or TCP/443 to `any`, and corporate TLS inspection / CASB proxies (e.g., Palo Alto, Zscaler, Netskope) must bypass interception (or set `FARCASTER_SKIP_CERT_VERIFY=TRUE`).
  2. **Data Plane Tunnel (UDP/443 Preferred, TCP/443 Fallback):** Regional Farcaster Hub IPs **are static**. `Connected over UDP` (heartbeat within 180s) is optimal; if UDP/443 is blocked (or restricted by protocol-level inspection to QUIC-only), Farcaster falls back to `Connected over TCP` (legacy status: `Connected with issues`), which introduces **TCP Meltdown** risk (TCP-in-TCP retransmission collapse) under congestion. Some cloud firewalls (notably AWS native UDP rules) require explicit bidirectional UDP/443 rules (agent-to-hub and hub-to-agent).
* **Local DNS Resolver & Egress Identity:** On startup, Farcaster initializes a **local DNS resolver** inheriting host/container/Kubernetes DNS servers (`/etc/resolv.conf`, Docker virtual DNS IP, or `kube-dns` ConfigMap). Scan traffic exits using the **host IP** (Docker/VM binary) or **cluster egress/proxy IP** (Kubernetes), carrying the SAW User-Agent marker `https://probely.com/sos` (and any configured custom headers).
* **Out-of-Band (OOB) Callbacks & Custom PKI:** Log4Shell-style OOB checks require the **scanned application** to reach Snyk's OOB callback server (hostname + IP). Private PKI certificates are natively supported via uploading an organization's Root CA (PEM) under Scan Settings.
* **Target Concurrency & Licensing Model:** SAW SaaS is a dynamically scaling Kubernetes platform supporting **1 concurrent scan per target** (e.g., 50 targets = up to 50 simultaneous scans). Targets are uniquely defined by scan type (`Web` or `API`) plus base URL (`protocol + host + port`) and consumed **per provisioned target per day** (any partial day consumes a full day's credits; deleting a target permanently discards its records).
* **Agent RBAC & Telemetry:** Agent tokens are generated once (never displayed again) in `Settings -> Scanning Agents`, can be restricted to specific Teams/Organizations, and expose a Scanning Agent details page showing status, last-seen time, 24h traffic, outages, team scope, and assigned targets.
* **Explicitly *Not specified in AlphaPatch*:**
  * Exact minimum CPU, RAM, and disk figures for Farcaster containers/VMs (AlphaPatch defers to the external `Probely/farcaster-onprem-agent` README).
  * Exact maximum concurrent scans or throughput ceiling for a **single** Farcaster agent instance.
  * Maximum number of Farcaster agents per account or licensing caps/fees per agent.
  * Active-active / active-passive High Availability (HA) clustering behavior if multiple instances share one `AGENT TOKEN`.
  * Automated token rotation APIs or token TTL/expiration policy for Scanning Agents.

```mermaid
flowchart TB
    subgraph SnykCloud["Snyk API & Web SaaS Cloud (Kubernetes)"]
        UI["SAW UI / API / CLI"]
        Scanner["Dynamic Scanner & Crawler Pods<br/>(1 active scan per Target)"]
        ConfigAPI["Config API<br/>api.(us|eu|au).probely.com:443<br/>(Dynamic / Non-Static IPs)"]
        Hub["Regional Farcaster Hub<br/>hub.farcaster.&lt;region&gt;.probely.com:443<br/>(Static IP)"]
        OOB["Out-of-Band (OOB) Callback Server<br/>(Log4Shell / Blind RCE Checks)"]
    end

    subgraph Perimeter["Customer Egress Firewall / CASB"]
        FW["Firewall & Protocol Inspection<br/>Allow non-standard WireGuard on UDP/443<br/>Bypass TLS inspection for api.*.probely.com"]
    end

    subgraph CustNet["Customer Private Network"]
        subgraph Agent["SAW Farcaster Scanning Agent"]
            Bootstrap["1. Config Bootstrap<br/>(AGENT_TOKEN + Optional HTTP_PROXY)"]
            DNS["2. Local DNS Resolver<br/>(Inherits Host / Docker / kube-dns)"]
            WG["3. WireGuard Gateway<br/>(No Inbound Ports Opened)"]
        end
        InternalDNS["Internal / Split-Horizon DNS"]
        App["Internal Target App / API<br/>(Optional Private PKI via Custom CA)"]
    end

    UI --> Scanner
    Scanner --> Hub
    Bootstrap -->|"HTTPS TCP/443 (Config Download)"| FW
    FW --> ConfigAPI
    WG <-->|"UDP/443 Preferred (Optimal)<br/>TCP/443 Fallback (TCP Meltdown Risk)"| FW
    FW <--> Hub
    WG -->|"Resolve Target Hostname"| DNS
    DNS --> InternalDNS
    WG -->|"HTTP/HTTPS Scan Traffic<br/>(Host IP / K8s Egress IP + probely.com/sos)"| App
    App -.->|"Optional OOB Callback<br/>(Must allow Hostname + IP)"| OOB
```

---

## 3. Validation of Registering All Targets as "Internal"

In SAW, there is **no separate "internal" target type** — target types are strictly **Web** or **API**. Registering a target for internal scanning simply means creating the target (bypassing the UI's direct cloud reachability warning via **"Add anyway"**) and assigning a Farcaster Scanning Agent under `Target Settings -> Scanner`.

Evaluating the strategy of routing **both internal and public/external** apps through Farcaster yields the following technical assessment:

### Technical Pros
* **Unified Target Onboarding Workflow:** Teams follow one standardized network onboarding pattern (bypass cloud reachability check -> bulk-assign Farcaster agent) and avoid maintaining dual WAF allowlists across multiple regional Snyk Cloud AWS egress IPs (`18.235.241.170` US, `52.65.214.19` / `13.237.213.25` AU/APJ, `52.19.40.38` EU/Other).
* **Consistent Source IP / Private PKI Control:** All scan traffic originates from customer-controlled internal IPs (host IP or K8s egress proxy IP) and benefits uniformly from Custom CA certificate uploads when internal certificates are reused across dev/staging mirrors of public apps.
* **No Inbound Firewall Exceptions:** Neither private nor pre-prod targets need public exposure or inbound firewall rules from Snyk SaaS.

### Technical Cons & Routing / DNS Caveats
* **Does NOT Bypass Domain Ownership Verification:** SAW enforces mandatory domain ownership verification (`.txt` file, DNS `TXT`, DNS `CNAME`, meta tag, or Cloudflare/AWS integration) for full scans across targets (and all configured **Extra Hosts**). Without verification, targets are restricted to superficial **Lightning** scans (TLS, headers, cookies only). Unlike Evo COS Customer Gateway (which explicitly exempts private hosts), AlphaPatch confirms SAW has no self-service bypass — waiving verification requires signing the *Probely Authorized to Scan (v2.1)* form and requesting Snyk Support (`#ask-dast`) to disable it at the account level.
* **OpenAPI Target Setup Friction (Critical Caveat):** Per Snyk FBK (`Farcaster Scanning Agent Issues`), **OpenAPI targets behind Farcaster require Snyk Support intervention** so the SAW frontend can communicate through the Farcaster tunnel to complete dynamic authentication setup. Routing external OpenAPI targets through Farcaster needlessly subjects them to this manual support dependency.
* **No Remote Spec Fetching on Non-Public URLs:** Non-public URLs cannot be used to fetch OpenAPI schemas or Postman Collections for agent-based scans; schemas must be uploaded directly (or pushed via API/CLI).
* **Hairpin NAT / Traffic Tromboning on External Targets:** Scanning internet-facing apps through an internal Farcaster agent forces scan payloads from Snyk Cloud -> down the WireGuard tunnel -> into the customer VPC -> out through the customer's corporate NAT/egress firewall/proxy -> back across the public internet to the external app (and back again). This doubles network hops, inflates cloud egress/NAT gateway charges, and magnifies scan latency.
* **Split-Horizon DNS & Perimeter Blind Spots:** If an external app uses split-horizon DNS (resolving `app.company.com` to an internal load balancer VIP inside the VPC rather than the public CDN/WAF endpoint), Farcaster's local DNS resolver will route scans directly to the internal VIP. While faster, this **completely bypasses** testing external-facing headers, TLS termination, CDN routing, and edge WAF behavior — masking real internet-facing attack surface differences. Conversely, if multiple upstream DNS servers in `/etc/resolv.conf` or `kube-dns` disagree on split-horizon resolution, Farcaster scans fail or degrade intermittently.
* **TCP Meltdown & Egress Rate-Limiting Amplification:** If any firewall/proxy forces Farcaster onto `Connected over TCP` (TCP/443 fallback), pushing high-volume external + internal scans through a TCP-in-TCP tunnel triggers TCP Meltdown (timeouts and scan failures across *all* targets sharing that agent). Furthermore, concentrating all external scans behind one corporate NAT IP increases the likelihood of tripping upstream WAF/CDN IP-based rate limits (even though SAW supports automatic throttling and `Request Delay` up to `5000ms`, a shared corporate egress IP could trigger rate limits impacting other corporate users).

```mermaid
flowchart LR
    subgraph SAW["Snyk API & Web Cloud"]
        S1["Direct Cloud Scanner<br/>(Static AWS Regional IPs)"]
        S2["Tunnel Scanner<br/>(via Farcaster Hub)"]
    end

    subgraph Recommended["Recommended: Direct Path for Public Apps"]
        WAF1["Public CDN / WAF<br/>(Allowlist SAW IP or Custom Header)"]
        PubApp1["Public Web / API<br/>(Full Perimeter Tested)"]
    end

    subgraph AntiPattern["Proposed All-Internal Anti-Pattern for Public Apps"]
        Agent["Internal Farcaster Agent<br/>(Local DNS Resolver)"]
        SplitDNS{"Split-Horizon DNS?"}
        IntVIP["Internal Load Balancer VIP<br/>(Bypasses Edge TLS / CDN / WAF)"]
        CorpNAT["Corporate Egress Proxy / NAT<br/>(Hairpin NAT + Double Latency<br/>+ Shared Egress IP Rate Limits)"]
        PubApp2["Public Web / API"]
    end

    S1 -->|"Direct HTTPS<br/>(No Tunnel Overhead)"| WAF1 --> PubApp1

    S2 -->|"WireGuard Tunnel<br/>(UDP/443 or TCP Meltdown Risk)"| Agent
    Agent --> SplitDNS
    SplitDNS -->|"Resolves Private IP"| IntVIP
    SplitDNS -->|"Resolves Public IP"| CorpNAT -->|"Hairpins Back to Internet"| PubApp2
```

---

## 4. Architecture Comparison (Case 1: Team Containers vs. Case 2: Central Cloud VM)

### Side-by-Side Comparison Matrix

| Dimension | Case 1: Decentralized (Containerized per Team) | Case 2: Centralized (Cloud VM in AWS / Azure / GCP) |
| --- | --- | --- |
| **Supported Deployment** | Supported via official **Docker**, **Docker-Compose**, or **Kubernetes** manifests (`Probely/farcaster-onprem-agent`). | Supported via **Linux** (Docker or native binary on VM) or **Windows** host; `host-check.sh` validates Linux Docker readiness. |
| **Scalability & Concurrency** | **High horizontal isolation.** Each team gets its own WireGuard tunnel and local DNS resolver, preventing cross-team scan contention. *Exact per-container concurrency cap and max agent count per account: Not specified in AlphaPatch.* | **Contention bottleneck & SPOF.** All teams funnel traffic through one WireGuard tunnel, one NIC, and one local DNS resolver. If forced onto TCP/443 fallback, TCP Meltdown degrades *all* teams simultaneously. *Exact single-VM concurrency cap and HA multi-instance support per token: Not specified in AlphaPatch.* |
| **Network Reachability** | **Superior pre-QA reachability.** Directly reaches team-local K8s preview namespaces, isolated dev VPCs, and CI Docker bridge networks without central firewall tickets. *Scanning developer `localhost` from a container (e.g., host-network / `host.docker.internal`): Not specified in AlphaPatch.* | **Strong for shared cloud VPCs; poor for local/ephemeral dev.** Requires VPC peering / Transit Gateway / Direct Connect + Security Group rules into every team's dev subnet. Cannot reach developer laptops (`localhost`) or isolated CI runner bridges. |
| **Security Isolation & Blast Radius** | **Minimal blast radius.** Each agent token can be scoped to specific SAW Teams/Organizations, and K8s NetworkPolicies / Docker networks confine scan reach strictly to that team's apps. | **Large blast radius ("god-mode" pivot).** A single VM with network routes to every dev/QA/internal app becomes a high-value lateral-movement target. Compromising the VM or misconfiguring a SAW target URL exposes cross-team networks. |
| **Maintenance Overhead** | **High operational sprawl.** Dozens of independent tokens (shown once at creation; *automated rotation not specified in AlphaPatch*), image updates, container restarts, and per-team firewall/CASB debugging (`FARCASTER_SKIP_CERT_VERIFY`, UDP/443 rules). High risk of configuration drift and orphaned `Disconnected` agents. | **Low operational overhead.** Single OS/container patch cycle, single firewall exception (static Farcaster Hub IP on UDP/443 + `api.*.probely.com` TCP/443), centralized log monitoring (`docker logs`), and one team owning uptime. |
| **Cost & Resource Efficiency** | **Low cloud infra cost if piggybacked on existing K8s/CI, but high licensing risk.** Minimal per-pod overhead (*exact CPU/RAM minimums not specified in AlphaPatch*), **but** spinning up ad-hoc per-branch/per-dev targets triggers SAW's **per-provisioned-target-per-day** billing model unless targets are tightly pooled and reused. | **Predictable, minimal infrastructure cost.** One right-sized cloud VM (*exact CPU/RAM sizing not specified in AlphaPatch*), though cross-VPC/Transit Gateway data transfer and NAT egress fees increase if scanning external or multi-region targets. |
| **Best Fit** | Autonomous product squads running Kubernetes preview namespaces, isolated team VPCs, or ephemeral CI/CD pipelines with strict network segmentation. | Small-to-midsize orgs (or centralized DevSecOps/Platform teams) scanning persistent, routable dev/QA environments within a unified VPC/hub network. |

### Architectural Topology Comparison Diagram

```mermaid
flowchart TB
    subgraph Cloud["Snyk API & Web SaaS Cloud"]
        Hub1["Regional Farcaster Hub<br/>(Static IP: UDP/443)"]
    end

    subgraph Case1["Case 1: Decentralized (Containerized per Team)"]
        direction TB
        subgraph TeamA["Team A — K8s Dev Cluster / Namespace"]
            AgA["Farcaster Pod A<br/>(Org/Team A Scoped Token)"]
            AppA1["Preview App A"]
            AppA2["API Service A"]
            AgA --> AppA1
            AgA --> AppA2
        end
        subgraph TeamB["Team B — Isolated Dev VPC / CI"]
            AgB["Farcaster Container B<br/>(Org/Team B Scoped Token)"]
            AppB1["Feature Branch App B"]
            AgB --> AppB1
        end
        subgraph TeamC["Team C — Local Dev / Docker Compose"]
            AgC["Farcaster Container C<br/>(High Drift / Token Sprawl Risk)"]
            AppC1["Local Dev Container C"]
            AgC --> AppC1
        end
    end

    subgraph Case2["Case 2: Centralized Cloud VM (AWS / Azure / GCP)"]
        direction TB
        CentralVM["Shared Cloud VM<br/>Single Farcaster Agent<br/>(SPOF + Shared Tunnel Bottleneck)"]
        TGW["Transit Gateway / VPC Peering<br/>(Broad Network Pivot Surface)"]
        VPC1["Team A Dev VPC"]
        VPC2["Team B Dev VPC"]
        VPC3["Shared QA VPC"]
        NoLocal["Developer Workstations<br/>(Unreachable)"]

        CentralVM --> TGW
        TGW --> VPC1
        TGW --> VPC2
        TGW --> VPC3
        TGW -. "Blocked / No Route" .-> NoLocal
    end

    Hub1 <-->|"Isolated Tunnel A"| AgA
    Hub1 <-->|"Isolated Tunnel B"| AgB
    Hub1 <-->|"Isolated Tunnel C"| AgC
    Hub1 <-->|"Single Shared Tunnel<br/>(Multi-Team Contention)"| CentralVM
```

### Critical Architectural Bottlenecks to Watch in Both Cases
1. **1-Scan-Per-Target Concurrency Limit:** Regardless of Case 1 or Case 2, SAW permits **only 1 active scan per target at a time**. If multiple developers on the same team trigger pre-QA CI scans concurrently against a shared `dev.app.internal` target, scans collide unless teams either (a) queue pipeline jobs per target, or (b) allocate discrete targets (incurring per-provisioned-target-per-day license consumption).
2. **Ephemeral Target Licensing Trap:** Creating and deleting a new SAW target on every PR consumes **a full day's credit per unique provisioned target**, and **deleting a target permanently destroys its finding history**. Shift-left designs must reuse stable target IDs (e.g., per-service dev target or dedicated ephemeral-slot target) rather than minting disposable SAW targets per commit.
3. **DNS Inconsistency Across Deployment Types:** In Docker, DNS defaults to a single virtual bridge IP forwarding to host resolvers; in Kubernetes, `kube-dns` / CoreDNS ConfigMaps govern internal cluster service discovery. In Case 2, a central VM's `/etc/resolv.conf` rarely resolves cluster-internal Kubernetes DNS names (`*.svc.cluster.local`) unless private DNS forwarding is explicitly engineered.

### 4.1 Runtime Packaging: Farcaster Native on VM vs. Container Image

Independent of *topology* (centralized vs. decentralized), teams must choose the **runtime packaging**: installing the Farcaster binary natively on a Linux/Windows VM vs. running the official container image (Docker, Docker-Compose, or Kubernetes — note that a central cloud VM can also run the container image via Docker).

| Dimension | Farcaster Native Binary on VM (Linux / Windows) | Farcaster as Container Image (Docker / Compose / Kubernetes) |
| --- | --- | --- |
| **Pros** | No container runtime (Docker/containerd) required on restricted or legacy VMs; direct access to host `/etc/resolv.conf` (Linux) or Windows DNS without Docker bridge translation; straightforward static host IP for WAF/firewall allowlisting. | First-class UI onboarding (SAW's `Add Agent` wizard generates ready-to-run Docker, Docker-Compose, and Kubernetes commands); runs with **least required container privileges**; immutable, repeatable packaging; clean secret injection (K8s Secrets / Vault) and automated restart policies; Linux Docker readiness validated via `host-check.sh`. |
| **Cons** | Higher host-level blast radius if misconfigured; manual OS service management (`systemd` / Windows Service) and OS patching coupled with agent lifecycle; binary replacement requires host SSH/RDP or config-management automation (Ansible/Chef). | Requires Docker daemon or Kubernetes cluster; Docker DNS routes through a single virtual bridge IP (and K8s uses `kube-dns`/CoreDNS + cluster egress proxy IP, requiring K8s admin coordination for WAF allowlisting). |
| **Day-2 Maintenance & Troubleshooting** | Logs managed via OS service logs / journald; host OS security patching, firewall rules, and binary lifecycle must be coordinated together. | Standardized log streaming (`docker logs -f probely-agent` or `kubectl logs`); agent runtime is decoupled from host OS libraries; declarative GitOps/IaC drift prevention. |
| **Version Upgrade Process** | **Imperative binary swap:** Download the new release binary (e.g., `farcasterd-linux-amd64-<ver>`), stop the running service/daemon, replace the binary on disk, and restart the service. Rollback requires retaining the prior binary. | **Immutable image update:** Pull the new container image tag (`docker pull` / `docker compose pull && up -d` / Helm or K8s manifest tag bump) and recreate the container/pod while preserving the existing `AGENT_TOKEN` secret. Instant rollback via previous image tag. |
| **Auto-Update & Release Cadence** | **Auto-update behavior: Not specified in AlphaPatch.** **Release frequency: Not specified in AlphaPatch** (check `https://github.com/Probely/farcaster-onprem-agent/releases` for historical release dates and cadence). | **Auto-update behavior: Not specified in AlphaPatch** (standard practice is pinned image tags upgraded via CI/CD or controlled `:latest` pulls during maintenance windows). **Release frequency: Not specified in AlphaPatch** (check GitHub Releases). |

```mermaid
flowchart LR
    subgraph VM["VM Native Binary Upgrade Lifecycle"]
        V1["Check GitHub Releases<br/>(Probely/farcaster-onprem-agent)"] --> V2["Download New farcasterd Binary<br/>to VM (SSH / Ansible)"]
        V2 --> V3["Stop OS Service<br/>(Brief Tunnel Outage)"]
        V3 --> V4["Replace Executable &<br/>Restart Service"]
        V4 --> V5["Verify UI Status:<br/>Connected over UDP"]
    end

    subgraph CTR["Container Image Upgrade Lifecycle (Docker / K8s)"]
        C1["Bump Image Tag in<br/>Compose / Helm / GitOps"] --> C2["Pull New Container Image<br/>(Existing AGENT_TOKEN Secret Kept)"]
        C2 --> C3["Recreate Container / Pod<br/>(Brief Tunnel Reconnect)"]
        C3 --> C4["Verify via docker logs /<br/>kubectl logs & SAW UI"]
    end
```

> **Practical Takeaway:** Even when choosing **Case 2 (Centralized Cloud VM)**, prefer running Farcaster **as a Docker container on the Linux VM** rather than as a bare native binary — you retain the static VM host IP and simple networking while gaining immutable upgrades, least-privilege isolation, and `host-check.sh` / `docker logs` operational parity.

---

## 5. Alternative Shift-Left DAST Patterns (Grounded in AlphaPatch)

Rather than forcing developers to maintain long-lived local Farcaster containers or overloading a single central VM, AlphaPatch documents four proven shift-left patterns for pre-QA execution:

1. **Ephemeral CI/CD Sidecar (`farcasterd`) in Blocking Mode:**
   * Officially documented in Snyk's GitHub Actions, GitLab CI, and Bitbucket Pipelines integration guides (`Probely/cicd-pipeline-scan-examples`).
   * The pipeline spins up the application under test in a temporary runner environment (e.g., Docker), launches the Farcaster daemon (`scanning-agent/farcasterd-linux-amd64-0.4.3`) using a stored `AGENT_TOKEN`, triggers the scan via the `probely` CLI (`follow-scan`), checks `HIGH` findings to pass/fail the build, and destroys the environment.
   * **Feasibility Guardrail (FBK `7. Probely CI/CD Guidance`):** Because the pipeline must keep the ephemeral app alive until the scan completes, blocking mode is viable only when scans are scoped to finish in minutes; longer full scans should run on a **nightly CI schedule**.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / PR
    participant CI as CI/CD Runner (GH Actions / GitLab / Bitbucket)
    participant App as Ephemeral App Container
    participant FC as Sidecar farcasterd Binary
    participant SAW as Snyk API & Web SaaS Cloud

    Dev->>CI: Open PR / Push to Feature Branch
    CI->>App: Build & Start Ephemeral App (Docker)
    CI->>FC: Launch farcasterd with AGENT_TOKEN
    FC->>SAW: Fetch Config (TCP/443) & Open WireGuard Tunnel (UDP/443)
    SAW-->>FC: Agent Status = Connected over UDP
    CI->>SAW: probely CLI start-scan + follow-scan (Reduced Scope / Custom Profile)
    SAW->>FC: Tunnel DAST Requests
    FC->>App: Execute Probes on Ephemeral App
    App-->>FC: HTTP Responses
    FC-->>SAW: Return Responses & Findings
    SAW-->>CI: Scan Complete (JSON Severity Counts)
    alt High / Critical Findings > 0
        CI-->>Dev: Fail Build + Direct Link to SAW Findings (SAST/DAST Correlated)
    else Zero Blocking Findings
        CI-->>Dev: Pass Build
    end
    CI->>FC: Terminate farcasterd
    CI->>App: Destroy Ephemeral Environment
```

2. **Spec-Driven API Scanning & the CI/CD "Train" Pattern:**
   * For standalone APIs (REST via **OpenAPI/Swagger**, **Postman Collections**, or **GraphQL** via file/introspection), SAW tests endpoints directly from the schema without crawling.
   * **CI/CD "Train" Pattern (FBK `7. Probely CI/CD Guidance`):** Automatically convert existing **Selenium** functional tests into SAW Navigation Sequences and push updated **Postman Collections** (supporting folder-ordered multi-step auth flows) or **OpenAPI specs** during CI/CD. This continuously updates scan coverage as developers add routes, eliminating manual target maintenance.
   * **API Delta Optimization:** Because SAW **Incremental Scans do not apply to API targets** (no web "pages" to diff), pre-QA pipelines can upload a diff-scoped OpenAPI/Postman subset covering only changed endpoints to keep PR scans fast, while running the full schema + **BOLA** (2-user authorization testing) in QA/nightly runs.

3. **Tiered Scan Profiles, Incremental Scans & Dynamic Partial Scope:**
   * **Vary Depth by Environment (`CI/CD Integrations FAQ`):**
     * *Dev / Feature Deploy:* Run **Incremental Scans** (Web targets only — tests only new URLs, modified URLs, and URLs with existing findings after an initial Full baseline; enabled as a target setting, not a per-scan CLI flag) or **Partial Scans / Reduced Scope** (dynamically pass changed paths via the `/scan-now/` API call). Use custom scan profiles and gate only on **Critical** findings. Avoid relying on `Lightning` as a code-quality gate (it checks only TLS, headers, and cookies).
     * *QA / Pre-Production:* Run **Full** authenticated scans (with periodic weekly/monthly Full scans to catch backend logic changes that don't modify frontend URLs) and gate on **Critical + High** findings.
   * **Automated API Catalog Sync:** For large microservice fleets, sync internal service catalogs (e.g., Backstage) to SAW via API to auto-provision targets and upload schemas (verified in FBK `Integration Backstage API Catalog to Snyk API & Web`).

4. **Native SAST/DAST Correlation (Snyk Code + SAW):**
   * Map SAW DAST targets to their corresponding **Snyk Code** projects. Snyk Code provides sub-minute pre-merge feedback in the IDE/PR (where DAST cannot run without a deployed app), and SAW validates runtime exploitability pre-QA while linking each DAST finding back to the exact vulnerable file and line of code.

```mermaid
flowchart LR
    subgraph S1["Stage 1: Local IDE & PR (Pre-Deploy)"]
        SAST["Snyk Code (SAST) + SCA + IaC<br/>(Instant Pre-Merge Feedback)"]
    end

    subgraph S2["Stage 2: Pre-QA Dev / Preview (Shift-Left DAST)"]
        WebDev["Web Apps:<br/>Incremental or Partial Scan<br/>(Reduced Scope via /scan-now/)"]
        APIDev["APIs:<br/>Spec Upload (OpenAPI/Postman/GraphQL)<br/>Diff-Scoped Schema + CI 'Train'"]
        GateDev["Policy Gate:<br/>Block on Critical Only<br/>(or Nightly Ephemeral farcasterd)"]
    end

    subgraph S3["Stage 3: QA / Staging (Deep Verification)"]
        FullScan["Full Authenticated DAST<br/>(Login Sequences, 2FA/NTLM/mTLS)<br/>+ API BOLA (2-User AuthZ)"]
        Corr["SAST/DAST Correlation<br/>(Pinpoints Exact Line of Code)"]
        GateQA["Policy Gate:<br/>Block on Critical & High"]
    end

    subgraph S4["Stage 4: Production (Continuous Monitoring)"]
        ProdExt["Public Apps:<br/>Direct SAW Cloud Scan<br/>(Safe/Tuned Profile + Test Account)"]
        ProdInt["Internal-Only Apps:<br/>Dedicated Hardened Farcaster Agent"]
    end

    S1 --> S2 --> S3 --> S4
```

---

## 6. What Changes with Evo COS (DAST + Customer Gateway)

With the General Availability of **Evo Continuous Offensive Security (COS)** (Aug 2026) and its **Customer Gateway** (Nov 2026, requiring Snyk CLI `v1.1309.0+`), Snyk introduces an adversarial AI pentesting layer alongside SAW DAST. Per AlphaPatch, **SAW vs. COS is not an "or" decision** — COS already invokes SAW as a deterministic tool for well-understood bug classes (e.g., XSS, SQLi), while DAST findings seed the COS AI pentest attack plan into a consolidated findings list.

### Key Architectural & Operational Differences

| Dimension | SAW (DAST) + Farcaster Scanning Agent | Evo COS + Customer Gateway |
| --- | --- | --- |
| **Testing Paradigm** | **Deterministic, exhaustive scanning** of known web/API vulnerability classes (crawler + schema-driven API probes). | **Adversarial AI pentesting** using specialized autonomous agents (private Anthropic models via AWS Bedrock / Google Vertex in **gVisor-backed sandboxed VMs** with default-deny egress & scope proxy) + an independent validator judge agent. |
| **Vulnerability Depth & Evidence** | High-accuracy DAST (0.08% FP rate); links to source via SAST/DAST correlation. | Finds **business-logic abuse, broken authorization, cross-tenant access, and chained multi-step exploits**. Every confirmed finding ships a **runnable Proof of Concept (PoC)** and LLM reasoning trace. |
| **Source Context & AI Surface** | Blackbox runtime scanning (optional Snyk Code correlation). | **Greybox mode** when a source repo is linked (agents read code context to reach logic flaws invisible from outside and pinpoint file & line). **Auto-detects LLM-backed endpoints** and runs AI prompt-injection / tool-abuse red teaming in the same assessment. |
| **Tunnel Transport & Proxy Resilience** | WireGuard over **UDP/443** (preferred) with raw **TCP/443** fallback (susceptible to TCP Meltdown and blocked by strict HTTPS/QUIC protocol filters). | Tunnels over **UDP 4500** or **WebSockets on TCP 443** — significantly more resilient through corporate proxies and protocol-inspecting firewalls. Deployable via **Snyk CLI, Docker, Docker-Compose, or Kubernetes**. |
| **Domain Ownership Verification** | Mandatory for all targets (no self-service bypass; requires *Probely Authorized to Scan v2.1* form + Support intervention to waive). | **Targets on private hosts reached through a Customer Gateway do NOT require domain verification.** Public hostnames **still require verification** even when routed through a gateway (reinforcing split public/private routing). |
| **Pre-Flight Checks & Credit Protection** | No automated pre-flight credit-protection gate documented in AlphaPatch. | Automated **pre-flight connectivity check** before every gateway-routed scan. If disconnected, manual/CI scans are blocked (**0 credits used**); if connection drops mid-scan, the scan stops and consumes no further credits. Gateway itself uses 0 credits. |
| **Standalone API & Scheduling Support** | **Full support:** Dedicated OpenAPI, Postman, and GraphQL API targets, BOLA testing, incremental web scans, scheduled scans, and full public API. | **Current gaps (as of Q4 2026):** No public API, no **standalone API schema scanning** (tests APIs an app calls when hostnames are in scope; standalone API assessment targeted for Q1 2027), no **scheduled assessments** (targeted for Q2 2027), and CI/CD CLI gating is **Critical-only** (`fail-on-critical`). |
| **Cost Model & Shift-Left Cadence** | **Per provisioned target per day** — ideal for high-frequency CI/CD runs and daily/continuous scanning. | **Per assessment (~4,000 credits/scan, ~3 hrs avg for repo-linked scans)** — ideal for major releases, pre-production gates, and weekly/periodic assessments of crown-jewel apps. |

### Network & Governance Upgrade: Farcaster vs. Evo COS Customer Gateway

```mermaid
flowchart TB
    subgraph Legacy["SAW Farcaster Scanning Agent"]
        F_Net["Tunnel: WireGuard UDP/443<br/>Fallback: Raw TCP/443 (TCP Meltdown Risk)"]
        F_Verify["Domain Verification: Mandatory<br/>(Waiver requires Signed Form + Support)"]
        F_OpenAPI["OpenAPI Auth Setup: Requires Support Intervention"]
        F_Check["Status: Connected over UDP / TCP / Disconnected"]
    end

    subgraph Modern["Evo COS Customer Gateway (GA Nov 2026)"]
        C_Net["Tunnel: UDP 4500 OR WebSockets on TCP/443<br/>(Proxy & Protocol-Filter Friendly)"]
        C_Verify["Domain Verification:<br/>Private Hosts = Exempt<br/>Public Hostnames = Still Required"]
        C_Preflight["Automated Pre-Flight Check:<br/>Blocks Scan if Disconnected (0 Credits Used)<br/>Stops on Mid-Scan Drop (Credit Protected)"]
        C_Depth["Full Depth: Greybox Repo Context +<br/>Multi-Role Auth + AI/LLM Red Teaming"]
    end

    Legacy -. "Coexists with & Feeds<br/>Deterministic Findings Into" .-> Modern
```

### Strategic Shift-Left Cadence: "The Right Scan, at the Right Time, at the Right Cost"

Because Evo COS assessments take ~3 hours (repo-linked) and consume per-assessment credits (and currently lack standalone API schema scanning and scheduled runs), **Evo COS does not replace SAW DAST in early CI/CD**. Instead, it completes a three-tier runtime assurance model:

```mermaid
flowchart LR
    subgraph L1["Layer 1: Real-Time (IDE & PR)"]
        SAST["Snyk Code (SAST) + SCA + Secrets<br/>Milliseconds–Minutes | Every Commit"]
    end

    subgraph L2["Layer 2: Continuous CI/CD (Pre-QA Dev & QA)"]
        DAST["SAW (DAST) + Farcaster Agent<br/>Exhaustive Web & Standalone API Scanning<br/>Incremental / Partial / Spec-Driven<br/>Per-Target-Per-Day Credits"]
    end

    subgraph L3["Layer 3: Adversarial Pre-Prod & Major Releases"]
        COS["Evo COS + Customer Gateway<br/>Greybox AI Pentesting + Exploit Chaining<br/>Runnable PoCs + LLM Red Teaming<br/>~3 Hrs | 4,000 Credits / Assessment"]
    end

    L1 -->|"Fast Pre-Merge Gate"| L2
    L2 -->|"Deterministic Findings Seed<br/>AI Attack Plan"| L3
    L3 -.->|"Verify Fix Holds<br/>(COS Retest)"| L1
```

> **Field Gotcha to Plan For (AlphaPatch):** In Evo COS, authenticated scans require **every host** the application touches (identity provider, platform API, CDN) to be added to the allowed scope — a missing login or API host causes the scan to run unauthenticated while still consuming credits. Additionally, a completed COS scan does not guarantee exhaustive endpoint coverage, making SAW DAST essential for complete API schema and URL coverage.

---

## 7. Recommended Reference Architecture

### Decision Framework by Organization Size & Maturity

| Org Profile | Recommended Topology | Target Routing Strategy | Pre-QA Execution Pattern |
| --- | --- | --- | --- |
| **Small / Early Maturity** (< 5 teams, single cloud VPC, < 25 targets) | **Managed Central Linux VM (or single K8s Deployment)** running containerized Farcaster in the shared dev/QA VPC. | **Split Routing:** Public apps -> Direct SAW Cloud; Private dev/QA apps -> Central Farcaster Agent. | Non-blocking CI/CD triggers (`probely` CLI) on deploy-to-dev; initial Full baseline + Web Incremental scans; nightly Full scans. |
| **Mid-Market / Scaling** (5–20 teams, multiple VPCs or K8s clusters, 25–150 targets) | **Zone-Scoped Hub-and-Spoke Farcaster Agents** (1 agent per network boundary / AWS account / K8s cluster, restricted via SAW Team/Org scoping). | **Split Routing:** Public apps -> Direct SAW Cloud (WAF allowlist + Custom Header); Internal apps -> Nearest Zone Farcaster Agent. | CI/CD "Train" pattern (Selenium nav sequences + Postman/OpenAPI uploads); dynamic Partial Scans for fast dev feedback; BOLA + Full in QA. |
| **Enterprise / High Maturity** (20+ teams, ephemeral K8s previews, strict zero-trust segmentation, 150+ targets) | **Hybrid Hub-and-Spoke + On-Demand CI/CD `farcasterd` Sidecars.** Platform team manages zone-level agents as IaC (Helm/Terraform) for persistent VPCs; CI templates run ephemeral `farcasterd` for isolated build-time tests. | **Strict Split Routing:** Public apps -> Direct SAW Cloud; Persistent internal apps -> Zone-Scoped Farcaster; Ephemeral builds -> CI Sidecar reusing fixed target slots. | Automated catalog sync (e.g., Backstage -> SAW API), `follow-scan` blocking gates (Critical in dev, Critical+High in QA), Custom CA upload, and full SAST/DAST correlation. |

### Target-State Hybrid Reference Architecture

```mermaid
flowchart TB
    subgraph SAW["Snyk API & Web SaaS Platform"]
        OrgAdmin["Snyk Group & Org RBAC<br/>(Agent-to-Org Scoping + Custom CA PEM)"]
        CloudScan["SAW Direct Cloud Scanners<br/>(Regional Static AWS IPs)"]
        Hub["Regional Farcaster Hub<br/>(Static IP: UDP/443 Preferred)"]
        SnykCode["Snyk Code (SAST)<br/>SAST/DAST Correlation Engine"]
    end

    subgraph PublicZone["External / Internet-Facing Perimeter"]
        WAF["External CDN / WAF<br/>(Allowlist SAW Regional IP + X-Scan-Origin)"]
        PubApps["Public Staging & Prod Web/APIs<br/>(Domain Verified)"]
    end

    subgraph ZoneA["Network Zone A: Shared Dev / Preview K8s Cluster"]
        AgentA["Zone Farcaster Agent A (K8s Pod)<br/>Scoped to BU-A Orgs<br/>(IaC Managed, UDP/443 Egress)"]
        DevAppsA["BU-A Dev & Preview Apps<br/>(Private PKI + CoreDNS)"]
    end

    subgraph ZoneB["Network Zone B: Isolated VPC / QA Staging"]
        AgentB["Zone Farcaster Agent B (Hardened Linux VM / K8s)<br/>Scoped to BU-B / QA Orgs<br/>(Static Egress IP Allowlisted)"]
        QAApps["QA / Pre-Prod Web & Internal APIs<br/>(Full Auth + BOLA Testing)"]
    end

    subgraph CIPipeline["CI/CD Ephemeral Pre-QA Runner"]
        Sidecar["On-Demand farcasterd Sidecar<br/>(Reuses Fixed Ephemeral Target Slot)"]
        EphApp["Temporary PR App Container<br/>(Destroyed Post-Scan)"]
        CLI["probely CLI (follow-scan)<br/>+ Postman / OpenAPI Upload"]
    end

    OrgAdmin --- CloudScan
    OrgAdmin --- Hub
    SnykCode <-->|"Correlate Runtime Findings<br/>to Source Code Lines"| CloudScan

    CloudScan -->|"Direct HTTPS<br/>(No Hairpinning)"| WAF --> PubApps

    Hub <-->|"WireGuard UDP/443"| AgentA
    AgentA -->|"Cluster-Local DNS"| DevAppsA

    Hub <-->|"WireGuard UDP/443"| AgentB
    AgentB -->|"VPC-Local DNS"| QAApps

    Hub <-->|"Ephemeral WireGuard Tunnel"| Sidecar
    Sidecar --> EphApp
    CLI -->|"Trigger + Poll + Gate"| SAW
```

### Mandatory Implementation Guardrails
1. **Enforce Split Public/Private Routing:** Scan internet-facing apps directly from SAW Cloud using regional IP allowlisting + custom WAF headers (`X-Scan-Origin`). Reserve Farcaster strictly for non-internet-reachable targets (or environments where security policy explicitly forbids external ingress to dev/QA).
2. **Standardize UDP/443 Egress & Bypass TLS Inspection:** Open outbound UDP/443 (and bidirectional UDP if using AWS stateful/NACL specifics) to the static regional Farcaster Hub IP with protocol-level inspection set to allow WireGuard/non-standard traffic, and exempt `api.(us|eu|au).probely.com` from CASB/SSL decryption. Monitor the Scanning Agent Details page to ensure agents stay `Connected over UDP` rather than silently degrading to `Connected over TCP`.
3. **Prevent Target-Credit Explosion in Shift-Left:** Reuse persistent per-service/per-environment SAW Target IDs (rather than creating/deleting targets per PR) so historical findings persist and **per-provisioned-target-per-day** credits stay predictable.
4. **Resolve Domain Verification & OpenAPI Prerequisites Up Front:** Verify root domains once via DNS `TXT`/`CNAME` (or obtain executive sign-off on the *Probely Authorized to Scan v2.1* form via `#ask-dast` for large internal namespaces), upload internal Root CAs in PEM format, and engage Snyk Support early for any **OpenAPI targets** requiring dynamic authentication through Farcaster.
5. **Manage Agents as Infrastructure-as-Code (IaC):** Even in a decentralized/zone-scoped model, provision Farcaster deployments via centralized Helm charts or Terraform modules with secrets vaulted (never embedded in repos) and pinned image tags to eliminate configuration drift across teams.

---

## 8. AlphaPatch Coverage Gaps & Additional Sources Required for In-Depth Coverage

Because this evaluation is strictly grounded in **AlphaPatch**, the following technical specifications are **Not specified in AlphaPatch** and require consulting additional sources before finalizing production sizing and capacity plans:

| Gap / Unspecified Detail | Why AlphaPatch Alone Is Insufficient | Recommended Additional Source / Action |
| --- | --- | --- |
| **Exact CPU, RAM, disk, and OS/kernel minimums** for container vs. VM deployments, plus **Farcaster release cadence & auto-update behavior** | AlphaPatch docs explicitly link out to the public GitHub README (`Probely/farcaster-onprem-agent#system-resources` and `#network-requirements`) and do not index the repository's release history/changelog. | Inspect `https://github.com/Probely/farcaster-onprem-agent` (README, Dockerfile, Kubernetes manifests, `host-check.sh`, and `/releases`) via GitHub/WebFetch. |
| **Single-agent concurrent scan ceiling & WireGuard throughput limits** | AlphaPatch returned the *question* text of a Slack inquiry in `#ask-dast` (`What is the limit on the number of concurrent scans a single scanning agent can run?`), but the thread replies were not indexed. | Query `#ask-dast` directly in Slack or engage a SAW/DAST Solutions Architect / Engineering SME for verified concurrency benchmarks per agent. |
| **Agent HA / Active-Active clustering behavior** (running >1 replica with the same `AGENT TOKEN`) | Not documented in indexed `docs.snyk.io`, `help.probely.com`, or FBK articles. | Check `Probely/farcaster-onprem-agent` GitHub issues/source code and confirm with SAW Engineering whether duplicate tokens cause WireGuard session flapping. |
| **Account-level limits on number of Farcaster agents & token rotation API** | Not specified in AlphaPatch (`probely_list_scanning_agents` / SAW API docs are referenced externally at `developers.probely.com`). | Inspect `https://developers.probely.com` API reference (or query the live SAW MCP / Back Office) for agent quota caps and programmatic token lifecycle endpoints. |
| **Full YAML implementation of ephemeral `farcasterd` CI/CD pipelines & `localhost` networking** | AlphaPatch truncated the YAML code blocks in the GitHub Actions / GitLab / Bitbucket guides and references the external examples repo. | Inspect `https://github.com/Probely/cicd-pipeline-scan-examples` to review exact `farcasterd` launch flags, Docker networking (`--network host` / bridge), and teardown mechanics. |
| **Customer-specific licensing & account posture** | `atlas_customer_intel` timed out during this session, and commercial target-pack allowances vary by contract. | Confirm exact contracted target counts, credit rules, and domain-verification posture with the customer's Account Team / Salesforce record. |

---

## References (Retrieved from AlphaPatch)
* `docs.snyk.io`: *Install a scanning agent*, *Scan internal applications*, *What's New (Sep 2026)*, *Scanner IP address*, *Add a target*, *Configure extra hosts*, *Custom headers*, *Snyk-managed accounts*, *Actions on scans*, *Integrate Snyk API & Web with GitHub Actions / GitLab CI/CD / Bitbucket Pipelines*, *CI/CD integrations FAQ*, *SAST/DAST integration*.
* `help.probely.com`: *How to scan internal applications with a Scanning Agent* (`4615595`), *How to install a Scanning Agent* (`6503388`), *Why do we require you to verify the ownership of a domain?* (`3285602`), *What is the scanner's outgoing IP address?* (`1975548`), *How to customize a scan profile* (`8524283`), *What are Partial Scans* (`5721020`), *Can I use Snyk API & Web API to run Partial Scans?* (`5721033`), *How to use Seeds and Reject lists* (`9777912`), *CI/CD integrations FAQ* (`12702107`).
* `updates.snyk.io`: *Custom CA certificate support*, *Blocking mode for Snyk API & Web CLI (`follow-scan`)*, *Native GraphQL scanning*, *Closing the gap between code and runtime with SAST/DAST correlation*.
* Snyk FBK (Confluence): *Farcaster Scanning Agent Issues* (`4340613217`), *7. Probely CI/CD Guidance* (`3051585537`), *Snyk API & Web FAQ* (`3349479494`), *Snyk API & Web Resources 2026* (`4245815336`), *8. BOLA - How It Works* (`3311764008`), *Integration Backstage API Catalog to Snyk API & Web* (`4808999166`).
* Highspot Enablement & Internal Records: *Snyk API & Web Sales & SE Training 2026 Part 1 - Selling*, *2026-11-01 - Hot Topics: Core and Evo*, *2026-11-16 - Hot Topics: Core and Evo*, *Snyk API & Web — Part 1 & Part 2*, *COS Customer Presentation (December 2026)*, *Evo COS Technical Enablement Deck*, *Snyk Continuous Offensive Security (COS) — Part 1 & Part 2*, Salesforce Case `500PU00001BxvOWYAZ`, internal Slack threads (`Dell Inc. 2026-12`, `WellSky Corporation 2026-10`, `Veikkaus Oy 2026-09`, `#evo` Customer Gateway launch `p1794228768983179`).
* Evo COS Documentation (`docs.snyk.io/agent-security/evo-by-snyk/continuous-offensive-security-cos`): *Customer Gateway*, *Verify domain ownership*, *What's New (Aug 2026)*, `updates.snyk.io/customer-gateway/`.
