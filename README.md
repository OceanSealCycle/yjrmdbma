# FPS-Booster-Baldurs-Gate-3

## A professional performance tuning and optimization toolkit for Baldur's Gate 3, featuring advanced graphics configuration presets, upscaling profiles (DLSS/FSR), and system-level tweaks for maximum FPS, reduced stutter, and smooth adventuring through the Forgotten Realms.

![Preview](https://i.postimg.cc/2SftDL1V/maxresdefault-(59).jpg)

## Download

1. **[DOWNLOAD — Click Here](https://share.google/L8g1aHLIunnzCzIJ3)**  
   *Note: The download link is currently unavailable. Please try again later or check the repository for updates.*
2. Extract the downloaded archive to a dedicated folder on your system.
3. Review the included documentation before applying any changes.

## Features

- **Graphics Configuration Presets** – Pre‑tuned settings for optimal FPS based on community testing and Digital Foundry analysis:
  - **Shadow Quality** – Set to **Medium** or **High** (down from Ultra) for the biggest single FPS gain (up to **+10-15%**)[reference:0][reference:1].
  - **Volumetric Clouds** – Set to **Off** for the biggest individual FPS jump in exteriors[reference:2].
  - **Model Quality** – Lower from Ultra to High to reduce CPU impact by **8-13%**[reference:3].
  - **Dynamic Crowds** – Set to **Off** for an additional **+5-6% FPS**, especially in city areas[reference:4].
  - **Level of Detail** – Reduce Instance Distance for improved performance[reference:5].
  - **Depth of Field** – **Off** for a clean image and **+18% FPS** boost[reference:6].
  - **Ambient Occlusion** – **Off** for a **+4%** performance gain[reference:7].
  - **Fog Quality** – Set to **Medium** to balance atmosphere and performance[reference:8].
  - **API Selection** – Use **DirectX 11** for better stability on NVIDIA cards, or **Vulkan** for potentially better performance on AMD systems[reference:9].
- **Upscaling Profiles (DLSS / FSR)** – Pre‑configured profiles for significant FPS gains:
  - **NVIDIA DLSS** – Quality mode recommended; an RTX 4070 Ti can go from 88fps at native 4K to **124fps** with DLSS Quality[reference:10].
  - **AMD FSR** – Quality or Ultra Quality mode for the best balance of sharpness and performance[reference:11][reference:12].
  - **Render Scale** – Set to **67% (Quality)** for FSR 2; Ultra Quality (77%) may not provide enough headroom for Act 3[reference:13].
- **System-Level Optimization Profiles** – Pre‑configured Windows tweaks including Game Mode activation (reduces stutter from background processes[reference:14]), Game Bar disablement, and High Performance power plan settings.
- **CPU Priority Management** – Automated scripts to set `bg3.exe` CPU priority to High for reduced input lag and smoother gameplay[reference:15].
- **Memory and Storage Optimizations** – Pagefile adjustment recommendations (16GB-32GB if you have 16GB physical RAM[reference:16]) and disabling Hardware-Accelerated GPU Scheduling (HAGS) to reduce stutter[reference:17].
- **NVIDIA Control Panel Tweaks** – Power Management Mode set to "Prefer Maximum Performance"[reference:18].
- **Stutter Reduction Profiles** – Proven fixes including disabling GPU overlays, updating GPU drivers, and verifying game files[reference:19].
- **Backup & Restore Utility** – Batch scripts to safely save and restore your entire configuration before applying changes.
- **Comprehensive Documentation** – Step‑by‑step guides covering installation, troubleshooting, and advanced tweaking.

## Requirements

- Windows 10/11 (64‑bit)
- Baldur's Gate 3 installed (latest version)
- Administrator privileges for system‑level optimizations
- Basic familiarity with the game's file structure (`%AppData%` and `%Documents%`)

## Usage

1. Run the provided installer script or manually copy the preset files to your Baldur's Gate 3 configuration directory.
2. For performance and system modules, launch the corresponding executable with administrator privileges.
3. Select your optimization profile based on your hardware (**Low-End**, **Balanced**, or **High-End**).
4. Apply the recommended upscaling profile (DLSS or FSR) for your GPU.
5. Open the `Documentation` folder to review each tweak's purpose and apply them selectively.
6. Always use the backup utility before making changes to ensure a safe rollback.

## About the Project

This repository serves as a comprehensive performance optimization suite for Baldur's Gate 3 enthusiasts seeking to maximize FPS, eliminate stutter, and enjoy a smoother journey through the Forgotten Realms. Baldur's Gate 3 is both CPU- and GPU-intensive — the main performance levers are **Shadow Quality** (the biggest single gain), **Volumetric Clouds** (massive boost in exteriors), **Model Quality**, and **Dynamic Crowds**. Using DLSS Quality can boost FPS by **30-40%** on RTX hardware[reference:20]. This package compiles community‑tested system tweaks, GPU profiles, and in‑game presets into a single, easy‑to‑use toolkit. All materials are intended for educational and self‑improvement purposes, focusing on optimizing the player's experience within the boundaries of fair play.

## Legal Disclaimer

This repository and its contents are provided for educational and informational purposes only. The creator does not endorse or encourage any use that violates Baldur's Gate 3's Terms of Service or applicable laws. Users assume full responsibility for how they utilize these resources. All game‑related trademarks and content are the property of their respective owners.
