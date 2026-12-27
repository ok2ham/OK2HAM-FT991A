# Version history

*[Česká verze](CHANGELOG.md)*

The radio has three firmwares. From set 2.1 on they all have the same number and are [flashed together](docs/nahrani.en.md):

| Firmware | What it does | Version now |
|---|---|---|
| **TFT display** | screen, waterfall, S-meter | OK2HAM 2.1 |
| **Transmitter (MAIN)** | transmitting, spectrum spans and wide SSB in the menu | OK2HAM 2.1 |
| **Noise reduction and filters (DSP)** | DNR profiles, SSB filters | OK2HAM 2.1 |

Before that, each firmware had its own number. TFT displays before v11 were experimental and are not described here. TFT display v16 is followed by 1.23; v17 to v22 were working builds and were not released.

## Set OK2HAM 2.1: TFT display 2.1, transmitter (MAIN) OK2HAM 2.1 and DSP OK2HAM 2.1 (27 December 2026)

**One set instead of two.** The separate Standard set ends. Wide SSB is switched on in the menu; according to the code, the radio has the normal width after a reset. The changes are relative to TFT display 1.36 and MAIN OK2HAM 1.3.

TFT display 2.1:
- Choose the colour of the frequency digits in the patcher: amber, green or your own. Tapping the frequency still switches to the original Yaesu digits.
- dBm, SWR, power, voltage and current are now shown in memory channels too, in all modes.
- The small S-meter is also visible in a memory that has no name.
- On scales I and P the S-meter moves smoothly below the Yaesu S1 as well. The dBm has `<` before the number there.
- The version screen shows OK2HAM 2.1 for all three parts.
- The secret surprise stays.

Transmitter (MAIN) OK2HAM 2.1:
- The same as MAIN OK2HAM 1.3, only the version number has changed. Reset the radio after flashing.

DSP OK2HAM 2.1:
- The same file as DSP OK2HAM 1.3. It reports V01-15 itself; the TFT display adds the number 2.1.

TFT displays 1.37 to 1.42 were working builds and were not released.

## Wide SSB: TFT display 1.36, transmitter (MAIN) OK2HAM 1.3 and DSP OK2HAM 1.3 (27 December 2026)

**A new set; all three firmwares have to be flashed.** Standard with TFT display 1.34 and transmitter (MAIN) OK2HAM 1.2 stays unchanged. Details are on the [Wide SSB](docs/siroke_ssb.en.md) page.

Transmitter (MAIN) OK2HAM 1.3, for TFT display 1.36:
- Menu 110 has the new settings MIC 4000 and USB 4000 for transmitting SSB from roughly 100 Hz to 4 kHz. USB 4000 has been measured, about 4.1 kHz. MIC 4000 is only calculated.
- WIDTH in SSB goes up to 4000 Hz. Above 3200 Hz the roofing filter switches to 15 kHz.
- Safeguard: without the right DSP the new settings transmit only at the normal width.
- The spectrum spans and the transmitter unlock are the same as in MAIN OK2HAM 1.2. A reset is needed after flashing.

DSP OK2HAM 1.3:
- Wider SSB transmit and receive filters, plus a correction for the treble that the radio's analogue filters remove.
- DNR passes audio up to 4 kHz when WIDTH is above 3200 Hz. The DNR profile can be chosen as in Standard.
- It reports V01-15 itself; TFT display 1.36 shows the name OK2HAM 1.3.

TFT display 1.36:
- The version screen shows OK2HAM 1.36, and OK2HAM 1.3 for the right DSP.
- Otherwise the same as TFT display 1.34.

TFT display 1.35 was a working build and was not released.

## TFT display 1.34 (25 December 2026)
- The S-meter has three scales: Y (Yaesu, default), I (IARU) and P (IARU including the preamplifier gain). Hold the frequency for 2 seconds to change them; the letter is to the left of the clock. Y and I are remembered after power-off.
- In receive, the signal level in dBm is shown next to the VFO label.
- The small S-meter at the top is always visible, also with the large S-meter and in the menu.
- The +20, +40 and +60 on the small S-meter are red, because blue was hard to read.
- The IARU scale and dBm also work in the airband, 118 to 137 MHz in AM.
- With white frequency digits the dBm and the scale letter are white too.
- The secret surprise stays.

The transmitter (MAIN) is unchanged, OK2HAM 1.2 is still current. TFT displays 1.31 to 1.33 were working builds and were not released.

## TFT display 1.30 and transmitter (MAIN) OK2HAM 1.2 (25 December 2026)

**The new spectrum spans need both firmwares.** MAIN OK2HAM 1.2 enables them in the menu, TFT display 1.30 draws their labels.

TFT display 1.30:
- Amber corner labels for the 5, 10 and 20 kHz spans, in the waterfall and in SPECTRUM.

Transmitter (MAIN) OK2HAM 1.2:
- Menu 116 now offers spectrum spans of 5, 10 and 20 kHz.
- The waterfall with spectrum is the default after a reset (menu 115).
- The transmitter modification is unchanged. Reset the radio after flashing, as before.
- The radio shows it as OK2HAM 1.2; the previous MAIN (1.1, transmitter unlock) shows just OK2HAM.

## TFT display 1.29 (24 December 2026)
- The CLAR offset and the VFO-B frequency below the main frequency use the same digits as the VFO and switch together with it.
- The digit style is remembered after power-off. The default is amber.
- After power-on you always get the waterfall with spectrum. F.WATERFALL stays in menu 115, but only lasts until power-off.
- If F.WATERFALL was saved, the white digits appear after flashing. Just tap the frequency once.

TFT display 1.28 was a working build and was not released.

## TFT display 1.27 (24 December 2026)
- The start screen shows the version number next to the OK2HAM signature.

## TFT display 1.26 (24 December 2026)
- Fixed: the small S-meter no longer flickers when the minute changes.
- A secret surprise.

TFT displays 1.24 and 1.25 were working builds and were not released.

## TFT display 1.23 (24 December 2026)
New since TFT display v16:
- A small S-meter above the frequency whenever the large one is hidden. While transmitting, its scale, label and colours follow METER.
- A number next to the VFO label while transmitting: SWR in steps of 0.1, power in watts, voltage and current.
- The SWR scale of the small S-meter is stretched between 1 and 2, with colours from green to red.
- The frequency turns red from SWR 3.2 when METER is set to SWR.
- Tapping the frequency switches between seven-segment and original Yaesu digits.

## TFT display v16 (22 December 2026)
- GAIN from 0.1 to 2.0 in steps of 0.1. Steps 0.1 to 0.9 are finely spread between a gain of 0.50 and 0.94.
- Below 64 colours, GAIN from 0.4 to 2.0 in steps of 0.2 and REF in steps of 4.
- At 64 colours, settings saved by v14 and v15 load with the same REF and the same or closest gain.

## TFT display v15 (22 December 2026)
- GAIN below 1.0 as well, from 0.5 to 2.0 in steps of 0.1.

## TFT display v14 (22 December 2026)
- Changing GAIN, REF, the number of colours or the palette recolours the whole waterfall at once.
- GAIN changes faster while − or + is held.

## TFT display v13 (22 December 2026)
- GAIN in steps of 0.1.
- More saturated colours; white is left only for the strongest signals.
- OK2HAM signature on the start screen.

## TFT display v12 (22 December 2026)
- All settings are stored exactly as shown on the display.
- Finer GAIN steps and new palettes.

## TFT display v11 (22 December 2026)
- Our own waterfall with a 160-line history, four heights, the WF REF and WF GAIN panel, and a view without the spectrum.
- Settings stored in the clock chip.
