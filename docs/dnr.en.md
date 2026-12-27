# Noise reduction (DSP), DNR based on the FTDX10

*[Česká verze](dnr.md) · [Back to the overview](../README.en.md)*

This page is about noise reduction. The filters for wide SSB, which are in the same DSP, are described on the [Wide SSB](siroke_ssb.en.md) page.

The DNR in the FT-991A is rather aggressive and removes some of the wanted signal along with the noise. The newer FTDX10 uses a more finely graded table for the same job, and both radios store it in the same format. This modification replaces the DNR coefficients in DSP V01-12 with the FTDX10 values. It affects reception only. With WIDTH above 3200 Hz the DNR also passes audio up to 4 kHz.

![DNR coefficients: original and FTDX10](obrazky/en/dnr_koeficienty.png)

DNR has 15 levels, each controlled by two numbers:

- **smoothing** (bank A, `0x16C40`): higher is smoother and slower, lower is faster and better suited to CW,
- **reduction depth** (bank B, `0x16C88`): higher removes more noise.

The tables differ in levels 1 to 8 for smoothing and 1 to 4 for depth; the rest is identical in both radios. The meaning of the numbers was inferred from their values and the behaviour of the radio, not from code analysis.

## Profiles

| Profile in the patcher | What it does | Checksum |
|---|---|---|
| SSB optimized | The whole FTDX10 table, strong and smooth reduction, best for voice | `0x00A62F4A` |
| CW friendly | FTDX10, but levels 2 and 6 stay fast for CW | `0x00A62EC2` |
| CW optimized | Original smoothing, FTDX10 depth | `0x00A62C52` |
| Stock | Original Yaesu DNR values | `0x00A62D16` |
| Custom | Set every level yourself with sliders | depends on settings |

The patcher shows the checksum, so you can easily confirm that you got the right profile.

**What has been tested:** SSB optimized has been verified on a radio, also with the wide SSB filters. Both CW profiles have only been tried in the earlier DSP without the wide filters, and nobody has yet judged how much they help CW reception. If you operate CW, [feedback in Issues](https://github.com/ok2ham/OK2HAM-FT991A/issues) is welcome.

## How to get it

Choose the profile in the [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) and you get it in the ZIP with the whole set. The buttons and the procedure are on the page [How to get and flash the set](nahrani.en.md#1-dsp).

If you want another profile later, flash only the new DSP. No reset is needed for that. **The radio will not show which profile it has,** so make a note of it.

A detailed write-up with the coefficient table is in the article [Experimentální FW pro FT991A II](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii) (in Czech).
