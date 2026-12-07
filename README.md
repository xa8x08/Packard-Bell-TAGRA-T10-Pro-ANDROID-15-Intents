ANDROID-15-Intents
# 🛠️ Packard Bell TARGA-F10PRO — Ultimate Android 15 Engineering Console

[![Android](https://img.shields.io/badge/Android-15%20(SDK%2035)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![SoC](https://img.shields.io/badge/SoC-Unisoc%20T7200%20%2F%20T606-0071C5?style=for-the-badge)](https://devcheck.app/devices/packard_bell/targa-f10pro)
[![Architecture](https://img.shields.io/badge/Arch-ARMv8.2--A%20(64--bit)-lightgrey?style=for-the-badge)](#0-device-intelligence--hardware-specifications)
[![Single File](https://img.shields.io/badge/Deployment-Single--File%20Offline%20HTML-orange?style=for-the-badge)](#quick-start)

A single-file, zero-dependency, offline-ready **Android Engineering, Diagnostics, and Field Service Console** built specifically for the **Packard Bell TARGA-F10PRO** (`targa-f10pro`). 

Designed for hardware technicians, firmware engineers, and power users, this console transforms a standard mobile browser into an interactive **one-click Intent, USSD/MMI, AOSP, GAPPS, and ADB/Fastboot command center**.

---

## ✨ Key Features

- **⚡ Zero-Dependency Single-File Architecture:** Pure HTML5, CSS3, and Vanilla JavaScript (`packard_bell_targa_f10pro_ultimate_engineering_console.html`). Works 100% offline directly from local storage (`file:///`) or hosted via GitHub Pages.
- **🚀 One-Click Android Intent Execution:** Dispatches native `intent:#Intent;...;end` URIs directly to the Android 15 `PackageManager`—no copy-pasting required to open hidden settings or system activities.
- **🪪 About Device & Developer Activation Suite:** Instant access to `DEVICE_INFO_SETTINGS` (Build Number, Android 15 version, Kernel, Baseband, IMEI/SIM status), `APPLICATION_DEVELOPMENT_SETTINGS` (Developer Options & USB Debugging), and Regulatory/OTA menus.
- **⚙️ 60+ Categorized AOSP Settings Launchers:** Filterable across *Network & Connectivity*, *System & Hardware*, *Apps & Permissions*, *Security & Privacy*, and *Display, Sound & UI*.
- **📦 Stock AOSP & Google Apps (GAPPS) Launchers:** Direct URI triggers for 20 stock AOSP apps (Dialer, Messages, Files/DocumentsUI, Camera, Contacts, Clock, Downloads) and 20 Google Mobile Services packages (Play Store, Play Services, Chrome, Gmail, Maps, Files by Google, Find My Device).
- **☎️ USSD, MMI & Unisoc Engineering Dialer Codes:** One-click `tel:` URI execution (with automatic `%23` encoding) for `*#06#`, AOSP Testing (`*#*#4636#*#*`), Unisoc/Spreadtrum Engineer Mode (`*#*#83781#*#*`), and hardware LCD/touch/sensor diagnostics.
- **🖥️ Copy-Ready ADB & Fastboot Field Console:** Pre-formatted diagnostic commands for `dumpsys`, `getprop`, `logcat`, `bugreport`, `screencap`, and bootloader inspection, paired with fault-finding playbooks and FRP/Recovery workflows.

---

## 📱 Target Hardware Profile (`targa-f10pro`)

| Specification | Details |
| :--- | :--- |
| **Manufacturer / Model** | Packard Bell `TARGA-F10PRO` (`targa-f10pro`) |
| **Operating System** | Android 15 (API Level 35 / VanillaIceCream) |
| **System on Chip (SoC)** | Unisoc T7200 / T606 (12 nm, ARMv8.2-A) |
| **CPU Topology** | Octa-Core: 6× Cortex-A55 (614–1612 MHz) + 2× Cortex-A75 (768–1612 MHz) |
| **GPU** | ARM Mali-G57 MP1 @ 650 MHz (Valhall, 1 CU) |
| **Display** | 10.10″ IPS LCD, 800 × 1280 px (WXGA), 149 dpi, 60 Hz |
| **Memory & Storage** | 6 GB RAM / 128 GB Internal Storage + microSDXC |
| **Cameras** | Rear: 13.1 MP (`4208×3120`) • Front: 5.0 MP (`2592×1944`) |
| **Battery** | 7000 mAh Li-Po |

---

## 🚀 Quick Start

### Option 1: Direct On-Device Usage (Offline)
1. Download `packard_bell_targa_f10pro_ultimate_engineering_console.html` to your Packard Bell TARGA-F10PRO.
2. Open the file using **Google Chrome** or **Android System WebView / HTML Viewer** (via *Files by Google* or *Downloads*).
3. Tap **Launch** or **Dial Now** on any card to invoke the corresponding Android activity or dialer code immediately.

### Option 2: Host via GitHub Pages
1. Fork or clone this repository.
2. Rename `packard_bell_targa_f10pro_ultimate_engineering_console.html` to `index.html` (or link directly to the file).
3. Enable **GitHub Pages** in your repository settings (`Settings → Pages → Deploy from branch`).
4. Bookmark the live URL on your test bench devices for instant browser access.

---

## 🧭 Console Modules Overview

| Section | Capabilities |
| :--- | :--- |
| **0. Device Intelligence** | Complete DevCheck-sourced SoC, CPU/GPU clock, display, camera, and sensor reference table. |
| **1. About Phone & Dev Mode** | Direct launchers for Build Number (7-tap Dev unlock), Developer Options, Regulatory info, and OTA updates. |
| **2. All AOSP Settings** | 60+ deep links including Wi-Fi IP settings, APN, USB Preferences, All Files Access, PiP, and Biometrics. |
| **3. Stock AOSP Apps** | Instant launchers for Dialer, SMS/MMS, DocumentsUI file picker, Downloads, Camera (Photo/Video), and Clock. |
| **4. Google Apps (GAPPS)** | Direct package/activity launchers and App Info inspectors for GMS, Play Store, Chrome, Maps, and more. |
| **5. USSD & Unisoc Codes** | Click-to-dial MMI codes including Unisoc Engineer Mode (`*#*#83781#*#*`) and AOSP Testing (`*#*#4636#*#*`). |
| **6. ADB Diagnostic Console** | 24 one-tap copy commands for thermal throttling, battery health, `meminfo`, `getprop`, and `SECRET_CODE` broadcasts. |
| **7. Fastboot Reference** | Bootloader variable inspection (`getvar all`), `fastbootd` userspace reboot, and recovery reboot commands. |
| **8. Recovery & Factory Reset** | Hardware key combo guide for Unisoc boot/recovery menus and Settings reset navigation. |
| **9. FRP & Account Recovery** | Pre-service account removal checklist and direct links to Google Account & Find My Device recovery portals. |
| **10. Custom URI Launcher** | Dynamic input fields to launch any custom package name, inspect its App Info, or fire raw Intent actions. |
| **11. Fault Playbooks** | Step-by-step triage guides for ADB authorization issues, battery drain, RAM pressure, and radio dropouts. |

---

## ⚠️ Technical & Security Disclaimer

- **Browser Sandbox Boundaries:** This console uses standard Android web-to-app URI schemes (`intent:#Intent;...;end` and `tel:`). Availability of specific hidden settings or engineering menus depends on the installed OEM firmware build and Android 15 intent-filter restrictions.
- **No Privilege Escalation:** A web page cannot grant root permissions, unlock a bootloader, or bypass hardware-backed Google Factory Reset Protection (FRP).
- **Engineering Mode Caution:** When accessing Unisoc Engineer Mode (`*#*#83781#*#*`), treat menus as **read-only diagnostics** unless following a verified OEM calibration procedure. Modifying NV/modem parameters or IMEI data can permanently disable cellular connectivity.

---

## 📄 License

This project is provided as an unofficial open-source diagnostic convenience utility for hardware technicians and Android enthusiasts. Not affiliated with Packard Bell or Google.
