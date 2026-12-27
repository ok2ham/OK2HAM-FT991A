# TFT display, OK2HAM 2.3

*[Česká verze](displej.md) · [Back to the overview](../README.en.md)*

A waterfall up to 151 lines tall, 64 colours, a small S-meter with an optional IARU scale, the signal level in dBm, SWR and power shown as numbers while transmitting, digits in a colour you choose, and settings that survive power-off. Based on the original TFT V02-00.

![The tallest waterfall on an FT-991A](obrazky/nejvetsi_vodopad.gif)

*The animation comes from a simulator running TFT display 1.36, the signals are artificial.*

The TFT display is flashed together with the DSP and MAIN as one set. The files, buttons and checksums are on the page [How to get and flash the set](nahrani.en.md).

## Compared with the original

The original Yaesu V02-00 display is on the left, the OK2HAM TFT display on the right, with the same signal and readings. For the largest waterfall and for SWR, the large S-meter is switched off in the OK2HAM TFT display and only the small one at the top remains, which the original does not have.

![The original Yaesu display and the OK2HAM TFT display side by side](obrazky/en/porovnani.png)

*The previews and animations come from a simulator, mostly running TFT display 1.34 or 1.36. They still show the dBm, SWR or power number at the top next to the VFO label; in version 2.3 it is mostly [in the lower line](#where-the-number-is). The REF and GAIN pictures are from version 1.23 or older: the small S-meter is not always there, its +20, +40 and +60 are blue, and the dBm and the scale letter are missing.*

## Features

- Four waterfall heights, switched by a tap.
- 64 colours instead of 29, reducible to 32, 16, 8 or 4.
- WF REF and WF GAIN right on the display. A change recolours the whole waterfall at once, not only new lines.
- The small S-meter at the top is always visible, also with the large one and in the menu. While transmitting, its scale follows METER.
- Three S-meter scales: Yaesu, IARU, and IARU including the preamplifier gain.
- The received signal level as a number in dBm.
- SWR, power, voltage or current as a number while transmitting. The SWR colour shows at a glance whether it is fine.
- [The number is large, in the lower line](#where-the-number-is), in VFO and memory mode and in all operating modes.
- The frequency turns red at high SWR.
- Labels for the 5, 10 and 20 kHz spectrum spans, together with MAIN OK2HAM.
- REF, GAIN, the number of colours, the digit style and the S-meter scale are remembered after power-off.
- Seven-segment frequency digits, amber or in [a colour you choose](#digit-colour), or the original Yaesu digits, switched by a tap. The VFO-B frequency and the CLAR offset below it use the same digits. The start screen shows a cat and the version number.

![Running waterfall and its four heights](obrazky/en/animace_vysky_vodopadu.gif)

*Animations and pictures marked SIMULATION were rendered by the firmware code in a simulator, with artificial signals and readings. The waterfall speed was chosen for the animation and differs on the radio.*

All four heights side by side:

![Four waterfall heights](obrazky/en/vysky.png)

| View | Waterfall with spectrum | Waterfall only |
|---|---|---|
| Original | 29 lines | |
| 1. Large S-meter and buttons | 39 | 68 |
| 2. Small S-meter only, buttons shown | 87 | 116 |
| 3. Large S-meter, no buttons | 74 | 103 |
| 4. Small S-meter only, no buttons | 122 | 151 |

The small S-meter at the top stays in all four heights.

![SPECTRUM, WATER FALL and F.WATERFALL modes](obrazky/en/animace_rezimy.gif)

## Controls

| Action | Result |
|---|---|
| Tap the waterfall or spectrum | Next height |
| Tap the frequency digits | Seven-segment or original Yaesu digits, also for VFO-B and CLAR |
| Hold the frequency for 2 s | Next S-meter scale, cycling through Y, I and P |
| Hold the waterfall for 0.6 s | Opens or closes the yellow panel |
| Tap the waterfall while the panel is open | Closes the panel and enlarges the waterfall |
| WF REF and − / + | Shifts the waterfall colours and the spectrum, −20 to +20 in steps of 0.5 |
| Tap WF REF when already selected | Resets REF to 0 |
| WF GAIN and − / + | Colour gain, 0.1 to 2.0 in steps of 0.1 |
| Hold − or + | The value keeps changing |
| Hold WF GAIN | Number of colours: 64, 32, 16, 8, 4 and back to 64 |
| Menu 115, tap the value | WATER FALL (with spectrum) or F.WATERFALL (without, until power-off) |

![The yellow WF REF and WF GAIN panel](obrazky/zluty_panel.png)

Below 64 colours the steps are coarser (GAIN from 0.4 in steps of 0.2, REF in steps of 4), otherwise the settings would not fit into the memory. The digit style is saved 2 seconds after the tap; the default is seven-segment. The S-meter scale Y or I is saved the same way. There was no room left in the memory for P, so it comes back as I after power-on. The waterfall height and F.WATERFALL are not stored; after power-on you always get the large S-meter, the buttons and the waterfall with spectrum.

**Upgrading from an older version:** REF, GAIN and the number of colours are kept. If F.WATERFALL was saved, the white original digits appear after flashing. Tap the frequency once and the seven-segment digits will stay.

### Digit colour

Choose the colour of the seven-segment digits in the [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) before downloading: amber, green `#00FF00` or your own shade. The lower frequency, the CLAR offset, the dBm number and the scale letter use the same colour. Tapping the frequency switches between this colour and the white Yaesu digits.

The colour is fixed in the flashed file. If you want another one, download a new ZIP and flash only the TFT display again, without a reset. The patcher refuses colours that are too dark, and for red it warns that you would not notice the [high SWR warning](#swr).

![Amber, green and original digits](obrazky/en/cislice.png)

### What REF and GAIN do

REF shifts the colour scale, GAIN compresses or stretches it. Below 1.0 the number is not an exact multiplier: steps 0.1 to 0.9 correspond to a gain of 0.50 to 0.94.

![REF and GAIN on the colour scale](obrazky/en/ref_gain_skala.png)
![REF and GAIN on the display](obrazky/en/ref_gain_displej.png)
![GAIN 0.1, 0.5, 1.0 and 2.0](obrazky/en/gain.png)

*The last two pictures were rendered by the firmware code in a simulator, using artificial signals.*

## Spectrum spans of 5, 10 and 20 kHz

The narrowest span of the original is 50 kHz. That is fine for FM but too coarse for HF. Menu 116 (SCP SPAN FREQ) now also offers 5, 10 and 20 kHz.

> [!IMPORTANT]
> **They need both the OK2HAM MAIN and TFT display.** [MAIN](vysilac.en.md) enables the new spans in the menu and the TFT display draws their labels in the corners. With the TFT display alone they do not appear in the menu; with MAIN alone they have no labels.

![The 5, 10, 20 and 50 kHz spans with labels](obrazky/en/rozsahy.png)

The labels of the new spans are amber; from 50 kHz up they remain white as made by Yaesu. A narrower span mainly magnifies the picture: it does not separate close signals any better, because that is set by the filter in the radio.

MAIN OK2HAM also makes the waterfall with spectrum the default. With the original MAIN only the spectrum appears after a reset; switch the waterfall on in menu 115 by choosing WATER FALL.

## S-meter Y, I, P and the signal level in dBm

The Yaesu S-meter reads higher when the preamplifier is on, and differently on each band and mode. The display can convert it to the IARU scale, and it shows the level in dBm.

**To change the scale, hold the frequency for 2 seconds.** Release it as soon as the letter to the left of the clock changes. It cycles through Y, I and P, for both the small and the large S-meter.

![The same signal on the Y, I and P scales](obrazky/en/smetr_stupnice.png)

| Letter | What the meter shows | Number in dBm |
|---|---|---|
| **Y** (default) | the Yaesu scale, unchanged | level at the antenna connector |
| **I** | IARU, preamplifier and ATT compensated, the same signal always reads the same | level at the antenna connector |
| **P** | IARU, but AMP1, AMP2 and ATT move the meter | level after the preamplifier and ATT |

According to IARU, S9 is −73 dBm up to 30 MHz and −93 dBm above 30 MHz, and one S-unit is 6 dB.

**Where it applies:** HF and 6 m, 2 m and 70 cm in SSB, CW, digital modes and FM, HF also in AM, and the airband 118 to 137 MHz in AM. Elsewhere the Yaesu scale stays, without a number. On 2 m, 70 cm and the airband I and P are the same, because there the radio does not report the preamplifier to the display.

**Keep in mind:**

- The conversion is based on signal generator measurements of a single FT-991A. Yours may differ by a few decibels; this is not a measuring instrument.
- The display does not know about a reduced RF GAIN, and the number then reads higher than the real signal. On HF the reading on scales I and P then jumps up, because the radio does not send the display any lower level. Set the RF GAIN threshold on scale Y, where it moves finely.
- Below the Yaesu S1, the meter on I and P continues with the same slope as above S1. The reading is accurate only about 1 to 3 dB below that point; lower down it is just a guide and the dBm has `<` before it.
- `<` before the number means a signal below the S-meter range, `>` above it. On 2 m FM the meter stops rising above −78 dBm.
- The number is an average so that it does not jump around, while the meter shows the instantaneous value. When a signal appears or disappears, the number is measured again at once.
- In WIRES-X no dBm is shown; the scales still work there.
- With white frequency digits the dBm and the letter are white too.

## Small S-meter and numbers while transmitting

The small S-meter sits between the VFO label and the clock. It stays there with the large S-meter, in the menu, in the F menu and during band selection. While transmitting it shows the quantity selected with the METER button, and for four of them also a number in place of the dBm:

![The small S-meter in receive and transmit](obrazky/en/animace_smetr.gif)

| METER | Number | Colour |
|---|---|---|
| PO | power in watts, peak of the last 0.8 s | red |
| SWR | 1.0 to 9.9 in steps of 0.1, `>10` from 10 up | depends on the value |
| VDD | voltage in steps of 0.1 V | green |
| ID | final stage current in whole amps | red |
| ALC, COMP | no number, meter only | |

![All scales of the small S-meter](obrazky/en/maly_smetr.png)

- The first number is measured within 75 ms of keying and appears at the next redraw of the display.
- The display derives watts from the power meter reading, so the accuracy depends on the alignment of the radio. It does not replace a wattmeter.
- If a memory channel has a name, it takes up the same space and the small S-meter is not drawn. In a memory without a name it is visible. It is not shown on the keypads either.

### Where the number is

The dBm, SWR, power, voltage and current are in the lower line, in large digits, in VFO and memory mode and in all operating modes.

![The number in VFO mode on 2 m and HF](obrazky/en/vfo_cislo.png)

In memory channels they stay there after you turn the knob (MT), in the menu and on the other option screens:

![Numbers in memory channels on HF and 2 m](obrazky/en/pameti.png)

| Band | Where the number is |
|---|---|
| HF and 6 m | in the lower line, between IPO/AMP and the CLAR offset or the lower frequency |
| 2 m and 70 cm | lower left, under the mode box, also with SPLIT |
| HF and 6 m with VFO-B in the lower line, or with SPLIT and CLAR together | there is no room below, so a smaller number is at the top: next to the VFO label in VFO mode, next to the mode in memory channels |

### SWR

The small S-meter scale is stretched between 1 and 2, where it matters when tuning. The number and the bar share one colour: green up to 1.5, amber up to 2, orange up to 3 and red from 3.

![SWR colours](obrazky/en/swr.png)

The whole screen while the tuner works on 3.773 MHz:

![Tuning with the tuner, SWR drops](obrazky/ladeni_tunerem.gif)

*The animation comes from a simulator running TFT display 1.36, the values are artificial. On the radio the number is a 0.4 s average, so during fast tuning it can differ from the bar for a moment.*

With METER set to SWR, **the frequency turns red too** from 3.2 up. It returns to normal below 3.0 or when you release PTT. This also works with the large S-meter and in the SPECTRUM mode. With any other METER setting the display does not know the SWR, so the frequency stays as it is.

![Red frequency at high SWR](obrazky/en/cervena_frekvence.png)

## What has been tested

Working on a real radio: the waterfall, WF REF and WF GAIN, settings kept after switching the radio off and on, transmitting with the panel open, the SPECTRUM mode (menu 115), and the clock. The clock and the display settings also survived a whole night with the 13.8 V supply switched off. All of this was verified with TFT display v16, which the newer ones are based on.

With TFT display 1.23, the following has been verified on the radio: tuning with the tuner, switching the digits, the scale change of the small S-meter while transmitting, the SWR number with its colours, the red frequency at high SWR, the power in watts, and the VDD and ID numbers. Since TFT display 1.26 the small S-meter no longer flickers when the minute changes. With TFT display 1.29 it has been verified on the radio that the digit style, REF and GAIN are remembered after power-off, and that the CLAR offset and the VFO-B frequency in SPLIT are amber. With TFT display 1.30 the 5, 10 and 20 kHz spectrum spans work on the radio.

With TFT display 1.34 it has been verified on the radio that the small S-meter stays on without flickering, also while transmitting in SSB, that the dBm is shown on scale Y as well, and that it comes back almost immediately after transmitting.

The scales and dBm have been verified with a signal generator on versions 1.32 and 1.33, which 1.34 is based on: scale I on 20 m, 2 m and 70 cm in SSB, on 2 m, 70 cm and 6 m in FM and at 125 MHz in AM, and scale P on 20 m. The reading was within 2 dB, except for 6 m FM with AMP2, where it was 3 dB too high; TFT display 1.34 corrects this. It has also been verified on the radio that scale I is remembered after power-off and that the dBm gives way to the METER reading while transmitting.

With version 1.37 the small S-meter in a memory without a name has been verified on the radio. With version 1.42 it has been verified that the digit choice is remembered, that the number on 2 m FM stays down in a memory, after turning the knob and with the F(M-LIST) menu open, and how a memory on CB with SPLIT looks.

With TFT display 2.1 it has been verified on the radio that the version screen shows OK2HAM 2.1 for all three parts, and that the number in memory channels is in its place in receive on 2 m FM and on 20 m in USB and FM. The green digits from the patcher have been verified too: a tap switches between them and the original white ones, and the choice is kept after the radio is switched on again.

TFT display 2.3 runs on the radio and the dBm number appears faster. In a memory channel on 7 MHz AM the number is in its place even with the tuner, ATT, AMP1 and CLAR all on. Other positions were verified with the previous build, which places the number the same way: on 2 m FM in VFO mode, with SPLIT and in a memory channel, there also while transmitting, and on 7 MHz AM in the lower line with the tuner, AMP1 and CLAR, and at the top with SPLIT and VFO-B.

**Not yet tested on a radio:** the number in the lower line in VFO mode while transmitting, in SSB and with ATT, the number and the small S-meter while transmitting CW, scales I and P on HF outside 20 m and on 6 m in SSB, the corrected reading on 6 m FM with AMP2, the clock running overnight with TFT display 1.34 or newer, the number in memory channels while transmitting outside 2 m and on HF with SPLIT, the I and P reading below S1, and a custom digit colour.

## How it works

The display has its own SH-2A processor. It measures the signal level supplied by the rest of the radio during a sweep and stores it in the history at the full 10 bits. Colours are assigned only when drawing.

![Signal path through the display](obrazky/en/cesta_signalu.png)

The settings are stored in 13 spare bits of the S-35190A real-time clock on the display board. Without the supply they are kept by the same backup cell as the clock.

![The clock chip and its power supply](obrazky/en/schema_rtc.png)

The version history is in [CHANGELOG.en.md](../CHANGELOG.en.md).

A detailed write-up with the background is in the article [Experimentální FW pro FT991A III](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii) (in Czech).
