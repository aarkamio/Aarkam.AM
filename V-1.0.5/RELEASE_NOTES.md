# Aarkam AM CLI Release Notes (`v1.0.5`)

| Release Metadata | Specification |
| :--- | :--- |
| **Product** | Aarkam AM CLI — Sovereign Storage Fabric Management CLI (`am` / `am.exe`) |
| **Release Version** | `v1.0.5` (`V-1.0.5-GA`) |
| **Release Date** | December 2026 |
| **Supported Platforms** | Linux `x86_64`, Windows `x64`, Docker (`linux/amd64`) |
| **Compatible Ecosystem** | Rokka `v1.0.5`, Abodi `v1.0.5`, Kdouja `v1.0.7` |
| **Official Repository** | `https://github.com/aarkamio/Aarkam.AM` |
| **Official Docker Image** | `aarkam/aarkam.am:v1.0.5` |

---

## 1. Key Achievements in `v1.0.5`

- **Consistent `<node-code>` Addressing Across All Commands**: Standardized node targeting to `<node-code>` across `cluster`, `node`, `volume`, `diagnose`, `repair`, `maintenance`, `rebalance`, and `abodi` commands for a predictable, uniform operator experience.
- **Automatic Session Propagation**: Once signed in with `am auth login`, your active operator session is automatically applied across Coordinator, Gateway, and Abodi diagnostic commands — eliminating repetitive credential flags.
- **Expanded Live Diagnostics Suite**: Upgraded `am diagnose` (`cluster`, `node`, `volume`, `object`, `network`, `bitrot`) with clear PASS/WARN/FAIL scorecards and actionable next steps.
- **Streamlined Error Guidance**: Clear, concise error messages and recovery hints across every command and exit code, without noisy raw stack traces.
- **Read-Only Certificate Verification**: `am cert` (`list`, `inspect`, `verify`) now focuses strictly on inspecting and verifying Aarkam-issued node certificates, aligned with centralized Aarkam Portal certificate issuance.
- **Unified Tenant & Quota Inspection**: Consolidated legacy standalone quota inspection into the `am tenant` command group for streamlined SAT single-tenant administration.
- **Refactored Documentation**: Updated product README, simplified Installation Guide, and refreshed Docker Hub usage examples.

---

## 2. How to Use the Updates

### Sign In Once and Operate Across the Fabric
```bash
am config set --endpoint "https://rokka-coordinator.aarkam:57774"
am auth login --username <operator-username>
am cluster status
am node list
```

### Run Live Diagnostics Using `<node-code>`
```bash
# Full cluster health scorecard
am diagnose cluster

# Node-specific health & Abodi S.M.A.R.T. checks
am diagnose node <NODE_CODE>
am abodi smart <NODE_CODE>

# Volume & network diagnostics
am diagnose volume <NODE_CODE>
am diagnose network <NODE_CODE>
```

### Inspect & Verify Node Certificates
```bash
am cert list
am cert inspect <NODE_CODE>
am cert verify <NODE_CODE>
```

### Inspect Tenant & Quota Status
```bash
am tenant inspect
am tenant quota
```

### Export Structured Output for Automation
```bash
am node list --json
am diagnose cluster --output ./cluster-report.json
```

---

## 3. Distribution Packages (`V-1.0.5`)

| Package | Platform | Contents |
| :--- | :--- | :--- |
| **`am-v1.0.5-linux-x64.zip`** | Linux `x86_64` | Single-file `am`, `install-am.sh`, settings & docs |
| **`am-v1.0.5-win-x64.zip`** | Windows `x64` | Single-file `am.exe`, `install-am.ps1`, settings & docs |
| **`aarkam/aarkam.am:v1.0.5`** | Docker (`linux/amd64`) | Containerized `am` CLI & interactive REPL |

> Full SHA-256 checksums are published in [`SHA256SUMS.txt`](./SHA256SUMS.txt).
