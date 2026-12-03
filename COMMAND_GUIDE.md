# Aarkam AM CLI (`am`) — Complete Operator & Commands Guide (`v1.0.5`)

> **Applies to:** `am` / `am.exe` (`V-1.0.5`)  
> **Ecosystem Compatibility:** Rokka `v1.0.5` · Abodi `v1.0.5` · Kdouja `v1.0.7`  
> **Platforms:** Linux `x86_64`, Windows `x64`, Docker (`aarkam/aarkam.am:v1.0.5`)  
> **Default Sovereign Endpoints:** Coordinator `https://rokka-coordinator.aarkam:57774` · Gateway `https://rokka-gateway.aarkam:57772`

This guide is the authoritative operational handbook and command reference for **Aarkam AM CLI (`am`)** — the single-binary distributed control plane CLI and interactive REPL shell for operating **Aarkam Rokka**, **Aarkam Abodi**, and **Aarkam Kdouja** storage clusters in 100% air-gapped enterprise environments.

> **Unified Node Identifier (`<node-code>`)**  
> Across all `am` commands (`cluster`, `node`, `volume`, `abodi`, `maintenance`, `rebalance`, `repair`, `diagnose`, `cert`, `network`), every storage server is addressed consistently by its authoritative **`<node-code>`** (for example, `FA5U-81X7-RH0ME`). This is the 15-character node identity registered in Rokka Coordinator and bound to the node's mTLS identity certificate.

---

## Table of Contents

