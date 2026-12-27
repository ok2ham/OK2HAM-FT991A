# OK2HAM FT-991A

*[Česká verze](README.md)*

[![Video on YouTube: the FT-991A with OK2HAM firmware](docs/obrazky/video_youtube.jpg)](https://youtu.be/oZaFq5l4S7A)

**▶ [Watch the video on YouTube](https://youtu.be/oZaFq5l4S7A)**: all three modifications including Wide SSB in 20 minutes, in English with English and Czech subtitles.

Unofficial firmware modifications for the Yaesu **FT-991A** transceiver. The radio contains three independent firmwares and each has its own modification.

| Modification | What you get | Yaesu base | OK2HAM version |
|---|---|---|---|
| **[Display](docs/displej.en.md)** | Waterfall up to 151 lines, 64 colours, IARU S-meter scale, signal level in dBm, SWR and power as numbers while transmitting | TFT V02-00 | **display (TFT) 1.34** |
| **[Noise reduction](docs/dnr.en.md)** | DNR based on the FTDX10, profiles for SSB and CW | DSP V01-12 | no number |
| **[Transmitter](docs/vysilac.en.md)** | Transmit on continuous 1.8–56 MHz, 137–164 and 420–470 MHz, spectrum spans of 5, 10 and 20 kHz | MAIN V02-07 | **MAIN OK2HAM 1.2** |

**The 5, 10 and 20 kHz spectrum spans need two modifications together:** MAIN `OK2HAM 1.2` enables them and display `1.30` or newer adds their labels. [More about the spans](docs/displej.en.md#spectrum-spans-of-5-10-and-20-khz)

## Two sets

| Set | Display (TFT) | Transmitter (MAIN) | DSP | What to flash |
|---|---|---|---|---|
| **Standard** | 1.34 | OK2HAM 1.2 | DNR profile, no number | one, two or all three modifications from the table above |
| **[Wide SSB 4 kHz](docs/siroke_ssb.en.md)** | 1.36 | OK2HAM 1.3 | OK2HAM 1.3 | **always all three** |

**Wide SSB** does everything Standard does and also transmits SSB from roughly 100 Hz to 4 kHz and receives with WIDTH up to 4000 Hz. The transmitted width measures about 4.1 kHz instead of 2.8 kHz, using the setting for audio over USB. The setting for the microphone is only calculated so far.

![Measured transmit signal: the 100-3000 setting and the new USB 4000](docs/obrazky/en/ssb_porovnani.png)

> [!WARNING]
> These modifications are experimental, do not come from Yaesu, and you use them **at your own risk**. Unofficial firmware can damage the radio permanently and voids the warranty. They are **for the FT-991A only**, not for the FT-991 without the "A".
>
> **An unlocked transmitter is not a permission to transmit.** Keep to the conditions of your licence.

![The tallest waterfall on an FT-991A](docs/obrazky/nejvetsi_vodopad.gif)

*The animation comes from a simulator running display 1.36, the signals are artificial.*

Tuning an antenna with the OK2HAM display (simulation):

![SWR drops while tuning and the colours change from red to green](docs/obrazky/en/animace_ladeni_swr.gif)

## How to get them

There is no ready-made firmware here, because it would contain Yaesu data. The **[universal patcher at ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html?lang=en)** builds it from the original:

![The patcher handles all three firmwares](docs/obrazky/en/patcher.png)

1. Open the [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) and choose **Standard** or **Wide SSB 4 kHz** at the top.
2. Download the package for the modification you want from yaesu.com, or all three for Wide SSB. The patcher page links to them. Drop each ZIP onto the dashed box with the 📻 icon, or click the box and choose the file. There is no need to unpack it. The patcher recognises the package by itself. Everything runs in your browser and the file never leaves your computer.
3. For noise reduction, choose a [DNR profile](docs/dnr.en.md#profiles). For Wide SSB the default is SSB optimized and you can change it too, even by hand.
4. When a green message with **Done** appears, click **⬇ Download**. Wide SSB comes as one ZIP with all the files, programs and instructions.
5. Flash the file with the program from the Yaesu package. Each firmware has its own program and key combination. The files in the table are for Standard:

| Modification | Yaesu package | Result | Flashing |
|---|---|---|---|
| Display | `FT-991A_TFW_V0200.zip` | `TFT_OK2HAM_1.34.bin` | [TFW](docs/displej.en.md#flashing-the-radio) |
| Noise reduction | `FT-991A DSP Firmware Version 01-12.zip` | `AH067_V112X.dat` | [FW-DSP](docs/dnr.en.md#flashing-the-radio) |
| Transmitter | `FT-991A_MAIN_V0207.zip` | `AH067_V0207.SFL` | [YFSW024](docs/vysilac.en.md#flashing-the-radio) |

The buttons for flashing are the same for both sets:

| What | Hold | And then |
|---|---|---|
| DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | switch on with `[POWER]` |
| Display | `F(M-LIST)` + `BAND` + `MODE` | press and hold `[POWER]` |
| MAIN | `TXW` + `SPLIT` | switch on the power supply, not `[POWER]` |
| Reset, always after MAIN | `F(M-LIST)` | press and hold `[POWER]` |

The reset erases the memories and settings, so write them down first. The full procedure for all three parts in one go is on the [Wide SSB page](docs/siroke_ssb.en.md#flashing-the-radio).

Keep the original files; you will need them to go back.

## More information

**User manual for display 1.34 (PDF):** [English](https://ok2ham.cz/FT-991A_OK2HAM_1.34_manual_en.pdf), [Czech](https://ok2ham.cz/FT-991A_OK2HAM_1.34_navod_cs.pdf)

**Wide SSB manual (PDF):** [English](https://ok2ham.cz/FT-991A_OK2HAM_wide_SSB_manual_en.pdf), [Czech](https://ok2ham.cz/FT-991A_OK2HAM_siroke_SSB_navod_cs.pdf)

In Czech only:

- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): overview of all modifications
- Articles: [part 1, transmitter](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [part 2, noise reduction](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [part 3, display](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [part 4, S-meter and dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv), [part 5, wide SSB](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v)

The [version history](CHANGELOG.en.md) is in English.

## Rights and disclaimer

This project is not affiliated with Yaesu. Yaesu, FT-991A and FTDX10 are designations of their respective owner. The repository contains neither the original nor the modified Yaesu firmware; everyone has to obtain the original themselves. The schematic is a simplified redrawing of our own.

The texts, pictures and video in this repository belong to OK2HAM, all rights reserved.

**The cat design on the start screen is expressly the property of OK2HAM.** Any use, modification or distribution of it outside this firmware is prohibited.

Up to the release of Wide SSB (27 December 2026), about 49 hours of work have gone into this project.

73, OK2HAM
