# Version history

*[Česká verze](CHANGELOG.md)*

The radio has three firmwares, each with its own version numbers:

| Firmware | What it does | Standard | Wide SSB |
|---|---|---|---|
| **Display (TFT)** | screen, waterfall, S-meter | 1.34 | 1.36 |
| **Transmitter (MAIN)** | transmitting, spectrum spans in the menu | OK2HAM 1.2 | OK2HAM 1.3 |
| **Noise reduction (DSP)** | DNR profiles, SSB filters | no number, only the [profiles](docs/dnr.en.md#profiles) change | OK2HAM 1.3 |

With Standard you choose what to flash. [Wide SSB](docs/siroke_ssb.en.md) needs all three parts.

Displays before v11 were experimental and are not described here. Display v16 is followed by 1.23; displays v17 to v22 were working builds and were not released.

## Wide SSB: display (TFT) 1.36, transmitter (MAIN) OK2HAM 1.3 and DSP OK2HAM 1.3 (27 December 2026)

**A new set; all three firmwares have to be flashed.** Standard with display (TFT) 1.34 and transmitter (MAIN) OK2HAM 1.2 stays unchanged. Details are on the [Wide SSB](docs/siroke_ssb.en.md) page.

Transmitter (MAIN) OK2HAM 1.3, for display (TFT) 1.36:
- Menu 110 has the new settings MIC 4000 and USB 4000 for transmitting SSB from roughly 100 Hz to 4 kHz. USB 4000 has been measured, about 4.1 kHz. MIC 4000 is only calculated.
- WIDTH in SSB goes up to 4000 Hz. Above 3200 Hz the roofing filter switches to 15 kHz.
- Safeguard: without the right DSP the new settings transmit only at the normal width.
- The spectrum spans and the transmitter unlock are the same as in MAIN OK2HAM 1.2. A reset is needed after flashing.

DSP OK2HAM 1.3:
- Wider SSB transmit and receive filters, plus a correction for the treble that the radio's analogue filters remove.
- DNR passes audio up to 4 kHz when WIDTH is above 3200 Hz. The DNR profile can be chosen as in Standard.
- It reports V01-15 itself; display 1.36 shows the name OK2HAM 1.3.

Display (TFT) 1.36:
- The version screen shows OK2HAM 1.36, and OK2HAM 1.3 for the right DSP.
- Otherwise the same as display 1.34.

Display 1.35 was a working build and was not released.

## Display (TFT) 1.34 (25 December 2026)
- The S-meter has three scales: Y (Yaesu, default), I (IARU) and P (IARU including the preamplifier gain). Hold the frequency for 2 seconds to change them; the letter is to the left of the clock. Y and I are remembered after power-off.
- In receive, the signal level in dBm is shown next to the VFO label.
- The small S-meter at the top is always visible, also with the large S-meter and in the menu.
- The +20, +40 and +60 on the small S-meter are red, because blue was hard to read.
- The IARU scale and dBm also work in the airband, 118 to 137 MHz in AM.
- With white frequency digits the dBm and the scale letter are white too.
- The secret surprise stays.

The transmitter (MAIN) is unchanged, OK2HAM 1.2 is still current. Displays 1.31 to 1.33 were working builds and were not released.

## Display (TFT) 1.30 and transmitter (MAIN) OK2HAM 1.2 (25 December 2026)

**The new spectrum spans need both firmwares.** MAIN OK2HAM 1.2 enables them in the menu, display 1.30 draws their labels.

Display (TFT) 1.30:
- Amber corner labels for the 5, 10 and 20 kHz spans, in the waterfall and in SPECTRUM.

Transmitter (MAIN) OK2HAM 1.2:
- Menu 116 now offers spectrum spans of 5, 10 and 20 kHz.
- The waterfall with spectrum is the default after a reset (menu 115).
- The transmitter modification is unchanged. Reset the radio after flashing, as before.
- The radio shows it as OK2HAM 1.2; the previous MAIN (1.1, transmitter unlock) shows just OK2HAM.

## Display (TFT) 1.29 (24 December 2026)
- The CLAR offset and the VFO-B frequency below the main frequency use the same digits as the VFO and switch together with it.
- The digit style is remembered after power-off. The default is amber.
- After power-on you always get the waterfall with spectrum. F.WATERFALL stays in menu 115, but only lasts until power-off.
- If F.WATERFALL was saved, the white digits appear after flashing. Just tap the frequency once.

Display 1.28 was a working build and was not released.

## Display (TFT) 1.27 (24 December 2026)
- The start screen shows the version number next to the OK2HAM signature.

## Display (TFT) 1.26 (24 December 2026)
- Fixed: the small S-meter no longer flickers when the minute changes.
- A secret surprise.

Displays 1.24 and 1.25 were working builds and were not released.

## Display (TFT) 1.23 (24 December 2026)
New since display v16:
- A small S-meter above the frequency whenever the large one is hidden. While transmitting, its scale, label and colours follow METER.
- A number next to the VFO label while transmitting: SWR in steps of 0.1, power in watts, voltage and current.
- The SWR scale of the small S-meter is stretched between 1 and 2, with colours from green to red.
- The frequency turns red from SWR 3.2 when METER is set to SWR.
- Tapping the frequency switches between seven-segment and original Yaesu digits.

## Display (TFT) v16 (22 December 2026)
- GAIN from 0.1 to 2.0 in steps of 0.1. Steps 0.1 to 0.9 are finely spread between a gain of 0.50 and 0.94.
- Below 64 colours, GAIN from 0.4 to 2.0 in steps of 0.2 and REF in steps of 4.
- At 64 colours, settings saved by v14 and v15 load with the same REF and the same or closest gain.

## Display (TFT) v15 (22 December 2026)
- GAIN below 1.0 as well, from 0.5 to 2.0 in steps of 0.1.

## Display (TFT) v14 (22 December 2026)
- Changing GAIN, REF, the number of colours or the palette recolours the whole waterfall at once.
- GAIN changes faster while − or + is held.

## Display (TFT) v13 (22 December 2026)
- GAIN in steps of 0.1.
- More saturated colours; white is left only for the strongest signals.
- OK2HAM signature on the start screen.

## Display (TFT) v12 (22 December 2026)
- All settings are stored exactly as shown on the display.
- Finer GAIN steps and new palettes.

## Display (TFT) v11 (22 December 2026)
- Our own waterfall with a 160-line history, four heights, the WF REF and WF GAIN panel, and a view without the spectrum.
- Settings stored in the clock chip.
