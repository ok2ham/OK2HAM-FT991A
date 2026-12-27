# Wide SSB up to 4 kHz

*[Česká verze](siroke_ssb.md) · [Back to the overview](../README.en.md)*

A set of three firmwares that lets the FT-991A transmit SSB from roughly 100 Hz to 4 kHz and receive with WIDTH up to 4000 Hz. The widest original setting, `100-3000`, measures about 3.0 kHz.

| Firmware | Version | What it does in the set |
|---|---|---|
| Noise reduction and filters (DSP) | **DSP OK2HAM 1.3** | wider transmit and receive filters, DNR up to 4 kHz |
| Display (TFT) | **display 1.36** | same as display 1.34, plus OK2HAM names on the version screen |
| Transmitter (MAIN) | **MAIN OK2HAM 1.3** | `MIC 4000` and `USB 4000` in menu 110, WIDTH up to 4000 Hz, otherwise the same as MAIN 1.2 |

> [!IMPORTANT]
> **Flash all three parts.** Wide SSB works properly only when the DSP, display and MAIN in the radio come from the same set. If you do not want the extra width, stay with [Standard](../README.en.md#two-sets) and flash only what you need.

![Measured transmit signal: the 100-3000 setting and the new USB 4000](obrazky/en/ssb_porovnani.png)

## Transmit

Menu **110 SSB TX BPF** sets the width. The five original settings stay and two new ones follow them:

![MIC 4000 and USB 4000 in menu 110](obrazky/en/ssb_menu.png)

- **`USB 4000`** is for computer audio over the USB cable. **Measured on a radio**, about 4.1 kHz wide.
- **`MIC 4000`** is for the microphone. **It is only calculated** from the schematic and component characteristics and has not been measured on a radio.

**These settings do not switch the input.** They only set the width and how much the treble is raised: at 4 kHz by 14 dB for USB and by 6.5 dB for the microphone. Menus 106 and 109 still choose where the audio comes from. "USB" here means the cable, not the sideband; both settings work in LSB and USB.

| Menu | Microphone | Computer audio over USB |
|---|---|---|
| 110 SSB TX BPF | `MIC 4000` | `USB 4000` |
| 106 SSB MIC SELECT | `MIC` | `REAR` |
| 109 SSB PORT SELECT | does not matter | `USB` |
| 108 SSB PTT SELECT | `DAKY` | `RTS` or `DTR`, depending on the program |
| TONE switch on the MH-31 microphone | 1 | does not matter |

- When you key with the PTT button on the microphone, the radio always takes the audio from the microphone.
- Do not talk into the microphone with `USB 4000`, it would sound unpleasantly sharp. Computer audio with `MIC 4000` would lack treble.
- Switch the speech processor (PROC) off, start with the parametric equaliser OFF and keep the ALC barely moving.
- With menu 108 on `RTS` or `DTR`, the radio may key briefly when a computer program opens the port.
- The `C.S` button gives quick access to menu 110: in MENU go to item 110 and press `C.S`, then `MENU`.
- Make the first test into a dummy load at low power.

Menu 110 does not apply to DATA modes such as FT8, or to AM. According to the code, their transmission does not change.

**Recommended width:** the IARU Region 1 band plan recommends phone no wider than 2.7 kHz on HF. It is only a recommendation and it is up to each amateur's conscience how to treat it. A station without wide enough filters simply will not hear the extra treble.

## Receive

1. Set menu **104 SSB HCUT FREQ** to `OFF`. The factory value is 3000 Hz and would keep cutting the treble.
2. Switch to WIDE with the `NAR/WIDE` button.
3. Increase **WIDTH**. After 3200 Hz there are now 3400, 3600, 3800 and 4000 Hz.

- **Above 3200 Hz** the roofing filter switches from 3 to 15 kHz. Strong stations close by then disturb more; on a crowded band go back to 3200 Hz or less.
- **DNR** originally cuts the audio at 2.8 kHz. In this set it passes the whole band up to 4 kHz when WIDTH is above 3200 Hz; up to 3200 Hz its width does not change.
- **The speaker** plays the highest tones more quietly. The filters after the DSP take away about 12 dB at 4 kHz (calculated).

## What has been measured

Noise over USB, transmitter into a dummy load, analyser behind attenuators. Width at the −10 dB points, read to about 0.1 kHz.

| Menu 110 | Mode and carrier | Transmitted band | Width |
|---|---|---|---|
| `100-3000`, final set | USB, 14,108.83 kHz | 14,108.9 to 14,111.9 kHz | 3.0 kHz |
| `USB 4000`, final set | USB, 14,108.83 kHz | 14,108.9 to 14,113.0 kHz | 4.1 kHz |
| `USB 4000` | USB, 14,109.4 kHz | 14,109.5 to 14,113.6 kHz | 4.1 kHz |
| `USB 4000` | LSB, 14,110.8 kHz | 14,106.6 to 14,110.7 kHz | 4.1 kHz |
| `USB 4000`, final set, 10 W | LSB, 14,109.0 kHz | 14,104.8 to 14,108.9 kHz | 4.1 kHz |

The first two rows are the ones in the chart above, averaged and taken at a low level. The bump left of the carrier with `100-3000` is the other sideband of the bass; with `USB 4000` it is not visible. The middle two rows are from working builds of MAIN and DSP. At 10 W the final set is flat within 3 dB from 300 Hz to 4 kHz and the skirts right next to the band are about 28 dB down. The carrier matches the VFO in both LSB and USB.

The two-tone test was done only with a working DSP that has the same treble correction: at 50 and 100 W, IMD3 to IMD7 differed from the original transmission by 3 dB at most. Distortion grows as the tones move apart; with 1000 + 3900 Hz at 50 W the lower IMD3 was 7 dB worse than with 1000 + 1900 Hz. Reducing the power helps.

## How it works

![Signal path in transmit and receive](obrazky/en/ssb_cesta.png)

In transmit, two DSP filters in series limit SSB: the one chosen in menu 110 and a fixed one after the modulator. Widening just one is not enough, so both change. Analogue audio filters before the DSP also take away treble. Firmware cannot change those, but the DSP can add in advance what they remove.

![Treble correction, calculated and measured](obrazky/en/ssb_dorovnani.png)

| Relative to 1 kHz, in dB | 3 kHz | 3.5 kHz | 4 kHz | Source |
|---|---|---|---|---|
| Filters remove, USB audio | −6 | −12 | −18 | calculated |
| Filters remove, microphone | −3 | −5 | −8 | calculated |
| DSP adds, `USB 4000` | +5 | +9 | +14 | calculated |
| DSP adds, `MIC 4000` | +2 | +4 | +6.5 | calculated |
| Transmitter without correction, USB | −4 | −9 | −15 | measured |
| Transmitter with `USB 4000` | 0 | +1 | −1 | measured |

So that the wider filter does not let the other sideband through, the wide settings move the internal carrier from 1500 to 2100 Hz and MAIN retunes the oscillator by the same amount. The frequency on the air does not change.

![The second DSP filter and the carrier shift](obrazky/en/ssb_nosna.png)

For a 100 Hz tone the other sideband comes out about 55 dB below the tone, compared with about 16 dB for the original `100-3000`. Both are calculated.

## What has been tested

Tested on a radio:
- transmit width with `USB 4000` in LSB and USB, and the treble correction,
- keying with `USB 4000`,
- receive with WIDTH up to 4000 Hz and DNR on noise, also while turning WIDTH quickly,
- the names of all three parts on the version screen.

**Not yet tested on a radio:**
- the `MIC 4000` setting and voice from a microphone,
- whether the first syllable is clipped when keying,
- suppression of the other sideband at the lowest tones,
- a two-tone test and harmonics with the final set,
- DATA modes,
- any DNR profile other than SSB optimized in this set.

## How to get it

1. Download all three packages from yaesu.com: `FT-991A DSP Firmware Version 01-12.zip`, `FT-991A_TFW_V0200.zip` and `FT-991A_MAIN_V0207.zip`.
2. Open the [patcher set to Wide SSB 4 kHz](https://ok2ham.cz/ft991a_patcher.html?lang=en&ssb=4k) and drop the packages onto it; there is no need to unpack them.
3. Choose a DNR profile. The default is SSB optimized; the other [profiles](dnr.en.md#profiles) and custom settings with sliders are available too.
4. Download the ZIP and unpack all of it. Do not rename the files.

| Folder in the ZIP | File for the radio | Program |
|---|---|---|
| `1_DSP` | `AH067_V112X.dat` | `FW-DSP.exe` |
| `2_DISPLAY` | `TFT_OK2HAM_1.36.bin` | `TFW.exe` |
| `3_MAIN` | `AH067_V0207.SFL` | `YFSW024.exe` |
| `BACK_TO_ORIGINAL` | your original files | the same programs |

Some modified and original files have the same name. Tell them apart by the folder.

## Flashing the radio

The reset at the end erases the memories and menu settings, so **back them up or write them down first**. Flash in this order and one reset is enough.

| Step | Hold | And then |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | switch on with `[POWER]` |
| 2. Display | `F(M-LIST)` + `BAND` + `MODE` | press and hold `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | switch on the power supply, not `[POWER]` |
| Reset after MAIN | `F(M-LIST)` | press and hold `[POWER]` |
| Version check | `A=B` + `A/B` | press and hold `[POWER]` |

### 1. DSP

1. Switch the radio off and disconnect the antenna and all other cables except power. Connect USB and leave the power supply on.
2. Hold `F(M-LIST)` + `MENU(SETUP)` + `BAND` and switch the radio on with `[POWER]`.
3. In `FW-DSP.exe` choose the Enhanced COM port under Configure, select `AH067_V112X.dat` with Browse and press WRITE. Do not interrupt the write.
4. After OK switch the radio off by holding `[POWER]` and close the program. No reset is needed here.

### 2. Display

1. Hold `F(M-LIST)` + `BAND` + `MODE` and, while holding them, press and hold `[POWER]`. The display stays blank and the bar to the right of VFO-A lights **red**. If it lights green or the normal screen appears, do not continue.
2. In `TFW.exe` select the Enhanced COM port, choose `TFT_OK2HAM_1.36.bin` with FileSelect and press Update once.
3. Wait for **TFT firmware update complete.** Until then do not switch off or disconnect anything. Nobody has verified how to recover the display after an interrupted write, and a repair may mean opening the radio.
4. Press OK, switch the radio off by holding `[POWER]` and choose End in TFW.

### 3. MAIN and reset

1. Switch off both the radio and the power supply and unplug the power cable. Connect USB, then plug the power cable back in with the supply still off.
2. Hold `TXW` + `SPLIT` below the VFO knob and switch on the power supply. Do not touch `[POWER]`. The radio stays dark, which is correct.
3. In `YFSW024.exe` choose the Enhanced COM port under Configure and select `AH067_V0207.SFL` with Browse. Check that PRODUCT NAME is `FT-991A` and [CHECK SUM] is `036D2F3D`.
4. Press WRITE and wait for **OK?** Do not interrupt the write.
5. Click OK, switch off the power supply, unplug USB and switch the supply on again.
6. **Reset:** hold `F(M-LIST)` and switch the radio on by holding `[POWER]`. Then switch it off and on normally.

### Version check

Switch the radio off, hold `A=B` + `A/B` and switch it on by holding `[POWER]`. It should show this:

![Version screen: Main OK2HAM 1.3, DSP OK2HAM 1.3, TFT OK2HAM 1.36](obrazky/ssb_verze.png)

| Line | Shows | What to do |
|---|---|---|
| Main | `V02-07`, `OK2HAM` or `OK2HAM 1.2` | the radio has a different MAIN; flash it and reset |
| DSP | `V01-12` | a DSP without wide SSB; flash it |
| DSP | `V01-15` | the DSP is right but the display is older; flash the display |
| DSP | `V00-00` | the DSP did not answer; flash it again and, if that does not help, flash the original |
| TFT | `V02-00` or a lower OK2HAM number | flash the display |

The modified DSP itself reports `V01-15`; display 1.36 replaces that with `OK2HAM 1.3`. C4FM does not matter, the modification does not touch it.

With any other DSP, MAIN 1.3 transmits the wide settings only at the normal 100 to 3000 Hz and limits WIDTH to 3200 Hz. This is a safeguard in the code, not tested on a radio, and no substitute for the missing part.

### Checksums

| File | Checksum |
|---|---|
| `TFT_OK2HAM_1.36.bin` | SHA-256 `1306705bb27ad930bcde23bb3d50b7dd0ca95e40adc5444a031a4ceb146cfc0d` |
| `AH067_V0207.SFL`, MAIN OK2HAM 1.3 | [CHECK SUM] `036D2F3D`, over the whole memory `056B2F3D` |
| `AH067_V112X.dat`, SSB optimized profile | `0x00A62F4A` |
| `AH067_V112X.dat`, CW friendly profile | `0x00A62EC2` |
| `AH067_V112X.dat`, CW optimized profile | `0x00A62C52` |
| `AH067_V112X.dat`, Stock profile | `0x00A62D16` |

Stock here means Yaesu's original DNR values; the wide SSB filters stay in the DSP.

### Going back

For normal width, just choose one of the original settings in menu 110 and set WIDTH to 3200 Hz or less. To return to the original firmware, flash all three files from the `BACK_TO_ORIGINAL` folder with the same buttons, including the reset after MAIN.

## Before you start modifying it yourself

> [!WARNING]
> **Without laboratory equipment, do not change the firmware blindly, least of all the DSP.** The radio could then cause interference outside its own channel and you would not hear it yourself. Only a spectrum analyser shows it.

The treble correction, the carrier and the second filter belong together and to MAIN; the numbers cannot be carried over piece by piece. The measurements here used a Siglent SSA3075X-R analyser and an SSG3032X generator, with a Bird 8922 load and 40 and 30 dB attenuators.

There is more in the article [Experimentální FW pro FT991A V](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v) (in Czech) and in the [Wide SSB manual (PDF)](https://ok2ham.cz/FT-991A_OK2HAM_wide_SSB_manual_en.pdf).
