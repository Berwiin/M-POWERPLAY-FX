# Changelog

Only what was added or fixed. The newest version is on top.

## v1.2.4 (28 December 2026)

**New**
* **TV Sign has a page of its own:** the sign, its colour, its *Size* with a slider in ten steps, and *Blink* (off, slow, fast). *Overlays*, *TV Sign*, OK.
* Owners of the black SE and of the HDMI models can get in touch from the first step of the web guide.

**Better**
* While the sign is being set it stands above the menu, so it can always be seen.
* Web guide: the warning about other .bin files is a red line of its own.

## v1.2.3 (28 December 2026)

**New**
* **TV Sign:** the words an old TV and its video recorder wrote into the picture. VIDEO, AV, CH 03, PLAY, STOP, PAUSE, REW, FF, SLOW, REC, EJECT, SP, LP, STEREO, TRACKING, VOLUME, MUTE, NO SIGNAL, in green, white, yellow or cyan. *Overlays*, *TV Sign*.

**Better**
* The countdown before switching off is a small panel in the look of the menu, top right, with a line that gets shorter.
* *Speed Info* also shows the codes of the last four buttons.
* Web guide and manual: the SD card does not have to be empty. *DCIM* and *IndexData.txt* may stay, but there must be no second .bin file.

**Fixed**
* **Any button stops the countdown** before switching off, and does nothing else at that moment.
* **The wheel outside the menu** listened to codes that the buttons never send. Now it knows the real ones. It is marked as experimental until it is confirmed on the device.

## v1.2.2 (28 December 2026)

**Better**
* The project has a new address: *github.com/TheBerwin/M-POWERPLAY-FX*. The page *Firmware Version* and its QR code lead there, and so do all links of the guide, the demo and the manuals.

## v1.2.1 (28 December 2026)

**Better**
* **The wheel outside the menu has a page of its own:** *General*, *Wheel in Live View*, OK. There is *Effect 1* with *Wheel Order* and *Wheel Effects*, or *Macros* with the four moves *Turn Left*, *Turn Right*, *Hold Left* and *Hold Right*. After choosing *Macros* the marker stands on the first of them.
* Rows that open a page show a small arrow.
* Demo: an own video can be used as the picture instead of the camera.

## v1.2.0 (28 December 2026)

**New**
* **Macros for the wheel:** outside the menu, turning left, turning right, holding left and holding right can each start an effect of your choice. The same move again switches it off. *General*, *Wheel in Live View*, *Macros*. The other choice, *Effect 1*, works as before.
* **Auto FX goes through the effects in places 1 to 5**, one at a time, each with its own style and strength. The time is fixed (1 to 60 seconds), random between two times, or it changes with every clip. The order is 1 to 5, 5 to 1 or at random.

**Better**
* The line about support is only on the start picture. The start show, own pictures with effects and own start videos run without it. It is written in white letters with a black rim, so it can be read on every picture without a bar behind it.
* Web guide: all 70 stickers are selected from the start (fewer only when many languages are added), the button that makes the firmware stands in the middle, the next open step stands out, and after the installation the screen shows that everything is ready.
* Demo: the menu has all eleven languages.
* Minor fixes.

## v1.1.1 (28 December 2026)

**New**
* **Languages of the menu can be added and removed freely**, eleven are there. English is the standard, it can be removed too when there is another one. All 70 stickers and a start video now fit together.
* **One more effect for every title:** glitch, blur, long shadow, outline, glow, wave and shake. It works with all twelve styles.
* **New effect Echo:** what moves leaves a bright copy in its own colours, also shorter, longer or dark.
* **The wheel in the live picture** goes only through the effects that are ticked in *Wheel Effects*, in order or shuffled (*Wheel Order*). Shuffled means that every effect comes once before one of them comes again.
* **Date and time** are set on a page in the style of the menu.
* **Files** shows how full the card is, with a bar and in percent.
* When the PowerPlay is switched off, the code for the support page is shown while everything is closed.

**Better**
* *Delete All* and *Format SD* can only be confirmed after five seconds, and then the question comes a second time.
* *Picture* is the second tab, *Effects* the third one. The red buttons that switch a tab off are the same everywhere and stand at the very bottom.
* The help beside the menu is only as big as its text.
* A set of titles without any text says that nothing has been added.
* The first sticker starts in the top left corner, the second one in the top right corner.
* The line at the bottom of the start screen stands in white letters on a black bar, so it can be read on every picture and video.
* Web guide: nine steps, the start screen is an optional part of the last step before flashing. Installing is shown on the camera, stickers get bigger under the mouse, own titles can be filled with random texts, all clips run without a seam.

**Removed**
* Three beeps: the beeper of the PowerPlay always made two long ones of them. One, two and none remain.

## v1.1.0 (28 December 2026)

**New**
* **Titles, five places:** three for text and two for stickers, side by side like the effects. All of them can be in the video at the same time, titles in the same place stand above each other.
* **70 stickers that look like photos:** cassettes, cameras, games, and a whole beach with palms, a flamingo ring and a cocktail. In the web guide a click switches each of them on or off, space for a start video is always kept. Four sizes, nine places.
* **Classic Tape**, the picture of a video recorder everybody knows from films: PLAY, a red REC that blinks, the battery, the counter, time and date. In *On Picture*. *Date in Picture* below it takes the date and time from the clock, or your own year, month, day, hour and minute. It is also used by *Video 8* and *Camcorder 90s*.
* **Frame Rate:** 60 fps NTSC, 50 fps PAL, 30 fps NTSC, 25 fps PAL, 24 fps like in the cinema, and *Custom* with a slider from 1 to 60. What is left out is spread evenly.
* **Hints:** a short explanation of every effect and setting beside the menu. Can be switched off in General.
* **Icon Guide** in folders: effects, frames, signs on the picture, menu, other signs. Every icon with an explanation.
* The tabs on the left stay visible on every page of the menu.
* **Web guide:** from the choice of the language on, the small screen runs the real new menu with your titles, stickers and languages. A checked backup can be used as the original firmware with one click. The case turns black when you choose the black one. A small mark explains why the black one is not tested yet. All texts are shorter and neutral.

**Better**
* **Mosaic** starts with much smaller pieces. *Stars* stand upright and have round corners.
* **Auto Power Off** asks the video chip whether there is a signal and listens to the microphone. The noise without a camera no longer counts as a picture.
* *Speed Info* shows PAL, NTSC or no signal.
* *Wheel in Live View* says what it is about: turning the wheel outside the menu changes the effect, or does nothing.
* *3 x* beeps really beep three times, before only two of them were heard.
* Settings of v1.0.0 are kept after the update.
* The web guide fits on one screen and does not move between the steps. The steps for flashing are shorter.

## v1.0.0 (27 December 2026)

**New**
* **Effects page:** five places side by side. Press one and effect, style and strength unfold below it, then the place shows the icon of the effect. The big red *Turn All Off* is at the end.
* **Bounce Fix:** the two halves of every TV picture are put to the same height, so nothing trembles up and down. It is in Recording and on from the start.
* **Sound level at the side:** at the bottom, at the top, or standing on the left or right. It never covers the histogram.
* **Icon Guide** in General: every icon with its name, in the order of the alphabet.
* A crossed out eye beside *Display*: these things are only on the screen, never in the video.
* **More languages:** Japanese, Korean, Italian and Portuguese in the web guide, the demo and the README. For the PowerPlay you add them in the guide. The guide also sets the language it speaks after switching on.
* **Web guide:** titles in two columns of 15 lines, or your own set. A page for the way back to the original firmware. It takes the ZIP file of the maker and remembers the original in your browser. The small screen shows a moving clip, five of them to choose from.

**Better**
* The newest videos are at the top of the list.
* *Frame Rate* also says NTSC and PAL.
* *Beep During REC* says what it does: a beep after 1, 5 or 10 minutes, so you know it is still recording.
* The QR codes are easier to scan, with our M in the middle.
* On the PowerPlay the start show ends with a line about support in your language, also over your own picture or video.
* **Demo:** the drifting car is first, all clips run in a loop without a jump, the small lever on the case can be dragged to the side and pressed, a round green button on the case goes one step back.

**Fixed**
* The start show was cut off right after switching on. A message about the battery was taken for a button.
* The bar and the time in the player flickered.
* The demo flickered and got slow in Safari on a Mac when the menu was pulled out.

## v0.11 (24 December 2026)

