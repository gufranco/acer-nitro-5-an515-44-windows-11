# Acer Nitro 5 AN515-44: Windows 11 Stability Guide

> Make Windows 11 stable on the Acer Nitro 5 AN515-44, the AMD Ryzen 4600H/4800H "Renoir" model with an NVIDIA GTX 1650 or 1650 Ti. This guide diagnoses the actual cause of freezes, BSODs, stuttering, and audio problems, then fixes each one. It does not assume a single silver bullet, because there is not one.

Last updated: 2026-07-05

## Read this first

Acer shipped this laptop with Windows 10 and never published a full Windows 11 driver set for it. That leaves several independent problems, and each has its own cause and its own fix:

- The AMD fTPM stutter, a firmware-level bug.
- DPC latency spikes that cause audio crackle and micro-freezes, usually from storage, GPU, or network drivers.
- The secondary M.2 SSD dropping off the bus, which triggers DPC_WATCHDOG_VIOLATION.
- WHEA hardware errors from marginal RAM, heat, or a tired battery.
- Windows Update replacing good drivers with generic ones.

The earlier version of this guide blamed everything on fTPM and told you to disable it. That fixes at most one of the causes above, and it carries a cost that matters on a gaming laptop: it breaks Riot Vanguard, so Valorant and other boot-level anti-cheat games stop launching. See [The fTPM decision](#the-ftpm-decision) before you disable anything.

The correct approach is: update the BIOS, do a clean install, install the right drivers in the right order, then diagnose what remains with real tools instead of guessing. Work through the stages in order.

## Table of Contents

1. [Stage 0: Update the BIOS first](#stage-0-update-the-bios-first)
2. [Stage 1: Clean Windows 11 install](#stage-1-clean-windows-11-install)
3. [Stage 2: BIOS configuration](#stage-2-bios-configuration)
4. [Stage 3: Windows settings](#stage-3-windows-settings)
5. [Stage 4: Clean driver install](#stage-4-clean-driver-install)
6. [Stage 5: Block Windows Update driver overwrites](#stage-5-block-windows-update-driver-overwrites)
7. [Stage 6: Power and latency tuning](#stage-6-power-and-latency-tuning)
8. [Diagnose what remains](#diagnose-what-remains)
9. [Stage 7: NitroSense recovery](#stage-7-nitrosense-recovery)
10. [Stage 8: Hardware upgrades](#stage-8-hardware-upgrades)
11. [The fTPM decision](#the-ftpm-decision)
12. [Remaining issues and specific fixes](#remaining-issues-and-specific-fixes)
13. [What each change fixes](#what-each-change-fixes)
14. [2026 notes: updates, anti-cheat, Secure Boot](#2026-notes-updates-anti-cheat-secure-boot)
15. [References](#references)

**Estimated total time:** 2 to 4 hours from a blank SSD to a stable, diagnosed system.

---

## Stage 0: Update the BIOS first

Do this before anything else, on the system you have now. A BIOS update can carry AMD microcode fixes, and skipping it is the single biggest omission in most Nitro 5 fix guides.

AMD's official fix for the fTPM stutter is a firmware update based on AGESA 1.2.0.7 or newer, not disabling fTPM. Whether Acer ever folded that AGESA into an AN515-44 BIOS is not something you can confirm from a forum post. So check the real source and test it yourself.

1. Go to the official Acer download page for this exact model: https://www.acer.com/us-en/support/product-support/AN515-44/downloads
2. Open the **BIOS/Firmware** category. Note the newest version and its date.
3. Compare it to your installed version. Press Win+R, type `msinfo32`, read the "BIOS Version/Date" line.
4. If a newer BIOS exists, read Acer's flashing instructions and apply it. Keep the laptop on AC power the entire time and do not interrupt it. See https://community.acer.com/en/kb/articles/17692-how-to-update-the-bios-on-an-acer-nitro
5. After updating, leave fTPM enabled for now and use the laptop normally for a day. If the stutter and crackle are gone, the microcode fix is present and you can keep fTPM on, which keeps anti-cheat and Windows Hello working.

If the newest available BIOS still stutters with fTPM enabled, then Acer never shipped the fix for this model, and the fTPM decision below becomes real. Do not disable fTPM until you have tested the latest BIOS with it on.

> No verified confirmation exists that Acer released an AGESA 1.2.0.7 BIOS for the AN515-44. Treat the latest Acer BIOS as "worth trying first," not "guaranteed to fix the stutter."

---

## Stage 1: Clean Windows 11 install

A clean install removes accumulated driver conflicts, corrupted services, and Acer bloatware. If you plan to disable fTPM later, the standard Windows 11 installer will refuse to proceed, and Rufus bypasses that check while writing the USB.

If your current install is already clean and stable enough to work in, you may skip to [Stage 2](#stage-2-bios-configuration) and treat this as a fallback if instability persists.

### What you need

| Item | Details |
|------|---------|
| USB flash drive | 8 GB minimum, it will be erased |
| Second USB drive, or a folder on the SSD | For drivers to install after Windows setup |
| Windows 11 ISO | Download from https://www.microsoft.com/software-download/windows11 , select "Download Windows 11 Disk Image (ISO)" |
| Rufus | Download from https://rufus.ie , version 4.x or later |
| Drivers | See the download list below |

### Download these drivers before starting

Save them to the second USB drive. You will install them after Windows is up, while still offline.

| Driver | Source |
|--------|--------|
| AMD Chipset | https://www.amd.com/en/support (use the Auto-Detect tool, or search "Ryzen 4000 Series Mobile Processors") |
| AMD Radeon graphics (Vega iGPU) | https://www.amd.com/en/support ("AMD Software: Adrenalin Edition" for Ryzen 4000 mobile). This is a separate download from the chipset driver |
| NVIDIA GPU | https://www.nvidia.com/download/index.aspx (GTX 1650 or 1650 Ti, Notebook, Windows 11 64-bit) |
| Realtek Audio | https://www.acer.com/us-en/support/product-support/AN515-44/downloads (Windows 10 section, installs on 11) |
| WiFi / Bluetooth | Check Device Manager > Network adapters for your card first. Intel AX200 uses Intel's driver, Realtek RTL8822CE uses Realtek's driver |
| Realtek Ethernet (LAN) | Realtek site, https://www.realtek.com/Download . Only needed if you use wired Ethernet and hit DPC_WATCHDOG_VIOLATION |
| AMD RAID/AHCI (only if the SSD is not detected during install) | Acer AN515-44 download page, "Driver" section |

Some SKUs ship an Intel AX200 card, which has better Windows 11 driver support than the Realtek card. Confirm which one you have before assuming you need the Realtek driver.

### Create the bootable USB with Rufus

1. Open Rufus. The current version is 4.x.
2. Configure the main window:

| Setting | Value |
|---------|-------|
| Device | Your USB flash drive, double check, this erases it |
| Boot selection | Click **SELECT**, choose the Windows 11 ISO you downloaded |
| Image option | **Standard Windows 11 Installation** |
| Partition scheme | **GPT** |
| Target system | **UEFI (non-CSM)** |
| Volume label | Any name, for example "WIN11" |
| File system | **NTFS**, the default |
| Cluster size | Default |

3. Click **START**.

4. Rufus shows a "Windows User Experience" dialog. This is the critical step. Set these:

| Option | Set? | Why |
|----------|--------|-----|
| Remove requirement for 4GB+ RAM, Secure Boot and TPM 2.0 | **Yes** | Lets the installer run even if you later disable fTPM. It does not force Secure Boot off; you keep Secure Boot enabled in the BIOS |
| Remove requirement for an online Microsoft account | **Yes** | Creates a local account, so you can stay offline during setup and Windows does not auto-install bad drivers |
| Create a local account with username | **Yes** | Type your username. Skips the Microsoft account screen |
| Disable data collection | **Yes** | Skips the privacy telemetry screens |
| Disable BitLocker automatic device encryption | **Yes** | Prevents Windows from silently encrypting the drive, which matters if you later disable TPM |

5. Click **OK**. Wait for Rufus to finish.

### Install Windows 11

1. Plug in the bootable USB.
2. Restart, press **F12** immediately for the boot menu.
3. Select the USB drive.
4. Select language and keyboard, click Next, click **Install now**.
5. Click "I don't have a product key". The key is in the firmware and Windows activates automatically once online.
6. Select the edition that was pre-installed, Home or Pro.
7. Accept the license terms.
8. Choose **Custom: Install Windows only (advanced)**.
9. **Delete all existing partitions** on the target drive, select the unallocated space, click Next.
10. Wait. The laptop restarts several times.

**If the SSD is not detected in step 9:** click "Load driver", browse to the AMD RAID/AHCI driver on the second USB, select it, and the SSD appears.

### First boot after install

Windows finishes with the local account you set in Rufus. No Microsoft account screen, no privacy questions.

**Stay offline for now.** Go to Stage 2 for the BIOS, then Stage 4 for drivers, all while offline. This stops Windows Update from installing generic drivers before your good ones are in place.

---

## Stage 2: BIOS configuration

This stage removes the largest set of problems in about 15 minutes.

### Entering BIOS

1. Shut down completely, not restart.
2. Press power, immediately tap F2.

### Step 1: Load defaults

Press F9 to load optimized defaults. This clears corrupted settings.

### Step 2: Set a Supervisor Password

Go to the **Security** tab, select "Set Supervisor Password", create one, write it down. Without it, the TPM and Secure Boot options stay hidden.

### Step 3: Apply these settings

**Main tab.** Press **Ctrl+S** to reveal hidden options, then:

| Setting | Set to | Why |
|---------|--------|-----|
| Fast Boot | **Disabled** | Causes black screen on boot, USB failures, Bluetooth loss, and HDMI not detected after restart |
| Touchpad Mode | **Advanced** | Enables two-finger scroll, pinch-to-zoom, three-finger swipe. If the touchpad stops working entirely, switch back to Basic |
| Keyboard Backlight Timeout | **Disabled** | Stops the backlight turning off after 30 seconds |

**Advanced tab:**

| Setting | Set to | Why |
|---------|--------|-----|
| Wake on LAN | **Disabled** | Drains battery while shut down |
| USB Charge in Power Off | **Disabled** | Drains battery while off |
| SVM (Virtualization) | **Enabled** | Required for WSL2, Docker, and Android emulators. Disable only if it causes a BSOD and you do not use virtualization |

**Security tab**, visible after setting the Supervisor Password:

| Setting | Set to | Why |
|---------|--------|-----|
| fTPM / TPM Device | **See the fTPM decision below** | Do not blindly disable this. It fixes one stutter cause but breaks anti-cheat, Windows Hello, and BitLocker. Read [The fTPM decision](#the-ftpm-decision) |
| Secure Boot | **Enabled** | Keep it on. Anti-cheat needs it, and the 2026 Secure Boot certificate refresh needs it. Disable only temporarily for a USB boot or Linux install |

**Boot tab:**

| Setting | Set to | Why |
|---------|--------|-----|
| Network Boot / PXE Boot | **Disabled** | Removes a boot delay from network boot attempts |

### Step 4: Save and exit

Press F10, confirm Yes.

---

## Stage 3: Windows settings

Disable the Windows-side counterparts to the BIOS changes.

### Disable Fast Startup, mandatory

BIOS Fast Boot and Windows Fast Startup are different things. Disable both.

1. Open **Control Panel**, not Settings.
2. Click **Power Options**.
3. Click **Choose what the power buttons do**.
4. Click **Change settings that are currently unavailable**.
5. Uncheck **Turn on fast startup (recommended)**.
6. Click **Save changes**.

### Disable VBS if you do not use it

Virtualization-Based Security can cost 5 to 25% of gaming performance. It also depends on TPM, so if you keep fTPM on for anti-cheat, leave VBS on too, since some anti-cheat now checks for it.

1. Open Start, search for **Core isolation**.
2. If you do not play games that require anti-cheat, turn off **Memory integrity** and restart.
3. If you play Valorant or similar, leave Memory integrity on.

### Disable Game DVR and Game Bar

Background recording consumes CPU and disk.

1. Settings > Gaming > Game Bar > turn off.
2. Settings > Gaming > Captures > turn off "Record what happened".

### Trim background activity

1. Settings > System > Notifications > turn off "Get tips and suggestions when using Windows".
2. Settings > Apps > Startup > disable anything you do not need on boot.

### SysMain and Windows Search, HDD only

Only if the boot drive is a mechanical HDD. Skip on an SSD.

1. Win+R, type `services.msc`.
2. Find **SysMain**, right-click > Properties > Startup type: **Disabled** > Stop > OK.
3. Do the same for **Windows Search**.

---

## Stage 4: Clean driver install

One-time procedure, 1 to 2 hours. It fixes GPU crashes, screen flicker, audio loss, and many BSODs. Stay offline the entire time.

You also need DDU, the Display Driver Uninstaller, from https://www.wagnardsoft.com .

On a fresh clean install, Windows has only generic drivers, so you can skip the DDU removal and install directly. If you are fixing an existing install, remove the old GPU drivers first:

1. **Disconnect from the internet.** Turn off WiFi, unplug Ethernet.
2. **Boot into Safe Mode.** Win+R, type `msconfig`, Boot tab, check "Safe boot" > Minimal, restart.
3. **Run DDU.** Select device type GPU. Clean **NVIDIA** and restart, then run DDU again and clean **AMD**.
4. **Exit Safe Mode.** Win+R, type `msconfig`, Boot tab, uncheck "Safe boot", restart.

### Install in this exact order

The most common driver mistake on this laptop is confusing the AMD chipset driver with the AMD graphics driver. They are two separate packages. The chipset driver handles the platform, power plan, USB, and SMBus. The Vega integrated GPU that drives the internal screen needs the separate AMD Radeon graphics driver.

| Order | Driver | Notes |
|-------|--------|-------|
| 1 | AMD Chipset | Platform, power plan, USB controllers, SMBus. Does not include the graphics driver |
| 2 | AMD Radeon graphics (Vega iGPU) | "AMD Software: Adrenalin Edition". Drives the internal panel and exposes Vari-Bright |
| 3 | NVIDIA GPU | Custom install > check "Perform a clean installation" > uncheck GeForce Experience |
| 4 | Realtek Audio | From Acer's download page. Install "Realtek Audio Console" from the Microsoft Store afterward only if you want the control panel |
| 5 | WiFi / Bluetooth | Intel driver for AX200, Realtek driver for RTL8822CE |
| 6 | Realtek Ethernet (LAN) | Only if you use wired Ethernet. The Windows-bundled version is a known DPC_WATCHDOG source |
| 7 | Touchpad | From Acer's page, only if gestures still fail after the BIOS change |

Restart after all drivers are installed.

### Understand the hybrid graphics layout

This is not a fault, so do not try to "fix" it. The AMD Vega iGPU drives the internal display. The NVIDIA GPU renders games and drives the HDMI output. This is Optimus / MSHybrid, and it is the intended design. Forcing the NVIDIA GPU globally causes more problems than it solves.

### Configure NVIDIA for stability

1. Open NVIDIA Control Panel.
2. Manage 3D settings > Preferred graphics processor: **Auto-select**.
3. Power management mode: **Optimal power**.
4. Under "Program Settings", assign specific games to the NVIDIA GPU. Do not force it globally.

### Disable AMD Vari-Bright to stop screen flicker

Vari-Bright lives in the AMD Radeon graphics driver you installed in step 2, so this needs that driver, not just the chipset.

1. Right-click the desktop > open AMD Software Adrenalin Edition.
2. Go to Settings > Display.
3. Turn off **Vari-Bright**.

If the Radeon graphics driver refuses to install and you are on a chipset-only setup, use the registry as a fallback:

- Open `regedit`.
- Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000`.
- Set `PP_VariBrightFeatureControl` to `0`.

The real fix is installing the graphics driver so the iGPU is properly managed. The registry route is a workaround.

---

## Stage 5: Block Windows Update driver overwrites

Without this, Windows Update replaces your working drivers with generic ones, and the problems come back. This is often why a system that was stable "yesterday" is broken today.

### Option A: Group Policy, Windows 11 Pro

1. Win+R, type `gpedit.msc`.
2. Go to Computer Configuration > Administrative Templates > Windows Components > Windows Update > Manage Updates Offered from Windows Update.
3. Enable **Do not include drivers with Windows Updates**.

### Option B: Registry, Windows 11 Home

1. Open `regedit`.
2. Navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`. Create the key path if it does not exist.
3. Create a DWORD named `ExcludeWUDriversInQualityUpdate`, set it to `1`.
4. Restart.

### Option C: "Show or hide updates" tool

Download `wushowhide.diagcab` from Microsoft. Run it after each Windows Update to hide any driver update Windows wants to push.

After blocking driver updates, reconnect to the internet and run Windows Update for security patches. Do not skip security patches: see the [2026 notes](#2026-notes-updates-anti-cheat-secure-boot).

---

## Stage 6: Power and latency tuning

These settings target the freezes, disconnects, and DPC latency spikes that fTPM alone does not explain.

### Stop the secondary SSD from dropping off the bus

A common DPC_WATCHDOG_VIOLATION on this laptop comes from the second M.2 SSD or a SATA drive going to sleep and not waking. Disable link power management.

1. Open **Control Panel > Power Options > Change plan settings > Change advanced power settings**.
2. Expand **PCI Express > Link State Power Management**, set both On battery and Plugged in to **Off**.
3. Expand **Hard disk > Turn off hard disk after**, set to **0**, which means never, on Plugged in.

Also check your SSD vendor's tool for a firmware update, since an outdated NVMe firmware is a frequent cause of the drive vanishing until a full shutdown.

### Test whether Turbo Boost is the instability source

On Ryzen mobile, an unstable boost can cause hard freezes. Setting Maximum processor state to **99%** disables Turbo Boost, which is a diagnostic, not a permanent tune.

1. Power Options > Change advanced power settings.
2. **Processor power management > Maximum processor state**, set to **99%** on both battery and plugged in.
3. Use the laptop for a day. If freezes stop, boost instability was the cause, and the real fix is better cooling, see [Stage 8](#stage-8-hardware-upgrades). If nothing changes, set it back to 100%.

Do not confuse this with the thermal tune below. 99% disables boost entirely. A value like 95% only trims the top of the boost range.

### Optional thermal tune

If you want lower temperatures and accept a small performance loss:

1. Set **Maximum processor state** to **95%** on both battery and plugged in.
2. This shaves 5 to 10 degrees C off peak temperatures.

### Set Minimum processor state

Some idle freezes on the AMD balanced plan clear when the CPU is not allowed to drop to its lowest idle state.

1. **Processor power management > Minimum processor state**, set to **5%** on both.
2. If idle freezes continue, raise it to **20%** and retest.

### Disable WiFi power management

1. Device Manager > Network adapters > right-click the WiFi adapter > Properties.
2. Power Management tab: uncheck "Allow the computer to turn off this device to save power".
3. Advanced tab: set "Roaming Aggressiveness" to **Lowest**.

### Disable USB selective suspend

1. Device Manager > expand Universal Serial Bus controllers.
2. For each **USB Root Hub**: Properties > Power Management > uncheck "Allow the computer to turn off this device to save power".

This fixes USB devices disconnecting and Bluetooth disappearing after sleep.

### Ryzen Controller for heavy gaming, optional

Download from https://ryzencontroller.com . Lower values reduce heat.

| Setting | Default | Try |
|---------|---------|-------------|
| STAPM Limit | 35W | 25 to 30W |
| Fast Limit | 54W | 35 to 40W |

---

## Diagnose what remains

Do not guess. If the system is still unstable after the stages above, measure the cause. This section is the piece the old guide was missing, and it is why "disable fTPM and pray" was not enough.

### For stutter, micro-freezes, and audio crackle: LatencyMon

1. Download LatencyMon from https://www.resplendence.com/latencymon .
2. Close everything, click the play button, let it run 5 to 10 minutes while you use the laptop.
3. Read the "Drivers" tab, sorted by "DPC count" and "Highest execution".

| Top driver | Points to | Fix |
|------------|-----------|-----|
| `Wdf01000.sys`, `ACPI.sys` | Firmware, often the fTPM stutter | Test the latest BIOS with fTPM on, then [The fTPM decision](#the-ftpm-decision) |
| `storport.sys`, `stornvme.sys` | Storage | PCIe link state off, SSD firmware update, [Stage 6](#stage-6-power-and-latency-tuning) |
| `nvlddmkm.sys` | NVIDIA driver | Reinstall clean with DDU |
| `ndis.sys`, `rt640x64.sys` | Network, Realtek LAN | Replace the Realtek Ethernet driver from Realtek's site |
| `ntoskrnl.exe` with high ISR | Power or interrupt handling | USB and WiFi power management off |

### For BSODs: read the stop code

1. Download BlueScreenView from https://www.nirsoft.net/utils/blue_screen_view.html , or use WhoCrashed.
2. Open it, read the most recent crash, note the **bug check string** and the driver named.

| Stop code | Usual cause on this laptop | Fix |
|-----------|----------------------------|-----|
| DPC_WATCHDOG_VIOLATION | Secondary SSD dropout, or Realtek LAN driver | PCIe link state off, SSD firmware, replace LAN driver |
| WHEA_UNCORRECTABLE_ERROR | Marginal RAM, heat, or a degraded battery | Reseat/replace RAM, repaste, check the battery report |
| DRIVER_POWER_STATE_FAILURE | A device not resuming from sleep | USB and WiFi power management off |
| VIDEO_TDR_FAILURE, `nvlddmkm` | NVIDIA driver | Clean reinstall with DDU |
| KERNEL_SECURITY_CHECK_FAILURE | Often a corrupt driver or bad RAM | `sfc /scannow`, then test RAM |

### For general instability

- **Event Viewer:** Win+R, `eventvwr`. Windows Logs > System, filter by Critical and Error around the crash time.
- **Reliability Monitor:** search "Reliability", it shows a timeline of crashes and the app or driver involved.
- **Memory test:** Win+R, `mdsched.exe`, run at next boot. Marginal RAM causes both WHEA and random freezes.

---

## Stage 7: NitroSense recovery

NitroSense breaks on Windows 11 due to corrupted service registrations. This reinstalls it cleanly.

1. **Deep uninstall.** Use Revo Uninstaller, free version. Uninstall NitroSense, let Revo delete leftover registry entries, restart.
2. **Reset the WMI repository.** Command Prompt as Administrator:
   ```
   winmgmt /resetrepository
   ```
   Restart.
3. **Reset performance counters.** Command Prompt as Administrator:
   ```
   lodctr /R
   ```
4. **Install Visual C++ prerequisites.** Install both x86 and x64 of the Visual C++ Redistributables, 2015 through latest, from https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist .
5. **Install NitroSense.** Download from Acer's AN515-44 download page, Windows 10 section. Extract, open the "NitroSense V3.x" subfolder, run the `.appxbundle`, restart.

If NitroSense still refuses to work, use **FanControl** from https://getfancontrol.com as an alternative for fan management.

---

## Stage 8: Hardware upgrades

Optional, high impact. These fix root causes that software cannot.

### RAM: go dual-channel

Many units ship a single 8 GB stick, which halves memory bandwidth and directly hurts the Vega integrated GPU and general responsiveness.

- **Upgrade to** 2x 8 GB or 2x 16 GB DDR4 3200 MHz SODIMM.
- **Slots:** 2 SODIMM, up to 64 GB total.
- **Confirmed compatible brands:** Crucial, Kingston, Corsair Vengeance.
- After installing, enter BIOS and confirm the speed. Marginal or mismatched RAM is a common WHEA and freeze cause, so if instability starts after a RAM change, reseat and retest one stick at a time.

### SSD: replace an HDD if present

If the boot drive is a mechanical HDD, moving to NVMe eliminates 100% disk usage at idle.

- **Slots:** 2x M.2 2280 NVMe PCIe Gen 3 x4, plus 1x 2.5-inch SATA III bay.
- **Recommended:** Samsung 970 EVO Plus, WD Black SN770, Kingston NV2.
- Apply the SSD firmware update from the vendor tool. This also addresses the DPC_WATCHDOG dropout.

### Thermal paste: repaste after 1 to 2 years

Factory paste dries out. Users report 10 to 17 degrees C drops after repasting, which also helps the boost-instability freezes from [Stage 6](#stage-6-power-and-latency-tuning).

- **Recommended paste:** Thermal Grizzly Kryonaut or Noctua NT-H2.
- **Disassembly guide:** https://laptopmedia.com/highlights/inside-acer-nitro-5-an515-44-disassembly-and-upgrade-options/
- While open, clear dust from the fans and heatsink fins with compressed air.

### WiFi card: swap only if you have the Realtek card and it is unstable

The WiFi card is M.2 2230 and removable. Many SKUs already ship an Intel AX200, which is fine, so check Device Manager first. If yours is the Realtek RTL8822CE and it disconnects constantly, an Intel **AX200** or **AX210** is a common swap.

- Confirm your current card before buying.
- A BIOS wireless allowlist on this model is not confirmed either way, so buy from a seller that accepts returns in case the card is rejected at boot.

---

## The fTPM decision

This is the most important correction to the old guide. Disabling fTPM is not a free win. Decide deliberately.

### What disabling fTPM does

It stops the SPI-flash transactions behind the AMD fTPM stutter. If LatencyMon pointed at `Wdf01000.sys` / `ACPI.sys` firmware latency and the latest BIOS did not fix it, disabling fTPM removes that one cause.

### What disabling fTPM costs

| You lose | Impact |
|----------|--------|
| Riot Vanguard, Valorant, and other boot-level anti-cheat | The game refuses to launch with VAN 9001 / 9003. Vanguard requires TPM 2.0 and Secure Boot on Windows 11. This is the big one on a gaming laptop |
| Windows Hello PIN, fingerprint, face | Use a password instead |
| BitLocker | Cannot encrypt the drive. If BitLocker is active, save the recovery key at https://account.microsoft.com/devices/recoverykey before disabling |
| Full VBS / HVCI protection | Degrades without TPM |

### How to decide

1. Update to the latest Acer BIOS first, per [Stage 0](#stage-0-update-the-bios-first), and keep fTPM on.
2. Run LatencyMon. If the stutter is not firmware-related, do not touch fTPM. Fix the real driver instead.
3. If firmware latency is confirmed and the latest BIOS did not fix it, choose:
   - **Keep fTPM on** if you play anti-cheat games. Reduce the stutter with the [Stage 6](#stage-6-power-and-latency-tuning) latency fixes and accept some residual stutter.
   - **Disable fTPM** if you do not play those games and value a stutter-free desktop. Set fTPM / TPM Device to Disabled in the BIOS Security tab.

There is no dTPM header on this laptop, so the desktop "buy a hardware TPM module" workaround does not apply here.

---

## Remaining issues and specific fixes

After the stages above, most problems are gone. This covers edge cases.

### Webcam not detected

1. Device Manager > View > Show hidden devices, look under "Cameras". If grayed out, right-click > Enable.
2. If missing, check the BIOS for a camera toggle on the Main or Advanced tab.
3. If still missing, open `regedit`, navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Media Foundation\Platform`, create DWORD `EnableFrameServerMode`, set to `0`, restart.
4. Last resort: uninstall all USB controllers in Device Manager and restart. The webcam uses an internal USB bus.

### Microphone picks up only static

1. Open Realtek Audio Console > Device advanced settings, try "Headset" mode.
2. Win+R, `mmsys.cpl` > Recording tab > right-click > Show disabled devices, enable the microphone if it appears.

### Audio crackling or popping that fTPM did not fix

Audio crackle is often DPC latency, not fTPM. If LatencyMon does not point at firmware:

1. Update or reinstall the Realtek audio driver from Acer's page.
2. If the crackle followed a DTS component, remove "DTS Audio" from installed apps and reinstall the base Realtek driver.
3. Realtek Audio Console > turn off audio enhancements.
4. Apply the storage and PCIe link-state fixes in [Stage 6](#stage-6-power-and-latency-tuning), since storage DPC spikes bleed into audio.

### HDMI external monitor not detected

The HDMI port is wired to the NVIDIA GPU. If the NVIDIA driver is installed, HDMI should work. If not:

1. Shut down, hold power 60 seconds, connect HDMI, boot. Windows auto-detects on a fresh boot.
2. Win+P > Duplicate, wait 5 seconds, Win+P > Extend.

### Hibernation keeps disabling itself

1. Enable it: Command Prompt as Administrator, `powercfg.exe /hibernate on`.
2. Find the culprit: `msconfig` > Services > check "Hide all Microsoft services" > disable all > restart.
3. If it stays on, re-enable services in groups to identify which one turns it off.

### Windows 11 feature update fails

1. Uninstall GPU drivers with DDU, [Stage 4](#stage-4-clean-driver-install) steps.
2. Uninstall the Realtek audio driver.
3. Attempt the update with generic drivers, then reinstall drivers after it completes.

If it still fails, mount the same ISO from Stage 1, run `setup.exe`, choose "Keep personal files and apps" for an in-place repair upgrade.

### Battery health check

Command Prompt as Administrator:
```
powercfg /batteryreport
```
Open the HTML report and compare "Design Capacity" with "Full Charge Capacity". If full charge has fallen well below the design figure, the cells are degraded, and a worn battery can also trigger WHEA errors under load. Replacement is the real fix.

---

## What each change fixes

| Problem | Fixed by | Stage |
|---------|----------|-------|
| Black screen on boot | BIOS Fast Boot off + Windows Fast Startup off | 2 + 3 |
| Micro-stuttering from firmware | Latest BIOS, then fTPM decision if unfixed | 0 + fTPM |
| Audio crackling and popping | Diagnose with LatencyMon: firmware, storage, or DTS | Diagnose + 6 |
| USB ports not working after boot | BIOS Fast Boot off | 2 |
| Battery drain while off | BIOS Wake on LAN off + USB Charge off | 2 |
| Bluetooth gone after reboot | BIOS Fast Boot off + USB power management off | 2 + 6 |
| Keyboard backlight off after 30s | BIOS Keyboard Backlight Timeout off | 2 |
| Touchpad gestures not working | BIOS Touchpad set to Advanced | 2 |
| BSOD from AMD graphics driver | Clean driver install with DDU | 4 |
| DPC_WATCHDOG_VIOLATION | PCIe link state off, SSD firmware, Realtek LAN driver | 6 + Diagnose |
| WHEA_UNCORRECTABLE_ERROR | RAM reseat/test, repaste, battery check | Diagnose + 8 |
| DRIVER_POWER_STATE_FAILURE | USB and WiFi power management off | 6 |
| Screen flickering | Vari-Bright off + AMD Radeon graphics driver installed | 4 |
| Drivers reverting after Windows Update | Block driver overwrites | 5 |
| WiFi random disconnections | WiFi power management off, correct card driver, swap Realtek card | 6 + 8 |
| Random idle freezes | Min processor state, Turbo test, thermals | 6 + 8 |
| NitroSense broken | Deep uninstall + reinstall | 7 |
| Gaming FPS lower than expected | NVIDIA GPU per game, dual-channel RAM | 4 + 8 |
| Games run on the wrong GPU | NVIDIA GPU assignment per game | 4 |
| Thermal throttling | Turbo test, Ryzen Controller, repaste | 6 + 8 |
| 100% disk usage at idle | SSD upgrade if HDD, disable SysMain | 3 + 8 |
| Slow performance overall | Dual-channel RAM | 8 |
| Valorant will not launch | Keep fTPM and Secure Boot on | fTPM |
| Webcam not detected | USB controller reset + registry fix | Specific fix |
| HDMI monitor not detected | Clean NVIDIA driver + power cycle | 4 + Specific fix |

---

## 2026 notes: updates, anti-cheat, Secure Boot

These are current realities that change how you run Windows 11 on unsupported hardware.

- **Install bypass still works.** Rufus 4.x installs Windows 11 24H2 and 25H2 on this laptop. The Ryzen 4000 CPU meets the SSE4.2 / POPCNT requirement that newer builds enforce, so the only blocker is the TPM check, which Rufus removes. See https://pureinfotech.com/create-windows-11-bootable-usb-unsupported-pc-rufus/
- **Feature updates may re-require the bypass.** Microsoft does not guarantee updates on unsupported hardware, and an annual feature update, 24H2 to 25H2, may re-check hardware. Monthly security updates generally still flow. See https://support.microsoft.com/en-us/windows/windows-11-on-devices-that-don-t-meet-minimum-system-requirements-0b2dc4a2-5933-4ad4-9c09-ef0a331518f1
- **Anti-cheat now enforces TPM.** Riot Vanguard requires TPM 2.0 and Secure Boot on Windows 11. Disabling fTPM breaks it regardless of the Secure Boot state, since it needs both. This is the reason the fTPM choice is no longer trivial. See https://support-valorant.riotgames.com/hc/en-us/articles/10088435639571
- **Keep Secure Boot enabled through 2026.** The 2011 Secure Boot certificates expire starting June 2026 and are being replaced by 2023 certificates through Windows Update. Microsoft's guidance is to keep Secure Boot on and take the certificate updates, not to disable it. Running with security updates blocked can leave you without the new certificates. See https://support.microsoft.com/en-us/topic/windows-secure-boot-certificate-expiration-and-ca-updates-7ff40d33-95dc-4c3c-8725-a9b95457578e

---

## References

### AMD fTPM and firmware

- [AMD PA-410: Intermittent system stutter with fTPM enabled](https://www.amd.com/en/resources/support-articles/faqs/PA-410.html)
- [Guru3D: AMD AGESA V2 1.2.0.7 microcode to fix fTPM stutters](https://www.guru3d.com/news-story/amd-agesa-v2-1-2-7-microcode-to-fix-ftpm-stutters.html)
- [XDA: AMD fTPM is still causing random stutters](https://www.xda-developers.com/amds-ftpm-is-still-causing-random-stutters-but-the-fix-could-cost-you-money/)
- [Level1Techs: solutions to the fTPM stutter with unpatched BIOS/AGESA](https://forum.level1techs.com/t/solutions-to-the-ftpm-stutter-issue-with-unpatched-bios-agesa/232072)

### Acer AN515-44 specific

- [Acer Official Support: AN515-44 downloads](https://www.acer.com/us-en/support/product-support/AN515-44/downloads)
- [Acer KB: How to update the BIOS on an Acer Nitro](https://community.acer.com/en/kb/articles/17692-how-to-update-the-bios-on-an-acer-nitro)
- [Acer Community: AN515-44-R4KA BIOS, AGESA, fTPM, stuttering, GPU blinking, crackling](https://community.acer.com/en/discussion/696680/an515-44-r4ka-bios-update-agesa-ftpm-windows-11-stuttering-gpu-blinking-crackling-sound)
- [Acer Community: BIOS update required to fix AMD TPM stutter on Win11](https://community.acer.com/en/discussion/699617/bios-update-required-to-fix-amd-cpus-tpm-stutter-problem-on-win11-in-nitro-an515-45)
- [Acer Community: how to turn fTPM off, stuttering problem](https://community.acer.com/en/discussion/677763/nitro-5-an515-44-how-ftpm-off-i-have-stuttering-problem)
- [Acer Community: NitroSense not working on Windows 11](https://community.acer.com/en/discussion/734959/nitrosense-not-working-on-acer-nitro-an515-44-windows-11-service-missing-installer-stuck-in-removal-mode)
- [Acer Community: Fast Startup black screen](https://community.acer.com/en/discussion/682977/nitro-5-an515-44-windows-fast-startup-problem)
- [Acer Community: screen flickering](https://community.acer.com/en/discussion/667429/acer-nitro-5-an515-44-screen-flickering-lag)
- [Acer Community: audio crackling](https://community.acer.com/en/discussion/669047/nitro-5-an515-44-audio-crackling)
- [Acer Community: SSD disconnecting, watchdog violation](https://community.acer.com/en/discussion/663032/ssd-disconnecting-due-to-watchdog-violation-nitro-5-an515)
- [Acer Community: auto-rebooting since bought](https://community.acer.com/en/discussion/687166/acer-nitro-5-an515-44-has-been-auto-rebooting-since-bought)
- [Acer Community: no Windows 11 drivers for AN515-44](https://community.acer.com/en/discussion/704597/why-windows-11-drivers-are-still-not-availalbe-for-an515-44-acer-nitro-5-ryzen7)
- [Acer Community: webcam not working](https://community.acer.com/en/discussion/639072/laptop-webcam-not-showing-in-device-manager-camera-not-working-too-acer-nitro-5-an515-44)
- [Acer Community: upgrade to Wi-Fi 6E](https://community.acer.com/en/discussion/647224/an515-44-upgrade-to-wi-fi-6e)
- [Notebookcheck: Acer Nitro 5 AN515-44 review, hardware config](https://www.notebookcheck.net/Acer-Nitro-5-AN515-44-Laptop-Review-AMD-dating-Nvidia.478287.0.html)

### Drivers and diagnosis tools

- [AMD Ryzen chipset drivers and Auto-Detect](https://www.amd.com/en/support)
- [NVIDIA driver downloads](https://www.nvidia.com/download/index.aspx)
- [Display Driver Uninstaller (DDU)](https://www.wagnardsoft.com/)
- [LatencyMon, DPC latency analysis](https://www.resplendence.com/latencymon)
- [BlueScreenView, BSOD stop-code reader](https://www.nirsoft.net/utils/blue_screen_view.html)

### Windows 11 on unsupported hardware, 2026

- [Rufus](https://rufus.ie/)
- [Pureinfotech: create a Windows 11 bootable USB for unsupported PCs with Rufus](https://pureinfotech.com/create-windows-11-bootable-usb-unsupported-pc-rufus/)
- [Microsoft: Windows 11 on devices that do not meet minimum requirements](https://support.microsoft.com/en-us/windows/windows-11-on-devices-that-don-t-meet-minimum-system-requirements-0b2dc4a2-5933-4ad4-9c09-ef0a331518f1)
- [Riot: troubleshooting VAN 9001 / 9003 / 9090 on Windows 11](https://support-valorant.riotgames.com/hc/en-us/articles/10088435639571)
- [Microsoft: Secure Boot certificate expiration and CA updates](https://support.microsoft.com/en-us/topic/windows-secure-boot-certificate-expiration-and-ca-updates-7ff40d33-95dc-4c3c-8725-a9b95457578e)

### Hardware upgrades

- [LaptopMedia: AN515-44 disassembly and upgrade options](https://laptopmedia.com/highlights/inside-acer-nitro-5-an515-44-disassembly-and-upgrade-options/)
