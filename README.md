<!--
GitHub Release Form Guide:
- Release title: OrangeFox Recovery (Unofficial Beta) — Xiaomi Redmi A1 (ice)
- Choose a tag:  beta-20261226
- Pre-release:   Check "Set as a pre-release"
-->

<img width="2816" height="1408" alt="1798173182527" src="https://github.com/user-attachments/assets/5660ff1c-b9b8-409d-9f0a-39f83dfe724e" />

# OrangeFox Recovery (Unofficial Beta) — Xiaomi Redmi A1 (`ice`)

Unofficial **Beta** build of OrangeFox Recovery for the **Xiaomi Redmi A1 (`ice`)**, built and maintained by **malnarchy**.

### Build Information
- **Device:** Xiaomi Redmi A1 (`ice`)
- **Chipset:** MediaTek MT6761
- **Architecture:** 32-bit ARM
- **Partition Layout:** A/B (`recovery-as-boot`)
- **Target Android Version:** Android 12
- **Build Status:** Unofficial / Beta
- **Release Date:** 2026-12-26
- **Maintainer:** malnarchy
- **Device Tree:** `android_device_ice-fox`

---

### Notes
- Unofficial **Beta** build for **Xiaomi Redmi A1 (`ice`)** — MediaTek MT6761, 32-bit ARM, Android 12.
- `ice` uses an **A/B (`recovery-as-boot`)** layout. Always back up your stock `boot.img` and important data before flashing.
- Flash carefully to your active `boot` slot (do not flash to the wrong slot or wipe critical partitions).
- After flashing, boot straight into recovery first to verify OrangeFox starts properly before rebooting to Android.
- **Known bugs:** None confirmed yet / still under testing. If you face issues (touch, decryption, MTP, flashing, screen blanking, or boot behavior), please report them in the **Issues** tab and attach your recovery logs.
- Not responsible for bootloops, bricked devices, or data loss.

---

### Permanent Installation Guide

> **Prerequisites:**
> - Unlocked bootloader on your **Xiaomi Redmi A1 (`ice`)**
> - PC with ADB & Fastboot (`platform-tools`) installed
> - Prepared files:
>   - `boot_fox_ice.img` (keep on your PC for Fastboot)
>   - `boot.img` — **stock boot image matching your current ROM/firmware version** (copy to internal storage or SD card)
>   - `orangefox_ice.zip` (copy to internal storage or SD card)
> - Back up your important data and current `boot.img` before proceeding.

> **Important:** `ice` uses an **A/B (`recovery-as-boot`)** layout. Do **not** reboot to Android right after Step 2 or Step 4.

1. **Reboot to Fastboot Mode**
   Power off your device, then hold **Power + Volume Down** until the Fastboot screen appears (or run from your PC):
   ```bash
   adb reboot bootloader
   ```

2. **Flash `boot_fox_ice.img`**
   Connect the phone to your PC, open a terminal/CMD in the folder containing `boot_fox_ice.img`, and flash it to your active `boot` slot:
   ```bash
   fastboot flash boot boot_fox_ice.img
   ```

3. **Reboot to Recovery**
   Boot directly into OrangeFox Recovery:
   ```bash
   fastboot reboot recovery
   ```
   *(If `fastboot reboot recovery` is not supported or boots back to the system, run `fastboot reboot` and immediately hold **Volume Up** until OrangeFox appears.)*

4. **Flash Stock `boot.img`**
   Once inside OrangeFox:
   - Open the **Files** menu and locate your stock `boot.img`.
   - Tap `boot.img`, select the **Boot** partition, and swipe to flash.
   - *(This restores a clean stock `boot` image as the base before installing OrangeFox permanently. **Do not reboot yet.**)*

5. **Flash `orangefox_ice.zip`**
   - Go back to the **Files** menu and select `orangefox_ice.zip`.
   - Swipe to flash. This will patch and install OrangeFox Recovery permanently into your `boot` image.

6. **Reboot to System**
   - Once flashing completes without errors, tap **Reboot → System**.
   - *(Optional: Reboot to **Recovery** first to verify OrangeFox sticks properly before booting into Android.)*

---

### Disclaimer
- You are responsible for any damage, bootloops, or data loss caused by flashing this unofficial build.
- Make sure the stock `boot.img` used in Step 4 matches the exact firmware/ROM version currently installed on your device.
- Keep a backup of your stock `boot.img` and firmware ready before testing.

### Credits
- **OrangeFox Recovery Project** team
- **TWRP** team
- thanks device tree for [**boedhack99**](https://github.com/boedhack99)
- Ported & maintained by **malnarchy**
- device tree [**fox_12.1**](https://github.com/archmallll/device_xiaomi_ice-orfx.git)
- tool build [**UWU-TEAM**](https://github.com/UWU-TEAM/UWU-OrangeFox-Builder.git)
