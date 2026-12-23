<div align="center">

# M-powerplay-FX

**Live effects, film looks, frames and titles for the white ImmersionRC PowerPlay.**
On the screen and in the recording, switched with the wheel.

<img src="docs/img/demo.gif" width="520" alt="Effects changing one after another">

### [Open the step by step guide](https://berwiin.github.io/M-powerplay-FX/) &nbsp;|&nbsp; [Download](https://github.com/Berwiin/M-powerplay-FX/releases) &nbsp;|&nbsp; [Česky](docs/NAVOD.md) &nbsp;|&nbsp; [Manual](docs/MANUAL.md)

</div>

> [!NOTE]
> **It works.** Version 0.6 was flashed to a real white PowerPlay on 22 December 2026: effects, frames, titles, languages and recording are confirmed on the device.
> **Version 0.7** (new menu, beeps, remembered settings, CRT, better film) fixes what that test showed. It passes all tests in the CPU emulator, nobody has confirmed it on a device yet.
> The guide below makes version 0.7. If you want to play safe, take [v0.6](https://github.com/Berwiin/M-powerplay-FX/releases/tag/v0.6).

> [!WARNING]
> Modified firmware can damage the device. You use it at your own risk, without any warranty. Make the backup from step 2 of the guide, it takes three minutes.
> Not affiliated with ImmersionRC.

## 30 effects, up to three at once

![All effects](docs/img/effects.jpg)

Choose *Effect 1*, *2* and *3* and they are put on top of each other. Every effect has its own styles, four strengths and it can change by itself (*Auto FX*) after some seconds or with every clip.

<table><tr><td width="50%">

**Mosaic, 12 shapes**

![Mosaic](docs/img/mosaic.jpg)

</td><td>

**Kaleido, 12 mirrors**

![Kaleido](docs/img/kaleido.jpg)

</td></tr></table>

**Infrared, film stocks and dithering**

![Looks](docs/img/looks.jpg)

## Old television

![CRT](docs/img/crt.jpg)

Bent glass, lines of the beam, stripes of the phosphor and a slow bar. Use it as an effect, or as *Screen* over everything else.

## Frames

![Frames](docs/img/frames.jpg)

Film runs at 16 or 24 pictures a second, with grain, dust, scratches, a lamp that flickers and a gate that is never quite straight. Cameras and the TV are pictures rendered for this project, the live picture sits inside their screen and is never stretched.

<p align="center"><img src="docs/img/burning.gif" width="32%" alt="Burning film"> <img src="docs/img/title.gif" width="32%" alt="Title"> <img src="docs/img/glitch.gif" width="32%" alt="Glitch"></p>

## Your own titles

![Titles](docs/img/titles.jpg)

Write 30 lines in the web guide, in any language and with a font of your choice. In the menu you pick the line, one of 12 styles and the place.

## A menu made for the wheel

<p align="center"><img src="docs/img/menu.gif" width="480" alt="Walking through the menu"></p>

Seven tabs, things that belong together are together. While you scroll through a list the picture changes at once. The menu opens where you left it.

![Menu](docs/img/menu.png)

English, Čeština, Español, Deutsch, Français, Polski, 中文. 18 colours for the menu and for the selected row. Icons in a corner of your choice show what is switched on.

## And the useful things

| | |
|---|---|
| **Bitrate** | 4, 8, 16, 24, 30 Mbps or stock |
| **Frame rate** | 60P / 50P or 30P / 25P |
| **Microphone** | +18 to −18 dB, mute, automatic |
| **Picture** | 12 looks, contrast, vignette, zoom up to 4×, histogram |
| **Overlays** | REC, timecode, PLAY, rewind, viewfinder, cinema bars, thirds |
| **Beeps** | two short = recording, one long = stopped. Or choose your own, with a reminder while recording |
| **Wheel** | in the live picture: turn = effect, hold = strength |
| **Turn All Off** | everything off at once |

After switching off, all effects are off again. That is on purpose: an effect that misbehaves can never survive a restart. Language, colours, icons, beeps, bitrate, frame rate, microphone, strength and wheel are remembered.

## How to get it

1. Open the **[guide](https://berwiin.github.io/M-powerplay-FX/)** and go step by step: backup, check, your titles, firmware, flashing. It speaks the same seven languages.
2. No internet at the workbench? Download [`M-powerplay-FX-patcher.html`](M-powerplay-FX-patcher.html) and open it with a double click. Same guide, works offline on Windows and macOS.

You need the original `powerplay.bin` **2.0032.01** from the [maker's download page](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544). It is not part of this project. The guide adds the effects to your copy inside the browser, nothing is uploaded.

| Model | |
|---|---|
| White ImmersionRC PowerPlay, firmware 2.0032.01 | supported |
| Black PowerPlay SE, Gen2 HDMI (`SigmastarUpgradeSD.bin`) | **no**, different chip |

**Way back:** flash the original `powerplay.bin` in the same manner, or the file the guide makes from your backup.

## Tried it?

Please [tell us](https://github.com/Berwiin/M-powerplay-FX/issues/new?template=test_report.md), even one line helps. Useful numbers: *General, Speed Info*.

<details>
<summary><b>For developers</b></summary>

```
python3 build.py stock/powerplay.bin              # writes out/powerplay.bin, only from the exact original (SHA256)
make -C engine/device && make -C engine/device host   # rebuild the engine, needs arm-none-eabi-gcc
python3 tools/emutest.py out/powerplay.bin        # runs the patched firmware code on an emulated Cortex-A7
```

| Where | What |
|---|---|
| `engine/device/fx.c`, `deco.c` | effects, frames and titles |
| `engine/device/menu.c`, `ui.c` | menu, texts |
| `engine/device/hook.c`, `stubs.S` | loader and hooks in the firmware |
| `assets/` | sources of frames (Blender scripts), icons, texts, demo clip |
| `docs/` | web guide, manual, [how it is hooked in](docs/HOOKS.md), [findings](docs/FINDINGS.md) |

**What is changed in the file:** a small resident part over the vendor's self test functions (only reachable from a serial console), 12 branches into it, one more line in the original menu, value ranges of 14 unused settings, and the engine with its data in an area of the flash that is empty (`0x460000` to `0x560000`). The engine is copied to RAM one second after the picture appears and checked by CRC. If anything is wrong it is not used and the camera works like the original. The boot code and the SD update are not touched.

**Tested before every release:** over 1000 combinations of effects, frames, titles and picture sizes with memory checks, 200 settings byte for byte on the emulated CPU, every value of every menu row, the settings file the firmware writes, damaged flash data, full memory.

</details>

## Thanks and licence

Scripts, engine and artwork: MIT, see [LICENSE](LICENSE). Fonts: Saira and Noto Sans SC, both SIL Open Font License. The idea of a wheel and a strength knob comes from camcorder style firmware such as INVIZ REPLAY, all code and pictures here are our own. The PowerPlay firmware belongs to its owners and is not part of this repository.
