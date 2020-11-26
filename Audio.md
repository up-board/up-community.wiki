This page lists available options to get sound input and output on the UP/UP^2 board.
# UP board 

## HDMI audio 
Audio output through HDMI and DP works on both [[Windows]] and [ubilinux](https://github.com/up-board/up-community/wiki/ubilinux). [Ubuntu](https://github.com/up-board/up-community/wiki/Ubuntu) 14.04 (Trusty Tahr) isn't supported, as it's currently running an older version of the kernel. Ubuntu HDMI audio support is supported on our kernel (4.10) on the 16.04 (Xenial Xerus).

If you switch from [Ubilinux](https://github.com/up-board/up-community/wiki/ubilinux) to [[Windows]] or vice versa and you need audio over the HDMI you will also need to change the audio setting in BIOS, to do this:<br />

* Press DEL during boot.<br />
* It will ask for a bios password but you can leave this blank and press enter.<br />

### For audio in [[Windows]]:
* Navigate to the “Chipset” Tab
* Choose “South Bridge”
* Choose “HD-Audio Configuration”
* Set HD-Audio DSP to “[Disable]”

### For audio in [Ubilinux](https://github.com/up-board/up-community/wiki/ubilinux):
* Navigate to the “Chipset” Tab
* Choose “South Bridge”
* Choose “HD-Audio Configuration”
* Set HD-Audio DSP to “[Enable]”

### For audio in [[Linux]] on UP Board:
* CRB Setup
* CRB Chipset
* South Bridge
* Audio Configuration
* Set LPE Audio Support to “[Disabled]”

## I²S 
The [40-pin GPIO header](https://github.com/up-board/up-community/wiki/Pinout) has pins connected to I2S for audio. Support is planned, but currently unavailable on official releases. 

## Analog USB adapters
Analog audio USB adapters should work out of the box. If a detected adapter is not producing any sound, check that the audio levels are correct and that the right card is selected from your system mixer panel or audio application settings.

### Verified on UP 

* Texas Instruments PCM2912A
* CSL Computer GmbH Mod-Nr.: 20613


# UP^2 board 

## HDMI audio 
Audio output through HDMI and display port works on both [[Windows]] and [[ubilinux]].

## I²S 
The 40-pin GPIO header and the exHAT have pins connected to I2S for audio. Support is planned, but currently unavailable on official releases.

We are waiting for Intel Support of Apollo Lake and Cherry Trail platform on Linux (planned on 4.13 kernel).
