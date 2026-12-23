# OK2HAM FT-991A TFT

*[Česká verze](README.md)*

An unofficial modification of the **display** firmware of the Yaesu **FT-991A** transceiver: a waterfall up to 151 lines tall, 64 colours, and settings that survive power-off. The current version is **v16**. It is based on the original TFT V02-00; the MAIN and DSP firmware stay untouched.

> [!WARNING]
> This modification is experimental, does not come from Yaesu, and you use it **at your own risk**. A failed firmware update can leave the radio unusable. It is **for the FT-991A only**, not for the FT-991 without the "A".

![The tallest waterfall on an FT-991A](docs/obrazky/nejvetsi_vodopad.jpg)

## All FT-991A modifications

This repository covers the display only. All OK2HAM firmware modifications together, i.e. the transmitter (MAIN), noise reduction (DSP) and the display (TFT), are at **[ok2ham.cz/ft991a](https://ok2ham.cz/ft991a)** (in Czech).

You will also find the [universal patcher](https://ok2ham.cz/ft991a_patcher.html) there (in Czech), which handles all three. It recognises the Yaesu package you give it and applies the right modification. The modifications do not depend on each other.

## How to get it

There is no ready-made firmware here, because it would contain Yaesu data. The **[web patcher at ok2ham.cz](https://ok2ham.cz/tft_patcher_v16.html)** builds it from the original. The page is in Czech, but there is little to do:

1. Download `FT-991A_TFW_V0200.zip` from yaesu.com. The patcher page links to it as well.
2. Open the [patcher](https://ok2ham.cz/tft_patcher_v16.html) and drop the ZIP onto the dashed box with the 📺 icon, or click the box and choose the file. There is no need to unpack it. Everything runs in your browser and the file never leaves your computer.
3. A green message starting with **Hotovo** ("Done") means the result matches the released version byte for byte. Click the green button **⬇ Stáhnout TFT_OK2HAM_v16.bin** ("Download"). The patcher rejects anything other than the clean original.

### Flashing the radio

1. Switch the radio off, disconnect the antenna and all other cables, connect USB and switch on the external power supply.
2. Hold `F(M-LIST)` + `BAND` + `MODE` and, while holding them, press and hold `[POWER]`. The display stays blank and the bar to the right of VFO-A lights **red**. If it lights green or the normal screen appears, do not continue.
3. In `TFW.exe` from the Yaesu package select the Enhanced COM port, choose `TFT_OK2HAM_v16.bin` with FileSelect and press Update once.
4. Wait for **TFT firmware update complete.** Until then do not switch off or disconnect anything.
5. Press OK, switch the radio off by holding `[POWER]`, choose End in TFW, unplug USB and switch the radio on normally.

To go back, flash the original `TFT_AH067M_V02-00.bin` the same way. Nobody has verified how to recover the display after an interrupted write, and a repair may mean opening the radio.

### Checksums

| File | SHA-256 |
|---|---|
| Original `TFT_AH067M_V02-00.bin` | `7df2119ce0d9b9074b1a0720bc20bf6f0189696884b2a8cc069fdf5104582fd4` |
| `TFT_OK2HAM_v16.bin` | `8869d8ff043a32f9bc80618d3eb5a681e4832848dbc921f4104379c8661eb9b8` |

A detailed write-up with the background is in the article [Experimentální FW pro FT991A III](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii) (in Czech).

## Features

- Four waterfall heights, switched by a tap.
- 64 colours instead of 29, reducible to 32, 16, 8 or 4.
- WF REF and WF GAIN right on the display. A change recolours the whole waterfall at once, not only new lines.
- REF, GAIN, the number of colours and the spectrum on/off setting are remembered after power-off.
- Amber seven-segment frequency digits on a black background, and a cat on the start screen.

![Four waterfall heights](docs/obrazky/en/vysky.jpg)

| View | Waterfall with spectrum | Waterfall only |
|---|---|---|
| Original | 29 lines | |
| 1. S-meter and buttons | 39 | 68 |
| 2. No S-meter, buttons shown | 87 | 116 |
| 3. S-meter shown, no buttons | 74 | 103 |
| 4. Neither | 122 | 151 |

With the S-meter hidden you cannot see power or SWR while transmitting.

## Controls

| Action | Result |
|---|---|
| Tap the waterfall or spectrum | Next height |
| Hold the waterfall for 0.6 s | Opens or closes the yellow panel |
| Tap the waterfall while the panel is open | Closes the panel and enlarges the waterfall |
| WF REF and − / + | Shifts the waterfall colours and the spectrum, −20 to +20 in steps of 0.5 |
| Tap WF REF when already selected | Resets REF to 0 |
| WF GAIN and − / + | Colour gain, 0.1 to 2.0 in steps of 0.1 |
| Hold − or + | The value keeps changing |
| Hold WF GAIN | Number of colours: 64, 32, 16, 8, 4 and back to 64 |
| Menu 115, tap the value | WATER FALL (with spectrum) or F.WATERFALL (without) |

![The yellow WF REF and WF GAIN panel](docs/obrazky/zluty_panel.jpg)

Below 64 colours the steps are coarser (GAIN from 0.4 in steps of 0.2, REF in steps of 4), otherwise the settings would not fit into the memory. The waterfall height is not stored; the S-meter and buttons are always visible after power-on.

### What REF and GAIN do

REF shifts the colour scale, GAIN compresses or stretches it. Below 1.0 the number is not an exact multiplier: steps 0.1 to 0.9 correspond to a gain of 0.50 to 0.94.

![REF and GAIN on the colour scale](docs/obrazky/en/ref_gain_skala.png)
![REF and GAIN on the display](docs/obrazky/en/ref_gain_displej.png)
![GAIN 0.1, 0.5, 1.0 and 2.0](docs/obrazky/en/gain.png)

*The last two pictures were rendered by the firmware code in a simulator, using artificial signals.*

## What has been tested

Working on a real radio: the waterfall, WF REF and WF GAIN, settings kept after switching the radio off and on, transmitting with the panel open, and the clock.

**Not yet tested on a radio:**

- whether the settings survive a whole night with the 13.8 V supply switched off,
- the SPECTRUM mode (in the simulator it matches the original at REF 0).

## How it works

The display has its own SH-2A processor. It measures the signal level supplied by the rest of the radio during a sweep and stores it in the history at the full 10 bits. Colours are assigned only when drawing.

![Signal path through the display](docs/obrazky/en/cesta_signalu.png)

The settings are stored in 12 spare bits of the S-35190A real-time clock on the display board. Without the supply they are kept by the same backup cell as the clock.

![The clock chip and its power supply](docs/obrazky/en/schema_rtc.png)

The version history is in [CHANGELOG.en.md](CHANGELOG.en.md).

## Rights and disclaimer

This project is not affiliated with Yaesu. Yaesu and FT-991A are designations of their respective owner. The repository contains neither the original nor the modified Yaesu firmware; everyone has to obtain the original themselves. The schematic is a simplified redrawing of our own.

The texts, photographs and pictures in this repository belong to OK2HAM, all rights reserved.

**The cat design on the start screen is expressly the property of OK2HAM.** Any use, modification or distribution of it outside this firmware is prohibited.

73, OK2HAM
