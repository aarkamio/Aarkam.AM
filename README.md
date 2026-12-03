# Aarkam AM CLI — Sovereign Storage Fabric Control Plane CLI (`v1.0.5`)

[![Version](https://img.shields.io/badge/version-am--v1.0.5-blue.svg?style=for-the-badge&logo=semver)](https://github.com/aarkamio/Aarkam.AM)
[![Docker Image](https://img.shields.io/badge/docker-aarkam%2Faarkam.am%3Av1.0.5-2496ED.svg?style=for-the-badge&logo=docker)](https://hub.docker.com/r/aarkam/aarkam.am)
[![Rokka Fabric](https://img.shields.io/badge/Rokka-v1.0.5-008080.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Rokka)
[![Abodi Agent](https://img.shields.io/badge/Abodi-v1.0.5-008080.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Abodi)
[![Kdouja Engine](https://img.shields.io/badge/Kdouja-v1.0.7-purple.svg?style=for-the-badge)](https://github.com/aarkamio/Aarkam.Kdouja)
[![Platform](https://img.shields.io/badge/Platform-Linux%20x64%20%7C%20Windows%20x64-333333.svg?style=for-the-badge&logo=linux)](https://github.com/aarkamio/Aarkam.AM)

**Aarkam AM CLI (`v1.0.5`)** (`am` / `am.exe`) is the unified administrative command-line tool and interactive REPL shell for operating the **Aarkam Sovereign Storage Fabric**. Built as a single self-contained binary with zero runtime dependencies, `am` orchestrates **Rokka (`v1.0.5`)**, **Abodi (`v1.0.5`)**, and **Kdouja (`v1.0.7`)** clusters in 100% air-gapped environments.

> **v1.0.5 Documentation:** [Complete Commands Guide](./COMMAND_GUIDE.md) · [Installation Guide](./V-1.0.5/INSTALLATION_GUIDE.md) · [Docker Deployment Guide](./DOCKER_README.md) · [v1.0.5 Release Notes](./V-1.0.5/RELEASE_NOTES.md) · [Checksums](./V-1.0.5/SHA256SUMS.txt)

---

## Key Capabilities

- **Unified Node-Code Experience**: Consistent `<node-code>` addressing across `cluster`, `node`, `volume`, `diagnose`, `repair`, `maintenance`, `rebalance`, and `abodi` commands.
- **Seamless Session Authentication**: Sign in once with `am auth login` and run commands seamlessly across Rokka Coordinator, Rokka Gateway, and Abodi nodes.
- **Offline License Activation & Inspection**: Inspect and apply AarkamCP `.arkbundle` / `.arklic` activation packages (`am cluster fingerprint`, `am license inspect`, `am license apply`).
- **Deep Cluster & Hardware Diagnostics**: Real-time health scorecards, Raft quorum checks, network probes, bitrot audits, and Abodi S.M.A.R.T. diagnostics (`am diagnose`, `am abodi`).
- **Read-Only Certificate Verification**: Inspect and verify Aarkam-issued node mTLS certificates (`am cert list`, `am cert inspect`, `am cert verify`).
- **Interactive REPL & Automation Output**: Supports interactive shell mode plus `--json`, `--yaml`, `--csv`, `--ndjson`, and `--table` output formats for automation pipelines.

---

## Ecosystem Compatibility (`v1.0.5`)

| Component | Version | Service / Container |
| :--- | :---: | :--- |
| **Aarkam AM CLI** | **`v1.0.5`** | `am` / `aarkam/aarkam.am:v1.0.5` |
| **Aarkam Rokka** | **`v1.0.5`** | `Aarkam.Rokka` & `Aarkam.Rokka.Gateway` / `aarkam/aarkam.rokka:v1.0.5` |
| **Aarkam Abodi** | **`v1.0.5`** | `Aarkam.Abodi` / `aarkam/aarkam.abodi:v1.0.5` |
| **Aarkam Kdouja** | **`v1.0.7`** | `KdoujaServer` / `aarkam/aarkam.kdouja:v1.0.7` |

---

## Quick Start

### Linux x64
```bash
sha256sum -c SHA256SUMS.txt
unzip am-v1.0.5-linux-x64.zip -d am-install
cd am-install && chmod +x install-am.sh
sudo ./install-am.sh --source ./am
```

### Windows x64
```powershell
Expand-Archive -Path .\am-v1.0.5-win-x64.zip -DestinationPath .\am-install
cd .\am-install
.\install-am.ps1
```

### Docker
```bash
docker pull aarkam/aarkam.am:v1.0.5
docker run --rm -it -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" aarkam/aarkam.am:v1.0.5
```

---

## Common Operator Commands

> **Full Reference & Operational Playbooks:** See [**COMMAND_GUIDE.md**](./COMMAND_GUIDE.md) for all **26 command groups**, every subcommand, option, alias, exit code, and 9 end-to-end production use-case playbooks (Day-0 air-gapped activation, node commissioning, planned maintenance & draining, incident triage, erasure coding migration, backup/restore, S3/KV operations, rolling upgrades, and CI/CD automation).

```bash
am --version
am auth login --username <operator-username>
am cluster status --detailed
am node list
am diagnose cluster
am cert list
am tenant inspect
```

---

## Release Archives (`V-1.0.5`)

- **Complete Commands Guide:** [`COMMAND_GUIDE.md`](./COMMAND_GUIDE.md) · [`V-1.0.5/COMMAND_GUIDE.md`](./V-1.0.5/COMMAND_GUIDE.md)
- **Linux x64:** `V-1.0.5/am-v1.0.5-linux-x64.zip` + `V-1.0.5/install-am.sh`
- **Windows x64:** `V-1.0.5/am-v1.0.5-win-x64.zip` + `V-1.0.5/install-am.ps1`
- **Integrity Manifest:** `V-1.0.5/SHA256SUMS.txt`
- **License:** See [`LICENSE`](./LICENSE)
