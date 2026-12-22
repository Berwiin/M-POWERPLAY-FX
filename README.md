# M-powerplay-FX (experimental)

> [!WARNING]
> **TESTING ONLY.** Flashing modified firmware can **brick** your PowerPlay. Use at your own risk.
> No warranty of any kind. Not affiliated with or endorsed by ImmersionRC.
>
> **Status 22 Dec 2026:** version 0.4 (menus only) was flashed to one real white PowerPlay. It starts,
> shows the picture and records. **Version 0.5 with the live effects has only run in a CPU emulator, not on a device yet.**
>
> **POUZE PRO TESTOVÁNÍ.** Verze 0.4 (jen menu) už na jednom skutečném bílém PowerPlayi běžela.
> **Verze 0.5 s živými efekty zatím běžela jen v emulátoru procesoru.** Na vlastní riziko.

> **Step by step manual (backup, install, going back):** [English](docs/MANUAL.md) · [Česky](docs/NAVOD.md)

Unofficial patch tools for the **white ImmersionRC PowerPlay SD DVR**, firmware **v2.0032.01**:
live video effects on the screen and in the recording, switched with the wheel.

**No firmware is included.** The tools patch your own copy of the stock `powerplay.bin`
and refuse to run on anything else (SHA256 check).

**Where to get the original firmware:** https://orqafpv.freshdesk.com/support/solutions
(section *Software & Firmware*, [PowerPlay](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544)).
This is only a link, the files belong to their owners.

## What version 0.5 does

![effects](docs/img/device_fx.jpg)

* **23 live effects**: Crush, Thermal, Thermal Echo, Prism Echo, RF, Bloom, Solar, Tube, Flip, Acid, VHS, Night,
  Glitch, Neon, Ghost, Grain, Pop, Kaleido, Sepia, B&W, Negative, Mosaic, Old Film.
* **Wheel in the live picture**: down = next effect, up = previous effect, hold up or down = stronger or weaker.
  The name shows on the screen for a moment (not in the recording). Can be switched off in the menu.
* New entries on the menu page **Dvr**, every one on its own:

| Entry | Values |
|---|---|
| Effect | Off and the 23 effects |
| FX Strength | Normal, Max, Soft, Light |
| Look | Normal, Vivid, Pale, Warm, Cold, Retro 80, Retro 90, Teal, Pink, Forest, Faded, Noir |
| Contrast | Normal, Soft, Strong, Max, Darker, Brighter |
| Vignette | Off, 1 to 5 |
| Overlay | REC, REC + Time, PLAY, Rewind, Fast Forward, Viewfinder, 16:9 Bars, Cinema Bars, Thirds, Cross, Info |
| Wheel | Effects, Off |
| Movie Quality, Sound Record, MIC Sensitivity, Movie Clip Time, Video Time Lapse | hidden entries of the stock firmware |

* Two bugs of the stock menu are fixed: long lists did not scroll (main page and submenus).
* **After switching off and on, all effects are off.** This is on purpose while the project is being tested:
  an effect that misbehaves can never survive a restart.

The *Info* overlay shows picture size and milliseconds per frame for recording and screen. Please include it in test reports.

![looks, contrast, vignette](docs/img/device_look.jpg)
![overlays](docs/img/device_ovl.jpg)

The effect names and the idea of a wheel and a strength knob follow camcorder style firmware such as INVIZ REPLAY.
All code and artwork here is our own.

## Supported hardware

| Model | Supported |
|---|---|
| White ImmersionRC PowerPlay, firmware v2.0032.01 (update file `powerplay.bin`) | Yes, experimental |
| Black PowerPlay SE / Gen2 HDMI (update file `SigmastarUpgradeSD.bin`) | **No.** Different chip |

## Step 0: back up and verify first (read only)

The stock firmware can dump the whole SPI flash to the SD card by itself.

1. FAT32 card, **no** `powerplay.bin` on it.
2. Create an empty file named exactly `DumpNor2SD.bin` in the card root.
3. Power on. After a while the screen says the dump is OK and then stays like that (a green letter D). The power button
   does not work in this state: **pull the battery** to switch off.
4. The file must have exactly 8,388,608 bytes. Keep 2 copies on your computer. **Delete it from the card**, otherwise the device dumps and stops on every start.
5. Drop the file into the patcher (below), it must say *COMPATIBLE*. Or with Python:

```
python3 tools/dumptools.py check DumpNor2SD.bin stock/powerplay.bin
python3 tools/dumptools.py restore DumpNor2SD.bin restore/powerplay.bin
```

## Easiest way: patch it yourself, no install

| System | How |
|---|---|
| **Windows, macOS** (offline) | Download [`M-powerplay-FX-patcher.html`](M-powerplay-FX-patcher.html) (on GitHub: *Download raw file*), double click it, it opens in your browser |
| **Any system** (online) | Open **https://berwiin.github.io/M-powerplay-FX/** |
| **iPhone, iPad, Android** | Open the online page in Safari or Chrome, pick `powerplay.bin` from Files, the result lands in Downloads. Copy it to the SD card with a USB-C card reader |

Everything runs locally, nothing is uploaded.

## Build with Python

```
pip install -r requirements.txt
python3 build.py stock/powerplay.bin        # writes out/powerplay.bin
```

The effect engine is already compiled in `engine/device/fxdev.json`. To change it you need `arm-none-eabi-gcc`:
`make -C engine/device`, then build again. See [engine/README.md](engine/README.md).

## Flash (only after step 0)

1. Fully charged device, FAT32 card, only `powerplay.bin` in the root.
2. Power on. The screen shows *Write ARM Firmware* with a progress bar. Do not switch off or remove the card.
3. Menu settings reset to defaults after an update.
4. To go back, flash the stock `powerplay.bin` (or your restore file) the same way.
5. Do **not** put a file named `mcu.bin` on the card.

## What is changed (and nothing else)

| File offset | Change |
|---|---|
| `0x10` | MD5 header, recomputed |
| `0x5F514`, `0x5F65C` | scaler task: finished frames (recording, screen) pass through the engine first |
| `0x645EC`, `0x77B68` | text lookup accepts our own texts; wheel in the live picture |
| `0x693A4` to `0x69A73` | MCU update routine (runs only if `SD:\mcu.bin` exists) returns at once, its space holds tables |
| `0x7D33C`, `0x7D92C` | menu scrolling fixes |
| `0x1EBEE0` to `0x1F1393` | engine and menus, over the vendor's OS self test functions (only reachable from a serial console) |
| `0x1F2C40` | the console command that starts those self tests does nothing |
| `0x3711C8`, `0x372720` | value range of the FX Strength setting; *Dvr* page list |

The boot code, the SD update and the flash layout are not touched. Details: [docs/FINDINGS.md](docs/FINDINGS.md).

## Help wanted: test reports

If you try it, please open an issue with the **Test report** template.

## License

Scripts and engine: MIT, see [LICENSE](LICENSE). The PowerPlay firmware belongs to its owners and is not part of this repository.
