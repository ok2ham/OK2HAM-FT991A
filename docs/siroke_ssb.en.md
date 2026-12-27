# Wide SSB up to 4 kHz

*[Česká verze](siroke_ssb.md) · [Back to the overview](../README.en.md)*

With the OK2HAM set the FT-991A can transmit SSB from roughly 100 Hz to 4 kHz and receive with WIDTH up to 4000 Hz. The widest original setting, `100-3000`, measures about 3.0 kHz.

**You switch it on in the menu.** According to the code, the radio has the normal SSB width after flashing and a reset. If you do not want the extra width, there is nothing to set.

> [!IMPORTANT]
> **You need all three parts of the set in the radio:** the DSP has the wider filters, MAIN the new menu settings, and the TFT display is the matching version. [How to get and flash them](nahrani.en.md)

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

### Two-tone test

Tones at 700 + 1900 Hz over USB into a dummy load, `USB 4000` in set 2.1. The numbers are dB below the stronger tone, below the band / above the band, accurate to about 1 dB. The power is the peak calculated from the tone levels.

| Radio set to | Transmission | Power | IMD3 | IMD5 | IMD7 |
|---|---|---|---|---|---|
| 10 W | original | 6.5 W | 31 / 33 | 42 / 44 | 59 / 59 |
| 10 W | `USB 4000` | 9 W | 32 / 33 | 40 / 42 | 54 / 55 |
| 50 W | original | 35 W | 33 / 37 | 34 / 37 | 44 / 47 |
| 50 W | `USB 4000` | 33 W | 31 / 33 | 35 / 37 | 45 / 48 |
| 100 W | original | 82 W | 31 / 31 | 32 / 36 | 36 / 40 |
| 100 W | `USB 4000` | 108 W | 28 / 29 | 31 / 35 | 35 / 39 |

![Two tones at 700 + 1900 Hz: original transmission on the left, USB 4000 on the right](obrazky/ssb_dvojton.png)

*Radio set to 50 W: original transmission on the left, about 35 W, `USB 4000` on the right, about 33 W. The scale on the right starts 8.5 dB higher.*

- **Compared with the original transmission,** IMD3 with `USB 4000` is 2 to 4 dB worse at 50 and 100 W and almost the same at 10 W. The power was not the same each time, though.
- **Distortion grows as the tones move apart.** With 1000 + 3900 Hz, IMD3 was 26 / 31 dB at 32 W and 27 / 32 dB at 104 W.
- **Do not overdrive.** At a peak of 146 W, IMD3 dropped to 18 / 19 dB. Reducing the power and the audio level helps.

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
- the OK2HAM names of all three parts on the version screen.

Apart from the two-tone test, the measurements and tests were done with TFT display 1.36 and MAIN and DSP OK2HAM 1.3. In version 2.1 the DSP is the same and MAIN differs only in its version number.

**Not yet tested on a radio:**
- the `MIC 4000` setting and voice from a microphone,
- whether the first syllable is clipped when keying,
- suppression of the other sideband at the lowest tones,
- harmonics with the final set,
- DATA modes,
- any DNR profile other than SSB optimized with the wide filters.

## Back to normal width

Choose one of the original settings in menu 110 and set WIDTH to 3200 Hz or less. Nothing has to be flashed for that. Going back to the original firmware is covered in the [flashing procedure](nahrani.en.md#going-back-to-the-original).

With any other DSP, MAIN 2.1 transmits the wide settings only at the normal 100 to 3000 Hz and limits WIDTH to 3200 Hz. This is a safeguard in the code, not tested on a radio, and no substitute for the missing part.

## Before you start modifying it yourself

> [!WARNING]
> **Without laboratory equipment, do not change the firmware blindly, least of all the DSP.** The radio could then cause interference outside its own channel and you would not hear it yourself. Only a spectrum analyser shows it.

The treble correction, the carrier and the second filter belong together and to MAIN; the numbers cannot be carried over piece by piece. The measurements here used a Siglent SSA3075X-R analyser and an SSG3032X generator, with a Bird 8922 load and 40 and 30 dB attenuators.

There is more in the article [Experimentální FW pro FT991A V](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v) (in Czech) and in the [OK2HAM 2.3 manual (PDF)](https://ok2ham.cz/FT-991A_OK2HAM_2.3_manual_en.pdf).