- [1. Quick Reference Matrix (All 26 Command Groups)](#1-quick-reference-matrix)
- [2. Real-World Operational Playbooks & Use Cases](#2-real-world-operational-playbooks--use-cases)
- [3. Architecture, Ports, Environment Variables & Interactive REPL](#3-architecture-ports-environment-variables--interactive-repl)
- [4. Global Options Reference](#4-global-options-reference)
- [5. Deterministic Exit Codes & Automation Scripting](#5-deterministic-exit-codes--automation-scripting)
- [6. `auth` — Operator Authentication & Session Management](#6-auth--operator-authentication--session-management)
- [7. `license` — Sovereign Licensing & Offline Activation](#7-license--sovereign-licensing--offline-activation)
- [8. `cluster` — Global Cluster State, Health, Doctor & Fingerprint](#8-cluster--global-cluster-state-health-doctor--fingerprint)
- [9. `mon` (`raft`) — Raft Consensus Quorum & Elections](#9-mon-raft--raft-consensus-quorum--elections)
- [10. `node` — Storage Fleet Lifecycle, Onboarding & Fencing](#10-node--storage-fleet-lifecycle-onboarding--fencing)
- [11. `volume` — Physical Disk Volumes & Mount Points](#11-volume--physical-disk-volumes--mount-points)
- [12. `object` — Distributed Object Inspection, Location & Verification](#12-object--distributed-object-inspection-location--verification)
- [13. `ec` — Ahmodi Cauchy Erasure Coding & Benchmarking](#13-ec--ahmodi-cauchy-erasure-coding--benchmarking)
- [14. `repair` (`heal`) — Self-Healing, Bitrot Scrubbing & Throttling](#14-repair-heal--self-healing-bitrot-scrubbing--throttling)
- [15. `transcode` — Live Replication-to-Erasure-Coding Policy Migration](#15-transcode--live-replication-to-erasure-coding-policy-migration)
- [16. `abodi` — Hardware Diagnostics, Node Scoring & S.M.A.R.T. Analytics](#16-abodi--hardware-diagnostics-node-scoring--smart-analytics)
- [17. `kdouja` — Metadata Engine Replication & Sync Reconciliation](#17-kdouja--metadata-engine-replication--sync-reconciliation)
- [18. `kv` — Direct Key-Value Operations on Kdouja LSM-Tree](#18-kv--direct-key-value-operations-on-kdouja-lsm-tree)
- [19. `s3` — S3-Compatible Buckets, Transfers, Profiles & Pre-Signed URLs](#19-s3--s3-compatible-buckets-transfers-profiles--pre-signed-urls)
- [20. `job` — Asynchronous Background Job Tracking & Control](#20-job--asynchronous-background-job-tracking--control)
- [21. `maintenance` — Safe Node Servicing & Maintenance Windows](#21-maintenance--safe-node-servicing--maintenance-windows)
- [22. `rebalance` — Cluster Capacity Balancing & Node Data Migration](#22-rebalance--cluster-capacity-balancing--node-data-migration)
- [23. `placement` — Failure Domain Validation & Outage Simulation](#23-placement--failure-domain-validation--outage-simulation)
- [24. `diagnose` — Live Root-Cause Incident Response & Diagnostics](#24-diagnose--live-root-cause-incident-response--diagnostics)
- [25. `tenant` — SAT Single-Tenant Namespace & Quota Inspection](#25-tenant--sat-single-tenant-namespace--quota-inspection)
- [26. `snapshot` — Point-in-Time Volume Snapshots & Clones](#26-snapshot--point-in-time-volume-snapshots--clones)
- [27. `backup` — Off-Cluster Encrypted Backups & Verification](#27-backup--off-cluster-encrypted-backups--verification)
- [28. `restore` — Asynchronous Volume Restoration Workflows](#28-restore--asynchronous-volume-restoration-workflows)
- [29. `cert` — Read-Only Node mTLS Certificate Inspection & Verification](#29-cert--read-only-node-mtls-certificate-inspection--verification)
- [30. `network` — Fabric Ping, Port/MTU Probes, TLS & Bandwidth Benchmarks](#30-network--fabric-ping-portmtu-probes-tls--bandwidth-benchmarks)
- [31. `upgrade` — Zero-Downtime Rolling Fleet Upgrades & Rollback](#31-upgrade--zero-downtime-rolling-fleet-upgrades--rollback)

---

## 1. Quick Reference Matrix

| Command | Aliases | Primary Operational Role | Key Subcommands |
| :--- | :---: | :--- | :--- |
| `am auth` | — | Operator sign-in, session status & logout | `login`, `logout`, `status`, `whoami` |
| `am license` | — | Offline `.arkbundle`/`.arklic` inspection & activation | `inspect`, `apply` |
| `am cluster` | — | Cluster overview, strict health gates, doctor & fingerprint | `status`, `health`, `nodes`, `register`, `remove`, `doctor`, `fingerprint` |
| `am mon` | `raft` | Raft consensus quorum monitoring & leadership transfer | `status`, `elect`, `peers` |
| `am node` | — | Storage node onboarding, quarantine, drain & revocation | `list`, `inspect`, `quarantine`, `drain`, `rejoin`, `add`, `remove`, `token create`, `list-pending`, `approve`, `revoke` |
| `am volume` | — | Mounted storage volumes & disk usage across nodes | `list`, `inspect` |
| `am object` | — | Distributed object layout, location & integrity checks | `inspect`, `locate`, `verify`, `delete` |
| `am ec` | — | Erasure-coded object transfer, inspection & SIMD benchmarks | `upload` (`put`), `download` (`get`), `inspect`, `bench` |
| `am repair` | `heal` | Automated chunk healing, bitrot scrubbing & rate limits | `status`, `scrub`, `throttle` |
| `am transcode` | — | Background 3x-to-Cauchy erasure coding migration | `status`, `start`, `pause`, `resume` |
| `am abodi` | — | Hardware telemetry plane, dynamic node scores & S.M.A.R.T. | `status`, `scores`, `smart` |
| `am kdouja` | — | Metadata database replication status & reconciliation | `sync-status`, `reconcile` |
| `am kv` | — | Direct Key-Value operations on Kdouja LSM-Tree | `put`, `get`, `del`, `scan`, `flush`, `compact` |
| `am s3` | — | S3 gateway profiles, buckets, object copy & presigned URLs | `config set/get`, `mb`, `rb`, `buckets` (`ls`), `objects`, `cp`, `stat` (`head`), `rm`, `presign` |
| `am job` | — | Monitor, pause, resume, cancel & tail background jobs | `list`, `inspect`, `pause`, `resume`, `cancel`, `logs` |
| `am maintenance` | — | Preflight-guarded node maintenance windows | `start`, `stop`, `status`, `list` |
| `am rebalance` | — | Plan and execute cluster-wide or per-node data balancing | `plan`, `start`, `status`, `pause`, `resume`, `cancel`, `node` |
| `am placement` | — | Failure-domain verification & node/rack outage simulation | `explain`, `locate`, `validate`, `violations`, `simulate` |
| `am diagnose` | — | Live root-cause incident diagnostics & report bundles | `cluster`, `node`, `object`, `volume`, `quorum`, `storage`, `network`, `latency`, `corruption`, `report` |
| `am tenant` | — | SAT single-tenant namespace & quota breakdown | `list`, `inspect`, `quota` |
| `am snapshot` | — | Immutable point-in-time snapshots, rollback & clones | `list`, `create`, `inspect`, `delete`, `restore`, `clone` |
| `am backup` | — | Encrypted off-cluster backups & deep SHA-256 verification | `create`, `list`, `inspect`, `verify`, `delete`, `restore` |
| `am restore` | — | Asynchronous restoration job lifecycle control | `start`, `status`, `pause`, `resume`, `cancel` |
| `am cert` | — | Read-only mTLS certificate inspection & trust verification | `list` (`ls`), `inspect`, `verify` |
| `am network` | — | Ping, port/MTU checks, TLS benchmark, latency mesh & throughput | `ping`, `test`, `tls`, `latency`, `bandwidth` |
| `am upgrade` | — | Zero-downtime rolling cluster upgrades & rollback | `preflight`, `plan`, `start`, `status`, `pause`, `resume`, `rollback` |

---

## 2. Real-World Operational Playbooks & Use Cases

These end-to-end playbooks demonstrate how multiple `am` commands combine to execute common Day-0, Day-1, and Day-2 production workflows safely.

### Use Case 1: Day-0 Air-Gapped Cluster Activation & First Operator Sign-In
**Scenario:** You just installed Rokka `v1.0.5` in an air-gapped datacenter and need to bind its hardware fingerprint in AarkamCP, apply the signed `.arkbundle` offline, and establish your first authenticated operator session.

```bash
# 1. Extract the cluster hardware fingerprint (works before authentication)
am cluster fingerprint -c https://rokka-coordinator.aarkam:57774

# 2. Download the signed .arkbundle from AarkamCP and verify it offline first
am license inspect --bundle ./cluster-prod.arkbundle

# 3. Apply and seal the bundle to the Rokka Coordinator
am license apply --bundle ./cluster-prod.arkbundle -c https://rokka-coordinator.aarkam:57774

# 4. Sign in as a provisioned operator (session automatically applies to all commands)
am auth login --username ops-admin

# 5. Verify active identity and cluster baseline
am auth status
am cluster status --detailed
am cluster doctor
```

---

### Use Case 2: Commissioning & Enrolling a New Abodi Storage Node
**Scenario:** You are adding a new NVMe storage server (`FA5U-81X7-RH0ME`) to expand cluster capacity and want strict zero-trust CSR approval before admitting it into the placement ring.

```bash
# 1. Mint a short-lived, single-use enrollment token bound to the node's Node Code
am node token create --node-code FA5U-81X7-RH0ME --tier SAT --role storage-node --ttl 15m

# 2. Save the issued token to a restricted file and deploy Abodi on the storage server
#    (using install-abodi.sh --node-code FA5U-81X7-RH0ME --token-file /secure/enroll.token)

# 3. Review pending CSR enrollments awaiting operator approval
am node list-pending

# 4. Approve the enrollment CSR to issue the node's X.509 mTLS identity
am node approve <ENROLLMENT_ID>

# 5. Verify node status, certificate trust, network latency, and SMART health
am node list --sort-by space
am cert verify FA5U-81X7-RH0ME
am network test FA5U-81X7-RH0ME
am abodi smart FA5U-81X7-RH0ME

# 6. Validate failure-domain placement across the expanded cluster
am placement validate --k 4 --m 2
```

---

### Use Case 3: Planned Hardware Maintenance (Safe Drain, Firmware Update & Rejoin)
**Scenario:** Storage server `K92B-44M1-PL8QX` needs a BIOS and NVMe firmware update with zero client downtime.

```bash
# 1. Simulate the outage first to verify stripe survivability under 4+2 erasure coding
am placement simulate --k 4 --m 2 --down-nodes K92B-44M1-PL8QX

# 2. Check cluster health gate (ensure minimum quorum/node headroom)
am cluster health --strict --min-nodes 6

# 3. Enter maintenance mode with throttled chunk draining (40 MB/s)
am maintenance start K92B-44M1-PL8QX --reason "Scheduled NVMe firmware update" --drain --rate 40

# 4. Monitor the background drain job until Completed
am job list --type drain
am job inspect <JOB_ID> --watch 5

# 5. Perform physical maintenance and reboot the server; verify Abodi comes back online
am network ping K92B-44M1-PL8QX
am abodi smart K92B-44M1-PL8QX

# 6. Exit maintenance mode and rejoin the node into active placement
am maintenance stop K92B-44M1-PL8QX
am cluster status
```

---

### Use Case 4: Emergency Incident Triage & Predictive Drive Failure Response
**Scenario:** Monitoring raises an alert for elevated write latency and a degrading NVMe drive on `FA5U-81X7-RH0ME`.

```bash
# 1. Run the consolidated live cluster diagnostics scorecard
am diagnose cluster

# 2. Drill into the specific node, its S.M.A.R.T. metrics, and transport latency
am diagnose node FA5U-81X7-RH0ME
am abodi scores --sort-by latency
am abodi smart FA5U-81X7-RH0ME --device nvme0n1

# 3. Immediately quarantine the failing node to stop new writes from landing on it
am node quarantine FA5U-81X7-RH0ME --reason "SMART media wear threshold exceeded on nvme0n1"

# 4. Evacuate existing chunks cleanly and throttle repair bandwidth if peak traffic is active
am node drain FA5U-81X7-RH0ME --rate 30
am repair status
am repair throttle 25

# 5. Export a full JSON incident bundle for post-mortem audit
am diagnose report --json --output ./incident-2026-12-03.json
```

---

### Use Case 5: Migrating 3x Replicas to Erasure Coding & Rebalancing Storage
**Scenario:** You want to reclaim ~58% raw storage overhead by transcoding older 3x replicated objects into `4+2` Cauchy Reed-Solomon stripes, then balance disk utilization across newly added nodes.

```bash
# 1. Benchmark host SIMD Cauchy Reed-Solomon throughput first
am ec bench --size-mb 100 --policy 4+2

# 2. Start non-blocking background policy migration (throttled to 40 MB/s)
am transcode start --target-policy 4+2 --max-rate 40 --reclaim-replicas
am transcode status --watch 5

# 3. Preview capacity rebalancing across storage nodes before committing
am rebalance plan --target-variance 5 --max-bandwidth 50

# 4. Execute cluster rebalancing and track progress
am rebalance start --max-bandwidth 50
am rebalance status --watch 5
```

---

### Use Case 6: Snapshots, Off-Cluster Encrypted Backup & Disaster Recovery Restore
**Scenario:** Before a major application schema change, create a point-in-time snapshot, back up the volume off-cluster to a cold archive bucket, verify integrity, and test a clone/restore.

```bash
# 1. Take an immutable point-in-time snapshot with 30-day retention
am snapshot create vol-ledger-prod --name pre-migration-20261203 --retention 30d
am snapshot list --volume vol-ledger-prod

# 2. Clone the snapshot into an isolated staging volume to rehearse the migration
am snapshot clone <SNAPSHOT_ID> --new-volume-id vol-ledger-staging

# 3. Create a Zstd-compressed, encrypted off-cluster backup archive
am backup create --scope vol-ledger-prod --destination s3://cold-archive/ledger/ --type Full --compression Zstd --key-id kms-key-prod

# 4. Perform deep SHA-256 verification of the backup archive
am backup verify <BACKUP_ID> --deep

# 5. If recovery is needed, restore into a clean target volume and track progress
am restore start <BACKUP_ID> --target-volume vol-ledger-recovered
am restore status <RESTORE_JOB_ID> --watch 5
```

---

### Use Case 7: S3 Gateway Operations & Direct Kdouja Key-Value Administration
**Scenario:** Configure an S3 operator profile, create a bucket, transfer objects, generate a temporary pre-signed URL, and inspect/compact metadata keys in Kdouja.

```bash
# 1. Configure the S3 gateway profile
am s3 config set \
  --endpoint https://rokka-gateway.aarkam:57772 \
  --access-key rokka_admin \
  --secret-key "<your-secret-key>" \
  --region sa-central-1 \
  --profile prod

# 2. Create bucket, upload, verify metadata, and generate a 30-minute download URL
am s3 mb s3://sovereign-vault --profile prod
am s3 cp ./quarterly-report.pdf s3://sovereign-vault/2026/q4.pdf --profile prod
am s3 stat s3://sovereign-vault/2026/q4.pdf --profile prod
am s3 presign s3://sovereign-vault/2026/q4.pdf --expires 30m --profile prod

# 3. Direct Kdouja LSM Key-Value operations (with synchronous WAL fsync)
am kv put config:retention_days 365 --sync
am kv get config:retention_days
am kv scan --start config: --limit 25
am kv flush
am kv compact
```

---

### Use Case 8: Zero-Downtime Rolling Upgrade & Safe Rollback
**Scenario:** Upgrade a live multi-node Rokka/Abodi fleet cleanly with preflight guards and failure-domain sequencing.

```bash
# 1. Validate quorum, active repairs, parity headroom, and compatibility
am upgrade preflight 1.0.5

# 2. Inspect the deterministic node-by-node upgrade sequence
am upgrade plan 1.0.5

# 3. Start the rolling upgrade and watch progress
am upgrade start 1.0.5
am upgrade status --watch 5

# 4. Pause or roll back immediately if an anomaly is observed
am upgrade pause
am upgrade rollback --yes --confirm
```

---

### Use Case 9: CI/CD, Cron & Automation Scripting
**Scenario:** Gate a nightly deployment pipeline on strict cluster health and export machine-readable node capacity metrics.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Strict machine-verifiable health gate (exits 0 only if healthy & >= 6 online nodes)
am cluster health --strict --min-nodes 6 --quiet

# Export structured node inventory as JSON and CSV for observability pipelines
am node list --json --output /var/reports/nodes.json
am volume list --format Csv --output /var/reports/volumes.csv

# Preview a destructive mutation safely with --dry-run
am object delete <FILE_ID> --dry-run
```

---

## 3. Architecture, Ports, Environment Variables & Interactive REPL

### Aarkam V2 Network Port Matrix

| Service / Plane | Plain / HTTP Port | TLS / mTLS Port | Protocol | Role |
| :--- | :---: | :---: | :--- | :--- |
| **Rokka Coordinator (`Aarkam.Rokka`)** | `7774` | `57774` | HTTP/2 gRPC & HTTPS | Cluster control plane, Raft quorum, node registry, enrollment & operator auth |
| **Rokka Gateway (`Aarkam.Rokka.Gateway`)** | `7772` | `57772` | HTTP / HTTPS (SigV4) | S3-compatible object API & Key-Value data gateway |
| **Abodi Data Plane (`Aarkam.Abodi`)** | `7775` | `57775` | HTTP/2 gRPC & mTLS | Storage chunk I/O and direct page operations |
| **Abodi Telemetry (`Aarkam.Abodi`)** | `7776` | `57776` | HTTP / HTTPS REST | Health probes, dynamic node scoring & S.M.A.R.T. diagnostics |
| **Kdouja Daemon (`kdoujad`)** | `7777` | `57777` | HTTP & HTTPS/gRPC | Standalone LSM-Tree & Direct-I/O PageStore storage engine |

### Environment Variables

| Variable | Description |
| :--- | :--- |
| `ROKKA_COORDINATOR_URL` | Default Rokka Coordinator endpoint (e.g. `https://rokka-coordinator.aarkam:57774`). Overridden by `-c` / `--coordinator`. |
| `ROKKA_GATEWAY_URL` | Default Rokka Gateway endpoint (e.g. `https://rokka-gateway.aarkam:57772`). |
| `ABODI_URL` | Override Abodi diagnostics endpoint (default: `http://127.0.0.1:7776`). |
| `SECURITY_ALLOW_INSECURE_TLS` | Set to `true` only in isolated lab/evaluation environments using self-signed certificates. |

### Interactive REPL Shell Mode
Running `am` with no arguments opens the interactive REPL shell with live cluster connection status, syntax highlighting, command history, and tab autocomplete:

```text
$ am
Aarkam Fabric Management Interface [V-1.0.5]
Connected to: https://rokka-coordinator.aarkam:57774

am> auth login --username ops-admin
am> cluster status
am> node list
am> diagnose cluster
am> exit
```

---

## 4. Global Options Reference

Global options work with **every** `am` command and may be supplied before or after the subcommand.

| Option | Aliases | Type | Default | Operational Purpose |
| :--- | :--- | :---: | :---: | :--- |
| `--coordinator` | `-c`, `--endpoint` | string | Configured URL | Overrides Rokka Coordinator URL for the command. |
| `--format` | `--output-format` | enum | `Table` | Output format: `Table`, `Json`, `Yaml`, `Ndjson`, or `Csv`. |
| `--json` | — | bool | `false` | Shorthand for `--format Json` (ideal for `jq` and automation). |
| `--yaml` | — | bool | `false` | Shorthand for `--format Yaml`. |
| `--table` | — | bool | `true` | Shorthand for aligned terminal table output. |
| `--output` | `-o` | path | stdout | Writes formatted output directly to a file path. |
| `--verbose` | `-v` | bool | `false` | Enables verbose diagnostic logging and request timings. |
| `--quiet` | `-q` | bool | `false` | Suppresses banners and non-essential progress text. |
| `--timeout` | `-t` | int | `30` | Maximum client execution timeout in seconds. |
| `--watch` | `-w` | int | off | Re-runs the command continuously every `N` seconds (default `2`). |
| `--dry-run` | — | bool | `false` | Simulates mutations and prints the planned change without applying it. |
| `--yes` | `-y` | bool | `false` | Auto-confirms interactive prompts while keeping safety preflights active. |
| `--confirm` | — | bool | `false` | Programmatic confirmation required for irreversible destructive actions. |
| `--force` | `-f` | bool | `false` | Overrides safety preflight guards (use with extreme caution). |
| `--help` | `-h`, `-?` | flag | — | Displays command or subcommand usage help. |
| `--version` | `-v` (root) | flag | — | Displays the installed AM CLI version (`V-1.0.5`). |

---

## 5. Deterministic Exit Codes & Automation Scripting

Every `am` invocation exits with a deterministic POSIX status code for reliable CI/CD, cron, systemd, and orchestrator integration:

| Exit Code | Identifier | Meaning | Suggested Action |
| :---: | :--- | :--- | :--- |
| **`0`** | `Success` | Operation completed cleanly. | Continue pipeline. |
| **`1`** | `GeneralFailure` | Unexpected runtime or server error. | Re-run with `--verbose` and inspect coordinator logs. |
| **`2`** | `InvalidArguments` | Missing, unknown, or malformed arguments. | Check syntax with `am <command> --help`. |
| **`3`** | `AuthenticationFailure` | Missing, expired, or invalid operator session. | Run `am auth login --username <user>`. |
| **`5`** | `NetworkFailure` | Connection refused, DNS failure, TLS error, or timeout. | Run `am network test <node-code>` and verify firewall/DNS. |
| **`7`** | `QuorumUnavailable` | Raft quorum has no leader or is partitioned. | Run `am mon status` and `am mon peers --ping`. |
| **`8`** | `ClusterUnhealthy` | Health gate detected degraded, offline, or critical state. | Run `am cluster doctor` and `am diagnose cluster`. |
| **`9`** | `ResourceNotFound` | Target node, volume, object, snapshot, backup, or job not found. | Verify identifier with the corresponding `list` command. |
| **`10`** | `Conflict` | Resource state conflict (e.g. maintenance already active). | Check `am maintenance list` or `am job list`. |
| **`11`** | `SafetyCheckFailed` | Rejected by preflight guard (e.g. quorum or parity risk). | Resolve cluster headroom before retrying. |
| **`13`** | `DataIntegrityFailure` | Checksum mismatch, bitrot, or parity verification failure. | Run `am repair scrub --deep --auto-heal`. |

---

## 6. `auth` — Operator Authentication & Session Management

Manages operator sign-in, local encrypted session persistence, identity verification, and logout. Once signed in, `am` automatically propagates your active operator session across Rokka Coordinator, Rokka Gateway, and Abodi diagnostics endpoints.

```text
Usage: am auth <login|logout|status|whoami> [options]
```

### `am auth login`
Authenticates an operator against Rokka Coordinator and persists the active session locally.

| Option | Aliases | Required | Description |
| :--- | :---: | :---: | :--- |
| `--username <username>` | `-u` | Yes | Operator username provisioned in your cluster activation bundle. |
| `--password <password>` | `-p` | No | Operator password. Omit to enter via secure masked prompt (recommended). |
| `--tenant <tenant>` | `-t` | No | Target tenant context identifier (defaults to `system`). |
| `--key-file <path>` | `-k` | No | Path to a private key file for key-based operator authentication. |

```bash
# Interactive masked password prompt (recommended — avoids shell history exposure)
am auth login --username ops-admin

# Authenticate against a specific Coordinator endpoint
am auth login -u ops-admin -c https://rokka-coordinator.aarkam:57774

# Key-based authentication for automated workflows
am auth login -u ci-operator --key-file /secure/ops-key.pem
```

### `am auth status`
Displays the active operator username, tenant, assigned roles, target Coordinator endpoint, and UTC/local session expiry timestamps.
```bash
am auth status
am auth status --json
```

### `am auth whoami`
Prints a concise single-line summary of the currently authenticated operator, tenant, and roles (ideal for scripts and shell prompts).
```bash
am auth whoami
```

### `am auth logout`
Invalidates and clears the locally stored operator session token.
```bash
am auth logout
```

---

## 7. `license` — Sovereign Licensing & Offline Activation

Inspects and applies Aarkam-signed `.arkbundle` and `.arklic` activation packages in 100% air-gapped environments. Both commands work prior to operator login.

```text
Usage: am license <inspect|apply> [options]
```

### `am license inspect`
Performs local offline verification of a license or genesis bundle without contacting Rokka Coordinator. Displays tier, capacity/node limits, expiration, hardware fingerprint binding, and provisioned operator claims.

| Option | Aliases | Required | Description |
| :--- | :---: | :---: | :--- |
| `--bundle <path>` | `-b`, `--file`, `-f` | Yes | Path to the `.arkbundle` or `.arklic` file to inspect. |

```bash
am license inspect --bundle ./cluster-prod.arkbundle
am license inspect -b ./cluster-prod.arkbundle --json
```

### `am license apply`
Submits and seals the signed `.arkbundle` or `.arklic` package onto the target Rokka Coordinator, activating cluster limits and ingesting provisioned operators.

| Option | Aliases | Required | Description |
| :--- | :---: | :---: | :--- |
| `--bundle <path>` | `-b`, `--file`, `-f` | Yes | Path to the `.arkbundle` or `.arklic` file to apply. |

```bash
am license apply --bundle ./cluster-prod.arkbundle -c https://rokka-coordinator.aarkam:57774
```

---

## 8. `cluster` — Global Cluster State, Health, Doctor & Fingerprint

Inspects cluster-wide health, capacity, Raft leadership, hardware fingerprints, and topology membership.

```text
Usage: am cluster <status|health|nodes|register|remove|doctor|fingerprint> [options]
```

### `am cluster status`
Displays active topology epoch, Raft consensus role/leader/term, storage node counts (`Online`, `Degraded`, `Offline`), and raw used/available capacity.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--detailed` | `-d` | `false` | Includes per-node topology breakdown, addresses, and failure domains. |

```bash
am cluster status
am cluster status --detailed
am cluster status --watch 3
```

### `am cluster health`
Machine-verifiable health gate returning exit code `0` (Healthy) or `8` (Unhealthy/Degraded) for automation, CI/CD, and load-balancer checks.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--strict` | `false` | Fails with exit code `8` if any node is degraded, quarantined, or parity headroom is reduced. |
| `--min-nodes <int>` | `1` | Minimum required online storage nodes to pass validation. |

```bash
am cluster health --strict --min-nodes 6
```

### `am cluster nodes`
Lists active storage nodes currently registered in the Coordinator topology.
```bash
am cluster nodes
am cluster nodes --json
```

### `am cluster register`
Registers a storage or gateway node directly with the Coordinator and advances the cluster topology epoch.

| Option | Aliases | Required | Description |
| :--- | :---: | :---: | :--- |
| `--node-code <code>` | `-n`, `--name` | Yes | Authoritative Node Code (e.g. `FA5U-81X7-RH0ME`). |
| `--address <url>` | `-a` | Yes | Node endpoint address (e.g. `https://10.0.1.15:57775`). |
| `--type <type>` | `-t` | Yes | Node type (`Storage` or `Gateway`). |
| `--id <int>` | — | No | Explicit integer ring ID (auto-assigned sequentially if omitted). |

```bash
am cluster register --node-code FA5U-81X7-RH0ME --address https://10.0.1.15:57775 --type Storage --id 5
```

### `am cluster remove`
Removes a decommissioned node from the Coordinator topology and advances the cluster epoch.

| Option | Aliases | Required | Description |
| :--- | :---: | :---: | :--- |
| `--node-code <code>` | `-n`, `--name` | Yes | Authoritative Node Code to remove. |

```bash
am cluster remove --node-code FA5U-81X7-RH0ME --yes
```

### `am cluster doctor`
Runs an automated multi-point cluster audit checking Raft quorum, capacity headroom, failure-domain diversity, and host SIMD acceleration, printing actionable remediation hints.
```bash
am cluster doctor
```

### `am cluster fingerprint`
Retrieves the canonical hardware fingerprint required to bind the cluster in AarkamCP (`https://aarkam.io/Administration/CurrentSubscription`). Works offline and before authentication.
```bash
am cluster fingerprint
am cluster fingerprint -c https://rokka-coordinator.aarkam:57774 --json
```

---

## 9. `mon` (`raft`) — Raft Consensus Quorum & Elections

Monitors and manages the Rokka Coordinator Raft consensus quorum. Both `am mon` and `am raft` are identical aliases.

```text
Usage: am mon <status|elect|peers> [options]
Alias: am raft <status|elect|peers> [options]
```

### `am mon status`
Shows active Raft role (`Leader`, `Follower`, `Candidate`), current election term, leader node ID, commit/applied log indices, and quorum survivability.
```bash
am mon status
am raft status --watch 2
```

### `am mon elect`
Triggers an orderly Raft leadership transfer (recommended before rebooting or patching the active leader Coordinator).

| Option | Aliases | Description |
| :--- | :---: | :--- |
| `--target <node-id>` | `-t` | Specific peer Coordinator nominated to become leader. |

```bash
am mon elect --target coord-02 --force
```

### `am mon peers`
Lists all peer Coordinators in the Raft cluster and optionally measures live round-trip reachability.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--ping` | `false` | Actively probes all peer Coordinators and reports round-trip latency. |

```bash
am mon peers --ping
```

---

## 10. `node` — Storage Fleet Lifecycle, Onboarding & Fencing

Controls storage node registration, zero-trust CSR enrollment, quarantine fencing, graceful draining, rejoin, and identity revocation.

```text
Usage: am node <list|inspect|quarantine|drain|rejoin|add|remove|token|list-pending|approve|revoke> [options]
```

### `am node list` (Alias: `am node ls`)
Lists storage daemon hosts across the fleet with state, capacity, and usage metrics.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--all` | `-a` | `false` | Include offline and decommissioned nodes. |
| `--state <state>` | `-s` | all | Filter by state: `Online`, `Degraded`, `Quarantined`, or `ReadOnly`. |
| `--sort-by <field>` | — | `id` | Sort order: `id`, `space`, `usage`, or `state`. |

```bash
am node list --all --sort-by usage
am node ls --state Degraded --json
```

### `am node inspect <node-code>`
Displays detailed registration metadata, endpoints, capacity, and optional live Abodi hardware diagnostics for a specific node.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--abodi` | `false` | Enriches output with live Abodi telemetry and health scores. |

```bash
am node inspect FA5U-81X7-RH0ME --abodi
```

### `am node quarantine <node-code>`
Fences a storage node so no new writes or placements are scheduled onto it (existing data remains readable for recovery).

| Option | Aliases | Description |
| :--- | :---: | :--- |
| `--reason <text>` | `-r` | Audit justification recorded for the quarantine action. |

```bash
am node quarantine FA5U-81X7-RH0ME --reason "Investigating elevated NVMe latency"
```

### `am node drain <node-code>`
Gracefully evacuates all chunks from a node to healthy peers prior to decommissioning or hardware replacement.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--rate <MB/s>` | `-r` | `40` | Bandwidth throttle limit in MB/s to protect production I/O. |

```bash
am node drain FA5U-81X7-RH0ME --rate 50
```

### `am node rejoin <node-code>`
Clears quarantine on a rehabilitated node and admits it back into active placement.
```bash
am node rejoin FA5U-81X7-RH0ME
```

### `am node add <node-code>`
Dynamically registers a storage daemon with explicit placement coordinates.

| Option | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `--address <url>` | Yes | — | gRPC endpoint of the storage node (e.g. `https://10.0.1.20:57775`). |
| `--int-id <int>` | Yes | — | Unique integer ID for placement ring mapping. |
| `--type <type>` | No | `Local` | Storage tier label (`Local`, `NVMe`, `SSD`, `HDD`). |

```bash
am node add FA5U-81X7-RH0ME --address https://10.0.1.20:57775 --int-id 6 --type NVMe
```

### `am node remove <node-code>` (Alias: `am node rm`)
Deregisters a drained or retired node from the cluster and placement ring.
```bash
am node remove FA5U-81X7-RH0ME --yes
```

### `am node token create`
Issues a short-lived, single-use enrollment token bound to a specific `<node-code>` for secure Abodi node commissioning.

| Option | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `--node-code <code>` | Yes | — | Authoritative Node Code bound to this token. |
| `--tier <tier>` | No | `SAT` | Storage tier classification. |
| `--role <role>` | No | `storage-node` | Node role (`storage-node`, `collector`, `gateway`). |
| `--ttl <duration>` | No | `15m` | Token lifetime (e.g. `15m`, `900s`, `1h`). |
| `--auto-approve` | No | `false` | Automatically approve the CSR upon valid token redemption. |

```bash
am node token create --node-code FA5U-81X7-RH0ME --tier SAT --ttl 15m
```

### `am node list-pending` (Alias: `am node csr-list`) & `am node approve <enrollment-id>`
Lists pending node enrollment CSRs awaiting operator review and approves a specific enrollment ID to issue its mTLS certificate.
```bash
am node list-pending
am node approve <ENROLLMENT_ID>
```

### `am node revoke <node-code>`
Immediately revokes a compromised or decommissioned node's mTLS identity across the cluster and terminates active streams.

| Option | Default | Description |
| :--- | :--- | :--- |
| `--reason <text>` | `Administrative security revocation` | Audit reason logged for the revocation. |

```bash
am node revoke FA5U-81X7-RH0ME --reason "Hardware decommissioned" --yes --confirm
```

---

## 11. `volume` — Physical Disk Volumes & Mount Points

Inspects mounted storage drives, available space, and health across storage nodes.

```text
Usage: am volume <list|inspect> [options]
```

### `am volume list` (Alias: `am volume ls`)
Lists mounted volumes across the cluster, optionally filtered to a single storage node.

| Option | Aliases | Description |
| :--- | :---: | :--- |
| `--node-code <code>` | `-n`, `--node` | Filter volumes by authoritative Node Code. |

```bash
am volume list
am volume ls --node-code FA5U-81X7-RH0ME --json
```

### `am volume inspect <node-code> <volume-path>`
Displays deep capacity, filesystem, mount health, and write-status details for a specific volume.
```bash
am volume inspect FA5U-81X7-RH0ME /mnt/nvme/aarkam
```

---

## 12. `object` — Distributed Object Inspection, Location & Verification

Inspects object stripe geometry, computes deterministic placement locations, verifies chunk integrity, and tombstones objects.

```text
Usage: am object <inspect|locate|verify|delete> <file-id> [options]
```

### `am object inspect <file-id>`
Displays erasure policy, stripe/chunk count, object size, and placement metadata.
```bash
am object inspect 8c97bfbe-ceee-43f2-866e-5eae3ad51474
```

### `am object locate <file-id>`
Computes deterministic rendezvous placement and lists the exact storage nodes and racks hosting each chunk.
```bash
am object locate 8c97bfbe-ceee-43f2-866e-5eae3ad51474 --json
```

### `am object verify <file-id>`
Probes hosting nodes to verify chunk availability, checksums, and parity integrity.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--deep` | `false` | Downloads all chunks and recomputes full end-to-end SHA-256 payload integrity. |

```bash
am object verify 8c97bfbe-ceee-43f2-866e-5eae3ad51474 --deep
```

### `am object delete <file-id>`
Deletes distributed chunks across storage nodes and tombstones metadata. Supports `--dry-run` to preview impact safely.
```bash
am object delete 8c97bfbe-ceee-43f2-866e-5eae3ad51474 --dry-run
am object delete 8c97bfbe-ceee-43f2-866e-5eae3ad51474 --yes --confirm
```

---

## 13. `ec` — Ahmodi Cauchy Erasure Coding & Benchmarking

Directly uploads, downloads, inspects, and benchmarks SIMD-accelerated Cauchy Reed-Solomon erasure-coded objects.

```text
Usage: am ec <upload|download|inspect|bench> [options]
```

### `am ec upload <file-path>` (Alias: `am ec put`)
Splits, encrypts, erasure-encodes, and distributes a local file directly across the storage ring, writing a stripe manifest JSON.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--policy <profile>` | `-p` | `4+2` | Erasure coding profile (`4+2`, `8+3`, or `16+4`). |
| `--key-file <path>` | — | — | Path to a restricted file containing your 32-byte encryption key (**recommended for production**). |
| `--key <hex64>` | `-k` | — | 64-character hex master key (avoid in shared shell history; prefer `--key-file`). |
| `--manifest <path>` | `-m` | `<fileId>.manifest.json` | Output path for the generated stripe manifest file. |

```bash
am ec upload ./archive.tar.zst --policy 4+2 --key-file /secure/master.key --manifest ./archive.manifest.json
```

### `am ec download <file-id> <out-path>` (Alias: `am ec get`)
Reconstructs and verifies an erasure-coded object transparently—even when up to `M` storage nodes are offline—using speculative hedged reads.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--manifest <path>` | `-m` | — | Explicit path to the stripe manifest JSON if `<file-id>` is a GUID. |
| `--key-file <path>` | — | — | Path to the 32-byte encryption key file. |
| `--key <hex64>` | `-k` | — | 64-character hex master key. |
| `--hedge-delay <ms>` | — | `50` | Latency threshold (ms) before issuing speculative hedged reads to parity peers. |

```bash
am ec download ./archive.manifest.json ./restored.tar.zst --key-file /secure/master.key --hedge-delay 40
```

### `am ec inspect <file-id>`
Displays stripe geometry (`K+M`), chunk health, and hosting nodes from a FileId or manifest file (`-m` / `--manifest`).
```bash
am ec inspect ./archive.manifest.json
```

### `am ec bench`
Benchmarks local CPU SIMD (AVX2 / AVX-512 / ARM NEON) Cauchy Reed-Solomon encode and reconstruction throughput.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--size-mb <int>` | `-s` | `50` | Payload size in MB to benchmark. |
| `--policy <profile>` | `-p` | `4+2` | Erasure coding profile (`4+2`, `8+3`, `16+4`). |

```bash
am ec bench --size-mb 256 --policy 8+3
```

---

## 14. `repair` (`heal`) — Self-Healing, Bitrot Scrubbing & Throttling

Controls background chunk reconstruction, integrity scrubbing, and repair bandwidth throttling. Both `am repair` and `am heal` are identical aliases.

```text
Usage: am repair <status|scrub|throttle> [options]
Alias: am heal <status|scrub|throttle> [options]
```

### `am repair status`
Shows active reconstruction queues, healthy vs. degraded stripe counts, and current bandwidth throttle.
```bash
am repair status --watch 5
```

### `am repair scrub [<node-code>]`
Triggers background bitrot verification across all nodes or a targeted `<node-code>`.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--deep` | `false` | Performs full byte-for-byte read and parity re-verification. |
| `--auto-heal` | `false` | Automatically schedules reconstruction for any corrupted chunk found. |

```bash
am repair scrub FA5U-81X7-RH0ME --deep --auto-heal
```

### `am repair throttle <rate-mbs>`
Dynamically adjusts reconstruction bandwidth (MB/s) to balance healing speed against client traffic.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--permanent` | `false` | Persists the throttle setting across Coordinator restarts. |

```bash
# Throttle down during peak daytime traffic, raise overnight
am repair throttle 15
am repair throttle 80 --permanent
```

---

## 15. `transcode` — Live Replication-to-Erasure-Coding Policy Migration

Monitors and controls non-blocking background conversion of 3x replicated objects into space-efficient Cauchy Reed-Solomon erasure-coded stripes.

```text
Usage: am transcode <status|start|pause|resume> [options]
```

### `am transcode status`
Reports migration progress, converted object counts, and reclaimed raw storage capacity.
```bash
am transcode status --watch 5
```

### `am transcode start`
Starts background policy transcoding across eligible objects.

| Option | Aliases | Default | Description |
| :--- | :---: | :---: | :--- |
| `--target-policy <p>` | `-p` | `4+2` | Target erasure coding policy (`4+2`, `8+3`, `16+4`). |
| `--max-rate <MB/s>` | `-r` | `40` | Maximum migration throughput limit in MB/s. |
| `--reclaim-replicas` | — | `false` | Reclaims original 3x replicas automatically once stripe commit succeeds. |

```bash
am transcode start --target-policy 4+2 --max-rate 40 --reclaim-replicas
```

### `am transcode pause` & `am transcode resume`
Temporarily pauses or resumes an active transcode job (optionally targeting a specific `--job-id <id>`).
```bash
am transcode pause --job-id <JOB_ID>
am transcode resume --job-id <JOB_ID>
```

---

## 16. `abodi` — Hardware Diagnostics, Node Scoring & S.M.A.R.T. Analytics

Queries the Abodi telemetry plane (`:7776` / `:57776`) for node health scores, hedged-read latency penalties, and physical drive S.M.A.R.T. predictions.

```text
Usage: am abodi <status|scores|smart> [options]
```

### `am abodi status`
Verifies connectivity and liveness of the Abodi diagnostics service.
```bash
am abodi status
```

### `am abodi scores`
Displays real-time node performance scores and hedged-read penalty multipliers used for intelligent routing.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--sort-by <metric>` | `score` | Sort order: `score`, `latency`, or `penalty`. |

```bash
am abodi scores --sort-by latency
```

### `am abodi smart <node-code>`
Retrieves physical NVMe/SATA S.M.A.R.T. metrics, temperature, flash wear endurance, and remaining useful life (RUL) forecasts.

| Option | Aliases | Description |
| :--- | :---: | :--- |
| `--device <dev>` | `-d` | Filter to a specific physical block device (e.g. `nvme0n1`, `sda`). |

```bash
am abodi smart FA5U-81X7-RH0ME
am abodi smart FA5U-81X7-RH0ME --device nvme0n1 --json
```

---

## 17. `kdouja` — Metadata Engine Replication & Sync Reconciliation

Monitors and reconciles cluster-wide Kdouja metadata engine synchronization across Coordinator peers.

```text
Usage: am kdouja <sync-status|reconcile> [options]
```

- **`am kdouja sync-status`**: Queries replication lag and consistency across metadata peers.
- **`am kdouja reconcile`**: Triggers an explicit reconciliation pass when recovering a peer after a network partition.

```bash
am kdouja sync-status
am kdouja reconcile
```

---

## 18. `kv` — Direct Key-Value Operations on Kdouja LSM-Tree

Executes direct key-value operations (`put`, `get`, `del`, `scan`) and storage maintenance (`flush`, `compact`) against the cluster's Kdouja LSM-Tree engine.

```text
Usage: am kv <put|get|del|scan|flush|compact> [options]
```

### `am kv put <key> <value>`
Inserts or updates a key-value entry.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--tenant <id>` | `default` | Target tenant namespace. |
| `--sync` | `false` | Forces immediate synchronous WAL fsync before returning. |

```bash
am kv put app:feature:billing enabled --sync
```

### `am kv get <key>`
Retrieves the stored value for `<key>` (optional `--tenant <id>`).
```bash
am kv get app:feature:billing
```

### `am kv del <key>`
Deletes `<key>` by writing an LSM tombstone (supports `--tenant <id>` and `--sync`).
```bash
am kv del app:feature:billing --sync
```

### `am kv scan`
Scans a lexicographically ordered key range.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--start <key>` | *(start)* | Optional inclusive start key. |
| `--end <key>` | *(end)* | Optional exclusive end key. |
| `--limit <int>` | `50` | Maximum number of records to return. |
| `--tenant <id>` | `default` | Target tenant namespace. |

```bash
am kv scan --start app: --end app; --limit 100
```

### `am kv flush` & `am kv compact`
Forces an immediate MemTable flush to disk (`flush`) or triggers manual SSTable compaction to reclaim tombstoned space (`compact`).
```bash
am kv flush
am kv compact
```

---

## 19. `s3` — S3-Compatible Buckets, Transfers, Profiles & Pre-Signed URLs

Manages local S3 connection profiles and performs bucket and object operations against **Aarkam Rokka Gateway (`:57772` / `:7772`)** using AWS SigV4 signing.

```text
Usage: am s3 <config|mb|rb|buckets|objects|cp|stat|rm|presign> [options]
```

### `am s3 config set` & `am s3 config get`
Configures or inspects named S3 gateway profiles.

| Option | Default | Description |
| :--- | :---: | :--- |
| `--endpoint <url>` | — | S3 Gateway URL (e.g. `https://rokka-gateway.aarkam:57772`). |
| `--access-key <id>` | — | S3 Access Key ID. |
| `--secret-key <secret>` | — | S3 Secret Access Key. |
| `--region <region>` | `sa-central-1` | Sovereign storage region identifier. |
| `--profile <name>` | `default` | Named profile for switching between clusters/environments. |
| `--insecure` | `false` | Skip TLS certificate validation (evaluation/lab only). |

```bash
am s3 config set --endpoint https://rokka-gateway.aarkam:57772 --access-key rokka_admin --secret-key "<secret>" --profile prod
am s3 config get --profile prod
```

### Bucket & Object Operations

| Command | Aliases | Key Options | Description |
| :--- | :---: | :--- | :--- |
| `am s3 mb <s3://bucket>` | `make-bucket` | `--profile` | Creates a new S3 bucket. |
| `am s3 rb <s3://bucket>` | `remove-bucket` | `--force`, `--profile` | Deletes a bucket (`--force` deletes non-empty buckets). |
| `am s3 buckets` | `ls` | `--profile` | Lists all buckets accessible under the profile. |
| `am s3 objects <bucket>` | — | `--prefix`, `--max-keys` (`100`), `--profile` | Lists objects inside `<bucket>`. |
| `am s3 cp <src> <dst>` | — | `--profile` | Transfers files between local paths and `s3://` URIs. |
| `am s3 stat <s3://b/k>` | `head` | `--profile` | Displays object size, content-type, ETag, and metadata. |
| `am s3 rm <s3://b/k>` | `delete` | `--profile` | Deletes an object from a bucket. |
| `am s3 presign <s3://b/k>` | — | `--expires` (`1h`), `--profile` | Generates a temporary pre-signed SigV4 download URL (`15m`, `1h`, `24h`). |

```bash
am s3 mb s3://enterprise-docs --profile prod
am s3 cp ./contract.pdf s3://enterprise-docs/2026/contract.pdf --profile prod
am s3 objects enterprise-docs --prefix 2026/ --max-keys 50 --profile prod
am s3 stat s3://enterprise-docs/2026/contract.pdf --profile prod
am s3 presign s3://enterprise-docs/2026/contract.pdf --expires 15m --profile prod
am s3 cp s3://enterprise-docs/2026/contract.pdf ./downloaded.pdf --profile prod
am s3 rm s3://enterprise-docs/2026/contract.pdf --profile prod
```

---

## 20. `job` — Asynchronous Background Job Tracking & Control

Tracks, pauses, resumes, cancels, and inspects logs for long-running background fabric operations (`drain`, `transcode`, `rebalance`, `scrub`, `restore`).

```text
Usage: am job <list|inspect|pause|resume|cancel|logs> [options]
```

### `am job list`

| Option | Default | Description |
| :--- | :---: | :--- |
| `--type <type>` | all | Filter by job type (`drain`, `transcode`, `rebalance`, `scrub`). |
| `--state <state>` | all | Filter by state (`Pending`, `Running`, `Paused`, `Completed`, `Failed`, `Cancelled`). |
| `--limit <int>` | `50` | Maximum number of jobs to display. |

### `am job inspect`, `pause`, `resume`, `cancel`, `logs`
```bash
am job list --state Running
am job inspect job-3494e60dd2fc --watch 3
am job logs job-3494e60dd2fc --tail 100
am job pause job-3494e60dd2fc
am job resume job-3494e60dd2fc
am job cancel job-3494e60dd2fc --yes
```

---

## 21. `maintenance` — Safe Node Servicing & Maintenance Windows

Places nodes into preflight-validated maintenance windows before hardware servicing, OS patching, or reboots, and cleanly returns them to production afterward.

```text
Usage: am maintenance <start|stop|status|list> [options]
```

### `am maintenance start <node-code>`

| Option | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `--reason <text>` | Yes | — | Operational audit reason for entering maintenance. |
| `--drain` | No | `false` | Evacuate chunks off the node before shutting down services. |
| `--rate <MB/s>` | No | `40` | Drain bandwidth throttle in MB/s. |

### `am maintenance stop`, `status`, `list`
```bash
am maintenance start FA5U-81X7-RH0ME --reason "Kernel security patching" --drain --rate 40
am maintenance status FA5U-81X7-RH0ME
am maintenance list --all
am maintenance stop FA5U-81X7-RH0ME
```

---

## 22. `rebalance` — Cluster Capacity Balancing & Node Data Migration

Calculates utilization skew across storage nodes and orchestrates throttled chunk redistribution.

```text
Usage: am rebalance <plan|start|status|pause|resume|cancel|node> [options]
```

### `am rebalance plan` & `am rebalance start`

| Command | Option | Default | Description |
| :--- | :--- | :---: | :--- |
| `plan` | `--target-variance <pct>` | `5` | Target maximum disk utilization variance percentage. |
| `plan` / `start` | `--max-bandwidth <MB/s>` | `50` | Rebalance throughput limit in MB/s. |

### `am rebalance node <node-code>`
Targets a specific node to shed excess load (`out`) or absorb data onto a newly commissioned node (`in`).

| Option | Default | Description |
| :--- | :---: | :--- |
| `--direction <in|out>` | `out` | Direction of chunk migration (`in` or `out`). |
| `--rate <MB/s>` | `50` | Bandwidth throttle in MB/s. |

```bash
am rebalance plan --target-variance 5 --max-bandwidth 50
am rebalance start --max-bandwidth 50
am rebalance status --watch 5
am rebalance node FA5U-81X7-RH0ME --direction in --rate 60
am rebalance pause <JOB_ID>
am rebalance resume <JOB_ID>
am rebalance cancel <JOB_ID>
```

---

## 23. `placement` — Failure Domain Validation & Outage Simulation

Explains deterministic chunk placement, audits rack/host failure-domain isolation, and simulates node or rack outages before real maintenance or capacity planning.

```text
Usage: am placement <explain|locate|validate|violations|simulate> [options]
```

| Subcommand | Arguments & Options | Operational Purpose |
| :--- | :--- | :--- |
| `explain <file-id>` | `--k <int>` (`4`), `--m <int>` (`2`) | Explains stripe distribution and failure-domain isolation for an object. |
| `locate <file-id>` | `--k <int>` (`4`), `--m <int>` (`2`) | Lists hosting nodes and drives for every chunk of an object. |
| `validate` | `--k <int>` (`4`), `--m <int>` (`2`) | Validates active cluster topology meets `K+M` failure-domain isolation rules. |
| `violations` | — | Scans topology for single points of failure or rack oversubscription. |
| `simulate` | `--k` (`4`), `--m` (`2`), `--down-nodes <csv>`, `--down-racks <csv>` | Simulates outages and reports compromised chunks, survivability, and repair I/O. |

```bash
am placement validate --k 4 --m 2
am placement violations
am placement explain 8c97bfbe-ceee-43f2-866e-5eae3ad51474 --k 4 --m 2
am placement simulate --k 4 --m 2 --down-nodes FA5U-81X7-RH0ME,K92B-44M1-PL8QX
am placement simulate --k 8 --m 3 --down-racks rack-a
```

---

## 24. `diagnose` — Live Root-Cause Incident Response & Diagnostics

Queries live Coordinator, Abodi, Raft, storage, and network subsystems to produce `PASS` / `WARN` / `FAIL` incident scorecards and exportable post-mortem bundles.

```text
Usage: am diagnose <cluster|node|object|volume|quorum|storage|network|latency|corruption|report> [options]
```

| Subcommand | Target Argument | What It Evaluates |
| :--- | :--- | :--- |
| `cluster` | — | Consolidated scorecard across Raft quorum, storage fleet, SIMD acceleration, and Abodi telemetry. |
| `node <node-code>` | Authoritative Node Code | Node reachability, health state, disk capacity, and live Abodi hardware metrics. |
| `object <file-id>` | Object UUID / key | Placement integrity, chunk reachability, and parity risk. |
| `volume <volume-id>` | Node code, volume path, or mount path | Mount availability, free capacity, health flags, and write permissions. |
| `quorum` | — | Raft leadership, term stability, voter count, and partition resilience. |
| `storage` | — | Fleet-wide fill ratios, capacity imbalance, and near-full bottlenecks. |
| `network` | — | Live gRPC/HTTPS transport reachability across Coordinator and storage ports. |
| `latency` | — | Live transport round-trip latency measurements to registered storage nodes. |
| `corruption` | — | Bitrot detection history, scrub job results, and unrepaired integrity alerts. |
| `report` | — | Generates an all-in-one incident diagnostic bundle (pair with `--json -o report.json`). |

```bash
am diagnose cluster
am diagnose node FA5U-81X7-RH0ME
am diagnose volume FA5U-81X7-RH0ME
am diagnose quorum
am diagnose latency
am diagnose corruption
am diagnose report --json --output ./incident-bundle.json
```

---

## 25. `tenant` — SAT Single-Tenant Namespace & Quota Inspection

Inspects the active SAT (Standalone Tier) single-tenant namespace, isolation settings, and capacity/object/bandwidth quota consumption.

```text
Usage: am tenant <list|inspect|quota> [options]
```

- **`am tenant list`**: Displays the active SAT tenant namespace and summary quota utilization.
- **`am tenant inspect [<tenant-id>]`**: Displays detailed tenant properties, active rate limits, and isolation profile (defaults to `default`).
- **`am tenant quota [<tenant-id>]`**: Shows detailed storage capacity, object count, and bandwidth quota breakdown.

```bash
am tenant list
am tenant inspect
am tenant quota --json
```

---

## 26. `snapshot` — Point-in-Time Volume Snapshots & Clones

Manages immutable point-in-time volume snapshots, instant rollbacks, and independent writable clones.

```text
Usage: am snapshot <list|create|inspect|delete|restore|clone> [options]
```

| Subcommand | Arguments & Options | Description |
| :--- | :--- | :--- |
| `list` | `--volume <id>` | Lists snapshots across the fabric or filtered to a volume. |
| `create <volume-id>` | `--name <label>`, `--retention <period>` (e.g. `7d`, `30d`) | Creates an immutable point-in-time snapshot. |
| `inspect <snapshot-id>` | — | Displays snapshot metadata, size, and manifest references. |
| `delete <snapshot-id>` | — | Deletes a snapshot and schedules unreferenced chunk reclamation. |
| `restore <snapshot-id>` | `--target-volume <id>` | Rolls back the original (or alternate) volume to the snapshot state. |
| `clone <snapshot-id>` | `--new-volume-id <id>` (required) | Creates a new independent writable volume from a snapshot. |

```bash
am snapshot create vol-analytics --name quarterly-2026q4 --retention 30d
am snapshot list --volume vol-analytics
am snapshot clone snap-vol-analytics-001 --new-volume-id vol-analytics-dev
am snapshot restore snap-vol-analytics-001 --target-volume vol-analytics-recovered
am snapshot delete snap-vol-analytics-001 --yes
```

---

## 27. `backup` — Off-Cluster Encrypted Backups & Verification

Creates, inspects, verifies, deletes, and restores encrypted secondary backups to off-cluster destinations.

```text
Usage: am backup <create|list|inspect|verify|delete|restore> [options]
```

### `am backup create`

| Option | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `--scope <scope>` | Yes | — | Source volume ID or `cluster-metadata`. |
| `--destination <uri>` | Yes | — | Target archive destination (e.g. `s3://cold-archive/backups/`). |
| `--type <strategy>` | No | `Full` | Backup strategy: `Full`, `Incremental`, or `Differential`. |
| `--compression <alg>` | No | `Zstd` | Compression algorithm: `Zstd`, `Lz4`, or `None`. |
| `--key-id <id>` | No | — | KMS envelope encryption key identifier. |

### `am backup list`, `inspect`, `verify`, `delete`, `restore`
```bash
am backup create --scope vol-db --destination s3://archive/db --type Full --compression Zstd --key-id kms-prod-01
am backup list --scope vol-db
am backup inspect bak-7835d8c93c6e
am backup verify bak-7835d8c93c6e --deep
am backup restore bak-7835d8c93c6e --target-volume vol-db-restored
am backup delete bak-7835d8c93c6e --yes
```

---

## 28. `restore` — Asynchronous Volume Restoration Workflows

Orchestrates and monitors asynchronous restoration jobs from off-cluster backup archives.

```text
Usage: am restore <start|status|pause|resume|cancel> [options]
```

```bash
# Start a restoration into a target volume
am restore start bak-vol-gold-001 --target-volume vol-restored

# Monitor throughput and completion percentage
am restore status <JOB_ID> --watch 5

# Pause, resume, or cancel an in-flight restoration
am restore pause <JOB_ID>
am restore resume <JOB_ID>
am restore cancel <JOB_ID> --yes
```

---

## 29. `cert` — Read-Only Node mTLS Certificate Inspection & Verification

Inspects and verifies Aarkam-issued X.509 node mTLS certificates across coordinators and storage daemons. Certificate issuance and renewal are managed centrally via the **Aarkam Portal**; `am cert` is strictly read-only.

```text
Usage: am cert <list|inspect|verify> [options]
```

- **`am cert list` (Alias: `am cert ls`)**: Lists active node certificates, subjects, UTC expiry dates, remaining days, clock skew, and health status.
- **`am cert inspect <node-code>`**: Displays full X.509 subject, issuer, thumbprint, serial number, validity window, negotiated TLS version/cipher, clock skew, and SAN entries.
- **`am cert verify <node-code>`**: Performs a live TLS handshake verification against the Aarkam CA trust chain, SAN match, and clock-skew tolerance.

```bash
am cert list
am cert inspect FA5U-81X7-RH0ME
am cert verify FA5U-81X7-RH0ME
```

---

## 30. `network` — Fabric Ping, Port/MTU Probes, TLS & Bandwidth Benchmarks

Diagnoses fabric connectivity, port reachability, jumbo frame MTU support, TLS handshake performance, inter-node latency, and streaming throughput.

```text
Usage: am network <ping|test|tls|latency|bandwidth> [options]
```

| Subcommand | Arguments & Options | Operational Purpose |
| :--- | :--- | :--- |
| `ping [<node-code>]` | Optional `<node-code>` | Measures RTT, jitter, and packet loss to one or all cluster nodes. |
| `test <node-code>` | Required `<node-code>` | Verifies Coordinator (`7774`/`57774`), Storage (`7775`/`57775`), Abodi (`7776`/`57776`) ports, MTU (1500 vs 9000 jumbo frames), and TCP window size. |
| `tls <node-code>` | Required `<node-code>` | Benchmarks TLS handshake latency, HTTP/2 ALPN negotiation, and cipher suite. |
| `latency` | — | Renders the inter-node latency mesh matrix across the fleet. |
| `bandwidth <node-code>` | `--size-mb` (`64`), `--streams` (`4`) | Runs a multi-stream synthetic gRPC throughput benchmark against a storage daemon. |

```bash
am network ping FA5U-81X7-RH0ME
am network test FA5U-81X7-RH0ME
am network tls FA5U-81X7-RH0ME
am network latency
am network bandwidth FA5U-81X7-RH0ME --size-mb 128 --streams 8
```

---

## 31. `upgrade` — Zero-Downtime Rolling Fleet Upgrades & Rollback

Plans, validates, and orchestrates failure-domain-aware rolling binary upgrades across Coordinators and storage nodes with pause, resume, and rollback controls.

```text
Usage: am upgrade <preflight|plan|start|status|pause|resume|rollback> [options]
```

| Subcommand | Argument | Operational Purpose |
| :--- | :---: | :--- |
| `preflight <target-version>` | Target version | Verifies quorum health, zero active critical repairs, parity headroom, and protocol compatibility. |
| `plan <target-version>` | Target version | Displays the deterministic node-by-node upgrade order respecting rack/host failure domains. |
| `start <target-version>` | Target version | Initiates the rolling upgrade workflow. |
| `status` | — | Shows current stage, active restarting node, and completion percentage. |
| `pause` | — | Pauses after the current node finishes upgrading. |
| `resume` | — | Resumes a paused rolling upgrade. |
| `rollback` | — | Halts the upgrade and reverts already-upgraded nodes back to the baseline version. |

```bash
am upgrade preflight 1.0.5
am upgrade plan 1.0.5
am upgrade start 1.0.5
am upgrade status --watch 5
am upgrade pause
am upgrade resume
am upgrade rollback --yes --confirm
```
