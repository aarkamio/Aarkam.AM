# Aarkam AM CLI — Sovereign Fabric Management Container (`v1.0.5`)

[![Version](https://img.shields.io/badge/version-v1.0.5--GA-blue.svg?style=for-the-badge&logo=semver)](https://github.com/aarkamio/Aarkam.AM)
[![Docker Image](https://img.shields.io/badge/docker-aarkam%2Faarkam.am%3Av1.0.5-2496ED.svg?style=for-the-badge&logo=docker)](https://hub.docker.com/r/aarkam/aarkam.am)
[![Rokka Fabric](https://img.shields.io/badge/Rokka-v1.0.5-008080.svg?style=for-the-badge)](https://hub.docker.com/r/aarkam/aarkam.rokka)
[![Abodi Agent](https://img.shields.io/badge/Abodi-v1.0.5-008080.svg?style=for-the-badge)](https://hub.docker.com/r/aarkam/aarkam.abodi)
[![Kdouja Engine](https://img.shields.io/badge/Kdouja-v1.0.7-purple.svg?style=for-the-badge)](https://hub.docker.com/r/aarkam/aarkam.kdouja)
[![Architecture](https://img.shields.io/badge/arch-linux%2Fx64-333333.svg?style=for-the-badge&logo=linux)](https://hub.docker.com/r/aarkam/aarkam.am)

Official container image for **Aarkam AM CLI (`v1.0.5`)** — the unified administrative CLI and interactive REPL shell for the **Aarkam Sovereign Storage Fabric**. Manage cluster topology, offline license activation, certificate verification, node lifecycle, S3 storage, and hardware diagnostics across **Rokka (`v1.0.5`)**, **Abodi (`v1.0.5`)**, and **Kdouja (`v1.0.7`)**.

> **Full CLI Reference & Use Cases:** See [**COMMAND_GUIDE.md**](./COMMAND_GUIDE.md) for all 26 command groups, flags, exit codes, and end-to-end production playbooks.

---

## 1. Quick Start

```bash
docker pull aarkam/aarkam.am:v1.0.5
# or latest
docker pull aarkam/aarkam.am:latest
```

---

## 2. Usage Modes

### A. Interactive REPL Shell Mode

Launch the interactive `am>` shell with live cluster context and tab completion:

```bash
docker run --rm -it \
  -v aarkam_am_state:/root/.aarkam \
  -v $(pwd):/workspace \
  -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" \
  aarkam/aarkam.am:v1.0.5
```

```text
Aarkam Fabric Management Interface [V-1.0.5]
Connected to: https://rokka-coordinator.aarkam:57774

am> auth login --username <operator-username>
am> cluster status
am> node list
am> diagnose cluster
```

### B. One-Shot Command Execution Mode

Pass any `am` command directly for CI/CD, scripting, or air-gapped administration:

```bash
# Check CLI version and help
docker run --rm aarkam/aarkam.am:v1.0.5 --version
docker run --rm aarkam/aarkam.am:v1.0.5 --help

# Authenticate operator session (persisted in mounted volume)
docker run --rm -it \
  --network aarkam-net \
  -v aarkam_am_state:/root/.aarkam \
  -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" \
  aarkam/aarkam.am:v1.0.5 auth login --username <operator-username>

# Query cluster status and node fleet
docker run --rm \
  --network aarkam-net \
  -v aarkam_am_state:/root/.aarkam \
  -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" \
  aarkam/aarkam.am:v1.0.5 cluster status

# Inspect and verify Aarkam-issued node mTLS certificates (read-only)
docker run --rm \
  --network aarkam-net \
  -v aarkam_am_state:/root/.aarkam \
  -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" \
  aarkam/aarkam.am:v1.0.5 cert list

# Run full cluster or node diagnostics
docker run --rm \
  --network aarkam-net \
  -v aarkam_am_state:/root/.aarkam \
  -e ROKKA_COORDINATOR_URL="https://rokka-coordinator.aarkam:57774" \
  aarkam/aarkam.am:v1.0.5 diagnose node <NODE_CODE>
```

---

## 3. Ecosystem Compatibility (`v1.0.5`)

| Component | Version / Tag | Container Image |
| :--- | :---: | :--- |
| **Aarkam AM CLI** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.am:v1.0.5` |
| **Aarkam Rokka** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.rokka:v1.0.5` |
| **Aarkam Abodi** | **`v1.0.5`** (`latest`) | `aarkam/aarkam.abodi:v1.0.5` |
| **Aarkam Kdouja** | **`v1.0.7`** (`latest`) | `aarkam/aarkam.kdouja:v1.0.7` |

---

## 4. Environment Variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `ROKKA_COORDINATOR_URL` | `https://rokka-coordinator.aarkam:57774` | Target Rokka Coordinator endpoint |
| `ROKKA_GATEWAY_URL` | `https://rokka-gateway.aarkam:57772` | Target Rokka Gateway endpoint |
| `DOTNET_CLI_TELEMETRY_OPTOUT` | `1` | Keeps container 100% air-gapped and zero-egress |

---

## 5. Persistent Volumes

| Container Path | Purpose |
| :--- | :--- |
| `/root/.aarkam` | Operator session state and CLI configuration |
| `/workspace` | Working directory for `.arkbundle` files, reports, and exports |
| `/etc/aarkam` | Global CLI configuration (`appsettings.json`) |
