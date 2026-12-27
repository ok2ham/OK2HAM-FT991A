# Transmitter (MAIN), OK2HAM 1.2

*[Česká verze](vysilac.md) · [Back to the overview](../README.en.md)*

> This page describes MAIN OK2HAM 1.2 from the Standard set with display (TFT) 1.34. MAIN OK2HAM 1.3 from the [Wide SSB](siroke_ssb.en.md) set does the same and also transmits and receives SSB up to 4 kHz. It is always flashed together with display 1.36 and DSP OK2HAM 1.3 and has a different checksum.

This modification of the main firmware MAIN V02-07 unlocks transmitting outside the ranges set by the region, adds spectrum spans of 5, 10 and 20 kHz and shows the waterfall with spectrum after a reset. The displayed version changes from `V02-07` to `OK2HAM 1.2`.

> [!CAUTION]
> **An unlocked transmitter is not a permission to transmit.** Transmitting outside the bands and conditions of your licence is illegal in the Czech Republic; elsewhere, local regulations apply. Use the extended ranges only where you are authorised to. Experiment into a dummy load and at low power.

## What changes

| Band | Original (EU) | Modified |
|---|---|---|
| HF and 6 m | amateur bands within 1.8–54 MHz | continuous 1.8–56 MHz |
| 30–50 MHz | not possible | unlocked |
| VHF (2 m) | 144–146 MHz | 137–164 MHz |
| UHF (70 cm) | 430–440 MHz | 420–470 MHz |

The receive ranges and the calibration of the radio do not change. Ten bytes unlock the transmitter: two overwritten jumps disable the region check and the rest adjusts the band limits.

New in version OK2HAM 1.2 (25 December 2026):

- **Menu 116 (SCP SPAN FREQ):** spectrum spans of 5, 10 and 20 kHz. Their labels are drawn by the [display from version 1.30 on](displej.en.md#spectrum-spans-of-5-10-and-20-khz), **so flash both firmwares**.
- **Menu 115 (SCP DISPLAY MODE):** the default is WATER FALL instead of SPECTRUM, so the waterfall with spectrum appears after a reset.

The transmitter modification is the same as in the previous version. That one is now numbered 1.1, but the radio shows it just as `OK2HAM`.

## Beware of 30–50 MHz

Here the radio uses the output filter meant for 6 m. At 30 MHz it barely attenuates the second harmonic; suppression becomes good only from about 42 MHz.

![Response of the 30–60 MHz output filter](obrazky/en/filtr_30_60.png)

- **30–42 MHz:** without an external filter you risk exceeding the limits for unwanted emissions.
- **Power and protection:** there are no calibration points outside the amateur bands, so the output power may not match the setting. The reflected power reading may be inaccurate and the protection may not react in time.
- **The built-in tuner** does not tune reliably here.

*The curve is calculated from the component values of the filter, not measured.*

## How to get it

The [web patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) builds `AH067_V0207.SFL` from `FT-991A_MAIN_V0207.zip`; the steps are in the [overview](../README.en.md#how-to-get-them).

| File | [FIRM Version] | [CHECK SUM] |
|---|---|---|
| Original | `V0207` | `036D3CAE` |
| OK2HAM 1.2 | `OK2HAM` | `036D3CC5` |
| OK2HAM 1.1 | `OK2HAM` | `036D3CC1` |

The file header says `OK2HAM` for both modifications, and only the radio shows the number 1.2. Go by [CHECK SUM], and note that the sums look alike: the new one ends in `CC5`, the older one in `CC1`.

There is no SHA-256 for the modified file because the patcher writes today's date into the header. YFSW024 also shows a sum over the whole memory at the bottom; for OK2HAM 1.2 it is `056B3CC5`.

### Flashing the radio

Back up or write down the radio's memories and settings first; the reset at the end erases them.

1. The modified file must be named exactly `AH067_V0207.SFL`; the program rejects any other name. The original has the same name, so keep it in a different folder.
2. Switch off both the radio and the power supply and connect USB.
3. Hold `TXW` + `SPLIT` below the VFO knob and switch on the power supply. Do not touch `[POWER]`. The radio stays dark, which is correct.
4. In `YFSW024.exe` from the Yaesu package choose the COM port under Configure and select `AH067_V0207.SFL` with Browse.
5. Check that PRODUCT NAME is `FT-991A` and [CHECK SUM] is `036D3CC5`, press WRITE and wait until it finishes. Do not interrupt the write.
6. When **OK?** appears, click OK, switch off the power supply, unplug USB and switch the supply on again. Then hold `F(M-LIST)` and, while holding it, press and hold `[POWER]`. This switches the radio on and resets it.
7. To check the version, switch the radio off and switch it on while holding `A=B` + `A/B`. MAIN should show `OK2HAM 1.2`. The display and DSP keep their original Yaesu numbers there even when modified.

To go back, flash the original `AH067_V0207.SFL` the same way. Do not skip the reset then either: an older MAIN does not know the stored 5, 10 and 20 kHz spans.

A detailed write-up covering the jumpers, filters and power calibration is in the article [Experimentální FW pro FT991A](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a) (in Czech).
