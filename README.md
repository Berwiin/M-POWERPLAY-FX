<div align="center">

# M-powerplay-FX

**Live effects, film looks, frames and titles for the white ImmersionRC PowerPlay.**
On the screen and in the recording, switched with the wheel.

<img src="docs/img/demo.gif" width="520" alt="Effects changing one after another">

### [Open the step by step guide](https://berwiin.github.io/M-powerplay-FX/) &nbsp;|&nbsp; [Download](https://github.com/Berwiin/M-powerplay-FX/releases) &nbsp;|&nbsp; [Česky](docs/NAVOD.md) &nbsp;|&nbsp; [Manual](docs/MANUAL.md) &nbsp;|&nbsp; [Support](https://ko-fi.com/martinfilip)

</div>

> [!NOTE]
> **It works.** Version 0.6 was flashed to a real white PowerPlay on 22 December 2026: effects, frames, titles, languages and recording are confirmed on the device.
> **Version 0.8** has a new menu with sliders, icons with numbers, beeps, a CRT and better film, and it keeps your language and colours (0.6 and 0.7 lose them). It passes all tests in the CPU emulator, nobody has confirmed it on a device yet.
> The guide below makes version 0.8. If you want to play safe, take [v0.6](https://github.com/Berwiin/M-powerplay-FX/releases/tag/v0.6).

> [!WARNING]
> Modified firmware can damage the device. You use it at your own risk, without any warranty. Make the backup from step 2 of the guide, it takes three minutes.
> Not affiliated with ImmersionRC.

## Try this

Four recipes, every one takes a few turns of the wheel.

**In the skatepark** ([video](https://berwiin.github.io/M-powerplay-FX/video/skate.mp4))

<table><tr><td width="46%"><img src="docs/img/tip-skate.webp" alt="Skateboarder with four different looks"></td><td>

| | In the menu |
|---|---|
| **90s skate tape** | Effect 1 *Fisheye*, Effect 2 *VHS* (strength 3), Colours *Retro 90*, Frame *Camcorder 90s* |
| **Neon lines** | Effect 1 *Neon*, strength 8 |
| **Comic** | Effect 1 *Sketch*, style *Comic*, Colours *Vivid* |
| **8 mm summer** | Effect 1 *Film*, Frame *8 mm Film*, Vignette 3 |

</td></tr></table>

The scene is modelled and rendered for this project ([sources](assets/demo)), then sent through the same engine that runs in the camera.

## 30 effects, up to three at once

![All effects](docs/img/effects.jpg)

Choose *Effect 1*, *2* and *3* and they are put on top of each other. Every effect has its own styles and its own strength on a slider from 1 to 10, and it can change by itself (*Auto FX*) after some seconds or with every clip.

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

Seven tabs in the order you need them: effects, picture, overlays, recording, sound, card, general. Style and strength sit right below their effect. While you scroll the picture changes at once, back takes it back. The menu opens where you left it.

**Sliders** for strength, brightness, contrast, saturation, vignette, zoom, microphone and bitrate. Only a strip at the bottom, so you see what you are doing.

**Icons with numbers.** The corner of the screen shows what is on, and the number 1, 2 or 3 on an icon is the number of the effect in the menu. Put them in any corner or switch them off. They are never recorded.

![Menu](docs/img/menu.png)

English, Čeština, Español, Deutsch, Français, Polski, 中文. 18 colours for the menu and for the selected row.

## And the useful things

| | |
|---|---|
| **Bitrate** | 4, 8, 16, 24, 30 Mbps or stock |
| **Frame rate** | 60P / 50P or 30P / 25P |
| **Microphone** | +18 to −18 dB, mute, automatic |
| **Picture** | 12 looks, brightness, contrast, saturation, vignette, zoom up to 4×, histogram |
| **Overlays** | REC, timecode, PLAY, rewind, viewfinder, cinema bars, thirds |
| **Beeps** | two short = recording, one long = stopped. Or choose your own, with a reminder while recording |
| **Wheel** | in the live picture: turn = effect, hold = strength |
| **Turn All Off** | everything off at once |

**What it remembers.** Language, colours, icons, beeps, bitrate, frame rate, microphone and the other settings always stay. For effects, colours of the picture, frames and titles you decide: *General, Remember Effects*. Off is the default, then every start is clean. If a remembered effect ever misbehaves, hold the wheel right after switching on and it starts without it.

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

**What is changed in the file:** a small resident part over the vendor's self test functions (only reachable from a serial console), 12 branches into it, one more line in the original menu, 18 unused settings that now hold ours (and the start function no longer cleans them away), and the engine with its data in an area of the flash that is empty (`0x460000` to `0x560000`). The engine is copied to RAM one second after the picture appears and checked by CRC. If anything is wrong it is not used and the camera works like the original. The boot code and the SD update are not touched.

**Tested before every release:** over 1000 combinations of effects, frames, titles and picture sizes with memory checks, 200 settings byte for byte on the emulated CPU, every value of every menu row, switching off and on with the settings files the firmware writes, damaged flash data, full memory.

</details>

## Thanks and licence

Scripts, engine and artwork: MIT, see [LICENSE](LICENSE). Fonts: Saira and Noto Sans SC, both SIL Open Font License. The idea of a wheel and a strength knob comes from camcorder style firmware such as INVIZ REPLAY, all code and pictures here are our own. The PowerPlay firmware belongs to its owners and is not part of this repository.

## Support the project

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="docs/img/kofi.svg" width="760" alt="This project runs on coffee. Support it on Ko-fi, ko-fi.com/martinfilip"></a></p>

<p align="center">Click the picture or point your phone at the code. The same code is in the camera: <i>General, Support Me</i>.</p>

<h3 align="center"><a href="https://github.com/Berwiin/M-powerplay-FX/stargazers">★</a> &nbsp;A star on GitHub helps too.</h3>
