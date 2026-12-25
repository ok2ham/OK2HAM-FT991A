# OK2HAM FT-991A

*[English version](README.en.md)*

[![Video na YouTube: FT-991A s firmwarem OK2HAM](docs/obrazky/video_youtube.jpg)](https://youtu.be/aOJwcpA8HZo)

**▶ [Pusť si video na YouTube](https://youtu.be/aOJwcpA8HZo)**: všechny tři úpravy i s displejem 1.34 za čtvrt hodiny, anglicky s českými titulky.

Neoficiální úpravy firmwaru transceiveru Yaesu **FT-991A**. Rádio má uvnitř tři nezávislé firmwary a každý má svou úpravu. Můžeš použít jednu, dvě nebo všechny tři.

| Úprava | Co přinese | Základ Yaesu | Verze OK2HAM |
|---|---|---|---|
| **[Displej](docs/displej.md)** | Vodopád až 151 řádků, 64 barev, S-metr podle IARU, síla signálu v dBm, SWR a výkon číslem při vysílání | TFT V02-00 | **displej (TFT) 1.34** |
| **[Potlačení šumu](docs/dnr.md)** | DNR podle FTDX10, profily pro SSB a CW | DSP V01-12 | bez čísla |
| **[Vysílač](docs/vysilac.md)** | Vysílání souvisle 1,8–56 MHz, 137–164 a 420–470 MHz, rozsahy spektra 5, 10 a 20 kHz | MAIN V02-07 | **MAIN OK2HAM 1.2** |

**Rozsahy spektra 5, 10 a 20 kHz potřebují dvě úpravy najednou:** MAIN `OK2HAM 1.2` je zapne a displej od verze `1.30` k nim doplní popisky. [Víc o rozsazích](docs/displej.md#rozsahy-spektra-5-10-a-20-khz)

> [!WARNING]
> Úpravy jsou experimentální, nejsou od Yaesu a používáš je **na vlastní riziko**. Neoficiální firmware může rádio nenávratně poškodit a zaniká tím záruka. Jsou **jen pro FT-991A**, do FT-991 bez áčka nepatří.
>
> **Odemčený vysílač neznamená oprávnění vysílat.** Drž se podmínek své koncese.

![Největší vodopád na FT-991A](docs/obrazky/nejvetsi_vodopad.jpg)

Ladění antény s displejem OK2HAM (simulace):

![SWR při ladění klesá a barvy se mění z červené na zelenou](docs/obrazky/animace_ladeni_swr.gif)

## Jak úpravy získat

Hotový firmware tu není, protože obsahuje data Yaesu. Složí ti ho **[univerzální patcher na ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html)** z originálu:

![Patcher zvládne všechny tři firmwary](docs/obrazky/patcher.png)

1. Stáhni z yaesu.com balík k úpravě, kterou chceš. Odkazy na všechny tři jsou v patcheru.
2. Otevři [patcher](https://ok2ham.cz/ft991a_patcher.html) a balík do něj přetáhni, rozbalovat ho nemusíš. Patcher sám pozná, co to je. Vše běží v prohlížeči, soubor nikam neodchází.
3. U potlačení šumu vyber profil.
4. Když se objeví zelené **Hotovo**, klikni na **⬇ Stáhnout**.
5. Nahraj soubor do rádia programem z balíku Yaesu. Každý firmware má jiný program i jinou kombinaci tlačítek:

| Úprava | Balík Yaesu | Výsledek | Postup nahrání |
|---|---|---|---|
| Displej | `FT-991A_TFW_V0200.zip` | `TFT_OK2HAM_1.34.bin` | [TFW](docs/displej.md#nahrání-do-rádia) |
| Potlačení šumu | `FT-991A DSP Firmware Version 01-12.zip` | `AH067_V112X.dat` | [FW-DSP](docs/dnr.md#nahrání-do-rádia) |
| Vysílač | `FT-991A_MAIN_V0207.zip` | `AH067_V0207.SFL` | [YFSW024](docs/vysilac.md#nahrání-do-rádia) |

Originální soubory si nech, budeš je potřebovat pro návrat.

## Víc informací

- **Uživatelská příručka k displeji 1.34 (PDF):** [česky](https://ok2ham.cz/FT-991A_OK2HAM_1.34_navod_cs.pdf), [anglicky](https://ok2ham.cz/FT-991A_OK2HAM_1.34_manual_en.pdf)
- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): přehled všech úprav na webu
- Články: [1. díl, vysílač](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [2. díl, potlačení šumu](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [3. díl, displej](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [4. díl, S-metr a dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv)
- [Historie verzí](CHANGELOG.md)

## Práva a upozornění

Projekt nijak nesouvisí se společností Yaesu. Yaesu, FT-991A a FTDX10 jsou označení jejich vlastníka. V repozitáři není originální ani upravený firmware Yaesu, originál si musí každý opatřit sám. Schéma je vlastní zjednodušené překreslení.

Texty, fotografie a obrázky v repozitáři patří OK2HAM, všechna práva vyhrazena.

**Design kočky v úvodní obrazovce je výslovně majetkem OK2HAM.** Je zakázáno ho jakkoli používat, upravovat a šířit mimo tento firmware.

Do vydání displeje 1.34 (25. 12. 2026) je za projektem asi 42 hodin práce.

73, OK2HAM
