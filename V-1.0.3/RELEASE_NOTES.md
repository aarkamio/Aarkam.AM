# Aarkam Sovereign Cloud & Tier 1 Storage Substrate
# Standalone AM CLI Release Notes (Version V-1.0.3-GA)

| Release Metadata | Specification |
| :--- | :--- |
| **Release Version** | `V-1.0.3-GA (General Availability)` |
| **Release Date** | November 2026 |
| **Product Line** | Aarkam Sovereign Enterprise Cloud & Control Plane CLI |
| **Classification** | Official Engineering GA Release Notes |
| **Compliance Level** | Saudi NCA ECC-2:2024, NCA CSCC-1:2023, FIPS 140-3 Zero-Trust Architecture |
| **Target Distribution** | Zero-Egress Air-Gapped Datacenters (Linux x64, Windows Server x64, OCI Container) |
| **Verification Baseline** | 184 / 184 Automated Tests Passing (100% Pass Rate) |

---

## 1. Executive Summary

**Aarkam Distributed Control Plane CLI (`am`) Version V-1.0.3-GA** is a production-hardening release delivering centralized, stack-trace-free error handling across all 28 CLI domains, complete removal of insecure demo/dev authentication bypass paths, strict session token validation in the local credential vault, bundled cross-platform production installer scripts (`install-am.ps1` and `install-am.sh`), and upgraded **.NET 10.0 / gRPC 2.85.0** dependencies aligned with **Rokka v1.0.3-GA** and **Abodi v1.0.3-GA**.

---

## 2. What's New in Version V-1.0.3-GA

### 2.1 Centralized CLI Error Boundary (`CliErrorHandler`)
- **Zero Raw Stack Traces to Operators**: `CommandTreeBuilder` now wraps every command and subcommand action via `CliErrorHandler.WrapCommandTree(root)`, guaranteeing that unhandled exceptions (gRPC connectivity errors, TLS/authentication failures, timeouts, socket errors, invalid input) never leak raw `.NET` stack traces.
- **Deterministic Exit Codes & Structured Output**: Translates exceptions into deterministic `ExitCodes` and renders concise `[✗]` diagnostics in table mode or structured `ErrorEnvelope` payloads in JSON/YAML output modes.
- **Clean Console Logging**: Simplified Serilog console output template to suppress noisy exception dumps while preserving structured file logging.
- **Unit Test Coverage**: Added dedicated `CliErrorHandlerTests` covering gRPC, network, authentication, and structured envelope formatting.

### 2.2 Zero-Trust Authentication & Credential Vault Hardening
- **Eliminated Dev/Demo Bypass Paths**: Permanently removed `--insecure-dev-bypass`, `AM_INSECURE_DEV_BYPASS`, and `AM:DemoMode` fallback authentication from `Program.cs` and `PersistentAuthService`, enforcing authoritative cluster authentication on every protected command.
- **Strict Token Validation (`FileCredentialsStore`)**: Refuses to persist empty or unverified `demo_token_*` tokens and automatically purges any legacy/invalid tokens on load.
- **Consistent Command Handler Error Hygiene**: Hardened error reporting across `abodi`, `cluster`, `diagnose`, `kdouja`, `kv`, `license`, `mon`, `node`, `object`, `rebalance`, `s3`, and `volume` command handlers.
- **Unified Node Identifier (`node-code`) & Enrollment Tier (`--tier`)**: Standardized all node-targeted commands and documentation on `node-code` / `--node-code` (replacing `node-id`), and added optional `--tier` (defaulting to `SAT`) on `am node token create` to align with Abodi commissioning workflows.

### 2.3 Production Installer Packaging & Release Alignment
- **Bundled Installers**: Both `am-v1.0.3-win-x64.zip` and `am-v1.0.3-linux-x64.zip` now include their respective production installer scripts (`install-am.ps1` / `install-am.sh`) alongside standalone binaries, `appsettings.json`, `LICENSE`, `INSTALLATION_GUIDE.md`, and `RELEASE_NOTES.md`.
- **Dependency Alignment**: Upgraded to **.NET 10.0**, `Grpc.Net.Client 2.85.0`, `Google.Protobuf 3.36.2`, `Microsoft.Extensions.* 10.0.11`, and `System.CommandLine 2.0.11`; removed direct local `Ahmodi` project references in favor of the Rokka client/contracts boundary.
- **Clean Version Strings**: Enabled `IncludeSourceRevisionInInformationalVersion=false` so `am --version` cleanly outputs `V-1.0.3`.

---

## 3. Official Standalone Distribution Artifacts

| Artifact File | Architecture | Contents | Description |
| :--- | :---: | :--- | :--- |
| **`am-v1.0.3-win-x64.zip`** | Windows x64 | `am.exe`, `install-am.ps1`, `appsettings.json`, `INSTALLATION_GUIDE.md`, `RELEASE_NOTES.md`, `LICENSE` | Standalone single-file binary & installer for Windows Server 2022/2025 and Windows 10/11 |
| **`am-v1.0.3-linux-x64.zip`** | Linux x64 | `am`, `install-am.sh`, `appsettings.json`, `INSTALLATION_GUIDE.md`, `RELEASE_NOTES.md`, `LICENSE` | Standalone single-file binary & installer for Ubuntu, Debian, RHEL, Rocky, and AlmaLinux |
| **`SHA256SUMS.txt`** | All | Cryptographic SHA-256 checksums of all release packages | Integrity verification manifest |
| **`aarkam/aarkam.am:v1.0.3`** | OCI Container (Linux x64) | Production-hardened container image with standalone `am` binary & interactive REPL | Docker Hub distribution |

---

## 4. Verification Evidence & Quality Assurance

All 184 automated unit and integration tests pass with a 100% pass rate on .NET 10.0 (`Release` configuration):

```text
=== TEST EXECUTION SUMMARY ===
   AM.CLI.Tests  Total: 184, Errors: 0, Failed: 0, Skipped: 0, Not Run: 0
   Pass Rate:    100%
   Status:       Certified Production Ready (V-1.0.3-GA)
```
