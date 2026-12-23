# TITAN T249 (v2.5.49) — Android APK (AAR)

TITAN **T249 / v2.5.49 GOVERNOR ROUTING** as a **self-contained Android APK**.

- Full modular Flask engine (numpy, pandas, flask, waitress) via **Chaquopy**
- Data locked to **Internal Storage / AAR**
- Server port **9567** (no conflict with previous Titan APKs)
- Completely new app icon & logo
- TTT hard-lock unlocked at build time

## Build APK

1. Upload `T249.zip` to the **root** of this repository
2. Go to **Actions** → **Build Titan T249 AAR APK** → **Run workflow**
3. Wait ~15–25 min
4. Download the APK from **Artifacts** or the **Release**

## Install

1. Uninstall any previous Titan app with the same package if needed
2. Install the APK
3. Grant **All files access** (Android 11+)
4. Wait 30–90 seconds for the engine to boot
5. Data & logs: `/storage/emulated/0/AAR/`
