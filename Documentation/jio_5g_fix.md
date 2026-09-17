# Fixing Jio 5G not working with Custom ROMs

> **Issue found on:** AC2001 (Indian variant).
> 
> **Root cause:** Jio fails to connect 5G network primarily due to baseband/RIL firmware mismatch or corruption. Flashing the correct base firmware (specifically OxygenOS 12.1 build `F.24`) resolves the issue.

Below are three progressive methods ordered from **least invasive (easiest)** to **complete restore (advanced)**. If a method does not resolve the issue, proceed to the next one.

---

## 📑 Table of Contents
- [Prerequisites & Precautions](#%EF%B8%8F-prerequisites--precautions)
- [Method 1: Flash Modem / RIL Firmware](#-method-1-flash-modem--ril-firmware)(Easy)
- [Method 2: Clean Re-flash via OxygenOS 12.1](#-method-2-clean-re-flash-via-oxygenos-121)(Moderate)
- [Method 3: EDL flashing and gradual update to Oxygen OS 12.1](#-method-3-edl-flashing--gradual-update-to-oxygen-os-121)(Hard)
- [Credits](#-credits)

---

## ⚠️ Prerequisites & Precautions
- **Device:** OnePlus Nord (`avicii`) - AC2001 (Indian variant)
- **Battery:** At least 50% charge recommended.
- **Backup:** Always perform a full backup of internal storage, especially before executing Methods 2 and 3.
- **Tools:** Working Fastboot/ADB setup, custom recovery (e.g., OrangeFox / TWRP), and a Windows PC (for EDL Method 3).

---

## 🔹 Method 1: Flash Modem / RIL Firmware
*Quickest fix; does not wipe your current ROM or data.*

**Guide Author:** Sreeshankar K

### Steps:
1. **Download Firmware:**  
   Head over to the [Flashable firmware XDA thread](https://xdaforums.com/t/firmware-flashable-firmware-modem-baseband-ril-oneplus-nord-avicii.4432439/) and download the standalone **Modem / RIL firmware** specifically for **`11 F.24 AC01DA`**.
   > **Note:** Ensure you only download version `11 F.24 AC01DA`.
2. **Boot to Recovery:**  
   Reboot your phone into your custom recovery (PitchBlack / OrangeFox / TWRP).
3. **Flash Zip:**  
   Transfer the zip to your device storage (or use ADB sideload/OTG) and flash it.
4. **Reboot & Verify:**  
   Boot back into your custom ROM and check if Jio 5G network registers and functions properly.

---

## 🔹 Method 2: Clean Re-flash via OxygenOS 12.1
*Recommended if Method 1 fails or base partitions are partially corrupted.*

**Guide Author:** Sreeshankar K

### Steps:
1. **Download OOS 12.1 Full Zip:**  
   Download the latest **OxygenOS 12.1 (Build `F.24`)** full update package using the [Oxygen Updater](https://play.google.com/store/apps/details?id=com.arjanvlek.oxygenupdater) app from Google Play Store.
2. **Flash OOS 12.1:**  
   Boot to custom recovery and follow standard recovery flashing procedures from [here](https://github.com/OnePlus-Nord-OSS-Development/.github/blob/main/Documentation/flash_oos121_via_custom_recovery.md).
3. **First Boot & Verification:**  
   - Boot completely into OxygenOS 12.1.
   - Set up your SIM card and verify that **Jio 5G is connecting and working**.
4. **Return to Custom ROM:**  
   - Once verified, boot back into recovery.
   - Flash your preferred custom ROM.
   - Perform a **Format Data** (`yes`) to prevent encryption/storage conflicts.
   - Reboot to system.

---

## 🔹 Method 3: EDL flashing & gradual update to Oxygen OS 12.1
*Recommended if both Method 1 & 2 fail.*

**Guide Author:** Diptesh Chakraborty

### Required Downloads:
- Qualcomm EDL USB Drivers ([QDLoader 9008](https://qdloader9008.com/))
- OnePlus Nord MSM Download Tool ([OxygenOS 10.5.11 package](https://onepluscommunityserver.com/list/Unbrick_Tools/OnePlus_Nord/India_AC01DA/Q/OnePlus_Nord_India_OxygenOS_10.5.11.zip))
- Custom recovery
- Custom ROM.

---

### Step-by-Step Guide:

#### 1. Device Preparation & Backup
- Perform a complete factory reset on your device.
- Back up all essential files to an external PC.

#### 2. Restore back to OxygenOS 10.5.11
- Full MSM download tool video tutorial:
<div align="left">
  <a href="https://www.youtube.com/watch?v=JIPqHRcme3M">
    <img src="https://i3.ytimg.com/vi/JIPqHRcme3M/maxresdefault.jpg" width="350px" alt="Watch the video" />
  </a>
</div>

#### 3. The Upgrade Path
1. Once restored, boot into OxygenOS 10.
2. Progressively perform system updates step-by-step through OTA until you reach **OxygenOS 12.1 (`F.24`)**.
3. Verify mobile network connectivity and 5G functionality on OOS 12.1.

#### 5. Re-flash Custom ROM
1. Unlock bootloader, and install/boot **custom recovery** via fastboot:
   ```bash
   fastboot flash recovery recovery.img
   # Or to boot the recovery:
   fastboot boot recovery.img
   ```
2. Boot into custom recovery.
3. Flash your preferred custom ROM.
4. Perform **Format Data** (`Format Data` &rarr; type `yes`).
5. Reboot to System and enjoy working Jio 5G!

---

## 🤝 Credits
- [Sreeshankar K](https://github.com/sreeshankark) – Methods 1 & 2
- [DocSniper](https://xdaforums.com/m/doc-sniper.3288532) - Flashable firmware zip (Creator)
- [TechFibre](https://www.youtube.com/@TechFibre) - MSM download tool video tutorial
- **Diptesh Chakraborty** (@ Telegram) – Method 3 (EDL Restoration Workflow)
