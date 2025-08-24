# minijv880.ini

The ini file is used to adjust the parameters of the hardware and the synthesizer as a whole. Basically, the settings of the main parameters such as the display and sound are the same as in [MiniDexed](https://github.com/probonopd/MiniDexed/wiki/Files#minidexedini). The button settings are of course different, as the Mini-JV880pi uses a lot of buttons in the original version.

Next, I will explain some settings of the ini file.

```
SoundDevice=i2s
#SoundDevice=pwm
#SoundDevice=hdmi
```
Configures the sound device.

* `SoundDevice` can be `pwm` (headphone jack, default, worst quality), `hdmi` (HDMI output, better quality), or `i2s` (i2s DAC, best quality). You need to choose the one that matches your hardware setup.
```
SampleRate=32000
```
* `SampleRate` is best left at its default. Do not change it, because samplerate is set at the hardware level in the original Mini-JV880 synthesizer. Maybe in the future, oversampling will be done, and this parameter will be changed.

#ChunkSize=256
DACI2CAddress=0
ChannelsSwapped=0
# Engine Type ( 1=Modern ; 2=Mark I ; 3=OPL )
EngineType=1

# MIDI
MIDIBaudRate=31250
#MIDIThru=umidi1,ttyS1
IgnoreAllNotesOff=0
MIDIAutoVoiceDumpOnPC=0
HeaderlessSysExVoices=0
# Program Change enable
#   0 = Ignore all Program Change messages.
#   1 = Respond to Program Change messages.
MIDIRXProgramChange=1
# Program Change mode
#   0 = Only recognise Program Change 0-31.
#   1 = Support 0-127 across four consecutive banks.
# NB: Only relevant if PerformanceSelectChannel=0
ExpandPCAcrossBanks=1
# Program Change action:
#   0 = Program Change messages select voices on the channel associated with each TG.
#   1-16 = Program Change messages on this channel select performances.
#   >16 = Program Change messages on ANY channel select performances.
# NB: In performance mode, all Program Change messages on other channels are ignored.
PerformanceSelectChannel=0

# Any LCD present ?
LCDEnabled=1

# HD44780 LCD
LCDPinEnable=17
LCDPinRegisterSelect=4
LCDPinReadWrite=0
LCDPinData4=22
LCDPinData5=23
LCDPinData6=24
LCDPinData7=25
LCDI2CAddress=0x00

# SSD1306 LCD
# For a 128x32 display, set LCDColumns=20; LCDRows=2
# For a 128x64 display, set LCDColumns=20; LCDRows=4
# For a 128x64 SSD1305 set SSD1306LCDWidth=132 
SSD1306LCDI2CAddress=0x3c
SSD1306LCDWidth=132
SSD1306LCDHeight=32
SSD1306LCDRotate=1
SSD1306LCDMirror=0

# ST7789 LCD
# SPIBus=0 for any RPi (GPIO 10,11,8,7).
#     Note: Leave blank (default) if no SPI device required.
# Select=0|1 for CE0 or CE1
# Data = GPIO pin number
# Optional: Reset, Backlight = GPIO pin numbers
# Rotation=0,90,180,270
# SmallFont=0 (default), 1
#
# For a 240 wide display set LCDColumns=15 with LCDRows=2
SPIBus=
ST7789Enabled=0
ST7789Data=
ST7789Select=
ST7789Reset=
ST7789Backlight=
ST7789Width=240
ST7789Height=240
ST7789Rotation=0
ST7789SmallFont=0

# Default is 16x2 display (e.g. HD44780)
LCDColumns=20
LCDRows=2

# GPIO Button Navigation
#  Any buttons set to 0 will be ignored
ButtonPinPreview=
ButtonActionPreview=click
ButtonPinLeft=
ButtonActionLeft=click
ButtonPinRight=
ButtonActionRight=click
ButtonPinData=
ButtonActionData=click
ButtonPinToneSelect=
ButtonActionToneSelect=click
ButtonPinPatchPerform=
ButtonActionPatchPerform=click
ButtonPinEdit=
ButtonActionEdit=click
ButtonPinSystem=
ButtonActionSystem=click
ButtonPinRhythm=
ButtonActionRhythm=
ButtonPinUtility=
ButtonActionUtility=click
ButtonPinMute=
ButtonActionMute=
ButtonPinMonitor=
ButtonActionMonitor=
ButtonPinCompare=
ButtonActionCompare=
ButtonPinEnter=11
ButtonActionEnter=click

# Timeouts in milliseconds for double click and long press
DoubleClickTimeout=400
LongPressTimeout=400

# KY-040 Rotary Encoder
EncoderEnabled=1
EncoderPinClock=10
EncoderPinData=9

# Debug
MIDIDumpEnabled=0
ProfileEnabled=0`