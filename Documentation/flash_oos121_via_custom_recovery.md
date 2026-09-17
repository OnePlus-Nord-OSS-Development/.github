# Flashing OxygenOS 12.1 OTA package via Custom Recovery

A concise and safe guide for flashing official OxygenOS 12.1 OTA package using custom recovery (e.g., Pitchblack / Orangefox / TWRP) using pre- and post-installation scripts.

---

## ⚠️ Prerequisites & Disclaimer

- **Backup Your Data:** Formatting data is mandatory in this process. Back up all crucial personal files off-device before proceeding.
- **OOS12.1 OTA zip**: Download using [OxygenUpdater](https://play.google.com/store/apps/details?id=com.arjanvlek.oxygenupdater).
- **Battery:** Ensure your device is charged to at least 50%.
- **Custom Recovery:** Make sure you are booted into a supported custom recovery environment containing the pre-installed helper scripts (`pre_oos_flash.sh` and `post_oos_flash.sh`).
- *Disclaimer: Modifying firmware carries risks. Follow each instruction carefully.*

---

## 📋 Step-by-Step Installation Guide

### Step 1: Pre-Flash Preparation
1. Boot your device into custom recovery.
2. Navigate to **Terminal**.
3. Execute the pre-flash preparation script:
   ```sh
   sh /system/bin/pre_oos_flash.sh
   ```
4. Done.

---

### Step 2: Flash the OOS12.1 OTA Package
1. Return to the main menu and select **Install**.
2. Locate and select your **OOS12.1 OTA zip** package.
3. Swipe to confirm flashing.

> ℹ️ **Notice on Error:**  
> During installation, you may encounter the error:  
> `kPostinstallError`  
> **This is expected behavior.** Simply ignore this error and proceed to the next step.

---

### Step 3: Post-Flash Configuration
1. Return to **Terminal**.
2. Execute the post-flash configuration script:
   ```sh
   sh /system/bin/post_oos_flash.sh
   ```
3. Done.

---

### Step 4: Format Data
1. Navigate to **Wipe** &rarr; **Format Data**.
2. Type `yes` and confirm to format the userdata partition.

---

### Step 5: Switch Slot & Reboot
1. Navigate to **Reboot** (or **Slot Selection** menu depending on recovery).
2. Manually change the active slot to the **updated slot** (e.g., if you were on Slot A, switch to Slot B, or vice-versa).
3. Select **Reboot System**.

---

## ❓ FAQ & Troubleshooting

- **Why did I see `kPostinstallError`?**  
  OxygenOS OTA update packages expect stock post-installation binaries. Custom recoveries bypass or flag this exit code, which is handled cleanly by the `post_oos_flash.sh` script.
- **Bootloop after restart?**  
  Ensure you formatted data via `yes` (not just standard wipe) and that you properly toggled to the slot where the update was flashed.
