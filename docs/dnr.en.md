# Noise reduction (DSP), DNR based on the FTDX10

*[Česká verze](dnr.md) · [Back to the overview](../README.en.md)*

> This page describes the DSP from the Standard set. DSP OK2HAM 1.3 from the [Wide SSB](siroke_ssb.en.md) set has the same DNR profiles, wider filters and different [checksums](siroke_ssb.en.md#checksums). It is always flashed together with display 1.36 and MAIN OK2HAM 1.3.

The DNR in the FT-991A is rather aggressive and removes some of the wanted signal along with the noise. The newer FTDX10 uses a more finely graded table for the same job, and both radios store it in the same format. This modification replaces the DNR coefficients in DSP V01-12 with the FTDX10 values and recalculates the checksum. It changes nothing else and affects reception only.

![DNR coefficients: original and FTDX10](obrazky/en/dnr_koeficienty.png)

DNR has 15 levels, each controlled by two numbers:

- **smoothing** (bank A, `0x16C40`): higher is smoother and slower, lower is faster and better suited to CW,
- **reduction depth** (bank B, `0x16C88`): higher removes more noise.

The tables differ in levels 1 to 8 for smoothing and 1 to 4 for depth; the rest is identical in both radios. The meaning of the numbers was inferred from their values and the behaviour of the radio, not from code analysis.

## Profiles

| Profile in the patcher | What it does | Checksum |
|---|---|---|
| SSB optimized | The whole FTDX10 table, strong and smooth reduction, best for voice | `0x00A60AFB` |
| CW friendly | FTDX10, but levels 2 and 6 stay fast for CW | `0x00A60A73` |
| CW optimized | Original smoothing, FTDX10 depth | `0x00A60803` |
| Stock | Original Yaesu values, for going back | `0x00A608C7` |
| Custom | Set every level yourself with sliders | depends on settings |

The patcher shows the checksum, so you can easily confirm that you got the right profile.

**What has been tested:** SSB optimized has been verified on a radio. Both CW profiles have been tried on a radio too, but nobody has yet judged how much they help CW reception. If you operate CW, [feedback in Issues](https://github.com/ok2ham/OK2HAM-FT991A/issues) is welcome.

## How to get it

The [web patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) builds `AH067_V112X.dat` from `FT-991A DSP Firmware Version 01-12.zip`; the steps are in the [overview](../README.en.md#how-to-get-them). Choose the profile before downloading.

**The radio will not show that the DSP is modified.** The version menu still says `DSP V01-12`. Only the "X" in the file name marks a modified file, so make a note of the profile you used.

### Flashing the radio

1. Keep the file name `AH067_V112X.dat`; the FW-DSP program does not accept a longer one.
2. Switch the radio off, disconnect the antenna and all other cables, connect USB and switch on the external power supply.
3. Hold `F(M-LIST)` + `MENU(SETUP)` + `BAND` and switch on with `[POWER]`. The radio starts in DSP write mode.
4. In `FW-DSP.exe` from the Yaesu package choose the Enhanced COM port under Configure, select `AH067_V112X.dat` with Browse and press WRITE. Do not interrupt the write.
5. After OK switch the radio off, close FW-DSP, unplug USB and switch the radio on normally.

To go back, flash the original `AH067_V0112.dat` or the output of the Stock profile the same way.

A detailed write-up with the coefficient table is in the article [Experimentální FW pro FT991A II](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii) (in Czech).
