# Transmitter (MAIN), OK2HAM 2.1

*[Česká verze](vysilac.md) · [Back to the overview](../README.en.md)*

This modification of the main firmware MAIN V02-07 unlocks transmitting outside the ranges set by the region, adds spectrum spans of 5, 10 and 20 kHz and settings for SSB up to 4 kHz, and shows the waterfall with spectrum after a reset. The version screen shows `OK2HAM 2.1` instead of `V02-07`.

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

Other changes:

- **Menu 116 (SCP SPAN FREQ):** spectrum spans of 5, 10 and 20 kHz. Their labels are drawn by the [TFT display](displej.en.md#spectrum-spans-of-5-10-and-20-khz).
- **Menu 115 (SCP DISPLAY MODE):** the default is WATER FALL instead of SPECTRUM, so the waterfall with spectrum appears after a reset.
- **Menu 110 (SSB TX BPF) and WIDTH:** the `MIC 4000` and `USB 4000` settings and reception up to 4000 Hz, see [Wide SSB](siroke_ssb.en.md).

MAIN 2.1 is the same as the previous OK2HAM 1.3, only the version number has changed.

## Beware of 30–50 MHz

Here the radio uses the output filter meant for 6 m. At 30 MHz it barely attenuates the second harmonic; suppression becomes good only from about 42 MHz.

![Response of the 30–60 MHz output filter](obrazky/en/filtr_30_60.png)

- **30–42 MHz:** without an external filter you risk exceeding the limits for unwanted emissions.
- **Power and protection:** there are no calibration points outside the amateur bands, so the output power may not match the setting. The reflected power reading may be inaccurate and the protection may not react in time.
- **The built-in tuner** does not tune reliably here.

*The curve is calculated from the component values of the filter, not measured.*

## How to get it

The [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) gives you `AH067_V0207.SFL` in the ZIP with the whole set. The buttons, the procedure and the reset are on the page [How to get and flash the set](nahrani.en.md#3-main-and-reset). **The reset after MAIN is required and erases the memories and settings,** so write them down first.

Before writing, check [CHECK SUM] in YFSW024:

| File | [FIRM Version] | [CHECK SUM] |
|---|---|---|
| Original | `V0207` | `036D3CAE` |
| **OK2HAM 2.1** | `OK2HAM` | `036D2F3C` |
| OK2HAM 1.3 | `OK2HAM` | `036D2F3D` |
| OK2HAM 1.2 | `OK2HAM` | `036D3CC5` |
| OK2HAM 1.1 | `OK2HAM` | `036D3CC1` |

The file header says just `OK2HAM` for all modifications; only the radio shows the number. The sums look alike: 2.1 ends in `F3C`, 1.3 in `F3D`.

A detailed write-up covering the jumpers, filters and power calibration is in the article [Experimentální FW pro FT991A](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a) (in Czech).
