# M-POWERPLAY-FX: step by step manual

<b>Choose your language:</b> &nbsp;<b>English</b> &nbsp;|&nbsp; <a href="NAVOD.md">Čeština</a> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> The **[web guide](https://theberwin.github.io/M-POWERPLAY-FX/?lang=en)** takes you through all steps, and in the **[demo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=en)** you can try the whole menu. This page has the details. **Version 1.1.1 runs on a real white PowerPlay.** Version 1.2.0 passed all tests in the emulator, the device test is still to come.

> [!WARNING]
> Modified firmware can damage the device. You do this at your own risk. Not affiliated with ImmersionRC.
> **Whatever you do, do not skip step 2 (backup).**

---

1. [What you need](#s1)
2. [Back up your PowerPlay (the most important step)](#s2)
3. [Check that it fits your PowerPlay](#s3)
4. [Make the modified firmware](#s4)
5. [Install and use it](#s5)
6. [Go back to the original state](#s6)
7. [Troubleshooting](#s7)
8. [Appendix: formatting the card as FAT32](#s8)

---

<a id="s1"></a>

## 1. What you need

| What | Why |
|---|---|
| **PowerPlay whose menu says `0002.0032.0001`** | The white one works. A black one with the same line should work too, but **that is not tested**, because I do not own one. Black SE (`RS_M860`) and the one with HDMI (`RS_M860_HDMI`) are **not supported yet**, they have a different chip and this file would break them. Owners of this model who would like to try it are welcome to get in touch. The source code will be sent to them ([Get in touch on GitHub](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 on the PowerPlay** | Check it in the original menu: **General → Firmware Version**. |
| **The original `powerplay.bin` v2.0032.01** | The modified firmware is made from it. [Download it from the maker](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544) or use the copy you already have. |
| **microSD card, 32 GB or smaller** | Must be **FAT32**. Formatting erases it, so nothing important on it. |
| **SD card reader** | To copy files. |
| **Charger or a charged battery** | Power must not drop during an update. |
| **The guide** | On the [web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=en), in any browser, also on a phone. |

> [!TIP]
> On Windows turn on file name extensions: File Explorer, **View → Show → File name extensions**. Otherwise a file can end up as `DumpNor2SD.bin.txt` without you noticing.

---

<a id="s2"></a>

## 2. Back up your PowerPlay (the most important step)

The PowerPlay has a hidden function that copies its **whole memory** to the SD card. Nothing is written to the device, it is only read. This backup is your safety net.

### 2.1 Prepare the card

1. Format the card as FAT32 ([appendix](#s8)). A card that is FAT32 already can be used as it is: `DCIM` (videos) and `IndexData.txt` (number of the last video) may stay. Nothing else, above all no `powerplay.bin`.
2. There must be **no** `powerplay.bin` on the card, otherwise the PowerPlay starts an update instead.

### 2.2 Create an empty file `DumpNor2SD.bin`

The web guide can save this file for you. By hand: it must be directly on the card, not in a folder, and named **exactly** `DumpNor2SD.bin`.

**Windows**
1. Open the card in File Explorer.
2. Right click an empty spot, **New → Text Document**.
3. Rename it to `DumpNor2SD.bin` and confirm the change of the extension with **Yes**.
4. Make sure it is **not** called `DumpNor2SD.bin.txt`.

**macOS**
1. Open **Terminal** (Cmd + Space, type Terminal).
2. Type `touch ` with a space, drag the icon of the card into the window, add `/DumpNor2SD.bin` and press Enter. It looks like this:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. In Finder check that the card now has `DumpNor2SD.bin` with 0 bytes.

### 2.3 Make the backup

1. Eject the card safely.
2. With the PowerPlay **switched off**, insert the card.
3. Connect the charger or a charged battery.
4. **Switch the PowerPlay on.** It starts copying its memory to the card.
5. **Wait at least 2 minutes** and do not touch anything. After a while the screen says that the dump is OK.
6. The screen then **stays like that** (a green letter D) and the PowerPlay **cannot be switched off with the button**. That is normal.
7. **Warning: pull the battery only when the backup is finished**, that is when the screen says Dump NOR to SD OK. Before that do not touch anything. Then **unplug the charger and pull the battery** and take the card out.

### 2.4 Keep the backup safe

1. Put the card in your computer.
2. `DumpNor2SD.bin` must now have exactly **8,388,608 bytes** (8 MB). If it has 0 bytes the backup did not run ([chapter 7](#s7)).
3. **Copy it to two different places**, for example the computer and a cloud or a USB stick.
4. **Delete `DumpNor2SD.bin` from the card.** Otherwise the PowerPlay backs up and stops on every start.

---

<a id="s3"></a>

## 3. Check that it fits your PowerPlay

1. Open the guide and go to the step **Check the backup**.
2. Drop your backup into the box.

| Result | What to do |
|---|---|
| **It matches** | Go on. |
| **It does not match** | **Stop. Do not flash anything.** Your PowerPlay has different firmware or hardware. |

3. Right now click **Save the restore file**. You get `powerplay-original.bin`, which puts your PowerPlay back **exactly as it is today**, settings included. Keep it with the backup.

---

<a id="s4"></a>

## 4. Make the modified firmware

1. Step **Original firmware**: drop the original `powerplay.bin` v2.0032.01. If the page says it is a different file, you have another version or a modified one. If the download does not work, click **Use the backup**: your backup from chapter 2 contains the same firmware and the guide takes it from there.
2. Step **Menu language**: English is there from the start. Any of the other ten languages can be added or removed, English too when another one is left. The language after switching on is chosen below, the line at the bottom of the start screen uses it as well.
2. Step **Titles**: five places, the same as on the PowerPlay. *Titles 1* are in the language of the menu, *Titles 2* in English, *Titles 3* are empty for your own 15 lines. Every line and every language can be changed, and you choose the lettering. The last two places are for stickers: a click switches each of the 70 on or off. Space for the start video is always reserved.
3. In the step **Make the firmware** the button **Start screen** opens an optional part: what is shown after switching on. Without a change it is the show with the laser. An own picture or video can be put there instead. A video may have 3 seconds: move the frame to the wanted part and set the length. The guide makes it fit into the memory by itself, short and calm parts look best.
4. Step **Make the firmware**: one click and the new `powerplay.bin` is saved.

> [!NOTE]
> The guide runs only in your browser, nothing is uploaded.

---

<a id="s5"></a>

## 5. Install and use it

### 5.1 Preparation

1. **Did you do chapters 2 and 3?** Backup in two places and the check said it matches? If not, go back.
2. **Fully charge** the PowerPlay and keep the charger connected.
3. The card must be FAT32. A card that already works in the PowerPlay does not have to be formatted.
4. Copy the modified `powerplay.bin` to the card. `DCIM` and `IndexData.txt` may stay there, nothing has to be deleted. Only one `.bin` file may be on the card:
   * directly on the card, not in a folder,
   * named exactly `powerplay.bin`,
   * **no** `mcu.bin` and no `DumpNor2SD.bin` on the card.
5. Eject the card safely.

### 5.2 Flashing

1. PowerPlay switched off, insert the card.
2. Switch it on. The screen shows *Write ARM Firmware* and a progress bar.
3. **Do nothing during the update:** do not switch off, do not remove the card, do not unplug power. Wait until it starts or switches off by itself (allow 2 to 5 minutes).
4. Then it switches itself off. That is normal, switch it on again.
5. The PowerPlay deletes `powerplay.bin` from the card by itself. If the file is still there, delete it so the update does not run again.

### 5.3 Check after installing

1. Does the PowerPlay start and show the live picture?
2. Settings return to defaults after an update. Check **date, time and video quality**.
3. First comes the start show (any button skips it), then the live picture. In the menu there are nine icons on the left and rows beside them. If the original blue menu opens with a line **FX: ...**, the effects did not load and the camera works like the original. Please send me that text.
4. **Your language:** the one you chose in the guide is already set. You can change it any time in the last tab (the gear), row **Language**.
5. Start with something light: *Effect 1* → *B&W*. Record a short clip and play it back. Then try the others.

### 5.4 Controls

| In the live picture | Result |
|---|---|
| Wheel right | next effect |
| Wheel left | previous effect |
| Hold the wheel right | stronger |
| Hold the wheel left | weaker |
| Hold the wheel right after switching on | starts without the remembered effects |

* The name of the effect shows on the screen for a moment, it is not recorded.
* Effects, colours, frames, titles, disturbance and clip fades are visible **on the screen and in the recording**. Histogram, sound level, icons, REC, time and speed info only on the screen.
* **Wheel outside the menu.** *General* → *Wheel in Live View*. One page holds everything about it, OK on this row opens it. *Effect 1*: turning goes through the effects, holding changes the strength. *Wheel Effects* chooses which ones, *Wheel Order* sets whether they come in order or shuffled. *Macros*: turning left, turning right, holding left and holding right each start an effect of your choice, the same move again switches it off. *Off*: the wheel does nothing there. It is experimental and may not work on every device.
* **The settings of the camera always stay:** language, colours, icons, sounds, microphone, bitrate and so on.
* **For the effects you decide:** *General* → *Remember Effects*.
  * **Off** (default): every start begins with a clean picture.
  * **On**: effects, picture colours, frame and title come back about three seconds after switching on. Switch off with the button. If you pull the battery, only what you set in the menu is saved.
* If a remembered effect misbehaves, **hold the wheel right after switching on** and it starts without it.

### 5.5 The menu

<img src="img/en/walk.webp" width="480" alt="The menu">

| Button | What it does |
|---|---|
| Wheel | next row. After the last row the next tab follows |
| Wheel pressed | opens a list or a slider, confirms a choice |
| Menu (back) | out of a list without a change, from the rows to the icons, from the icons out |

In a list **you see the change in the picture at once**, before you confirm it. The dot marks what is set now. The menu opens where you left it. A dot at the icon of a tab means that something in it is on. While you choose a title, its style or its place, the list gets shorter and moves out of the way, so you see the title.

**Sliders** open as a strip at the bottom, so you see the whole picture. Wheel right is more, left is less, press to confirm, back restores the old value.

**Icons on the picture.** The corner shows what is on. The number 1 to 5 on an icon is the number of the effect in the menu. Choose the corner or switch them off: *Display* → *Icons*.

**Frames of cameras, the phone and the TV** have *Frame Zoom*: from the whole device to only the frame around its screen.

| Tab | What is in it |
|---|---|
| **Files** | your videos with a preview: play, lock, delete. The original player, delete all, format, free space |
| **Picture** | colours, brightness, contrast, saturation, tint from green to purple, vignette in black or white, zoom. The red button at the end brings back the default values |
| **Effects** | five places side by side for five effects on top of each other. Press a place and its effect, style and strength unfold below it, back closes it and the place shows the icon. Below them automatic changes, and a big red button that switches all effects off |
| **Overlays** | frame and its zoom, screen of a TV over everything, signs on the picture, random disturbance, start and end of a clip. The red button at the end switches all of them off |
| **Titles** | five places side by side: three titles with style and place, two stickers with size and place. All of them can be in the video at once. The red button switches them off |
| **Recording** | mode, quality, bitrate, frame rate (60, 30 NTSC, 50, 25 PAL, 24 cinema or your own from 1 to 60), bounce fix, clip time, time lapse. Bitrate and frame rate count from the next recording |
| **Sound** | sound recording, microphone in dB, start beep and stop beep, a beep every few minutes that reminds you that it is still recording, button beep |
| **Display** | icons, histogram (also in RGB), sound level in dB, place of REC and of the recording time, speed info |
| **General** | a guide to all icons, language, colours and transparency of the menu, hints beside the menu, wheel, remember effects, start show, automatic power off, clock, version with a QR code, support me, reset |

**Files.** The newest video is on top. Pressing the wheel on a video offers *Play*, *Lock* and *Delete*. A locked video survives *Delete All*. *Delete All* and *Format SD* can only be confirmed after five seconds, and then the question comes a second time. The line at the bottom shows how full the card is. Leaving the player leads back to the list.

**Beeps.** One means start, two mean stop. In the tab *Sound* each of them can be one, two or none, and it sounds at once. They sound before the recording begins and after it ends, so they are not in the video. Other lengths, tones or numbers are not possible, the beeper of the PowerPlay knows only these two.

**Disturbance.** Digital glitches or noise from a tape come by themselves, every time different. *How Often* goes from every few seconds to every few minutes, for example every 5 to 15 s, and *How Strong* is a slider.

**Histogram and sound level.** Left is dark, right is bright. A red bar at the right end means burnt out white, at the left end lost black. The sound level has the marks of a camcorder: green is fine, yellow is loud, red is too much. The level can be at the bottom, at the top or stand on the left or right, and it never covers the histogram.

**What an icon means.** *General* → *Icon Guide* lists all icons with their names in the order of the alphabet. The crossed out eye beside the heading *Display* says that everything in that tab is only on the screen and never in the video.

**Frame rate.** The camera decides how many pictures there are: NTSC (America, Japan) sends 60 a second, PAL (Europe) sends 50. The PowerPlay can record all of them or fewer, but never more. Smoothest are the numbers of your own standard: 60 or 30 with NTSC, 50 or 25 with PAL. *Custom* opens a slider from 1 to 60: below 24 the file keeps a usual frame rate, so every player opens it, and only the picture changes as rarely as you want. Flickering lamps cannot be cured here, they depend on the shutter of the camera: in Europe use a PAL camera, in America an NTSC one.

**Bounce fix.** An analog camera sends every picture in two halves, and one of them belongs one row lower. The original firmware shows both at the same height, so everything trembles up and down. *Recording* → *Bounce Fix* finds out which half is which and moves it to its place. It is on by default and only matters for 60 / 50 fps.

**Automatic power off.** *General* → *Auto Power Off*. After the chosen time without a camera signal, without sound and without a button the PowerPlay switches itself off. The noise you see without a camera does not count as a picture. Ten seconds before that it warns you, and it never does so while recording.

**Auto FX** shows only one of the effects in places 1 to 5 at a time and changes it by itself. *Interval*: a fixed time from 1 to 60 seconds, a random one between *From* and *To*, or with every clip. *Order*: 1 to 5, 5 to 1 or at random. Empty places are left out.

> [!TIP]
> Five effects at once are a lot of work for the chip. When it cannot keep up it calculates fewer rows or only every second picture. **30 / 25 fps** gives it twice the time. *Display* → *Speed Info* shows what it costs, please send me these numbers.

### 5.6 What to try

Twelve recipes with moving pictures are in the [README](../README.md).

---

<a id="s6"></a>

## 6. Go back to the original state

Both options are flashed exactly like the install in chapter 5. The guide has a page for this, **Back to the original** below the last step: drop your backup there and it saves the finished `powerplay.bin`.

| File | Result |
|---|---|
| **Original `powerplay.bin` v2.0032.01** | Original firmware back, settings to defaults. |
| **`powerplay-original.bin` from chapter 3** | Exactly the state of the backup, settings included. **Rename it back to `powerplay.bin`** before copying. |

1. Format the card as FAT32.
2. Copy one of the two files to it as `powerplay.bin`.
3. Fully charged PowerPlay, switched off, insert the card, switch on, wait until it is done.
4. The PowerPlay deletes `powerplay.bin` from the card by itself. If the file is still there, delete it so the update does not run again.

---

<a id="s7"></a>

## 7. Troubleshooting

**`DumpNor2SD.bin` still has 0 bytes after the backup**
* Wrong name (for example `DumpNor2SD.bin.txt`) or in a folder. Fix it and try again.
* The card is not FAT32. Format it ([appendix](#s8)) and try again.
* There was also a `powerplay.bin` on the card. It wins, delete it.

**After the backup the PowerPlay stopped and does not react**
* That is right, the button does not work now. Unplug the charger, pull the battery, take the card out and delete `DumpNor2SD.bin` from it.

**The guide says it is a different file**
* Another version than 2.0032.01, or a file that somebody already modified (for example INVIZ REPLAY). You need exactly the original v2.0032.01.

**The update does not start**
* The file must be named exactly `powerplay.bin` and be directly on the card.
* The card must be FAT32. Try a card of 32 GB or less.

**The PowerPlay does not accept `powerplay-original.bin`**
* Use the original `powerplay.bin` v2.0032.01 instead and set your settings by hand.

**The original menu opens after installing**
* Is there a line **FX: ...** in it? Please send me its text.
* Check **General → Firmware Version** and repeat the install.

**The picture stutters, freezes or an effect misbehaves**
* Pull the battery and start again. With *Remember Effects* on, hold the wheel right after switching on.
* Tell me which effect it was and what *Display* → *Speed Info* shows.

**The PowerPlay does not start after installing (black screen)**
1. **Do not panic and do not open it yet.**
2. Flash the original `powerplay.bin` (chapter 6). The update from the card is started by the card handling, not by the menus, so it can work even if the rest does not.
3. If that does not help either, the last option is writing the backup straight into the memory chip with a programmer (for example **CH341A** with a **SOIC8** clip). Write the file **`DumpNor2SD.bin`** itself, not `powerplay.bin`. This needs opening the PowerPlay and some experience with electronics. If unsure, write to me on GitHub.

**Never**
* switch off or remove the card during an update,
* put a file named `mcu.bin` on the card,
* flash this to a black PowerPlay SE or Gen2 HDMI.

**Something else, or a wish? Write to me on GitHub, a few words are enough:**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Report a problem</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Ask for an effect</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Tell me how it went</a></b>

---

<a id="s8"></a>

## 8. Appendix: formatting the card as FAT32

> [!CAUTION]
> Formatting erases everything on the card. Copy your recordings off first.

**macOS**
1. Open **Disk Utility**.
2. **View → Show All Devices**.
3. Select the **whole card** on the left (the top entry, not the volume under it).
4. **Erase**: Format **MS-DOS (FAT)**, Scheme **Master Boot Record**, confirm **Erase**.

**Windows, card of 32 GB or less**
1. Right click the card in File Explorer, **Format**.
2. File system **FAT32**, tick **Quick Format**, **Start**.

**Windows, larger card**
* Windows offers only exFAT for these cards. The easiest way is a card of 32 GB or less, formatting it on a Mac, or a FAT32 formatting tool from somebody else.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/en/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/en/star.svg" width="760" alt="A star on GitHub helps too."></a></p>
