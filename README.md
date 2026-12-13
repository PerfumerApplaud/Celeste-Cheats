# Celeste‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-9333ea?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-dc2626?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-1d4ed8?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

*Version 2.3.0* – A versatile, community‑driven toolkit for extending the gameplay experience in **Celeste**.

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started – Installation Guide](#getting-started---installation-guide)
3. [How to Use – Quick‑Start Examples](#how-to-use---quick‑start-examples)
4. [Configuration Options – Full Reference Table](#configuration-options---full-reference-table)
5. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
6. [Contributing to the Project](#contributing-to-the-project)
7. [License & Legal Information](#license--legal-information)
8. [Acknowledgements & Community Resources](#acknowledgements--community-resources)

---

## Overview

**Celeste‑Cheats** is an open‑source utility that empowers players to customise their experience in the indie platformer *Celeste* without altering the original game files. The project provides a set of runtime modules that can be toggled, parameterised, or combined to create new challenges, accessibility aids, or experimental play styles.

Key design goals include:

* **Safety first** – All modifications are applied in memory at runtime; the original executable and assets remain untouched.
* **Modular architecture** – Each feature lives in its own self‑contained module, making it easy to enable only the parts you need.
* **Cross‑platform support** – The toolkit runs on Windows, macOS, and Linux, leveraging the same core code base.
* **Extensible API** – Advanced users can write their own modules in C# or Lua and plug them into the framework.

The repository contains the core engine, a collection of ready‑made modules, documentation, and a test suite that validates behaviour on the three major operating systems.

---

## Getting Started – Installation Guide

Below is a step‑by‑step walkthrough for installing **Celeste‑Cheats** on a fresh system. The process assumes you already have a legitimate copy of *Celeste* installed via Steam, GOG, or the Epic Games Store.

### 1. Prerequisites

| Component | Minimum version | Why it’s needed |
|-----------|----------------|-----------------|
| .NET 6.0 SDK | 6.0.300 | Provides the runtime for the toolkit and enables building from source. |
| Git | 2.30+ | Required for cloning the repository. |
| Visual Studio Code (optional) | 1.80+ | Helpful for editing configuration files and extending the project. |
| A supported operating system (see Compatibility Matrix) | – | The toolkit runs on Windows 10+, macOS 12+, and major Linux distributions. |

> **Note:** On Windows, you may need to enable *Developer Mode* to allow the injection of the toolkit into the game process. On macOS and Linux, the `chmod +x` command may be required for the launcher script.

### 2. Clone the Repository

Open a terminal (or PowerShell on Windows) and execute:

```bash
git clone https://github.com/yourusername/Celeste-Cheats.git
cd Celeste-Cheats
```

### 3. Build the Project

If you prefer to use the pre‑compiled binaries, skip to step 4. Otherwise, compile the source to ensure you have the latest fixes:

```bash
dotnet restore
dotnet build -c Release
```

The resulting binaries will appear in `./bin/Release/net6.0/`.

### 4. Install the Launcher

The launcher is a small script that injects the toolkit into the running Celeste process. Copy it to a location that is convenient for you, for example:

```bash
# Windows (PowerShell)
Copy-Item .\bin\Release\net6.0\CelesteCheats.dll "$env:USERPROFILE\Documents\Celeste\Mods\CelesteCheats.dll"
Copy-Item .\scripts\launch.ps1 "$env:USERPROFILE\Desktop\Launch Celeste with Cheats.ps1"

# macOS / Linux
cp ./bin/Release/net6.0/CelesteCheats.dll ~/Library/Application\ Support/Celeste/Mods/
cp ./scripts/launch.sh ~/bin/launch-celeste-cheats
chmod +x ~/bin/launch-celeste-cheats
```

### 5. Verify the Installation

Run the launcher script. If everything is set up correctly, you will see a small overlay in the top‑right corner of the game window indicating that **Celeste‑Cheats** is active.

```bash
# Windows PowerShell
.\launch.ps1

# macOS / Linux
launch-celeste-cheats
```

If the overlay does not appear, consult the **Troubleshooting** section of the documentation (located in `docs/troubleshooting.md`) or open an issue on GitHub.

---

## How to Use – Quick‑Start Examples

The toolkit is driven by a JSON configuration file named `cheats-config.json`. By default it lives in the same directory as the DLL. Below are three practical examples that illustrate common use‑cases.

### Example 1 – Unlimited Stamina

```json
{
 "modules": {
    "StaminaBooster": {
      "enabled": true,
      "maxStamina": 9999
    }
 }
}
```

*What it does:* The player’s stamina meter will never deplete, allowing continuous dashing and climbing.

*How to activate:* Save the file, restart Celeste via the launcher, and the effect takes place instantly.

### Example 2 – Ghost Mode (Non‑Destructive Exploration)

```json
{
 "modules": {
    "GhostMode": {
      "enabled": true,
      "opacity": 0.5,
      "collision": false
    }
 }
}
```

*What it does:* The character becomes semi‑transparent and passes through solid platforms, which is useful for level design testing or speed‑run practice.

*Toggle on‑the‑fly:* Press **F9** while the game is running to toggle Ghost Mode without editing the config file.

### Example 3 – Custom Speedrun Timer

```json
{
 "modules": {
    "Timer": {
      "enabled": true,
      "displayPosition": "bottom-left",
      "precision": "0.01"
    }
 }
}
```

*What it does:* A high‑precision timer appears on screen, tracking the total play time and optionally splitting on chapter transitions.

*Exporting results:* After finishing a run, press **Ctrl+Shift+T** to write a `run-report.json` file to the `Reports/` folder.

### Advanced Usage – Scripting with Lua

For users who want to go beyond the built‑in modules, the toolkit includes an embedded Lua interpreter. Create a file named `custom.lua` in the `Scripts/` folder:

```lua
-- Example: Randomly invert gravity every 30 seconds
local timer = 0
function onUpdate(dt)
    timer = timer + dt
    if timer >= 30 then
        invertGravity()
        timer = 0
    end
end
```

Enable the script by adding the following to `cheats-config.json`:

```json
{
 "scripts": {
    "custom.lua": {
      "enabled": true
    }
 }
}
```

The Lua API provides functions such as `setHealth`, `teleport(x, y)`, and `spawnEntity(name, x, y)`. Full API documentation is available in `docs/lua-api.md`.

---
