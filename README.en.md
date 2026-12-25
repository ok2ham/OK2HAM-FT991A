# OK2HAM FT-991A

*[Česká verze](README.md)*

[![Video on YouTube: the FT-991A with OK2HAM firmware](docs/obrazky/video_youtube.jpg)](https://youtu.be/aOJwcpA8HZo)

**▶ [Watch the video on YouTube](https://youtu.be/aOJwcpA8HZo)**: all three modifications including display 1.34 in 15 minutes, in English with English and Czech subtitles.

Unofficial firmware modifications for the Yaesu **FT-991A** transceiver. The radio contains three independent firmwares and each has its own modification. You can use one, two or all three.

| Modification | What you get | Yaesu base | OK2HAM version |
|---|---|---|---|
| **[Display](docs/displej.en.md)** | Waterfall up to 151 lines, 64 colours, IARU S-meter scale, signal level in dBm, SWR and power as numbers while transmitting | TFT V02-00 | **display (TFT) 1.34** |
| **[Noise reduction](docs/dnr.en.md)** | DNR based on the FTDX10, profiles for SSB and CW | DSP V01-12 | no number |
| **[Transmitter](docs/vysilac.en.md)** | Transmit on continuous 1.8–56 MHz, 137–164 and 420–470 MHz, spectrum spans of 5, 10 and 20 kHz | MAIN V02-07 | **MAIN OK2HAM 1.2** |

**The 5, 10 and 20 kHz spectrum spans need two modifications together:** MAIN `OK2HAM 1.2` enables them and display `1.30` or newer adds their labels. [More about the spans](docs/displej.en.md#spectrum-spans-of-5-10-and-20-khz)

> [!WARNING]
> These modifications are experimental, do not come from Yaesu, and you use them **at your own risk**. Unofficial firmware can damage the radio permanently and voids the warranty. They are **for the FT-991A only**, not for the FT-991 without the "A".
>
> **An unlocked transmitter is not a permission to transmit.** Keep to the conditions of your licence.

![The tallest waterfall on an FT-991A](docs/obrazky/nejvetsi_vodopad.jpg)

Tuning an antenna with the OK2HAM display (simulation):

![SWR drops while tuning and the colours change from red to green](docs/obrazky/en/animace_ladeni_swr.gif)

## How to get them

There is no ready-made firmware here, because it would contain Yaesu data. The **[universal patcher at ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html?lang=en)** builds it from the original:

![The patcher handles all three firmwares](docs/obrazky/en/patcher.png)

1. Download the package for the modification you want from yaesu.com. The patcher page links to all three.
2. Open the [patcher](https://ok2ham.cz/ft991a_patcher.html?lang=en) and drop the ZIP onto the dashed box with the 📻 icon, or click the box and choose the file. There is no need to unpack it. The patcher recognises the package by itself. Everything runs in your browser and the file never leaves your computer.
3. For noise reduction, choose a profile under **DNR profile**.
4. When a green message with **Done** appears, click **⬇ Download**.
5. Flash the file with the program from the Yaesu package. Each firmware has its own program and key combination:

| Modification | Yaesu package | Result | Flashing |
|---|---|---|---|
| Display | `FT-991A_TFW_V0200.zip` | `TFT_OK2HAM_1.34.bin` | [TFW](docs/displej.en.md#flashing-the-radio) |
| Noise reduction | `FT-991A DSP Firmware Version 01-12.zip` | `AH067_V112X.dat` | [FW-DSP](docs/dnr.en.md#flashing-the-radio) |
| Transmitter | `FT-991A_MAIN_V0207.zip` | `AH067_V0207.SFL` | [YFSW024](docs/vysilac.en.md#flashing-the-radio) |

Keep the original files; you will need them to go back.

## More information

**User manual for display 1.34 (PDF):** [English](https://ok2ham.cz/FT-991A_OK2HAM_1.34_manual_en.pdf), [Czech](https://ok2ham.cz/FT-991A_OK2HAM_1.34_navod_cs.pdf)

In Czech only:

- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): overview of all modifications
- Articles: [part 1, transmitter](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [part 2, noise reduction](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [part 3, display](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [part 4, S-meter and dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv)

The [version history](CHANGELOG.en.md) is in English.

## Rights and disclaimer

This project is not affiliated with Yaesu. Yaesu, FT-991A and FTDX10 are designations of their respective owner. The repository contains neither the original nor the modified Yaesu firmware; everyone has to obtain the original themselves. The schematic is a simplified redrawing of our own.

The texts, photographs and pictures in this repository belong to OK2HAM, all rights reserved.

**The cat design on the start screen is expressly the property of OK2HAM.** Any use, modification or distribution of it outside this firmware is prohibited.

Up to the release of display 1.34 (25 December 2026), about 42 hours of work have gone into this project.

73, OK2HAM
