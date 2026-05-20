# 💾 Installation Guide

Welcome to the official setup guide for Toast Revised. Depending on how you want to manage your game instance, choose one of the three exclusive deployment methods below.

---

## 🟢 Method 1: Modrinth Launcher (`.mrpack`)
*Exclusive to Modrinth. Recommended for the fastest automated setup and native launch scaling.*

1. **Download the File:** Grab the official `Toast-Revised-[Version].mrpack` exclusively from our [Modrinth Versions Page](https://modrinth.com/modpack/toast-revised/versions).
2. **Open Your Launcher:** Launch the **Modrinth App**, **Prism Launcher**, or **ATLauncher**.
3. **Import the Pack:**
   * *Modrinth App:* Click **Create Instance** > **From File** and select the downloaded `.mrpack`.
   * *Prism Launcher:* Click **Add Instance** > **Import** > **Browse** and select the `.mrpack`.
4. **Launch & Play:** The launcher will automatically read the index manifest, download all approved utility mods, inject the custom `YOSBR` asset profiles, and set up your game instantly.

---

## 🟠 Method 2: CurseForge App (`.zip`)
*Exclusive to CurseForge. Recommended if you prefer using the standard CurseForge ecosystem.*

1. **Download the File:** Grab the latest official distribution zip exclusively from our [Curseforge Version Page](https://curseforge.com/minecraft/modpacks/toast-revised/files). *(Note: This file contains only a manifest index, not the raw mod files).*
2. **Open CurseForge:** Launch the **CurseForge App** on your PC.
3. **Import the Profile:**
   * Look at the top navigation bar and select **Create Custom Profile**.
   * Instead of typing a name, click the **Import** hyperlink text at the top of the pop-up window.
   * Direct the file explorer to your downloaded CurseForge `.zip` profile.
4. **Automatic Compilation:** CurseForge will read our project index tracker, automatically install the correct version of **Fabric**, pull all correct mod versions from their CDN, and construct your instance.

---

## 🔵 Method 3: GitHub Manual Source Archive (`.zip`)
*Exclusive to [Github Release Page](https://github.com/Adventurehkus/Toast-Revised/releases). Recommended for vanilla launcher users, MultiMC, or manual profile builders. This standalone archive includes our raw config directories, custom scripts, options, and server configurations.*

### 🛠️ Prerequisites
Before extracting the files, ensure you have created a clean, standalone **Fabric** profile matching the Minecraft version of the release you downloaded.

### 📂 Archive Contents Overview
Inside this GitHub-exclusive archive, you will find the following core directories and structures:
* `mods/` — Core performance overhauls and utility tools.
* `resourcepacks/` — Pre-mapped visual, immersive, and 3D geometry assets.
* `shaderpacks/` — Cinematic performance light pipelines (`Complementary Reimagined`).
* `config/` — Fine-tuned hardware scaling and mod setting profiles.
* `options.txt` — Pre-loaded controls, interface scales, and rendering defaults.
* `servers.dat` — Our community multiplayer configurations pre-mapped to your multiplayer list.

### ⚙️ Manual Deployment Steps
1. **Locate Your Directory:** Open your launcher's instance folder, or open your default system game path:
   * **Windows:** Press `Win + R`, type `%appdata%\.minecraft`, and hit Enter.
2. **Backup Existing Data:** If you are overwriting an existing active profile, make a backup copy of your personal `saves/` or `options.txt` files first.
3. **Extract & Merge:** Extract the contents of the GitHub source `.zip` directly into your target game or instance folder. 
   * Allow your operating system to safely merge directories and **overwrite** files if prompted (this ensures our custom configuration profiles, `servers.dat`, and optimized `options.txt` map correctly).
4. **Boot Up:** Start your launcher, verify your profile is set to boot the correct version of **Fabric**, and hit Play!

---

### 💡 Peak Performance Checklist
To get the absolute smoothest frame pacing out of your fresh installation, verify these parameters on first boot:
* **RAM Allocation:** Allocate between **4 GB and 8 GB** in your launcher settings.
* **GPU Detection:** Hit `F3` in-game to verify Minecraft is utilizing your dedicated performance GPU rather than integrated system graphics.