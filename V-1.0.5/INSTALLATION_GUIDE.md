# Aarkam AM CLI Installation & Quick-Start Guide (`V-1.0.5`)

This guide provides clear, step-by-step instructions for installing, configuring, and verifying **Aarkam AM CLI `v1.0.5`** (`am` / `am.exe`) on **Linux (`x86_64`)**, **Windows (`x64`)**, and **Docker**.

All release archives are **self-contained single-file `.NET 10` binaries** — no separate `.NET` runtime download or internet access is required.

---

## 1. Prerequisites

- **Architecture:** 64-bit `x86_64` / `amd64`
- **OS:** Ubuntu 22.04/24.04 LTS, Debian 12+, RHEL/Rocky/AlmaLinux 9+, or Windows 10/11 / Windows Server 2022/2025 (`x64`)
- **Target Cluster:** Reachable **Aarkam Rokka Coordinator (`v1.0.5`)** on port `57774`

> **Security Note:** The AM CLI installation scripts (`install-am.sh` and `install-am.ps1`) are pure binary deployment scripts with zero security or cryptographic logic in shell.

---

## 2. Linux Installation (`install-am.sh`)

### Step 1: Verify & Extract the Release Archive
```bash
sha256sum -c SHA256SUMS.txt
unzip am-v1.0.5-linux-x64.zip -d am-install
cd am-install
chmod +x install-am.sh
```

### Step 2: Run the Installer
```bash
# System-wide installation to /usr/local/bin/am (recommended)
sudo ./install-am.sh --source ./am --coordinator-url "https://rokka-coordinator.aarkam:57774"

# Non-root user installation to ~/.local/bin/am
./install-am.sh --user-only --source ./am
```

### Step 3: Verify Installation
```bash
am --version
am --help
```

### Linux Installer Options (`install-am.sh`)

| Option | Default | Description |
| :--- | :--- | :--- |
| `--source <path>` | Current directory | Path to `am` binary, extracted directory, or `am-v1.0.5-linux-x64.zip` |
| `--install-dir <path>` | `/usr/local/bin` | Target directory for the `am` executable |
| `--coordinator-url <url>` | `https://rokka-coordinator.aarkam:57774` | Default Rokka Coordinator endpoint written to `appsettings.json` |
| `--user-only` | Off | Install to `~/.local/bin` without requiring `sudo` |

---

## 3. Windows Installation (`install-am.ps1`)

### Step 1: Verify & Extract the Release Archive
```powershell
Get-FileHash .\am-v1.0.5-win-x64.zip -Algorithm SHA256
Expand-Archive -Path .\am-v1.0.5-win-x64.zip -DestinationPath .\am-install
cd .\am-install
```

### Step 2: Run the Installer
```powershell
# System-wide install to C:\Program Files\Aarkam\AM (run PowerShell as Administrator)
.\install-am.ps1 -CoordinatorUrl "https://rokka-coordinator.aarkam:57774"

# Non-admin per-user install to %LOCALAPPDATA%\Aarkam\AM
.\install-am.ps1 -UserOnly
```

The installer automatically prepends the install folder to your `PATH` and notifies open shells.

### Step 3: Verify Installation
```powershell
am --version
am --help
```

### Windows Installer Parameters (`install-am.ps1`)

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `-SourcePath` | Script directory | Path to extracted directory or `am-v1.0.5-win-x64.zip` |
| `-InstallDir` | `C:\Program Files\Aarkam\AM` *(Admin)* or `%LOCALAPPDATA%\Aarkam\AM` *(User)* | Target directory for `am.exe` and `appsettings.json` |
| `-CoordinatorUrl` | `https://rokka-coordinator.aarkam:57774` | Default Rokka Coordinator endpoint |
| `-UserOnly` | Off | Install for the current user without requiring Administrator elevation |

---

## 4. First-Time Configuration & Login

```bash
# 1. Point AM CLI to your Rokka Coordinator
am config set --endpoint "https://rokka-coordinator.aarkam:57774"

# 2. (Optional) Inspect & apply offline cluster activation bundle
am cluster fingerprint
am license inspect --bundle ./cluster.arkbundle
am license apply --bundle ./cluster.arkbundle

# 3. Sign in as an operator
am auth login --username <operator-username>

# 4. Verify cluster health & storage nodes
am cluster status
am node list
am diagnose cluster
```

---

## 5. Docker Usage

See [`DOCKER_README.md`](./DOCKER_README.md) for interactive REPL and one-shot containerized usage.

---

## 6. Upgrading from Earlier Versions

1. Download and verify `am-v1.0.5-linux-x64.zip` or `am-v1.0.5-win-x64.zip`.
2. Re-run `install-am.sh` (Linux) or `install-am.ps1` (Windows). Existing operator sessions and configuration files are preserved automatically.
3. Verify the upgrade with `am --version`.
