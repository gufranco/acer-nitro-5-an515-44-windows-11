# Acer Nitro 5 AN515-44: Windows 11 Fix Guide

> Complete guide to install and run Windows 11 without freezes, BSODs, stuttering, or driver issues on the Acer Nitro 5 AN515-44 (AMD Ryzen 4600H/4800H + NVIDIA GTX 1650/1650 Ti).

Last updated: 2026-04-10

Acer abandoned this laptop. No Windows 11 drivers on the support page, no BIOS update with the AMD fTPM fix. The hardware is still good. This guide makes Windows 11 stable on it by disabling what is broken instead of trying to fix what Acer will not.

Follow the phases in order. Each builds on the previous one. Start with the clean install, then apply each phase sequentially.

## Table of Contents

1. [Phase 0: Clean Windows 11 Install](#phase-0-clean-windows-11-install)
2. [Phase 1: BIOS Configuration](#phase-1-bios-configuration)
3. [Phase 2: Windows Settings](#phase-2-windows-settings)
4. [Phase 3: Clean Driver Install](#phase-3-clean-driver-install)
5. [Phase 4: Block Windows Update Driver Overwrites](#phase-4-block-windows-update-driver-overwrites)
6. [Phase 5: Performance Tuning](#phase-5-performance-tuning)
7. [Phase 6: NitroSense Recovery](#phase-6-nitrosense-recovery)
8. [Phase 7: Hardware Upgrades](#phase-7-hardware-upgrades)
9. [Remaining Issues and Specific Fixes](#remaining-issues-and-specific-fixes)
10. [What These Changes Fix](#what-these-changes-fix)
11. [References](#references)

**Estimated total time:** 2-3 hours from a blank SSD to a fully configured, stable system.

---

## Phase 0: Clean Windows 11 Install

Start fresh. A clean install removes accumulated driver conflicts, corrupted services, and Acer bloatware. Since we are disabling fTPM in the BIOS, the standard Windows 11 installer will refuse to proceed. Rufus bypasses this.

### What you need

| Item | Details |
|------|---------|
| USB flash drive | 8 GB minimum, will be erased |
| Second USB drive (or a folder on the SSD) | For drivers to install after Windows setup |
| Windows 11 ISO | Download from https://www.microsoft.com/software-download/windows11 (select "Download Windows 11 Disk Image (ISO)") |
| Rufus | Download from https://rufus.ie (version 4.x or later) |
| Drivers | See the download list below |

### Download these drivers before starting

Save them to the second USB drive. You will need them after Windows is installed.

| Driver | Source |
|--------|--------|
| AMD Chipset | https://www.amd.com/en/support (search "Ryzen 4000 Series Mobile Processors") |
| NVIDIA GPU | https://www.nvidia.com/Download/index.aspx (GTX 1650 or 1650 Ti, Notebook, Windows 11 64-bit) |
| Realtek Audio | https://www.acer.com/us-en/support/product-support/Nitro_AN515-44 (Windows 10 section, works on 11) |
| WiFi / Bluetooth | Intel or Realtek manufacturer site (check Device Manager > Network adapters for your card model before wiping) |
| AMD RAID/AHCI (only if SSD is not detected during install) | Acer AN515-44 support page, under "Driver" section |

### Create the bootable USB with Rufus

1. Open Rufus.
2. Configure the main window:

| Setting | Value |
|---------|-------|
| Device | Your USB flash drive (double check, this will erase it) |
| Boot selection | Click **SELECT**, choose the Windows 11 ISO you downloaded |
| Image option | **Standard Windows 11 Installation** |
| Partition scheme | **GPT** |
| Target system | **UEFI (non-CSM)** |
| Volume label | Any name you want, e.g. "WIN11" |
| File system | **NTFS** (default) |
| Cluster size | Default |

3. Click **START**.

4. Rufus shows a "Windows User Experience" dialog with checkboxes. This is the critical step. Check these boxes:

| Checkbox | Check? | Why |
|----------|--------|-----|
| Remove requirement for 4GB+ RAM, Secure Boot and TPM 2.0 | **Yes** | We are disabling fTPM to fix the stutter bug. Without this, the installer blocks the installation. |
| Remove requirement for an online Microsoft account | **Yes** | Allows creating a local account during setup without needing internet. Keeps you offline during install so Windows does not auto-install bad drivers. |
| Create a local account with username: | **Yes** | Type your desired username here. Skips the Microsoft account screen entirely. |
| Disable data collection (Skip privacy questions) | **Yes** | Skips the privacy telemetry screens during setup. |
| Disable BitLocker automatic device encryption | **Yes** | We are disabling TPM, so BitLocker cannot work anyway. This prevents Windows from trying to enable it and failing. |

5. Click **OK**. Wait for Rufus to finish writing the USB.

### Install Windows 11

1. Plug in the bootable USB.
2. Restart the laptop, press **F12** immediately to open the boot menu.
3. Select the USB drive from the list.
4. The Windows installer starts. Select language and keyboard, click Next, click **Install now**.
5. Click "I don't have a product key" (the key is in the firmware, Windows activates automatically after connecting to the internet).
6. Select your Windows 11 edition (Home or Pro, match what was pre-installed).
7. Accept the license terms.
8. Choose **Custom: Install Windows only (advanced)**.
9. **Delete ALL existing partitions** on the target drive. Select the unallocated space and click Next. Windows creates the partitions it needs.
10. Wait for installation to complete. The laptop restarts several times.

**If the SSD is not detected in step 9:** click "Load driver", browse to the second USB with the AMD RAID/AHCI driver, select it. The SSD appears.

### First boot after install

Windows finishes setup with the local account you configured in Rufus. No Microsoft account screen, no privacy questions.

**Do not connect to the internet yet.** Proceed to Phase 1 (BIOS), then come back for Phase 3 (drivers) while still offline. This prevents Windows Update from installing bad drivers before you get the good ones in place.

---

## Phase 1: BIOS Configuration

This single phase eliminates the most problems. 15 minutes of work.

### Entering BIOS

1. Shut down completely (not restart).
2. Press the power button, immediately start tapping F2.

### Step 1: Load defaults

Press F9 to load optimized defaults. This clears any corrupted settings.

### Step 2: Set a Supervisor Password

Navigate to the **Security** tab. Select "Set Supervisor Password" and create one. Write it down. Without this password, TPM and Secure Boot options are hidden.

### Step 3: Apply these settings

**Main tab:**

Press **Ctrl+S** to reveal hidden options. Then:

| Setting | Set to | Why |
|---------|--------|-----|
| Fast Boot | **Disabled** | Causes black screen on boot, USB failures, Bluetooth loss, HDMI not detected after restart |
| Touchpad Mode | **Advanced** | Enables two-finger scroll, pinch-to-zoom, three-finger swipe. If the touchpad stops working entirely, come back and switch to Basic |
| Keyboard Backlight Timeout | **Disabled** | Stops the backlight from turning off after 30 seconds |

**Advanced tab:**

| Setting | Set to | Why |
|---------|--------|-----|
| Wake on LAN | **Disabled** | Drains battery while the laptop is shut down |
| USB Charge in Power Off | **Disabled** | Drains battery while the laptop is off |
| SVM (Virtualization) | **Enabled** | Required for WSL2, Docker, Android emulators. Only disable if it causes BSOD and you do not use virtualization |

**Security tab** (visible after setting the Supervisor Password):

| Setting | Set to | Why |
|---------|--------|-----|
| fTPM / TPM Device | **Disabled** | Eliminates micro-stuttering, audio crackling, and random 0.5-2 second freezes. This is the AMD fTPM bug that Acer never patched. See "What you lose" below |
| Secure Boot | **Enabled** | Keep on for normal use. Only disable temporarily for USB boot or Linux install |

**Boot tab:**

| Setting | Set to | Why |
|---------|--------|-----|
| Network Boot / PXE Boot | **Disabled** | Removes unnecessary boot delay from network boot attempts |

### Step 4: Save and exit

Press F10, confirm Yes.

### What you lose by disabling fTPM

| Feature lost | Impact |
|-------------|--------|
| Windows Hello PIN | Use password login instead |
| Windows Hello Fingerprint/Face | Use password login instead |
| BitLocker | Cannot encrypt the drive. If BitLocker is active, save your recovery key at https://account.microsoft.com/devices/recoverykey BEFORE disabling TPM |
| Windows 11 compliance check | Windows 11 still runs fine. No enforcement exists today |

Most users do not actively use any of these features. The stability gain is worth the trade-off.

---

## Phase 2: Windows Settings

Disable the Windows-side counterparts to the BIOS changes.

### Disable Fast Startup (mandatory)

The BIOS Fast Boot and Windows Fast Startup are different things. Disable both.

1. Open **Control Panel** (not Settings).
2. Click **Power Options**.
3. Click **Choose what the power buttons do**.
4. Click **Change settings that are currently unavailable**.
5. Uncheck **Turn on fast startup (recommended)**.
6. Click **Save changes**.

### Disable VBS (Virtualization-Based Security)

Windows 11 enables this by default. It reduces gaming performance by 5-25%.

1. Open Start, search for **Core isolation**.
2. Turn off **Memory integrity**.
3. Restart.

### Disable Game DVR and Game Bar

Background recording consumes CPU and disk.

1. Settings > Gaming > Game Bar > turn off.
2. Settings > Gaming > Captures > turn off "Record what happened".

### Disable unnecessary background activity

1. Settings > System > Notifications > turn off "Get tips and suggestions when using Windows".
2. Settings > Privacy & security > General > turn off all toggles.
3. Settings > Apps > Startup > disable everything you do not need on boot.

### Disable SysMain and Windows Search (if you have an HDD)

Only needed if the boot drive is a mechanical HDD. Skip if you have an SSD.

1. Press Win+R, type `services.msc`.
2. Find **SysMain**, right-click > Properties > Startup type: **Disabled** > Stop > OK.
3. Find **Windows Search**, same procedure.

---

## Phase 3: Clean Driver Install

One-time procedure. Takes 1-2 hours. Fixes BSODs, screen flickering, audio loss, and GPU crashes.

You should already have the drivers on your USB from Phase 0. You also need DDU (Display Driver Uninstaller) from wagnardsoft.com.

On a clean install, Windows has only generic drivers, so you can skip the DDU removal and go straight to installing. If you are fixing an existing installation instead of a clean install, remove old drivers first:

1. **Disconnect from the internet.** Disable WiFi, unplug Ethernet.
2. **Boot into Safe Mode:** Press Win+R, type `msconfig`. Boot tab > check "Safe boot" > Minimal. Restart.
3. **Run DDU:** Select GPU as device type. Select **AMD** first, click "Clean and restart". After reboot, run DDU again. Select **NVIDIA**, click "Clean and restart".
4. **Exit Safe Mode:** Press Win+R, type `msconfig`. Boot tab > uncheck "Safe boot". Restart.

### Install new drivers in this exact order

Stay offline during the entire installation.

| Order | Driver | Notes |
|-------|--------|-------|
| 1 | AMD Chipset | Handles the integrated GPU, USB controllers, and platform drivers |
| 2 | NVIDIA GPU | Choose "Custom" > check "Perform a clean installation" > uncheck GeForce Experience |
| 3 | Realtek Audio | From Acer's support page |
| 4 | WiFi / Bluetooth | From Intel or Realtek manufacturer site |
| 5 | Touchpad | From Acer's support page (only if gestures do not work after BIOS change) |

Restart after all drivers are installed.

### Configure NVIDIA for stability

1. Open NVIDIA Control Panel.
2. Manage 3D settings > Preferred graphics processor: **Auto-select**.
3. Power management mode: **Optimal power**.
4. In "Program Settings", set specific games to use the NVIDIA GPU. Do not force it globally.

### Disable AMD VariBright (fixes screen flickering)

1. Open AMD Radeon Settings (right-click desktop).
2. Navigate to Display.
3. Disable **Vari-Bright**.

If AMD Radeon Settings is not installed (chipset-only install), use the registry:
- Open `regedit`.
- Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000`.
- Set `PP_VariBrightFeatureControl` to `0`.

---

## Phase 4: Block Windows Update Driver Overwrites

Without this step, Windows Update will replace your working drivers with generic ones that cause instability. This is what makes the problems come back.

### Option A: Group Policy (Windows 11 Pro)

1. Press Win+R, type `gpedit.msc`.
2. Navigate to Computer Configuration > Administrative Templates > Windows Components > Windows Update > Manage Updates Offered from Windows Update.
3. Enable **Do not include drivers with Windows Updates**.

### Option B: Registry (Windows 11 Home)

1. Open `regedit`.
2. Navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`.
3. Create this key path if it does not exist.
4. Create a DWORD value named `ExcludeWUDriversInQualityUpdate` and set it to `1`.
5. Restart.

### Option C: Microsoft "Show or hide updates" tool

Download `wushowtool.exe` from Microsoft. Run it after each Windows Update to hide any driver updates that Windows wants to install.

After blocking driver updates, reconnect to the internet and run Windows Update for security patches.

---

## Phase 5: Performance Tuning

### Ensure games use the NVIDIA GPU

Windows 11 sometimes routes games through the AMD integrated GPU.

1. Settings > System > Display > Graphics.
2. Add your game's .exe file.
3. Click Options > select **High performance**.

### Reduce CPU thermals without hardware changes

1. Open "Edit power plan" > "Change advanced power settings".
2. Processor power management > Maximum processor state: set to **95%** for both battery and plugged in.
3. This prevents the CPU from hitting peak boost, dropping temperatures 5-10 degrees C with minimal performance loss.

### Ryzen Controller (optional, for heavy gaming)

Download from https://ryzencontroller.com/. Adjust:

| Setting | Default | Recommended |
|---------|---------|-------------|
| STAPM Limit | 35W | 25-30W |
| Fast Limit | 54W | 35-40W |

Lower values = lower temperatures. Adjust until you find a balance between heat and performance.

### Disable WiFi power management

1. Open Device Manager.
2. Network adapters > right-click WiFi adapter > Properties.
3. Power Management tab: uncheck "Allow the computer to turn off this device to save power".
4. Advanced tab: set "Roaming Aggressiveness" to **Lowest**.

### Disable USB power management

1. In Device Manager, expand Universal Serial Bus controllers.
2. For each USB Root Hub: Properties > Power Management > uncheck "Allow the computer to turn off this device to save power".

This fixes USB devices disconnecting randomly and Bluetooth disappearing after sleep.

---

## Phase 6: NitroSense Recovery

NitroSense breaks on Windows 11 due to corrupted service registrations. This procedure reinstalls it cleanly.

1. **Deep uninstall:** Download Revo Uninstaller (free). Find NitroSense, uninstall, let Revo scan and delete all leftover registry entries. Restart.

2. **Reset WMI repository.** Open Command Prompt as Administrator:
   ```
   winmgmt /resetrepository
   ```
   Restart.

3. **Reset performance counters.** Open Command Prompt as Administrator:
   ```
   lodctr /R
   ```

4. **Install Visual C++ prerequisites.** Download and install both x86 and x64 versions of all Visual C++ Redistributables (2015 through latest) from https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist.

5. **Install NitroSense.** Download from Acer's AN515-44 support page (Windows 10 section). Extract the archive. Find the "NitroSense V3.x" subfolder. Run the `.appxbundle` file. Restart.

If NitroSense still refuses to work, use **FanControl** (https://getfancontrol.com/) as an alternative for fan speed management.

---

## Phase 7: Hardware Upgrades

Optional but high-impact. These address root causes that software cannot fix.

### RAM: dual-channel (highest impact for AMD Ryzen)

Many AN515-44 units ship with a single 8 GB stick. This halves memory bandwidth, which directly hurts the AMD integrated GPU and overall system responsiveness.

- **Upgrade to:** 2x 8 GB or 2x 16 GB DDR4 3200 MHz SODIMM.
- **Slots:** 2 SODIMM slots, up to 64 GB total.
- **Confirmed compatible:** Crucial, Kingston, Corsair Vengeance.
- After installing, enter BIOS and verify speed is 3200 MHz. Some units default to 2666 MHz and need XMP enabled.

### SSD: replace HDD if present

If the boot drive is a mechanical HDD, upgrading to NVMe eliminates 100% disk usage at idle and transforms responsiveness.

- **Slots:** 2x M.2 2280 NVMe (PCIe Gen 3 x4) + 1x 2.5-inch SATA III bay.
- **Recommended:** Samsung 970 EVO Plus, WD Black SN770, Kingston NV2.

### Thermal paste: repaste after 1-2 years

Factory thermal paste dries out. Users report 10-17 degrees C drops after repasting.

- **Recommended paste:** Thermal Grizzly Kryonaut or Noctua NT-H2.
- **Disassembly guide:** https://laptopmedia.com/highlights/inside-acer-nitro-5-an515-44-disassembly-and-upgrade-options/
- While the laptop is open, clean dust from the fans and heatsink fins with compressed air.

### WiFi card: swap if persistently unstable

The M.2 WiFi card is replaceable. If the factory Realtek card causes constant disconnections, replace it with an **Intel AX200** or **AX210**. Better driver support, better stability. One screw, 5-minute swap.

---

## Remaining Issues and Specific Fixes

After completing Phases 1-5, most problems are gone. This section covers edge cases.

### Webcam not detected

1. Device Manager > View > Show hidden devices. Look under "Cameras". If grayed out, right-click > Enable.
2. If missing entirely: check BIOS for a camera toggle (Main or Advanced tab).
3. If still missing: open `regedit`, navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Media Foundation\Platform`. Create DWORD `EnableFrameServerMode`, set to `0`. Restart.
4. Last resort: uninstall all USB controllers in Device Manager and restart. The webcam uses an internal USB bus.

### Microphone picks up only static

1. Open Realtek Audio Console > Device advanced settings > try switching to "Headset" mode.
2. Press Win+R, type `mmsys.cpl` > Recording tab > right-click > Show disabled devices. Enable the microphone if it appears.

### HDMI external monitor not detected

The HDMI port is wired to the NVIDIA GPU. If the NVIDIA driver is properly installed (Phase 3), HDMI should work. If not:

1. Shut down completely, hold power button 60 seconds, connect HDMI, boot. Windows auto-detects on fresh boot.
2. Press Win+P > Duplicate > wait 5 seconds > Win+P > Extend.

### Hibernation keeps disabling itself

A background service is turning it off after each restart.

1. Enable it: open Command Prompt as Administrator, run `powercfg.exe /hibernate on`.
2. Find the culprit: open `msconfig` > Services > check "Hide all Microsoft services" > disable all > restart.
3. If hibernation stays on, re-enable services in groups to identify which one turns it off.

### Windows 11 feature update fails (error 0x80070001)

1. Uninstall all GPU drivers with DDU (Phase 3 steps).
2. Uninstall Realtek audio driver.
3. Attempt the update with generic drivers.
4. After the update completes, reinstall drivers following Phase 3.

If it still fails, mount the same ISO you used in Phase 0, run `setup.exe`, choose "Keep personal files and apps". This performs an in-place repair upgrade.

### Battery health check

Open Command Prompt as Administrator:
```
powercfg /batteryreport
```
Open the HTML report. Compare "Design Capacity" with "Full Charge Capacity". If full charge is below 35 Wh (60% of the 58.75 Wh design), the battery cells are degraded and replacement is the real fix.

---

## What These Changes Fix

Summary of every known AN515-44 Windows 11 issue and which phase eliminates it.

| Problem | Fixed by | Phase |
|---------|----------|-------|
| Black screen on boot | BIOS: Fast Boot off + Windows: Fast Startup off | 1 + 2 |
| Random micro-stuttering (0.5-2 second freezes) | BIOS: fTPM off | 1 |
| Audio crackling and popping | BIOS: fTPM off | 1 |
| USB ports not working after boot | BIOS: Fast Boot off | 1 |
| Battery drain while laptop is off | BIOS: Wake on LAN off + USB Charge off | 1 |
| Bluetooth disappears after reboot | BIOS: Fast Boot off | 1 |
| Keyboard backlight turns off after 30 seconds | BIOS: Keyboard Backlight Timeout off | 1 |
| Touchpad gestures not working | BIOS: Touchpad set to Advanced | 1 |
| Slow boot from network attempts | BIOS: Network Boot off | 1 |
| BSOD from AMD graphics driver | Clean driver install with DDU | 3 |
| BSOD DRIVER_POWER_STATE_FAILURE | USB/WiFi power management off | 5 |
| Screen flickering | VariBright off + clean driver install | 3 |
| Audio disappears after Windows Update | Block driver overwrites | 4 |
| WiFi random disconnections | WiFi power management off + manufacturer driver | 3 + 5 |
| Bluetooth drops after sleep | USB power management off | 5 |
| NitroSense broken | Deep uninstall + reinstall procedure | 6 |
| Gaming FPS lower than expected | VBS off + Game DVR off + NVIDIA GPU assignment | 2 + 5 |
| GPU not being used in games | NVIDIA GPU assignment per game | 5 |
| Thermal throttling | Max CPU state 95% + Ryzen Controller + repaste | 5 + 7 |
| 100% disk usage at idle | SSD upgrade (if HDD) + disable SysMain | 2 + 7 |
| Slow performance overall | Dual-channel RAM upgrade | 7 |
| Windows 11 update failures | Clean driver removal before update | 3 |
| Webcam not detected | USB controller reset + registry fix | Specific fix |
| HDMI monitor not detected | Clean NVIDIA driver + power cycle | 3 + Specific fix |

---

## References

- [Acer Official Support: Nitro AN515-44](https://www.acer.com/us-en/support/product-support/Nitro_AN515-44)
- [Acer Community: Windows 11 crashing on AN515-44](https://community.acer.com/en/discussion/689215/windows-11-is-crashing-for-acer-nitro-5-gaming-an515-44)
- [Acer Community: BSOD 11 per 20 minutes on AN515-44](https://community.acer.com/en/discussion/721194/yesterday-was-about-11-blue-screen-per-20-minutes-bsod-acer-nitro-5-an515-44)
- [Acer Community: NitroSense fix for AN515-44 on Windows 11](https://community.acer.com/en/discussion/734959/nitrosense-not-working-on-acer-nitro-an515-44-windows-11-service-missing-installer-stuck-in-removal-mode)
- [Acer Community: AMD fTPM stutter BIOS update request](https://community.acer.com/en/discussion/699617/bios-update-required-to-fix-amd-cpus-tpm-stutter-problem-on-win11-in-nitro-an515-45)
- [Acer Community: fTPM, GPU blinking, crackling on AN515-44](https://community.acer.com/en/discussion/696680/an515-44-r4ka-bios-update-agesa-ftpm-windows-11-stuttering-gpu-blinking-crackling-sound)
- [Acer Community: Fast Startup black screen on AN515-44](https://community.acer.com/en/discussion/682977/nitro-5-an515-44-windows-fast-startup-problem)
- [Acer Community: Screen flickering on AN515-44](https://community.acer.com/en/discussion/667429/acer-nitro-5-an515-44-screen-flickering-lag)
- [Acer Community: Touchpad not working on AN515-44](https://community.acer.com/en/discussion/667210/nitro-5-an515-44-touchpad-not-working)
- [Acer Community: Bluetooth issues on AN515-44](https://community.acer.com/en/discussion/615805/nitro-5-an515-44-bluetooth-other-issues)
- [Acer Community: Hibernation not working on AN515-44](https://community.acer.com/en/discussion/667281/in-my-laptop-nitro-an515-44-hibernation-dont-work)
- [Acer Community: USB port issues on AN515-44](https://community.acer.com/en/discussion/667443/an515-44-usb-port-not-working-properly)
- [Acer Community: Black screen at startup on AN515-44](https://community.acer.com/en/discussion/695994/nitro-5-an515-44-windows-11-stays-on-a-black-screen-at-startup)
- [Acer Community: No Windows 11 drivers for AN515-44](https://community.acer.com/en/discussion/704597/why-windows-11-drivers-are-still-not-availalbe-for-an515-44-acer-nitro-5-ryzen7)
- [Acer Community: Lag spikes on AN515-44](https://community.acer.com/en/discussion/634829/lag-spikes-and-stuttering-in-usual-apps-and-windows-in-acer-nitro-5-an515-44)
- [Acer Community: Webcam not working on AN515-44](https://community.acer.com/en/discussion/639072/laptop-webcam-not-showing-in-device-manager-camera-not-working-too-acer-nitro-5-an515-44)
- [Acer Community: Battery drain on AN515-44](https://community.acer.com/en/discussion/682729/)
- [AMD: fTPM stutter acknowledgement](https://www.amd.com/en/resources/support-articles/faqs/PA-410.html)
- [AMD PSP firmware integration guide](https://doc.coreboot.org/soc/amd/psp_integration.html)
- [LaptopMedia: AN515-44 disassembly and upgrade options](https://laptopmedia.com/highlights/inside-acer-nitro-5-an515-44-disassembly-and-upgrade-options/)
