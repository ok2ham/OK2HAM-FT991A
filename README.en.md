# OK2HAM FT-991A

*[Česká verze](README.md)*

[![Video on YouTube: the FT-991A with OK2HAM firmware](docs/obrazky/video_youtube.jpg)](https://youtu.be/oZaFq5l4S7A)

**▶ [Watch the video on YouTube](https://youtu.be/oZaFq5l4S7A)**: a tour of the modifications and wide SSB in 20 minutes, in English with English and Czech subtitles. It was made with the previous set, TFT display 1.36.

Unofficial firmware modifications for the Yaesu **FT-991A** transceiver. The radio contains three firmwares and the **OK2HAM** set modifies all three.

| Part | What you get | Yaesu base | Version |
|---|---|---|---|
| **[TFT display](docs/displej.en.md)** | Waterfall up to 151 lines, 64 colours, IARU S-meter scale, signal level in dBm, SWR and power as numbers while transmitting, in VFO and memory mode, digits in a colour you choose | TFT V02-00 | **OK2HAM 2.3** |
| **[Noise reduction and filters (DSP)](docs/dnr.en.md)** | DNR based on the FTDX10 with profiles for SSB and CW, filters for SSB up to 4 kHz | DSP V01-12 | **OK2HAM 2.1** |
| **[Transmitter (MAIN)](docs/vysilac.en.md)** | Transmit on continuous 1.8–56 MHz, 137–164 and 420–470 MHz, spectrum spans of 5, 10 and 20 kHz, settings for wide SSB | MAIN V02-07 | **OK2HAM 2.1** |

> [!IMPORTANT]
> **Always flash all three parts and finish with a reset.** They belong together, and one without the others cannot do everything described here. [How to get and flash them](docs/nahrani.en.md)

## Wide SSB up to 4 kHz

If you want to, you can transmit SSB from roughly 100 Hz to 4 kHz and receive with WIDTH up to 4000 Hz. The transmitted width measures about 4.1 kHz instead of 3.0 kHz, using the setting for audio over USB. The setting for the microphone is only calculated so far. You switch it on in the menu; after a reset the radio has the normal width. [More about wide SSB](docs/siroke_ssb.en.md)

![Measured transmit signal: the 100-3000 setting and the new USB 4000](docs/obrazky/en/ssb_porovnani.png)

> [!WARNING]
> These modifications are experimental, do not come from Yaesu, and you use them **at your own risk**. Unofficial firmware can damage the radio permanently and voids the warranty. They are **for the FT-991A only**, not for the FT-991 without the "A".
>
> **An unlocked transmitter is not a permission to transmit.** Keep to the conditions of your licence.

![The tallest waterfall on an FT-991A](docs/obrazky/nejvetsi_vodopad.gif)

*The animation comes from a simulator running TFT display 1.36, the signals are artificial.*

Tuning an antenna with the OK2HAM TFT display (simulation):

![SWR drops while tuning and the colours change from red to green](docs/obrazky/en/animace_ladeni_swr.gif)

## Yaesu original first

> [!CAUTION]
> **Before you flash OK2HAM, flash the original Yaesu firmware and try it out,** even if the radio already has it. This checks that the flashing programs, the driver, the cable and the USB port work on your computer. OK2HAM is flashed the same way, so what fails with the original will fail with it too.
>
> Every flash carries a risk, including the original. An interrupted write can leave part of the radio dead and repairable only by a service centre. So keep off the keyboard and the mouse while flashing and [turn the antivirus off](docs/nahrani.en.md#flashing-the-radio).

The procedure is in the [guide to flashing the original (PDF)](https://ok2ham.cz/FT-991A_Yaesu_original_manual_en.pdf). Read all of it: **the password you need to get into the patcher is at the end**.

## How to get them

There is no ready-made firmware here, because it would contain Yaesu data. The **[patcher at ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html?lang=en)** builds it from the originals:

![The patcher handles all three firmwares](docs/obrazky/en/patcher.png)

1. Download all three Yaesu packages; the [patcher page](https://ok2ham.cz/ft991a_patcher.html?lang=en) links to them. Flash the original from them and try it out [as described in the guide](https://ok2ham.cz/FT-991A_Yaesu_original_manual_en.pdf).
2. Open the [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) with the password from the end of the guide and drop the original ZIPs onto it; there is no need to unpack them. Everything runs in your browser and the files never leave your computer.
3. Choose a [DNR profile](docs/dnr.en.md#profiles) and the [digit colour](docs/displej.en.md#digit-colour).
4. Download one ZIP with all the files, programs and instructions.
5. Flash the DSP, the TFT display and MAIN, in this order, and finish with a reset. [The full procedure step by step](docs/nahrani.en.md#flashing-the-radio)

| What | Hold | And then |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | switch on with `[POWER]` |
| 2. TFT display | `F(M-LIST)` + `BAND` + `MODE` | press and hold `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | switch on the power supply, not `[POWER]` |
| Reset, always after MAIN | `F(M-LIST)` | press and hold `[POWER]` |
| Version check | `A=B` + `A/B` | press and hold `[POWER]` |

The reset erases the memories and settings, so write them down first. Keep the original files; you will need them to go back.

## More information

**User manual OK2HAM 2.3 (PDF):** [English](https://ok2ham.cz/FT-991A_OK2HAM_2.3_manual_en.pdf), [Czech](https://ok2ham.cz/FT-991A_OK2HAM_2.3_navod_cs.pdf)

In Czech only:

- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): overview of all modifications
- Articles: [part 1, transmitter](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [part 2, noise reduction](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [part 3, display](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [part 4, S-meter and dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv), [part 5, wide SSB](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v)

The [version history](CHANGELOG.en.md) is in English.

## Rights and disclaimer

This project is not affiliated with Yaesu. Yaesu, FT-991A and FTDX10 are designations of their respective owner. The repository contains neither the original nor the modified Yaesu firmware; everyone has to obtain the original themselves. The schematic is a simplified redrawing of our own.

The texts and pictures in this repository belong to OK2HAM, all rights reserved.

**The cat design on the start screen is expressly the property of OK2HAM.** Any use, modification or distribution of it outside this firmware is prohibited.

As of 28 December 2026, about 71 hours of work have gone into this project.

73, OK2HAM
