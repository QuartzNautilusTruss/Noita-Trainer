# Noita‑Trainer

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0f766e?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

*Empowering players with a robust, configurable training framework for Noita.*

---

## Overview

**Noita‑Trainer** is an open‑source, community‑driven project that provides a flexible, scriptable environment for players who wish to experiment with Noita’s mechanics, test new strategies, or simply enjoy a more controlled gameplay experience. Built with extensibility in mind, the trainer offers a clean API, a modular architecture, and a set of ready‑to‑use modules that can be combined, extended, or replaced to suit any play style.

The repository contains the core engine written in C++/Lua, a collection of example scripts, comprehensive documentation, and a suite of automated tests that ensure reliability across Windows and Linux platforms. Whether you are a seasoned modder looking to prototype a new spell system, a researcher interested in procedural generation, or a casual player who wants to practice difficult sections without the frustration of permanent loss, Noita‑Trainer provides the tools you need while respecting the original game’s design philosophy.

---

## Key Features

- **Full‑featured API** – Access player stats, world state, entity properties, and spell casting functions through a well‑documented Lua interface.
- **Modular Architecture** – Core functionality is split into independent modules (e.g., *Input Manager*, *State Tracker*, *Visualization Layer*). Modules can be enabled, disabled, or replaced without recompiling the whole project.
- **Live Reloading** – Edit Lua scripts while the game is running; changes are applied instantly, allowing rapid iteration and immediate feedback.
- **Cross‑Platform Support** – Tested on Windows 10/11 and major Linux distributions (Ubuntu, Fedora, Arch). Build scripts for both MSVC and GCC/Clang are provided.
- **Configurable Profiles** – Define multiple profiles (e.g., *Speedrun*, *Practice*, *Exploration*) with separate settings for health, mana, inventory, and environmental parameters. Switch profiles on the fly via a hotkey or command line.
- **Integrated UI Overlay** – An optional ImGui‑based overlay displays real‑time statistics, active modules, and a console for executing Lua commands without leaving the game.
- **Extensive Logging** – All trainer actions are logged to a rotating file system with timestamps, facilitating debugging and reproducibility of experiments.
- **Automated Test Suite** – Unit tests for core components and integration tests that simulate typical gameplay scenarios. Continuous Integration (CI) pipelines run on each pull request.
- **Documentation & Samples** – Over 30 example scripts demonstrate common use‑cases such as infinite mana, custom spell generators, and deterministic world seeds.
- **Community‑First Licensing** – Distributed under the permissive MIT License, encouraging contributions, forks, and commercial use while preserving credit to the original authors.

---

## Configuration

### 1. Repository Layout

```
Noita-Trainer/
├─ src/ # C++ source files (engine, bindings)
├─ lua/ # Core Lua scripts and example modules
├─ config/ # Default configuration files (YAML)
│ ├─ trainer.yml # Global trainer settings
│ └─ profiles/ # Individual profile definitions
├─ docs/ # Markdown documentation, API reference
├─ tests/ # Unit and integration test suites
├─ CMakeLists.txt # Build configuration for CMake
└─ README.md # This file
```

### 2. Global Settings (`config/trainer.yml`)

| Setting | Type | Default | Description |
|------------------------|---------|---------|-------------|
| `log_level` | string | `info` | Minimum severity to write to the log (`debug`, `info`, `warn`, `error`). |
| `enable_overlay` | bool | `true` | Toggles the ImGui overlay at startup. |
| `overlay_opacity` | float | `0.85` | Transparency of the overlay (0.0 – 1.0). |
| `lua_path` | string | `lua/` | Base directory for loading Lua modules. |
| `hotkey.toggle_overlay`| string | `F12` | Keyboard shortcut for showing/hiding the overlay. |
| `profile.default` | string | `standard` | Name of the profile loaded on launch. |

### 3. Profile Definition (`config/profiles/<name>.yml`)

Each profile can override any global setting and specify gameplay parameters:

```yaml
name: speedrun
health: 100
mana: 300
inventory:
 - wand: "wand_001"
 - potion: "potion_healing"
world_seed: 123456789
flags:
 infinite_mana: true
 god_mode: false
```

### 4. Custom Module Loading

Modules are Lua scripts placed in `lua/modules/`. To load a module, add its name to the `modules` list in `trainer.yml`:

```yaml
modules:
 - "modules/input_manager.lua"
 - "modules/state_tracker.lua"
 - "modules/custom_spell_generator.lua"
```

The trainer will resolve the path relative to the `lua_path` entry.

---

## Usage

### Prerequisites

| Dependency | Minimum Version | Installation Notes |
|------------|----------------|--------------------|
| CMake | 3.15+ | `sudo apt-get install cmake` (Linux) or download from https://cmake.org |
| Git | any | Required for cloning the repository. |
| Visual Studio 2019/2022 (Windows) **or** GCC/Clang (Linux) | N/A | Ensure C++17 support. |
| Noita (Steam) | 2022‑09‑15 or later | The trainer attaches to the running Noita process. |
| OpenGL 3.3+ | N/A | Required for the overlay rendering. |

### Step‑by‑Step Guide

1. **Clone the Repository**

   ```bash
 git clone https://github.com/yourusername/Noita-Trainer.git
 cd Noita-Trainer
   ```

2. **Initialize Submodules (if any)**

 The project may include optional third‑party libraries as git submodules.

   ```bash
 git submodule update --init --recursive
   ```

3. **Configure the Build**

 Create a dedicated build directory and run CMake:

   ```bash
 mkdir build && cd build
 cmake .. -DCMAKE_BUILD_TYPE=Release
   ```

 - On Windows, you can add `-G "Visual Studio 17 2022"` to generate a VS solution.
 - On Linux, the default Makefiles are generated.

4. **Compile**

   ```bash
 cmake --build . --config Release --parallel
   ```

 The resulting binary (`NoitaTrainer.exe` or `NoitaTrainer`) will appear in the `build/bin` folder.

5. **Prepare Configuration**

 - Edit `config/trainer.yml` if you wish to change global defaults.
 - Create or modify profiles in `config/profiles/`.
 - Add any custom Lua modules to `lua/modules/` and reference them in `trainer.yml`.

6. **Launch Noita**

 Start Noita normally from Steam or your preferred launcher. Allow the game to reach the main menu before proceeding.

7. **Start the Trainer**

 Run the compiled trainer executable. It will automatically locate the running Noita process, inject the Lua runtime, and apply the default profile (or the one specified with `--profile <name>`).

   ```bash
 ./NoitaTrainer --profile speedrun
   ```

 Optional command‑line flags:

 - `--no-overlay` – disables the UI overlay.
 - `--log-level <level>` – overrides the log level for this session.

8. **Interact via the Overlay**

 - Press **F12** (or the hotkey defined in the config) to toggle the overlay.
 - Use the *Modules* tab to enable/disable individual modules.
 - The *Console* tab accepts Lua commands; for example, `player:SetHealth(999)` instantly adjusts health.

9. **Live Reload Scripts**

 While the trainer is active, edit any Lua file under `lua/`. The next time the overlay refreshes (or when you press **Ctrl+R**), the modified script is reloaded without restarting the game.

10. **Shut Down**

    Close the overlay or press **Esc** in the trainer console to detach cleanly. All logs are flushed, and Noita continues running unaffected.

---
