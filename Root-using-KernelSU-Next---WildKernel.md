# 🌿 WildKernel Root Guide (KernelSU Next + SUSFS)

![Platform](https://img.shields.io/badge/Platform-OxygenOS-blue)
![Root Method](https://img.shields.io/badge/Root-KernelSU-green)
![Kernel](https://img.shields.io/badge/Kernel-WildKernel-purple)
![Module](https://img.shields.io/badge/Module-SUSFS-orange)
![Risk](https://img.shields.io/badge/Risk-Unlock%20Bootloader-red)

---

## ⚠️ Disclaimer

Rooting your device may:

- Void warranty
- Break OTA updates
- Cause bootloops or bricks
- Trip safety protections and banking app detection

👉 Proceed only if you understand the risks  
👉 Always keep firmware backups  

---

# 📑 Table of Contents

- [Overview](#-overview)
- [Requirements](#-requirements)
- [Reverting to Stock](#-reverting-to-stock)
- [Rooting Steps](#-rooting-steps)
- [Configuring SUSFS](#-configuring-susfs)
- [Advanced SUSFS Configuration](#-advanced-susfs-configuration)
- [Verification](#-verification)
- [Troubleshooting](#-troubleshooting)
- [Credits](#-credits)

---

# 📖 Overview

This guide explains how to root **OxygenOS devices** using:

- KernelSU Next
- WildKernel
- SUSFS root hiding module

This method provides:

✅ Systemless root  
✅ Kernel-based root (more stealth than Magisk in some cases)  
✅ Advanced detection bypass via SUSFS  

---

# 📌 Requirements

### Device Requirements
- OxygenOS (**Required**), No support for ColorOS as of now.
- Unlocked bootloader.
- USB debugging enabled

### PC Requirements
- ADB & Fastboot installed

### Files Required
- KernelSU Next APK
- WildKernel build for your device
- SUSFS module
-`init_boot.img` of your current firmware

---

# 🔄 Reverting to Stock

If you want to remove root or fix boot issues, flash: