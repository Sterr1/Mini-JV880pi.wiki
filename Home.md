Welcome to the Mini-JV880pi wiki!

# Mini-JV880pi 

![JV880](https://github.com/user-attachments/assets/04f92b10-9d01-4172-8356-1d199547d564)

Mini-JV880pi is a rompler-style synthesizer closely modeled on the famous JV-880 by a well-known Japanese manufacturer running on a bare metal Raspberry Pi (without a Linux kernel or operating system).

## Acknowledgements

This project stands on the shoulders of giants. Special thanks to:
- [giulioz](https://github.com/giulioz) for idea run Mini-JV880(Nuked-SC55) on Raspberry Pi
- [plamikcho](https://github.com/plamikcho) for some modifications of [giulioz](https://github.com/giulioz) code
- [nukeykt](https://github.com/nukeykt) for the [Nuked SC-55](https://github.com/nukeykt/Nuked-SC55) emulator, on which this synth is based on
- [probonopd](https://github.com/probonopd) for [MiniDexed](https://github.com/probonopd/MiniDexed), which served as basis for this version
- [rsta2](https://github.com/rsta2) for [Circle](https://github.com/rsta2/circle), the library to run code on bare metal Raspberry Pi (without a Linux kernel or operating system) and for the bulk of the MiniDexed code
- [smuehlst](https://github.com/smuehlst) for [circle-stdlib](https://github.com/smuehlst/circle-stdlib), a version with Standard C and C++ library support

## Introduction

Initially, the project was based on [MiniDexed](https://github.com/probonopd/MiniDexed), so it supported the entire Raspberry Pi line. But it turned out that even the redesigned [Nuked SC-55](https://github.com/nukeykt/Nuked-SC55) emulator does not work on a single core. That's why [giulioz](https://github.com/giulioz) had the idea to switch to 2 cores. One core emulates the operation of the MCU, the second core (PCM) processes samples using DSP. [Giulioz](https://github.com/giulioz) was unable to fully synchronize the cores, so the sound was very bad, with clicks. This is not visible in his video, but no one was able to compile a working kernel.  I've been working on core synchronization for a long time. After all, this is an almost direct (hardware) emulator and the processor and DSP used there work in very tight synchronization. And when it falls apart, there are artifacts in the sound.  It was only after I was able to build a normal ring buffer that the sound became what it was.

The same issue arose with the display. Originally, the display consists of two lines with 24 characters each. However, the main problem is that most readily available displays have only 20 characters (SSD1306/5) or fewer (HD44780). This is the core issue regarding displaying information from the synthesizer. Moreover, considering that the synthesizer is controlled using a cursor that moves across the screen, the problem becomes even more complex. Specifically, at the moment, the display image scrolls in order to show all the information. Also added experimental small font mode for OLED displays
 SSD1305/SSD1306 which contain 25x4(8) symbols.

## Hardware requirements

Based on the above, currently only multi-core Raspberry Pi models — **Pi 3** (including **Zero 2W**), **Pi 4**, and **Pi 5** — are officially supported. Other models can be compiled for, but will run on a single core, which handles all peripheral operations. The third core, which is responsible for emulating the entire synthesizer, and the fourth core, which handles audio rendering, will not run — and consequently, nothing functional will work, except perhaps the display output.

Taking only this limitation into account, the project remains fundamentally based on [MiniDexed](https://github.com/probonopd/MiniDexed), just as it was originally. All hardware supported by [MiniDexed](https://github.com/probonopd/MiniDexed) must continue to function. This includes [HD44780](https://github.com/probonopd/MiniDexed/wiki/Hardware#16x2-lcd), [1602](https://github.com/probonopd/MiniDexed/wiki/Hardware#16x2-lcd), [SSD1306](https://github.com/probonopd/MiniDexed/wiki/Hardware#ssd1306-128x32-and-128x64-i2c-oled), [SSD1305](https://github.com/probonopd/MiniDexed/wiki/Hardware#ssd1305-i2c-oled), and [ST7789](https://github.com/probonopd/MiniDexed/wiki/Hardware#spi-st7789-displays) displays; standard [rotary encoders](https://github.com/probonopd/MiniDexed/wiki/Hardware#rotary-encoder); [Serial MIDI](https://github.com/probonopd/MiniDexed/wiki/Hardware#classic-midi-input) and [USB MIDI](https://github.com/probonopd/MiniDexed/wiki/Hardware#usb-midi-devices) interfaces; I2S DACs such as the [PCM5102](https://github.com/probonopd/MiniDexed/wiki/Hardware#i2s-dac) and similar chips, [HDMI Sound](https://github.com/probonopd/MiniDexed/wiki/Hardware#hdmi-to-audio) and, of course, various compatible HATs.

