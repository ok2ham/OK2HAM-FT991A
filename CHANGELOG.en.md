# Version history

*[Česká verze](CHANGELOG.md)*

The radio has three firmwares. They are [flashed together](docs/nahrani.en.md) and each has its own number:

| Firmware | What it does | Version now |
|---|---|---|
| **TFT display** | screen, waterfall, S-meter | OK2HAM 2.3 |
| **Transmitter (MAIN)** | transmitting, spectrum spans and wide SSB in the menu | OK2HAM 2.1 |
| **Noise reduction and filters (DSP)** | DNR profiles, SSB filters | OK2HAM 2.1 |

The current versions contain everything listed under the older ones, unless a newer one changed it.

## TFT display 2.3 (27 December 2026)
- The dBm and, while transmitting, the SWR, power, voltage or current are in large digits in the lower line in VFO mode too, not only in memory channels. On HF and 6 m the number stays at the top when VFO-B is in the lower line or SPLIT and CLAR are both on.
- The dBm number responds faster when a signal appears or disappears.
- The transmitter (MAIN) and DSP do not change and stay at OK2HAM 2.1. From set 2.1 you only need to flash the TFT display, without a reset.

## Set OK2HAM 2.1: TFT display 2.1, transmitter (MAIN) OK2HAM 2.1 and DSP OK2HAM 2.1 (27 December 2026)

**One set; all three parts are flashed.** Wide SSB is switched on in the menu; according to the code, the radio has the normal width after a reset.

TFT display 2.1:
- In memory channels, dBm, SWR, power, voltage and current are shown in all modes, in large digits lower down.
- The version screen shows OK2HAM 2.1 for all three parts.

Transmitter (MAIN) OK2HAM 2.1:
- The same as MAIN OK2HAM 1.3 with a new version number. Reset the radio after flashing, and write down the memories and settings first.

DSP OK2HAM 2.1:
- The same file as DSP OK2HAM 1.3. It reports V01-15 itself; the TFT display adds the number 2.1.

## TFT display 1.42 (27 December 2026)
- Choose the colour of the frequency digits in the patcher: amber, green or your own. The lower frequency, the CLAR offset, the dBm and the scale letter use the same colour.
- Tapping the frequency switches between the chosen colour and the original Yaesu digits.

## TFT display 1.41 (27 December 2026)
- In FM memory channels the number stays in place in the F(M-LIST) menu, MENU, the memory list, CW TEXT, GPS and while choosing a band or mode.

## TFT display 1.40 (27 December 2026)
- After you turn the knob in a memory channel (from MEM to MT), the number in FM stays down and does not jump to the top.

## TFT display 1.39 (27 December 2026)
- In FM memory channels on HF, including CB, and on 6 m, the number is large, with its unit, in the lower line, and does not disappear with ATT or the tuner.

## TFT display 1.38 (27 December 2026)
- FM memory channels show the dBm and, while transmitting, the SWR, power, voltage or current, lower left under the FM box.
- On scales I and P the S-meter also moves smoothly a little below the Yaesu S1.

## TFT display 1.37 (27 December 2026)
- The small S-meter is also visible in a memory that has no name.

## Wide SSB: TFT display 1.36, transmitter (MAIN) OK2HAM 1.3 and DSP OK2HAM 1.3 (27 December 2026)

Details are on the [Wide SSB](docs/siroke_ssb.en.md) page.

Transmitter (MAIN) OK2HAM 1.3:
- Menu 110 has the new settings MIC 4000 and USB 4000 for transmitting SSB from roughly 100 Hz to 4 kHz. USB 4000 has been measured, about 4.1 kHz. MIC 4000 is only calculated.
- WIDTH in SSB goes up to 4000 Hz. Above 3200 Hz the roofing filter switches to 15 kHz.
- Safeguard: without the right DSP the new settings transmit only at the normal width.

DSP OK2HAM 1.3:
- Wider SSB transmit and receive filters, plus a correction for the treble that the radio's analogue filters remove.
- DNR passes audio up to 4 kHz when WIDTH is above 3200 Hz.

TFT display 1.36:
- The version screen shows the OK2HAM name for the DSP too.

## TFT display 1.35 (26 December 2026)
- The version screen shows the OK2HAM number for the TFT display instead of V02-00.

## TFT display 1.34 (25 December 2026)
- The dBm is also shown on the default scale Y.
- After transmitting or changing the band or preamplifier, the dBm comes back within 0.2 s.
- A more accurate reading above S9 on 6 m FM.

## TFT display 1.33 (25 December 2026)
- The small S-meter at the top is always visible, also with the large S-meter, in the menu and on the option screens.
- The +20, +40 and +60 on the small S-meter are red, because blue was hard to read.
- The IARU scale and dBm also work in the airband, 118 to 137 MHz in AM.
- With white frequency digits the dBm and the scale letter are white too.

## TFT display 1.32 (25 December 2026)
- In receive, the signal level in dBm is shown next to the VFO label. `<` and `>` mean that the signal is outside the S-meter range.

## TFT display 1.31 (25 December 2026)
- The S-meter has three scales: Y (Yaesu, default), I (IARU) and P (IARU including the preamplifier gain). Hold the frequency for 2 seconds to change them; the letter is to the left of the clock.
- Scales Y and I are remembered after power-off.

## TFT display 1.30 and transmitter (MAIN) OK2HAM 1.2 (25 December 2026)

**The new spectrum spans need both firmwares.** MAIN OK2HAM 1.2 enables them in the menu, TFT display 1.30 draws their labels.

TFT display 1.30:
- Amber corner labels for the 5, 10 and 20 kHz spans, in the waterfall and in SPECTRUM.

Transmitter (MAIN) OK2HAM 1.2:
- Menu 116 now offers spectrum spans of 5, 10 and 20 kHz.
- The waterfall with spectrum is the default after a reset (menu 115).
- The transmitter modification is unchanged. Reset the radio after flashing, as before.
- The radio shows it as OK2HAM 1.2.

## TFT display 1.29 (24 December 2026)
- The digit style is remembered after power-off. The default is amber.
- After power-on you always get the waterfall with spectrum. F.WATERFALL stays in menu 115, but only lasts until power-off.
- If F.WATERFALL was saved, the white digits appear after flashing. Just tap the frequency once.

## TFT display 1.28 (24 December 2026)
- The CLAR offset and the VFO-B frequency below the main frequency use the same digits as the VFO and switch together with it.

## TFT display 1.27 (24 December 2026)
- The start screen shows the version number next to the OK2HAM signature.

## TFT display 1.24 to 1.26 (24 December 2026)
- Fixed: the small S-meter no longer flickers when the minute changes.
- A secret surprise.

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

## Transmitter (MAIN) OK2HAM 1.1 (December 2026)
- Continuous transmitting on 1.8 to 56 MHz, 137 to 164 MHz and 420 to 470 MHz.
- The version screen shows OK2HAM instead of V02-07.

## Noise reduction (DSP), DNR profiles (December 2026)
- DNR based on the FTDX10, with profiles for SSB and CW and custom settings for all 15 levels.
