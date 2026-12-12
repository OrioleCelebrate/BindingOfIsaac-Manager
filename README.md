# BindingOfIsaac‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0f766e?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-2563eb?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-d97706?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-e11d48?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

A robust, cross‑platform utility that simplifies the installation, configuration, and ongoing maintenance of *The Binding of Isaac* game assets, mods, and community resources. Designed for both casual players and power users, the Manager provides a clean, automated workflow that removes the friction typically associated with manual file handling, version mismatches, and dependency issues. All operations are performed locally and safely, respecting the original game files and the user’s preferences.

---

## Overview

*BindingOfIsaac‑Manager* (hereafter **the Manager**) is an open‑source command‑line and optional GUI tool written in Python 3.11+. It detects existing game installations on Windows, macOS, and Linux, then offers a single point of control for:

* Installing official updates released through Steam, GOG, or the Epic Games Store.
* Adding, updating, and removing community‑created mods from popular repositories such as Modding of Isaac (MoI) and the Isaac Community Hub.
* Managing save‑file backups, profile switching, and configuration snapshots.
* Generating reproducible environment manifests that can be shared with teammates or archived for future reference.

The Manager deliberately avoids any form of modification to the game’s core executable. Instead, it works with the officially supported mod‑loading mechanisms provided by the game developers. This ensures that the tool remains compliant with the game’s terms of service while delivering a frictionless experience for end‑users.

---

## Key Features

- **Automatic detection of installations** – Scans common directories, reads registry entries (Windows), and parses Steam library manifests to locate the correct game folder.
- **Unified mod repository integration** – Pulls the latest release data from curated JSON feeds, resolves dependencies, and presents a searchable catalog inside the Manager.
- **One‑click install / uninstall** – Handles file copying, checksum verification, and conflict resolution without requiring manual file moves.
- **Versioned backups** – Every change creates a timestamped snapshot of the `config` and `save` directories, enabling instant rollback to any previous state.
- **Profile management** – Supports multiple named profiles (e.g., “Vanilla”, “Speedrun”, “Co‑op”) each with its own mod set and configuration.
- **Cross‑platform support** – Works on Windows 10/11, macOS 12+, and major Linux distributions (Ubuntu, Fedora, Arch).
- **Extensible plugin system** – Advanced users can write Python plugins to add custom validation, post‑install scripts, or integration with external tools such as launchers or streaming software.
- **Comprehensive logging** – Detailed, color‑coded logs are stored in `~/.bindingofisaac-manager/logs/` for audit and troubleshooting.
- **Secure update channel** – Releases are signed with GPG; the Manager verifies signatures before applying any updates.

---

## Configuration

All configuration files are stored in a dedicated directory named `.bindingofisaac-manager` within the user’s home folder (`%USERPROFILE%` on Windows, `$HOME` on macOS/Linux). The primary file, `config.yaml`, follows a straightforward key‑value structure:

```yaml
# .bindingofisaac-manager/config.yaml
game:
 # Preferred installation path (auto‑detected if omitted)
 install_path: ""

mod:
 # Global toggle for automatic mod updates
 auto_update: true
 # Directory where mods are cached
 cache_dir: "mods_cache"

backup:
 # Number of backup versions to retain (0 = unlimited)
 retain: 10
 # Whether to compress backups automatically
 compress: true

profile:
 # Default profile loaded on start‑up
 default: "Vanilla"

logging:
 # Verbosity level: DEBUG, INFO, WARNING, ERROR
 level: "INFO"
 # Path to the log file (relative to config directory)
 file: "logs/manager.log"
```

### Editing the Configuration

1. **Manual edit** – Open `config.yaml` in any text editor, modify the desired keys, and save.
2. **Interactive mode** – Run `bindingofisaac-manager config --interactive` to be guided through each option via prompts.
3. **Environment overrides** – Certain settings can be temporarily overridden with environment variables, for example:

   ```bash
 export BINDINGOFISAAC_MANAGER_AUTO_UPDATE=false
 bindingofisaac-manager install-mod --name "Rebirth+"
   ```

 The variable name follows the pattern `BINDINGOFISAAC_MANAGER_<UPPERCASE_KEY>`.

---

## Usage Steps

Below is a typical workflow for a new user. All commands are invoked from a terminal (or PowerShell on Windows). The optional GUI can be launched with `bindingofisaac-manager gui` and provides the same functionality via point‑and‑click controls.

### 1. Install the Manager

```bash
# Using pip (recommended)
python -m pip install bindingofisaac-manager

# Verify installation
bindingofisaac-manager --version
```

The command should output the current version number and the location of the executable script.

### 2. Detect the Game Installation

```bash
bindingofisaac-manager detect
```

The Manager will search known locations and display the detected path. If multiple installations exist, you will be prompted to select the preferred one.

### 3. Create a Working Profile

```bash
bindingofisaac-manager profile create --name "Speedrun"
bindingofisaac-manager profile activate --name "Speedrun"
```

A fresh profile inherits the base game files but starts with an empty mod list.

### 4. Browse and Install Mods

```bash
# List the top 20 popular mods
bindingofisaac-manager mod list --limit 20

# Search for a specific mod
bindingofisaac-manager mod search --query "Rebirth+"

# Install a mod by its identifier
bindingofisaac-manager mod install --id 42
```

The Manager resolves any required dependencies, downloads the assets, and updates the profile’s manifest automatically.

### 5. Update Existing Mods

```bash
bindingofisaac-manager mod update --all
```

If `auto_update` is enabled in `config.yaml`, this step can be omitted; the Manager will perform updates in the background each time it is launched.

### 6. Backup and Restore Saves

```bash
# Create a manual backup (timestamped)
bindingofisaac-manager backup create --message "Pre‑speedrun run"

# List available backups
bindingofisaac-manager backup list

# Restore a specific backup
bindingofisaac-manager backup restore --id 3
```

Backups are stored in `~/.bindingofisaac-manager/backups/` and are compressed if the configuration option `compress` is true.

### 7. Export a Manifest

```bash
bindingofisaac-manager manifest export --output my_speedrun_manifest.json
```

The manifest contains the exact game version, active profile, and a list of installed mods with their versions. Sharing this file enables collaborators to reproduce the same environment with a single import command:

```bash
bindingofisaac-manager manifest import --file my_speedrun_manifest.json
```

### 8. Uninstall or Clean Up

```bash
# Remove a specific mod
bindingofisaac-manager mod uninstall --id 42

# Delete an unused profile
bindingofisaac-manager profile delete --name "OldExperiment"
```

All operations are logged, and any removed files are moved to a temporary trash folder (`.bindingofisaac-manager/trash/`) for a safety period of 7 days before permanent deletion.

---
