# M-powerplay-FX (experimental)

> [!WARNING]
> **TESTING ONLY. NOTHING HERE HAS BEEN TRIED ON A REAL DEVICE YET.**
> Everything was built by reverse engineering the firmware file on a computer.
> Flashing a modified firmware can **brick** your PowerPlay. Use at your own risk.
> No warranty of any kind. Not affiliated with or endorsed by ImmersionRC.
>
> **POUZE PRO TESTOVÁNÍ. NIC Z TOHO ZATÍM NEBYLO VYZKOUŠENO NA SKUTEČNÉM ZAŘÍZENÍ.**
> Nahrání upraveného firmwaru může PowerPlay nevratně poškodit. Na vlastní riziko.

> **Step by step manual (backup, install, going back):** [English](docs/MANUAL.md) · [Česky](docs/NAVOD.md)

Unofficial patch tools for the **white ImmersionRC PowerPlay SD DVR**, firmware **v2.0032.01**.
They unlock camera features that already exist inside the stock firmware but are hidden on PowerPlay.

**No firmware is included.** The tools patch your own copy of the stock `powerplay.bin`
and refuse to run on anything else (SHA256 check).

## What it does

The firmware is built on a dashcam SDK. Its camera menu ("Movie Mode", 23 items) is never shown
on PowerPlay, which only shows the pages *Dvr* and *General*. The patch adds these existing SDK
items to the *Dvr* page:

| Item | Values |
|---|---|
| Effect | 14 entries: Normal, Sepia, B&W, Negative, Emboss, Oil, Sketch, Crayon, Vivid, Mode 1 to Mode 5 |
| Color | Natural, Vivid, Pale |
| Contrast, Saturation, Sharpness, Gamma | image adjustments |
| Movie Quality | Super Fine, Fine |
| Sound Record, MIC Sensitivity | audio |
| Movie Clip Time | Off, 1, 2, 3, 5, 10 min |
| Video Time Lapse | Off, 1, 5, 10, 30, 60 s |

The ISP of the chip supports 24 image effects (IDs 0 to 23); the stock menu used 4.
Normal (0), Sepia (2), Negative (3) and B&W (17) are proven by the stock firmware.
The rest are mapped from the SDK effect list and still need to be checked on hardware.
`out/scan` is a second build that lists the 10 remaining effects so testers can see all 24.

## Supported hardware

| Model | Supported |
|---|---|
| White ImmersionRC PowerPlay, firmware v2.0032.01 (update file `powerplay.bin`) | Yes, untested |
| Black PowerPlay SE / Gen2 HDMI (update file `SigmastarUpgradeSD.bin`) | **No.** Different chip |

## Step 0: back up and verify first (read only, no risk)

The stock firmware can dump the whole SPI flash to the SD card by itself.

1. FAT32 card, **no** `powerplay.bin` on it.
2. Create an empty file named exactly `DumpNor2SD.bin` in the card root.
3. Power on. The firmware writes the full flash (about 8 MB) into that file and stops. Wait a minute, power off.
4. Copy `DumpNor2SD.bin` to your computer (keep 2 copies). **Delete it from the card**, otherwise the device dumps and stops on every start.
5. Check that your device runs exactly the firmware these tools expect:

```
python3 tools/dumptools.py check DumpNor2SD.bin stock/powerplay.bin
```

Both *IPL* and *main program* must say `IDENTICAL`. If not, do not flash anything from this project.

6. Make an update file that restores your exact current state (settings included):

```
python3 tools/dumptools.py restore DumpNor2SD.bin restore/powerplay.bin
```

## Easiest way: patch it yourself, no install

You bring your own stock `powerplay.bin`, the patcher turns it into the modified one.
Everything runs locally, nothing is uploaded. The modified firmware itself is not stored in this
repository because the original firmware belongs to ImmersionRC.

| System | How |
|---|---|
| **Windows, macOS** (offline) | Download [`M-powerplay-FX-patcher.html`](M-powerplay-FX-patcher.html) (on GitHub: *Download raw file*), double click it, it opens in your browser |
| **Any system** (online) | Open **https://berwiin.github.io/M-powerplay-FX/** |
| **iPhone, iPad, Android** | Open the online page in Safari or Chrome, pick `powerplay.bin` from Files, the result lands in Downloads. Copy it to the SD card with a USB-C card reader |

The patcher also checks your `DumpNor2SD.bin` backup (step 0) and can build a restore file from it.

## Build with Python


```
pip install -r requirements.txt
python3 build.py stock/powerplay.bin
```

Output: `out/main/powerplay.bin` and `out/scan/powerplay.bin`.
Custom effect list (up to 13, labels must be strings that exist in the firmware):

```
python3 tools/fxmenu.py stock/powerplay.bin out.bin 15:Emboss 2:Sepia "12:Warm Color"
```

## Flash (only after step 0)

1. Fully charged device, FAT32 card, only `powerplay.bin` in the root.
2. Power on, let the update finish, do not switch off or remove the card.
3. Menu settings reset to defaults after an update.
4. To go back, flash the stock `powerplay.bin` (or your restore file) the same way.
5. Do **not** put a file named `mcu.bin` on the card (see below).

## What is changed (and nothing else)

| File offset | Change |
|---|---|
| `0x10` to `0x1F` | MD5 header, recomputed |
| `0x600B0` to `0x600E7` | effect setter: menu value to ISP effect ID through a byte table |
| `0x693A4` to `0x69A73` | MCU firmware update routine (runs only if `SD:\mcu.bin` exists) returns at once; its space holds the new menu items |
| `0x372720` to `0x372727` | *Dvr* page: item count and list |
| `0x374C04` to `0x374C0B` | *Effect* menu: item count and list |

Details and the safety audit: [docs/FINDINGS.md](docs/FINDINGS.md).

## Help wanted: test reports

If you try it, please open an issue with the **Test report** template: device, does it boot,
which menu items appear, what each effect looks like (photos welcome).

## FX engine (desktop preview, not in the firmware yet)

[`engine/`](engine/) contains 18 live effects (THERMAL ECHO, PRISM ECHO, RF, BLOOM, VHS, GLITCH and more)
and camcorder overlays (blinking REC, timecode, date stamp, battery, audio meter, vignette, tape rewind,
frame guides, icons, blue CAMERA SET menu), each with its own switch and level 0 to 10.
It runs on a computer for previews; hooking it into the PowerPlay firmware is the next big step
(candidate hook points: [docs/HOOKS.md](docs/HOOKS.md)).

![effects](docs/img/effects.jpg)

## License

Scripts: MIT, see [LICENSE](LICENSE). The PowerPlay firmware belongs to its owners and is not part of this repository.
