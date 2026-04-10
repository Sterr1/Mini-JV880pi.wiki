# minijv880.ini

The ini file is used to adjust the parameters of the hardware and the synthesizer as a whole. Basically, the settings of the main parameters such as the display and sound are the same as in [MiniDexed](https://github.com/probonopd/MiniDexed/wiki/Files#minidexedini). Some settings and button settings are of course different, as the Mini-JV880pi uses a lot of buttons in the original version. For convenient configuration, you can use [minijv880-configurator.html](https://github.com/Sterr1/Mini-JV880pi/blob/main/src/minijv880-configurator.html), which comes with the release. There, all this can be configured visually and without problems.

Next, I will explain some settings of the ini file.

```
# Mini-JV880 engine instruction lenght
# Depends used RPI model (CPU, FREQ)
# Bigger - slower, Less - faster
# Zero 2w = 12
# RPI3 = 10
# RPI4 = 8
# RPI5 = 5
MCUcycles =12
```
Average execution time of one instruction on the MСU CPU. Dependent on the RPi platform used. The figures are calculated based on clock frequencies and performance. This parameter is currently being tested and therefore requires a test report. This parameter can also be used to speed up or slow down the emulator. Theoretically, within small limits, this shouldn't affect sound quality.

```
# Load Expanded ROM at start
# 1 SR-JV80-01 Pop - CS 0x3F1CF705.bin
# 2 SR-JV80-02 Orchestral - CS 0x3F0E09E2.BIN
# 3 SR-JV80-03 Piano - CS 0x3F8DB303.bin
# 4 SR-JV80-04 Vintage Synth - CS 0x3E23B90C.BIN
# 5 SR-JV80-05 World - CS 0x3E8E8A0D.bin
# 6 SR-JV80-06 Dance - CS 0x3EC462E0.bin
# 7 SR-JV80-07 Super Sound Set - CS 0x3F1EE208.bin
# 8 SR-JV80-08 Keyboards of the 60s and 70s - CS 0x3F1E3F0A.BIN
# 9 SR-JV80-09 Session - CS 0x3F381791.BIN
# 10 SR-JV80-10 Bass & Drum - CS 0x3D83D02A.BIN
# 11 SR-JV80-11 Techno - CS 0x3F046250.bin
# 12 SR-JV80-12 HipHop - CS 0x3EA08A19.BIN
# 13 SR-JV80-13 Vocal - CS 0x3ECE78AA.bin
# 14 SR-JV80-14 Asia - CS 0x3C8A1582.bin
# 15 SR-JV80-15 Special FX - CS 0x3F591CE4.bin
# 16 SR-JV80-16 Orchestral II - CS 0x3F35B03B.bin
# 17 SR-JV80-17 Country - CS 0x3ED75089.bin
# 18 SR-JV80-18 Latin - CS 0x3EA51033.BIN
# 19 SR-JV80-19 House - CS 0x3E330C41.BIN
ExpRom=0 # if 0 Expanded rom not loaded
```
If you want, you can load any one of the modules in the list into the Expanded ROM slot at startup. It will be accessed from the synthesizer's Utility menu. The modules must be located on the SD card in the roms folder. You can download it [here](https://drive.google.com/drive/folders/1QSKLarGJKSNhTMIEgeYqedLQsc0p9LxM). Pass is "jv880pi".

```
SoundDevice=i2s
#SoundDevice=pwm
#SoundDevice=hdmi
```
Configures the sound device.

* `SoundDevice` can be `pwm` (headphone jack, default, worst quality), `hdmi` (HDMI output, better quality), or `i2s` (i2s DAC, best quality). You need to choose the one that matches your hardware setup.
```
SampleRate=64000
```
* `SampleRate` is best left at its default. Do not change it, because samplerate is set at the hardware level in the original Mini-JV880 synthesizer. From version 1.1.0 where turned on internal resampler, samplerate fixed to 64000. You can set it to 32000 but sound will octave lower. You can set any value, but the note frequency will depend on it. The correct value is 64000 and its multiples. I decided not to implement an additional resampler at 44.1 or 48 kHz because it would degrade the sound quality. Just compare VirtualJV with this emulator.
```
ChunkSize=256
DACI2CAddress=0
ChannelsSwapped=0
```
* `ChunkSize` is best left at its default, but if you have any sound problems, you can change it multiple (512, 1024 e.t.c.). Every 256 bytes add 4 ms letency.
* `DACI2CAddress` can be `0` or the i2c address of your i2s DAC (some DACs are using i2c in addition to i2s for control). Leaving it at `0` will try to autodetect well-known DACs. Note that when entering an i2c address, you can use a decimal number or a hexadecimal number prefixed with `0x`
* `ChannelsSwapped` can be set to `1` if you encounter the left and right stereo channel being swapped. Some hardware is (wrongly) swapping stereo channels

### MIDI
```
MIDIBaudRate=31250
```
Configures MIDI settings.

* `MIDIBaudRate` determines the speed of the MIDI bus. Should normally be left at `31250`

### LCD
```
# Any LCD present ?
LCDEnabled=1
```
If LCD present, set to 1, else 0

```
# HD44780 LCD
LCDPinEnable=17
LCDPinRegisterSelect=4
LCDPinReadWrite=0
LCDPinData4=22
LCDPinData5=23
LCDPinData6=24
LCDPinData7=25
LCDI2CAddress=0x00
```
Configures the pinout for the optional HD44780 LCD.

To use a HD44780 device with __i2c__ (requiring only 4 wires instead of many), set

```
LCDEnabled=1
LCDI2CAddress=0x27
```

In this case, all other values in this section will be ignored.

To use a HD44780 device __without i2c__ (requiring more wires but faster), set
```
LCDI2CAddress=0x00
```
In this case, all other values in this section will be used.

### SSD1306/SSD1305 OLED displays
```
# SSD1306/SSD1305 LCD
# For a 128x32 display, set LCDColumns=20; LCDRows=2 (scroll mode)
# For a 128x64 display, set LCDColumns=20; LCDRows=4 (scroll mode)
# For a any SSD1305 set SSD1306LCDWidth=132
# If you want view all JV880 display with small font, 
# set LCDColumns=25; LCDRows=4 for 128x32 display
# or set LCDColumns=25; LCDRows=8 for 128x64 display
SSD1306LCDI2CAddress=0x3c
SSD1306LCDWidth=132
SSD1306LCDHeight=32
SSD1306LCDRotate=1
SSD1306LCDMirror=0
```
Configures the optional SSD1306 and SSD1305 based OLED (may be 1309, but not tested). 128x32 and 128x64 display modules with i2c can be used, but currently only 128x32 pixels are used for text mode; contributions to graphically display the selected alogrithm would be very welcome.

* If you use a SSD1306/5 based OLED, set `SSD1306LCDI2CAddress` to the i2c address of the particular module, usually `0x3c`
* For a 128x32 display, set LCDColumns=20; LCDRows=2 (scroll mode)
* For a 128x64 display, set LCDColumns=20; LCDRows=4 (scroll mode)

If you want view all JV880 display with small font, 
* set LCDColumns=25; LCDRows=4 for 128x32 display
* or set LCDColumns=25; LCDRows=8 for 128x64 display

The screen of the original synthesizer contains 24 characters in 2 lines. Therefore, when using a display with a width of 20 characters (usually HD44780, SSD1306/5), some characters will be scrolled. Unfortunately, this is the only method to convert the image from the original synthesizer. With new driver 5x8 you can see full JV880 image at OLED Displays SSD130x. You can select it with LCDColumns and LCDRows.


If you use **SSD1305** display, you must set 
```
SSD1306LCDWidth=132
```
In the SSD1305 display controller the internal architecture contains 132 horizontal cells and slightly different controls. Although the screen itself is usually 128x32 or 128x64 pixels. Therefore, if you specify this parameter 132, the SD1305 display driver will be used, if you specify 128, the SSD1306 display driver will be used.

If you use a SSD1306 based display, you can rotate and mirror the display in the following ways:

* To rotate the display by 180 degrees, set `SSD1306LCDRotate=1`
* To mirror the display along the short axis, set `SSD1306LCDMirror=1`
* To mirror the display along the long axis, set both `SSD1306LCDMirror=1` and `SSD1306LCDRotate=1`

### ST7789 TFT LCD
```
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
```
There is some support for ST7789 based graphical displays.  On a Raspberry Pi the default SPI bus (0) uses GPIO 10 and 11.  SPI GPIO pin 9 (MISO) is not required.  One of the chip select pins (0 or 1) should be configured.  For the default SPI bus (0) these are on GPIO 8 and 7.

On a Raspberry Pi 4 or above there are additional SPI bus and pin options ([more here](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#spi-overview)).

To fully control a ST7789 display also requires a data pin.  Some displays also include options for a reset pin and pin to control the backlight.

The other options (width, height, rotation) should be set for the display.  SmallFont can be enabled if the display is relatively low resolution, but for displays of 240 pixels or higher is not recommended.

For a 240 pixel display without SmallFonts, the display will only support 15 columns:
```
LCDColumns=15
LCDRows=2
```
For SSD1306/05 added experimental 5x8 font mode. If you need view full JV880 display without scroll, you can set for 128x32 displays:
```
LCDColumns=25
LCDRows=4
```
And may be **LCDRows=8** (not tested) for 128x64 displays. It's **only for OLED SSD1306/5**! 

### Buttons
```
# GPIO Button Navigation
#  Any buttons set to 0 will be ignored
ButtonPinPreview=17
ButtonActionPreview=click
ButtonPinLeft=27
ButtonActionLeft=click
ButtonPinRight=22
ButtonActionRight=click
ButtonPinData=12
ButtonActionData=click
ButtonPinToneSelect=13
ButtonActionToneSelect=click
ButtonPinPatchPerform=23
ButtonActionPatchPerform=click
ButtonPinEdit=24
ButtonActionEdit=click
ButtonPinSystem=5
ButtonActionSystem=click
ButtonPinRhythm=
ButtonActionRhythm=
ButtonPinUtility=6
ButtonActionUtility=click
ButtonPinMute=
ButtonActionMute=
ButtonPinMonitor=
ButtonActionMonitor=
ButtonPinCompare=
ButtonActionCompare=
ButtonPinEnter=11
ButtonActionEnter=click
ButtonPinUp=
ButtonActionUp=
ButtonPinDown=
ButtonActionDown=
ButtonPinSaveNVRAM=12
ButtonActionSaveNVRAM=longpress
```
This section configures which pins are used for buttons, and which actions are triggered by which button actions (click, double-click, long-press). By default, the only button being used is the button that is built into the rotary encoder. Pins not used for buttons are set to `0` (disabled). `ButtonPinShortcut` defines the pin that is used for rotating the rotary encoder knob while the button is pressed. Probably you will want the button that is built into the rotary encoder to be used for shortcuts.
Buttons `ButtonPinUp` and `ButtonPinDown` repeat encoder rotation, if you haven't encoder. 
Button `ButtonPinSaveNVRAM` saves current NVRAM content to incremental file in folder "nvram".

### Timeouts
```
#Timeouts in milliseconds for double click and long press
DoubleClickTimeout=400
LongPressTimeout=400
```
Defines the timing for double-click and long-press actions. __NOTE:__ For logical reasons, `LongPressTimeout` cannot be lower than `DoubleClickTimeout` (if it is, then the higher value of the two will be used).

### KY-040 Rotary Encoder
```
# KY-040 Rotary Encoder
EncoderEnabled=1
EncoderPinClock=10
EncoderPinData=9
```
Configures the pinout for the optional KY-040 Rotary Encoder.

* `EncoderEnabled` can be set to `0` if no encoder is attached.
* `EncoderPinClock` sets the pin attached to one of the Rotary Encoder data pins ("clock" is a bit misleading but Rotary Encoders are labeled this way)
* `EncoderPinData` sets the pin attached to the other of the Rotary Encoder data pins
* `EncoderPinSwitch` sets the pin attached to the push button

```
# MIDI Encoder Enabled
MIDIEncoder=1
MIDIEncoderCC=62
# Relative encoder command if 0 mean <64
# if not 0 mean >64
MIDIEncoderUp=1
MIDIEncoderDown=0
```
MIDI encoder. You can use MIDI encoder if your hardware can emulate this. You must send MIDI CC message with value  < 64 to rotate in one direction and > 64 in another. One CС message = one rotation click.


```
# MIDI Button Navigation
#  Specify MIDI CC to act as a button
#  NB: Off < 64 < ON
# CC channel: 0=OFF; 1-16 MIDI Ch; >16 Omni
MIDIButtonCh=1
# MIDI CC commands
MIDIButtonPreview=46
MIDIButtonLeft=47
MIDIButtonRight=48
MIDIButtonData=49
MIDIButtonToneSelect=50
MIDIButtonPatchPerform=51
MIDIButtonEdit=52
MIDIButtonSystem=53
MIDIButtonRhythm=54
MIDIButtonUtility=55
MIDIButtonMute=56
MIDIButtonMonitor=57
MIDIButtonCompare=58
MIDIButtonEnter=59
MIDIButtonUp=60
MIDIButtonDown=61
MIDISaveNVRAM=56
```
It is possible to emulate any of the UI buttons over MIDI either using MIDI Control Change (CC) messages. This section configures which MIDI Control Change (CC) to listen to for each button action.

NOTE: Need to set MIDIButtonCh=17 (Omni mode) if Mini-JV880pi should react to these buttons when the MIDI controller is set to any MIDI channel. Also need to define the number of the Control Change message the respective button on the MIDI controller is sending.

NOTE: The MIDI controller may need to be configured so that it does not "Toggle" but "Trigger/Release". Please refer to the documentation of your MIDI controller. (This has been tested on the Nektar Impact LX61+.)

```
# Network
NetworkEnabled=0
NetworkDHCP=1
# NetworkType ( wlan ; ethernet )
NetworkType=wlan
NetworkHostname=Mini-JV880pi
NetworkIPAddress=0
NetworkSubnetMask=0
NetworkDefaultGateway=0
NetworkDNSServer=0
NetworkFTPEnabled=0
NetworkSyslogEnabled=0
NetworkSyslogServerIPAddress=0
UDPMIDIEnabled=0
# Destination address for udp midi data. 0.0.0.0 disables transmit.
UDPMIDIIPAddress=0.0.0.0
```
**FTP username and password is** "**admin**"

Set `NetworkEnabled` to `1` if you would like to activate any networking functionality.

Set `NetworkType` to either `wlan` for WLAN or `ethernet` for wired LAN.

The default configuration attempts to get an IP address and DNS server from your network via DHCP. If you prefer to use a static IP address, you can edit the values for `NetworkIPAddress`, `NetworkSubnetMask`, `NetworkDefaultGateway`, and `NetworkDNSServer` accordingly.

__NOTE:__ If you have more than one Mini-JV880pi device on the same network, you need to change the value for `NetworkHostname` to unique values in order to distinguish between them.

In the file `wpa_supplicant.conf`, edit the configuration:

```
#
# wpa_supplicant.conf
#

#country=DE

network={
	ssid="my-ssid"
	psk="my-password"
	proto=WPA2
	key_mgmt=WPA-PSK
}
```

Uncomment the line `country=` and set the correct [country code for your location](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements). Replace `my-ssid` with the SSID of your WLAN and replace `my-password` with the password of your WLAN.

__NOTE:__ Failure to set the correct country code may result in inability to connect to certain WLANs, especially 5 GHz access points.

__NOTE:__ ⚠️ This is very insecure and should only be used in your private network in which you are the only user. Currently anyone on your network can access your Mini-JV880pi device. Furthermore, anyone with physical access to the microSD card in your Raspberry Pi can read the WLAN password in clear text.

If the network configuration is working, Mini-JV880pi should show the IP address assigned to it via DHCP when booted

You will need this IP address to connect to Mini-JV880pi over the network.

## rtpMIDI

rtpMIDI (also known as  "AppleMIDI") allows you to send MIDI data from a host computer to Mini-JV880pi.
The data is sent using UDP but this is separate from the "UDP MIDI" functionality Mini-JV880pi also supports (see below).

### Windows

RTP-MIDI on Windows 11 using loopMIDI and rtpMIDI works very nicely as described [here](https://github.com/dwhinham/mt32-pi/wiki/Networking%3A-RTP-MIDI-%28AppleMIDI%29#windows). Playing MIDI from REAPER to Mini-JV880pi over the network.

![image](https://github.com/user-attachments/assets/9b6555d5-a987-4b4e-86d0-dd18e21ead58)

### macOS

* Open __Audio MIDI Setup__
* In the __MIDI Studio__ window, double-click __Network__
* In the __MIDI Network Setup__ window, __Mini-JV880pi__ will appear after a while in "Directory". Set it up like below.

![mac](https://github.com/user-attachments/assets/cd7df89f-0ba2-4a90-a456-31ca87e14db4)

Tested with Logic Pro 9.1.8 on Mac OS X 10.6.8. Unfortunately GarageBand does not support sending MIDI data to external MIDI devices.

__NOTE:__ If DNS-SD service discovery a.k.a. "Bonjour", "Zeroconf" is not available on your machine, you will need to enter the IP address of your Mini-JV880pi device manually by clicking "+" under "Directory".

### Linux

[rtpmidid](https://github.com/davidmoreno/rtpmidid) works using both auto discovery and fixed connections in /etc/rtpmidid/default.ini.
Use aconnect or equivalent gui tools to route midi data. 
For example to forward from the kernel Through device to Mini-JV880pi on rtpmidid:
```me@linux:~$ aconnect 14:0 128:4```

Here's an example output from aconect -l with vmpk sending to linux thru device which is then connected to Mini-JV880pi:
```
me@linux:~$ aconnect -l
client 0: 'System' [type=kernel]
    0 'Timer           '
        Connecting To: 145:0
    1 'Announce        '
        Connecting To: 145:0, 128:3
client 14: 'Midi Through' [type=kernel]
    0 'Midi Through Port-0'
        Connecting To: 128:4
        Connected From: 130:0
client 128: 'rtpmidid' [type=user,pid=1404460]
    0 'Network Export  '
    1 'yamahapi        '
    2 'wifimidi        '
    4 'Mini-JV880pi   '
        Connected From: 14:0
client 129: 'MIDI In' [type=user,pid=1247728]
    0 'in              '
client 130: 'MIDI Out' [type=user,pid=1247728]
    0 'out             '
        Connecting To: 14:0
client 145: 'PipeWire-System' [type=user,pid=3114]
    0 'input           '
        Connected From: 0:1, 0:0
client 146: 'PipeWire-RT-Event' [type=user,pid=3114]
    0 'input  
```

## UDP MIDI

Like rtpMIDI, UDP MIDI also allows you to send and receive MIDI data with a host computer to Mini-JV880pi.

It listens on udp port 1999 and transmits to udp port 1999

There are 2 configuration settings in minijv880.init:
```
# Allow send and receive of udp midi on port 1999
UDPMIDIEnabled=0
# Destination address for udp midi data. 0.0.0.0 disables transmit.
UDPMIDIIPAddress=0.0.0.0
```

This can be used in conjunction with the `MIDI Button Navigation` functionality to simulate keys being pressed on the Mini-JV880pi device (which is neat for e.g., test automation):

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
Send MIDI messages to Mini-JV880pi to navigate the menu.
This script is useful to automate operating the Mini-JV880pi menu, e.g., for test automation.
"""

import sys
import socket
import time

server_address = "minijv880.local"

# This may require Apple Bonjour on Windows or Avahi on Linux to be installed to resolve the hostname
ip_address = socket.gethostbyname(server_address)

