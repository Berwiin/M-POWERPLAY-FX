<div align="center">

# M-powerplay-FX

**Live effects, film looks, frames and titles for the white ImmersionRC PowerPlay.**<br>
On the screen and in the recording, switched with the wheel.

<b>Choose your language:</b> &nbsp;<b>English</b> &nbsp;|&nbsp; <a href="docs/README.cs.md">Čeština</a> &nbsp;|&nbsp; <a href="docs/README.es.md">Español</a> &nbsp;|&nbsp; <a href="docs/README.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="docs/README.fr.md">Français</a> &nbsp;|&nbsp; <a href="docs/README.pl.md">Polski</a> &nbsp;|&nbsp; <a href="docs/README.zh.md">中文</a>

<img src="docs/img/en/demo.webp" width="480" alt="Effects changing one after another">

### [Open the step by step guide](https://berwiin.github.io/M-powerplay-FX/?lang=en)

[Manual](docs/MANUAL.md) &nbsp;|&nbsp; [Download](https://github.com/Berwiin/M-powerplay-FX/releases) &nbsp;|&nbsp; [Support](https://ko-fi.com/martinfilip)

</div>

> [!TIP]
> **You can change the language everywhere.** This page: the links at the top. The web guide: the buttons at the top. The menu in the camera: *General* → *Language*.

> [!NOTE]
> **It works.** Version 0.6 was flashed to a real white PowerPlay on 22 December 2026: effects, frames, titles, languages and recording are confirmed on the device.
> **Version 0.8** has a new menu with sliders, icons with numbers, beeps, a CRT and better film, and it keeps your language and colours (0.6 and 0.7 lose them). It passes all tests in the CPU emulator, nobody has confirmed it on a device yet. The guide makes version 0.8. If you want to play safe, take [v0.6](https://github.com/Berwiin/M-powerplay-FX/releases/tag/v0.6).

> [!WARNING]
> Modified firmware can damage the device. You use it at your own risk, without any warranty. Make the backup from step 2 of the guide, it takes three minutes. Not affiliated with ImmersionRC.

## Try this

Three clips, twelve recipes. Every one takes a few turns of the wheel.

**In the skatepark** ([video](https://berwiin.github.io/M-powerplay-FX/video/skate.mp4))

<table><tr><td width="25%" valign="top"><img src="docs/img/tip-skate-1.webp" width="100%" alt="90s skate tape"><br><b>90s skate tape</b><br><sub>Effect 1: <i>Fisheye</i><br>Effect 2: <i>VHS</i>, Strength 3<br>Colours: <i>Retro 90</i><br>Frame: <i>Camcorder 90s</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-skate-2.webp" width="100%" alt="Neon lines"><br><b>Neon lines</b><br><sub>Effect 1: <i>Neon</i>, Strength 8</sub></td><td width="25%" valign="top"><img src="docs/img/tip-skate-3.webp" width="100%" alt="Comic"><br><b>Comic</b><br><sub>Effect 1: <i>Sketch</i><br>Style: <i>Comic</i><br>Colours: <i>Vivid</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-skate-4.webp" width="100%" alt="8 mm summer"><br><b>8 mm summer</b><br><sub>Effect 1: <i>Film</i><br>Frame: <i>8 mm Film</i><br>Vignette: <i>3</i></sub></td></tr></table>

**Night flight** ([video](https://berwiin.github.io/M-powerplay-FX/video/city.mp4))

<table><tr><td width="25%" valign="top"><img src="docs/img/tip-city-1.webp" width="100%" alt="Neon dream"><br><b>Neon dream</b><br><sub>Effect 1: <i>Bloom</i><br>Colours: <i>Vivid</i><br>On Picture: <i>Cinema Bars</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-city-2.webp" width="100%" alt="Heat camera"><br><b>Heat camera</b><br><sub>Effect 1: <i>Thermal</i><br>Style: <i>Rainbow</i><br>On Picture: <i>Viewfinder</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-city-3.webp" width="100%" alt="Kaleidoscope"><br><b>Kaleidoscope</b><br><sub>Effect 1: <i>Kaleido</i><br>Style: <i>6 fold</i><br>Colours: <i>Vivid</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-city-4.webp" width="100%" alt="Old CRT"><br><b>Old CRT</b><br><sub>Effect 1: <i>Glitch</i>, Strength 3<br>Effect 2: <i>CRT TV</i></sub></td></tr></table>

**The train arrives** ([video](https://berwiin.github.io/M-powerplay-FX/video/train.mp4))

<table><tr><td width="25%" valign="top"><img src="docs/img/tip-train-1.webp" width="100%" alt="8 mm, warm"><br><b>8 mm, warm</b><br><sub>Effect 1: <i>Film</i><br>Style: <i>Warm</i><br>Frame: <i>8 mm Film</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-train-2.webp" width="100%" alt="Black and white TV"><br><b>Black and white TV</b><br><sub>Frame: <i>Old TV</i><br>Frame Zoom: <i>4</i><br>Screen: <i>B&W TV</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-train-3.webp" width="100%" alt="Silent film"><br><b>Silent film</b><br><sub>Effect 1: <i>Old Film</i><br>Style: <i>Silent</i><br>Frame: <i>1950s Film</i></sub></td><td width="25%" valign="top"><img src="docs/img/tip-train-4.webp" width="100%" alt="Burning film, wait a moment"><br><b>Burning film, wait a moment</b><br><sub>Frame: <i>Burning Film</i></sub></td></tr></table>

All three scenes are modelled and rendered for this project ([sources](https://github.com/Berwiin/M-powerplay-FX/blob/main/assets/demo)), then sent through the same engine that runs in the camera.

## 30 effects, up to three at once

![30 effects, up to three at once](docs/img/en/effects.webp)

Choose *Effect 1*, *Effect 2* and *Effect 3* and they are put on top of each other. Every effect has its own styles and its own strength on a slider from 1 to 10, and it can change by itself (*Auto FX*) after some seconds or with every clip.

<table><tr><td width="50%">

**Mosaic, 12 shapes**

![Mosaic, 12 shapes](docs/img/en/mosaic.webp)

</td><td>

**Kaleidoscope, 12 mirrors**

![Kaleidoscope, 12 mirrors](docs/img/en/kaleido.webp)

</td></tr></table>

**Infrared, film stocks and dithering**

![Infrared, film stocks and dithering](docs/img/en/looks.webp)

## Old television

![Old television](docs/img/en/crt.webp)

Bent glass, lines of the beam, stripes of the phosphor and a slow bar. Use it as an effect, or as *Screen* over everything else.

## Frames

![Frames](docs/img/en/frames.webp)

Film runs at 16 or 24 pictures a second, with grain, dust, scratches, a lamp that flickers and a gate that is never quite straight. Cameras and the TV are pictures rendered for this project, the live picture sits inside their screen and is never stretched.

**The whole phone, or only its frame.** The slider *Frame Zoom* moves closer until only the border around the screen is left.

![Frame Zoom](docs/img/en/zoom.webp)

<p align="center"><img src="docs/img/burning.webp" width="32%" alt="Burning Film"> <img src="docs/img/en/title.webp" width="32%" alt="Title"> <img src="docs/img/glitch.webp" width="32%" alt="Glitch"></p>

## Your own titles

![Your own titles](docs/img/en/titles.webp)

Write 30 lines in the web guide, in any language and with a font of your choice. In the menu you pick the line, one of 12 styles and the place.

## A menu made for the wheel

<p align="center"><img src="docs/img/en/walk.webp" width="480" alt="A menu made for the wheel"></p>

Seven tabs in the order you need them. Style and strength sit right below their effect. While you scroll the picture changes at once, back takes it back. The menu opens where you left it.

**Sliders** for strength, brightness, contrast, saturation, vignette, zoom, microphone and bitrate. Only a strip at the bottom, so you see what you are doing.

**Icons with numbers.** The corner of the screen shows what is on, and the number 1, 2 or 3 on an icon is the number of the effect in the menu. Put them in any corner or switch them off. They are never recorded.

![A menu made for the wheel](docs/img/en/menu.webp)

English, Čeština, Español, Deutsch, Français, Polski, 中文. Seven languages, 18 colours for the menu and for the selected row.

## And the useful things

| | |
|---|---|
| **Bitrate** | 4, 8, 16, 24, 30 Mbps or stock |
| **Frame Rate** | 60P / 50P or 30P / 25P |
| **Mic Volume** | +18 to −18 dB, mute, automatic |
| **Picture** | 12 looks, brightness, contrast, saturation, vignette, zoom up to 4×, histogram |
| **On Picture** | REC, time, PLAY, rewind, viewfinder, cinema bars, thirds |
| **Start Beep** | two short = recording, one long = stopped. Or choose your own |
| **Wheel** | in the live picture: turn = effect, hold = strength |
| **Turn All Off** | everything off at once |

**What it remembers.** Language, colours, icons, beeps, bitrate, microphone and the other settings always stay. For effects, frames and titles you decide: *General* → *Remember Effects*. Off is the default, then every start is clean. If a remembered effect ever misbehaves, hold the wheel right after switching on and it starts without it.

## How to get it

1. Open the **[guide](https://berwiin.github.io/M-powerplay-FX/?lang=en)** and go step by step: backup, check, your titles, firmware, flashing.
2. No internet at the workbench? Download [`M-powerplay-FX-patcher.html`](https://github.com/Berwiin/M-powerplay-FX/blob/main/M-powerplay-FX-patcher.html) and open it with a double click. Same guide, works offline on Windows and macOS.

You need the original `powerplay.bin` **2.0032.01** from the [maker’s download page](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544). It is not part of this project. The guide adds the effects to your copy inside the browser, nothing is uploaded.

| Model | |
|---|---|
| White ImmersionRC PowerPlay, firmware 2.0032.01 | supported |
| Black PowerPlay SE, Gen2 HDMI (`SigmastarUpgradeSD.bin`) | **no**, different chip |

**Way back:** flash the original `powerplay.bin` in the same manner, or the file the guide makes from your backup.

## A problem, or a wish?

Something does not work, or you miss an effect, a frame or a language? Do not hesitate to write to me here on GitHub. Click, write a few words and send it. English or your own language, both are fine.

<h3 align="center"><a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=problem.md">Report a problem</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=effect_request.md">Ask for an effect</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=test_report.md">Tell me how it went</a></h3>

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
| `engine/device/hook.c`, `store.c`, `stubs.S` | loader, settings and hooks in the firmware |
| `assets/` | sources of frames and demo clips (Blender scripts), icons, texts in seven languages |
| `docs/` | web guide, manuals, [how it is hooked in](docs/HOOKS.md), [findings](docs/FINDINGS.md) |
| `tools/make_readme.py` | writes this page in all languages |

**What is changed in the file:** a small resident part over the vendor's self test functions (only reachable from a serial console), 12 branches into it, one more line in the original menu, 18 unused settings that now hold ours (and the start function no longer cleans them away), and the engine with its data in an area of the flash that is empty (`0x460000` to `0x560000`). The engine is copied to RAM one second after the picture appears and checked by CRC. If anything is wrong it is not used and the camera works like the original. The boot code and the SD update are not touched.

**Tested before every release:** over 900 combinations of effects, frames, titles and picture sizes with memory checks, 200 settings byte for byte on the emulated CPU, every value of every menu row, switching off and on with the settings files the firmware writes, damaged flash data, full memory.

</details>

## Thanks and licence

Scripts, engine and artwork: MIT, see [LICENSE](https://github.com/Berwiin/M-powerplay-FX/blob/main/LICENSE). Fonts: Saira and Noto Sans SC, both SIL Open Font License. The idea of a wheel and a strength knob comes from camcorder style firmware such as INVIZ REPLAY, all code and pictures here are our own. The PowerPlay firmware belongs to its owners and is not part of this repository.

## Support the project

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="docs/img/en/kofi.svg" width="760" alt="This project runs on coffee ko-fi.com/martinfilip"></a></p>

<p align="center">Click the picture or point your phone at the code. The same code is in the camera: <i>General</i> → <i>Support Me</i>.</p>

<p align="center"><a href="https://github.com/Berwiin/M-powerplay-FX"><img src="docs/img/en/star.svg" width="760" alt="A star on GitHub helps too."></a></p>