**New**
* **Start show:** a laser finds the letter M, which splits it into all colours. When the laser moves, the colours move too.
* **Your own video at the start.** The web guide cuts it (up to 3 seconds), makes it small and shows how it will look on the device. Your own picture is still possible.
* **[Demo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html):** the whole menu and all effects in the browser, with five clips or your own camera. An arrow on the case puts the menu beside the PowerPlay.
* **Red buttons** at the end of a tab: *Turn All Off* in Effects, *Turn All Off* in Overlays, *Default Values* in Picture. Each one only changes its own tab.
* The web guide looks like the menu.

**Better**
* **Start Beep and Stop Beep:** one, two, three or off, each of them on its own. Standard is one for start and two for stop. "Long" and "very long" are gone, the beeper of the PowerPlay cannot do that.
* *Select Colour* stands above *Menu Colour*.
* White letters on the blue row, easier to read on the small screen.
* The name of an effect no longer shows through the open menu.

**Removed**
* Start Melody.

## v0.10 (23 December 2026)

**New**
* **Titles in two languages.** The web guide takes thirty lines for each of them. On the device you change the language at the top of the title list, and it is remembered.
* **The title is visible while you choose it.** The list gets shorter and moves out of the way, also for the style and the place.
* **Tint** from green to purple, with a slider.
* **Vignette** in black or white.
* The web guide asks which PowerPlay you have. Black ones with firmware 2.0032.01 can use it too, not tested yet.
* New logo and start picture. The QR code on the version page has the logo in its middle.

**Better**
* Blue is the standard colour of the menu again, orange can be chosen.
* All lines of the title list have the same lettering.

**Fixed**
* **Transparency of the menu** did nothing on the device. Now every step from 0 to 100 % works.
* **Sound level** did not move. The microphone is now also started in the live picture. Both bars show the same, so it is right with mono cameras too.

## v0.9 (23 December 2026)

**New**
* **Files** is the first tab: list of videos with a preview, play, lock, delete, delete all, free space. The player has a bar in the style of the menu and returns to the list.
* Up to **five effects** at once.
* Effects of old Sony, Canon and Panasonic camcorders: Strobe, Flash, Slow Shutter, Delay, 4, 9 and 16 pictures, Still in Picture, Ball, Cube, Flag, Colour Mask, Lumi Key, Art, Pastel, Oil Paint, Relief, Slim, Stretch, Funhouse.
* **Bad Tape**: Tracking, Rewind, Fast Forward, Dropouts, Crumpled, Dirty Heads.
* **Disturbance**: digital glitches or tape noise that come by themselves, every time different. You choose how often and how strong.
* **Clip Fade**: ten ways to open and close a clip.
* **Start picture** that runs through a few effects. Your own one can be put in with the web guide.
* **Start Melody**: twenty well known tunes, or off.
* RGB histogram and a **sound level** in dB for left and right.
* New REC sign and recording time, each of them can be moved or switched off.
* **Auto Power Off** after 1 to 60 minutes without a picture and without a button.
* Slider for the **transparency** of the menu.
* Page with the version, QR code and link to this project.
* Film styles Super 8 and Home Movie.
* Web guide: dark by itself when the system is dark, picture of the real device, green tick or red cross after the check, original firmware can be taken from your own backup.

**Better**
* Film, glitch and tape look much closer to the real thing, without blocks.
* All texts of the menu have the same size.
* The wheel turned to the right always means more, also on sliders and for the strength of an effect.
* Start and stop beeps are no longer in the video.
* The histogram is not shown when no camera is connected.

**Fixed**
* Wrong colours of the menu, QR code that let the picture shine through.

## v0.8 (23 December 2026)

* Sliders for strength, brightness, contrast, saturation, vignette, zoom, microphone and bitrate.
* Icons in the corner carry the number of the effect.
* Language, colours and all settings of the camera stay after switching off. Remember Effects decides about the effects.
* Frame Zoom.
* Support Me with a QR code.

## v0.7 (23 December 2026)

* New menu with tabs, the picture changes while you scroll.
* Beeps at the start and at the end of a recording.
* CRT television, softer old film, frames in 4:3.

## v0.6 (22 December 2026)

* 29 effects with styles, three at once.
* Frames, titles, seven languages, colours of the menu.
* Bitrate, 30P / 60P, microphone in dB, histogram.
* Step by step guide in the browser.

## v0.5 (22 December 2026)

* First version with our own live effects, switched with the wheel.
