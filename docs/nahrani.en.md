# How to get and flash the set

*[Česká verze](nahrani.md) · [Back to the overview](../README.en.md)*

The OK2HAM set has three parts that belong together: TFT display 2.3, MAIN 2.1 and DSP 2.1. **Always flash all three from one ZIP and reset the radio after MAIN.** With mixed versions, not everything described here may work.

## Yaesu original first

Before you flash OK2HAM, flash the original Yaesu firmware and try it out, even if the radio already has it. It uses the same programs, buttons and cable, so it shows whether your computer is ready for flashing. **If the original fails, do not flash OK2HAM**; sort out the computer, the driver, the cable or the USB port first.

This test really writes to the radio too, and you do it at your own risk. The reset after MAIN erases the memories and settings, so write them down first.

The full procedure is in the [guide to flashing the original (PDF)](https://ok2ham.cz/FT-991A_Yaesu_original_manual_en.pdf). The password for the patcher is at its end.

## What to download

1. Download all three packages from yaesu.com; the patcher page links to them: `FT-991A DSP Firmware Version 01-12.zip`, `FT-991A_TFW_V0200.zip` and `FT-991A_MAIN_V0207.zip`.
2. Open the [patcher at ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html?lang=en), enter the password from the end of the guide and drop the original ZIPs onto it. There is no need to unpack them. Everything runs in your browser and the files never leave your computer.
3. Choose a [DNR profile](dnr.en.md#profiles). If unsure, keep SSB optimized.
4. Choose the [colour of the frequency digits](displej.en.md#digit-colour): amber, green or your own.
5. Download the ZIP and unpack all of it into a folder on your disk. Do not rename the files and do not run the programs from inside the ZIP.

| Folder in the ZIP | File for the radio | Program |
|---|---|---|
| `1_DSP` | `AH067_V112X.dat` | `FW-DSP.exe` |
| `2_DISPLAY` | `TFT_OK2HAM_2.3.bin` | `TFW.exe` |
| `3_MAIN` | `AH067_V0207.SFL` | `YFSW024.exe` |
| `BACK_TO_ORIGINAL` | your original files | the same programs |

Some modified and original files have the same name. Tell them apart by the folder.

You need a Windows computer, a USB cable and Yaesu's virtual COM port driver for the FT-991A. Install the driver before connecting the radio.

## Buttons

MAIN is always followed by a reset, as Yaesu requires. It erases the memories and menu settings, so **back them up or write them down first**. The reset erases them, not the flashing of MAIN itself. The call sign, position, date and time and CW texts stay. Flash in this order and one reset is enough.

| Step | Hold | And then |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | switch on with `[POWER]` |
| 2. TFT display | `F(M-LIST)` + `BAND` + `MODE` | press and hold `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | switch on the power supply, not `[POWER]` |
| Reset after MAIN | `F(M-LIST)` | press and hold `[POWER]` |
| Version check | `A=B` + `A/B` | press and hold `[POWER]` |

## Flashing the radio

> [!IMPORTANT]
> This applies to all three programs, also when testing with the original:
>
> **Leave the computer alone while flashing.** Do not touch the keyboard or the mouse until the program has finished, and do nothing else on the computer. Close all other programs and turn off sleep mode beforehand.
>
> **Turn the antivirus off while flashing.** The Yaesu programs are old, and an antivirus may wrongly flag them as a threat, block them or interfere with the write. Download them only from yaesu.com or the mirror at ok2ham.cz, disconnect from the internet before turning the antivirus off, and turn it back on when you have finished.

### 1. DSP

1. Switch the radio off and disconnect the antenna and all other cables except power. Connect USB and leave the power supply on.
2. Hold `F(M-LIST)` + `MENU(SETUP)` + `BAND` and switch the radio on with `[POWER]`.
3. In `FW-DSP.exe` choose the Enhanced COM port under Configure, select `AH067_V112X.dat` with Browse and press WRITE. Do not interrupt the write.
4. After OK switch the radio off by holding `[POWER]` and close the program. No reset is needed here.

### 2. TFT display

1. Hold `F(M-LIST)` + `BAND` + `MODE` and, while holding them, press and hold `[POWER]`. The display stays blank and the bar to the right of VFO-A lights **red**. If it lights green or the normal screen appears, do not continue.
2. In `TFW.exe` select the Enhanced COM port, choose `TFT_OK2HAM_2.3.bin` with FileSelect and press Update once.
3. Wait for **TFT firmware update complete.** Until then do not switch off or disconnect anything. Nobody has verified how to recover the TFT display after an interrupted write, and a repair may mean opening the radio.
4. Press OK, switch the radio off by holding `[POWER]` and choose End in TFW.

### 3. MAIN and reset

1. Switch off both the radio and the power supply and unplug the power cable. Connect USB, then plug the power cable back in with the supply still off.
2. Hold `TXW` + `SPLIT` below the VFO knob and switch on the power supply. Do not touch `[POWER]`. The radio stays dark, which is correct.
3. In `YFSW024.exe` choose the Enhanced COM port under Configure and select `AH067_V0207.SFL` with Browse. Check that PRODUCT NAME is `FT-991A` and [CHECK SUM] is `036D2F3C`.
4. Press WRITE and wait for **OK?** Do not interrupt the write, and keep off the keyboard and the mouse.
5. Click OK, switch off the power supply, unplug USB and switch the supply on again.
6. **Reset:** the radio must be off and the power supply on. Press and hold `F(M-LIST)`, then also hold `[POWER]` until the radio comes on, and only then release both.
7. **Check the reset:** menu 110 must show `300-2700` and only memory channel 01 may remain. If your memories or settings are still there, the reset did not run. Switch the radio off and repeat it.

## Version check

Switch the radio off, hold `A=B` + `A/B` and switch it on by holding `[POWER]`. Main and DSP should show **OK2HAM 2.1** and TFT **OK2HAM 2.3**:

![Version screen: Main and DSP show OK2HAM 2.1, TFT shows OK2HAM 2.3](obrazky/verze.png)

| Line | Shows | What to do |
|---|---|---|
| Main | `V02-07` or a lower OK2HAM number | the radio has a different MAIN; flash it and reset |
| DSP | `V01-12` | the original or an older DSP; flash it |
| DSP | `V01-15` | the DSP is right but the TFT display is old; flash the TFT display |
| DSP | `V00-00` | the DSP did not answer; flash it again and, if that does not help, flash the original |
| TFT | `V02-00` or a lower OK2HAM number | flash the TFT display |

The modified DSP itself reports `V01-15`; the TFT display replaces that with `OK2HAM 2.1`. The C4FM line does not matter, the modification does not touch it.

## Upgrading from an older version

- From an older OK2HAM version too, try out the [Yaesu original](#yaesu-original-first) first and then flash all three parts.
- Reset the radio every time you flash MAIN, also when upgrading from an older OK2HAM version. It erases the memories and menu settings, so write them down first.

The separate Standard set is no longer released. If you do not want the extra width, there is nothing to set: according to the code, the radio has the normal SSB width after a reset, and the wide settings apply only once you choose them in the menu.

## Checksums

| File | Checksum |
|---|---|
| `TFT_OK2HAM_2.3.bin`, amber digits | SHA-256 `c6f34ebeae26c8657f3dfcf9205e6a34e331b223eb96e3ede25e3b69fd023ac7` |
| `AH067_V0207.SFL`, MAIN OK2HAM 2.1 | [CHECK SUM] `036D2F3C`, over the whole memory `056B2F3C` |
| `AH067_V112X.dat`, SSB optimized profile | `0x00A62F4A` |
| `AH067_V112X.dat`, CW friendly profile | `0x00A62EC2` |
| `AH067_V112X.dat`, CW optimized profile | `0x00A62C52` |
| `AH067_V112X.dat`, Stock profile | `0x00A62D16` |

With another digit colour the TFT display has a different checksum, because two bytes change. The patcher first verifies the amber file and only then replaces the colour. There is no SHA-256 for MAIN because the patcher writes today's date into the header. Stock means Yaesu's original DNR values; the wide SSB filters stay in the DSP.

| Yaesu original | Checksum |
|---|---|
| `TFT_AH067M_V02-00.bin` | SHA-256 `7df2119ce0d9b9074b1a0720bc20bf6f0189696884b2a8cc069fdf5104582fd4` |
| `AH067_V0207.SFL` | [CHECK SUM] `036D3CAE` |

## Going back to the original

Flash all three files from the `BACK_TO_ORIGINAL` folder with the same buttons and the same procedure. Do not skip the reset after MAIN then either: the original MAIN does not know some of the stored settings.
