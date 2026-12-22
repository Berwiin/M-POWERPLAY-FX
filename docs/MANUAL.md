# M-powerplay-FX: step by step manual

> [!WARNING]
> **This is a testing project.** Version 0.4 (menus only) has run on one real PowerPlay.
> **Nobody has tried version 0.5 with the live effects on a real device yet**, it has only run in a CPU emulator.
> Modified firmware can permanently brick your device. You do this at your own risk.
> Not affiliated with ImmersionRC.
>
> The manual has five steps. **Do not skip any of them, especially step 2 (backup).**

Česká verze: [NAVOD.md](NAVOD.md)

---

## Contents

1. [What you need](#1-what-you-need)
2. [Back up your PowerPlay](#2-back-up-your-powerplay-the-most-important-step)
3. [Check that it fits your PowerPlay](#3-check-that-it-fits-your-powerplay)
4. [Make the modified firmware](#4-make-the-modified-firmware)
5. [Install](#5-install)
6. [Go back to the original state](#6-go-back-to-the-original-state)
7. [Troubleshooting](#7-troubleshooting)
8. [Appendix: formatting the card as FAT32](#8-appendix-formatting-the-card-as-fat32)

---

## 1. What you need

| What | Why |
|---|---|
| **White ImmersionRC PowerPlay** | Only this model. Black PowerPlay SE and Gen2 HDMI are **not supported**, they use a different chip. |
| **Firmware v2.0032.01** on the PowerPlay | Check it in **General → Firmware Version**. |
| **Stock `powerplay.bin` v2.0032.01** | The modified firmware is made from it. Download it here: https://orqafpv.freshdesk.com/support/solutions (section *Software & Firmware*, [PowerPlay](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544)), or use the copy you already have. |
| **microSD card**, ideally 32 GB or smaller | Must be **FAT32**. Formatting erases it, so nothing important on it. |
| **SD card reader** | To copy files. |
| **Charger or a charged battery** | Power must not drop during an update. |
| **The patcher** | [`M-powerplay-FX-patcher.html`](../M-powerplay-FX-patcher.html) (Windows, macOS) or https://berwiin.github.io/M-powerplay-FX/ (any system, phones too). |

> [!TIP]
> On Windows turn on file name extensions: File Explorer **View → Show → File name extensions**.
> Otherwise a file can end up as `DumpNor2SD.bin.txt` without you noticing.

---

## 2. Back up your PowerPlay (the most important step)

The PowerPlay has a hidden function that copies its **whole memory** to the SD card.
Nothing is written to the device, it is only read. This backup is your safety net.

### 2.1 Prepare the card
1. Format the card as FAT32 ([appendix](#8-appendix-formatting-the-card-as-fat32)).
2. There must be **no** `powerplay.bin` on the card, otherwise the PowerPlay starts an update instead.

### 2.2 Create an empty file `DumpNor2SD.bin`

It must be in the root of the card (not in a folder) and named **exactly** `DumpNor2SD.bin`.

**Windows**
1. Open the card in File Explorer.
2. Right click an empty spot → **New → Text Document**.
3. Rename it to `DumpNor2SD.bin` and confirm the extension change with **Yes**.
4. Make sure it is **not** called `DumpNor2SD.bin.txt`.

**macOS**
1. Open **Terminal** (Cmd + Space, type Terminal).
2. Type `touch ` (with a space), drag the card icon into the window, add `/DumpNor2SD.bin`, press Enter. For example:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. In Finder check that the card now has `DumpNor2SD.bin` with 0 bytes.

### 2.3 Make the backup
1. Eject the card safely.
2. With the PowerPlay **switched off**, insert the card.
3. Connect the charger or a charged battery.
4. **Switch the PowerPlay on.** It starts copying its memory to the card.
5. **Wait at least 2 minutes** and do not touch anything. After a while the screen says the dump is OK.
6. The screen then **stays like that** (a green letter D) and the PowerPlay **cannot be switched off with the button**. That is normal.
7. To switch it off, **unplug the charger and pull the battery**. Then take the card out.

### 2.4 Keep the backup safe
1. Put the card in your computer.
2. `DumpNor2SD.bin` must now have exactly **8,388,608 bytes** (8 MB). If it has 0 bytes the backup did not run (see [chapter 7](#7-troubleshooting)).
3. **Copy it to two different places** (computer and cloud or a USB stick). Rename the copies, for example `my-powerplay-backup.bin`.
4. **Delete `DumpNor2SD.bin` from the card.** Otherwise the PowerPlay backs up and stops on every start.

---

## 3. Check that it fits your PowerPlay

1. Open the patcher.
2. In **STEP 0** drop your backup into the box (or click it and choose the file).
3. The patcher compares your backup with the firmware this mod is made for:

| Result | What to do |
|---|---|
| **COMPATIBLE**, both lines IDENTICAL | Go on. |
| **NOT COMPATIBLE** | **Stop. Do not flash anything.** Your PowerPlay has different firmware or hardware. |

4. Right now click **Download restore file**. You get a `powerplay.bin` that puts your PowerPlay back **exactly as it is today**, settings included. Rename it `powerplay-RESTORE.bin` and keep it with the backup.

---

## 4. Make the modified firmware

1. In **STEP 1** drop the **stock** `powerplay.bin` v2.0032.01.
2. You must see the green *Stock firmware v2.0032.01 recognised*. Red means a different file (other version, or already modified).
3. Click **Download modified powerplay.bin**.

> [!NOTE]
> The patcher runs only in your browser, nothing is uploaded. It works offline.

---

## 5. Install

### 5.1 Preparation
1. **Did you do steps 2 and 3?** Backup in two places and COMPATIBLE? If not, go back.
2. **Fully charge** the PowerPlay and keep the charger connected.
3. Format the card as FAT32.
4. Copy **only** the modified `powerplay.bin` to the card:
   * in the root, not in a folder,
   * named exactly `powerplay.bin`,
   * **no** `mcu.bin` and no `DumpNor2SD.bin` on the card.
5. Eject the card safely.

### 5.2 Flashing
1. PowerPlay switched off, insert the card.
2. Switch it on. The update starts: the screen shows *Write ARM Firmware* and a progress bar.
3. **Do nothing during the update:** do not switch off, do not remove the card, do not unplug power. Wait until it starts or switches off by itself (allow 2 to 5 minutes).
4. If it switches off after the update, switch it on again.
5. Switch off, take the card out and **delete `powerplay.bin`** from it so the update does not run again.

### 5.3 Check after installing
1. Does the PowerPlay start and show the live camera picture?
2. Menu settings return to defaults after an update. Check **date, time and video quality**.
3. On the **Dvr** page scroll below *Format SD*. You should find: Effect, FX Strength, Look, Contrast, Vignette, Overlay, Wheel, Movie Quality, Sound Record, MIC Sensitivity, Movie Clip Time, Video Time Lapse.
4. Start with something light: **Effect → B&W**. Record a short clip and play it back.
5. Then try the other effects.

### 5.4 Controls

| In the live picture | Result |
|---|---|
| Wheel down | next effect |
| Wheel up | previous effect |
| Hold the wheel up | stronger |
| Hold the wheel down | weaker |

* The name of the effect shows on the screen for a moment, it is not recorded.
* Effects, Look, Contrast, Vignette and Overlay are visible **on the screen and in the recording**.
* To switch the wheel function off: **Dvr → Wheel → Off**.
* **After switching off and on, all effects are off.** This is on purpose: if an effect misbehaves, pull the battery and start again.
* **Overlay → Info** shows the picture size and how many milliseconds one frame takes. Please send us these numbers.

If something does not work, go back to stock (chapter 6) and tell us in **GitHub Issues → Test report**.

---

## 6. Go back to the original state

Both options are flashed exactly like the install in chapter 5.

| File | Result |
|---|---|
| **Stock `powerplay.bin` v2.0032.01** | Original firmware back, settings to defaults. |
| **`powerplay-RESTORE.bin`** from step 3 | Exactly the state of the backup, settings included. **Rename it back to `powerplay.bin`** before copying. |

Steps:
1. Format the card as FAT32.
2. Copy one of the two files to it as `powerplay.bin`.
3. Fully charged PowerPlay, switched off, insert card, switch on, wait until done.
4. Delete `powerplay.bin` from the card.

---

## 7. Troubleshooting

**`DumpNor2SD.bin` still has 0 bytes after the backup**
* Wrong name (for example `DumpNor2SD.bin.txt`) or in a folder. Fix and retry.
* Card not FAT32. Format it (appendix) and retry.
* A `powerplay.bin` was also on the card. It wins; delete it.

**After the backup the PowerPlay stopped and does not react**
* Expected, it stops after the backup and the button does not work. Unplug the charger, pull the battery, take the card out and delete `DumpNor2SD.bin` from it.

**The patcher says it is not the stock firmware**
* Different version than 2.0032.01, or an already modified file (for example INVIZ REPLAY). You need the exact stock v2.0032.01.

**The update does not start**
* The file must be named exactly `powerplay.bin` and be in the root of the card.
* The card must be FAT32. Try a card of 32 GB or less.

**The PowerPlay does not accept `powerplay-RESTORE.bin`**
* Use the stock `powerplay.bin` v2.0032.01 instead and set your settings by hand.

**No new menu items after installing**
* Check **General → Firmware Version** and repeat the install.

**The picture stutters, freezes or an effect misbehaves**
* Pull the battery and start again. All effects are off after a start.
* Tell us which effect it was and what **Overlay → Info** shows.

**The PowerPlay does not start after installing (black screen)**
1. **Do not panic and do not open it yet.**
2. Flash the stock `powerplay.bin` (chapter 6). The SD update is started by the SD card handling, not by the menus, so it can still work even if the rest does not.
3. If that does not help either, the last option is writing the backup straight into the memory chip with a programmer (for example **CH341A** with a **SOIC8** clip). Write the **`DumpNor2SD.bin` file itself**, not `powerplay.bin`. This needs opening the PowerPlay and some electronics experience. Ask in GitHub Issues if unsure.

**Never**
* Switch off or remove the card during an update.
* Put a file named `mcu.bin` on the card.
* Flash this to a black PowerPlay SE or Gen2 HDMI.

---

## 8. Appendix: formatting the card as FAT32

> [!CAUTION]
> Formatting erases everything on the card. Copy your recordings off first.

**macOS** (any card size)
1. Open **Disk Utility**.
2. **View → Show All Devices**.
3. Select the **whole card** on the left (the top entry, not the volume under it).
4. **Erase**: Format **MS-DOS (FAT)**, Scheme **Master Boot Record**, confirm **Erase**.

**Windows, card 32 GB or smaller**
1. Right click the card in File Explorer → **Format**.
2. File system **FAT32**, tick **Quick Format**, **Start**.

**Windows, card larger than 32 GB**
* Windows does not offer FAT32 for these cards (only exFAT). Easiest is a card of 32 GB or less, formatting it on a Mac, or a third party FAT32 formatting tool.
