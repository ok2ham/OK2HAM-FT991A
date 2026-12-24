# Transmitter (MAIN), wider ranges

*[Česká verze](vysilac.md) · [Back to the overview](../README.en.md)*

This modification of the main firmware MAIN V02-07 unlocks transmitting outside the ranges set by the region and changes the displayed version from `V02-07` to `OK2HAM`.

> [!CAUTION]
> **An unlocked transmitter is not a permission to transmit.** Transmitting outside the bands and conditions of your licence is illegal in the Czech Republic; elsewhere, local regulations apply. Use the extended ranges only where you are authorised to. Experiment into a dummy load and at low power.

## What changes

| Band | Original (EU) | Modified |
|---|---|---|
| HF and 6 m | amateur bands within 1.8–54 MHz | continuous 1.8–56 MHz |
| 30–50 MHz | not possible | unlocked |
| VHF (2 m) | 144–146 MHz | 137–164 MHz |
| UHF (70 cm) | 430–440 MHz | 420–470 MHz |

The receive ranges and the calibration of the radio do not change. Ten bytes unlock the transmitter: two overwritten jumps disable the region check and the rest adjusts the band limits. Another 8 bytes are the displayed version.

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
| Modified | `OK2HAM` | `036D3CC1` |

There is no SHA-256 for the modified file because the patcher writes today's date into the header. YFSW024 also shows a sum over the whole memory at the bottom; for the modified file it is `056B3CC1`.

### Flashing the radio

Back up or write down the radio's memories and settings first; the reset at the end erases them.

1. The modified file must be named exactly `AH067_V0207.SFL`; the program rejects any other name. The original has the same name, so keep it in a different folder.
2. Switch off both the radio and the power supply and connect USB.
3. Hold `TXW` + `SPLIT` below the VFO knob and switch on the power supply. Do not touch `[POWER]`. The radio stays dark, which is correct.
4. In `YFSW024.exe` from the Yaesu package choose the COM port under Configure and select `AH067_V0207.SFL` with Browse.
5. Check that PRODUCT NAME is `FT-991A` and [CHECK SUM] is `036D3CC1`, press WRITE and wait until it finishes. Do not interrupt the write.
6. Switch the radio off, then switch it on by holding `[POWER]` + `F(M-LIST)`. This resets it.
7. To check the version, switch the radio off and switch it on while holding `A=B` + `A/B`. MAIN should show `OK2HAM`.

To go back, flash the original `AH067_V0207.SFL` the same way.

A detailed write-up covering the jumpers, filters and power calibration is in the article [Experimentální FW pro FT991A](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a) (in Czech).
