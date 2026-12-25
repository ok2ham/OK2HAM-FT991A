# Version history

*[Česká verze](CHANGELOG.md)*

Versions without a label are the display (TFT); the main firmware is marked MAIN.

Display versions before v11 were experimental and are not described here.

Starting with 1.23 the numbering is 1.23, 1.24 and so on. Versions v17 to v22 were working builds and were not released.

## 1.34 (25 December 2026)
- The S-meter has three scales: Y (Yaesu, default), I (IARU) and P (IARU including the preamplifier gain). Hold the frequency for 2 seconds to change them; the letter is to the left of the clock. Y and I are remembered after power-off.
- In receive, the signal level in dBm is shown next to the VFO label.
- The small S-meter at the top is always visible, also with the large S-meter and in the menu.
- The +20, +40 and +60 on the small S-meter are red, because blue was hard to read.
- The IARU scale and dBm also work in the airband, 118 to 137 MHz in AM.
- With white frequency digits the dBm and the scale letter are white too.
- The secret surprise stays.

MAIN is unchanged, OK2HAM 1.2 is still current. Versions 1.31 to 1.33 were working builds and were not released.

## 1.30 and MAIN OK2HAM 1.2 (25 December 2026)

**The new spectrum spans need both firmwares.** MAIN OK2HAM 1.2 enables them in the menu, display 1.30 draws their labels.

Display 1.30:
- Amber corner labels for the 5, 10 and 20 kHz spans, in the waterfall and in SPECTRUM.

MAIN OK2HAM 1.2:
- Menu 116 now offers spectrum spans of 5, 10 and 20 kHz.
- The waterfall with spectrum is the default after a reset (menu 115).
- The transmitter modification is unchanged. Reset the radio after flashing, as before.
- The radio shows it as OK2HAM 1.2; the previous release (1.1, transmitter unlock) shows just OK2HAM.

## 1.29 (24 December 2026)
- The CLAR offset and the VFO-B frequency below the main frequency use the same digits as the VFO and switch together with it.
- The digit style is remembered after power-off. The default is amber.
- After power-on you always get the waterfall with spectrum. F.WATERFALL stays in menu 115, but only lasts until power-off.
- If F.WATERFALL was saved, the white digits appear after flashing. Just tap the frequency once.

Version 1.28 was a working build and was not released.

## 1.27 (24 December 2026)
- The start screen shows the version number next to the OK2HAM signature.

## 1.26 (24 December 2026)
- Fixed: the small S-meter no longer flickers when the minute changes.
- A secret surprise.

Versions 1.24 and 1.25 were working builds and were not released.

## 1.23 (24 December 2026)
New since v16:
- A small S-meter above the frequency whenever the large one is hidden. While transmitting, its scale, label and colours follow METER.
- A number next to the VFO label while transmitting: SWR in steps of 0.1, power in watts, voltage and current.
- The SWR scale of the small S-meter is stretched between 1 and 2, with colours from green to red.
- The frequency turns red from SWR 3.2 when METER is set to SWR.
- Tapping the frequency switches between seven-segment and original Yaesu digits.

## v16 (22 December 2026)
- GAIN from 0.1 to 2.0 in steps of 0.1. Steps 0.1 to 0.9 are finely spread between a gain of 0.50 and 0.94.
- Below 64 colours, GAIN from 0.4 to 2.0 in steps of 0.2 and REF in steps of 4.
- At 64 colours, settings saved by v14 and v15 load with the same REF and the same or closest gain.

## v15 (22 December 2026)
- GAIN below 1.0 as well, from 0.5 to 2.0 in steps of 0.1.

## v14 (22 December 2026)
- Changing GAIN, REF, the number of colours or the palette recolours the whole waterfall at once.
- GAIN changes faster while − or + is held.

## v13 (22 December 2026)
- GAIN in steps of 0.1.
- More saturated colours; white is left only for the strongest signals.
- OK2HAM signature on the start screen.

## v12 (22 December 2026)
- All settings are stored exactly as shown on the display.
- Finer GAIN steps and new palettes.

## v11 (22 December 2026)
- Our own waterfall with a 160-line history, four heights, the WF REF and WF GAIN panel, and a view without the spectrum.
- Settings stored in the clock chip.
