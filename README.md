# OK2HAM FT-991A

*[English version](README.en.md)*

[![Video na YouTube: FT-991A s firmwarem OK2HAM](docs/obrazky/video_youtube.jpg)](https://youtu.be/oZaFq5l4S7A)

**▶ [Pusť si video na YouTube](https://youtu.be/oZaFq5l4S7A)**: všechny tři úpravy i Široké SSB za 20 minut, anglicky s českými titulky.

Neoficiální úpravy firmwaru transceiveru Yaesu **FT-991A**. Rádio má uvnitř tři nezávislé firmwary a každý má svou úpravu.

| Úprava | Co přinese | Základ Yaesu | Verze OK2HAM |
|---|---|---|---|
| **[Displej](docs/displej.md)** | Vodopád až 151 řádků, 64 barev, S-metr podle IARU, síla signálu v dBm, SWR a výkon číslem při vysílání | TFT V02-00 | **displej (TFT) 1.34** |
| **[Potlačení šumu](docs/dnr.md)** | DNR podle FTDX10, profily pro SSB a CW | DSP V01-12 | bez čísla |
| **[Vysílač](docs/vysilac.md)** | Vysílání souvisle 1,8–56 MHz, 137–164 a 420–470 MHz, rozsahy spektra 5, 10 a 20 kHz | MAIN V02-07 | **MAIN OK2HAM 1.2** |

**Rozsahy spektra 5, 10 a 20 kHz potřebují dvě úpravy najednou:** MAIN `OK2HAM 1.2` je zapne a displej od verze `1.30` k nim doplní popisky. [Víc o rozsazích](docs/displej.md#rozsahy-spektra-5-10-a-20-khz)

## Dvě sestavy

| Sestava | Displej (TFT) | Vysílač (MAIN) | DSP | Co nahrát |
|---|---|---|---|---|
| **Standard** | 1.34 | OK2HAM 1.2 | profil DNR, bez čísla | jednu, dvě nebo všechny tři úpravy z tabulky výš |
| **[Široké SSB 4 kHz](docs/siroke_ssb.md)** | 1.36 | OK2HAM 1.3 | OK2HAM 1.3 | **vždycky všechny tři** |

**Široké SSB** umí všechno co Standard a navíc vysílá SSB zhruba od 100 Hz do 4 kHz a přijímá s WIDTH až 4000 Hz. Na vysílači je změřená šířka asi 4,1 kHz místo 2,8 kHz, a to s volbou pro zvuk přes USB. Volba pro mikrofon je zatím jen spočítaná.

![Změřené vysílání: volba 100-3000 a nová USB 4000](docs/obrazky/ssb_porovnani.png)

> [!WARNING]
> Úpravy jsou experimentální, nejsou od Yaesu a používáš je **na vlastní riziko**. Neoficiální firmware může rádio nenávratně poškodit a zaniká tím záruka. Jsou **jen pro FT-991A**, do FT-991 bez áčka nepatří.
>
> **Odemčený vysílač neznamená oprávnění vysílat.** Drž se podmínek své koncese.

![Největší vodopád na FT-991A](docs/obrazky/nejvetsi_vodopad.gif)

*Animace je ze simulátoru displeje 1.36, signály jsou umělé.*

Ladění antény s displejem OK2HAM (simulace):

![SWR při ladění klesá a barvy se mění z červené na zelenou](docs/obrazky/animace_ladeni_swr.gif)

## Jak úpravy získat

Hotový firmware tu není, protože obsahuje data Yaesu. Složí ti ho **[univerzální patcher na ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html)** z originálu:

![Patcher zvládne všechny tři firmwary](docs/obrazky/patcher.png)

1. Otevři [patcher](https://ok2ham.cz/ft991a_patcher.html) a nahoře vyber **Standard**, nebo **Široké SSB 4 kHz**.
2. Stáhni z yaesu.com balík k úpravě, kterou chceš, pro Široké SSB všechny tři. Odkazy jsou v patcheru. Balíky do něj přetáhni, rozbalovat je nemusíš. Patcher sám pozná, co to je. Vše běží v prohlížeči, soubor nikam neodchází.
3. U potlačení šumu vyber [profil DNR](docs/dnr.md#profily). U Širokého SSB je výchozí SSB optimized a změnit ho můžeš taky, i ručně.
4. Když se objeví zelené **Hotovo**, klikni na **⬇ Stáhnout**. Široké SSB dostaneš jako jeden ZIP se všemi soubory, programy a návodem.
5. Nahraj soubor do rádia programem z balíku Yaesu. Každý firmware má jiný program i jinou kombinaci tlačítek. Soubory v tabulce jsou pro Standard:

| Úprava | Balík Yaesu | Výsledek | Postup nahrání |
|---|---|---|---|
| Displej | `FT-991A_TFW_V0200.zip` | `TFT_OK2HAM_1.34.bin` | [TFW](docs/displej.md#nahrání-do-rádia) |
| Potlačení šumu | `FT-991A DSP Firmware Version 01-12.zip` | `AH067_V112X.dat` | [FW-DSP](docs/dnr.md#nahrání-do-rádia) |
| Vysílač | `FT-991A_MAIN_V0207.zip` | `AH067_V0207.SFL` | [YFSW024](docs/vysilac.md#nahrání-do-rádia) |

Tlačítka pro nahrávání jsou u obou sestav stejná:

| Co | Drž | A k tomu |
|---|---|---|
| DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | zapni `[POWER]` |
| Displej | `F(M-LIST)` + `BAND` + `MODE` | podrž `[POWER]` |
| MAIN | `TXW` + `SPLIT` | zapni napájecí zdroj, ne `[POWER]` |
| Reset, vždycky po MAINu | `F(M-LIST)` | podrž `[POWER]` |

Reset smaže paměti i nastavení, předem si je opiš. Celý postup pro všechny tři části najednou je u [Širokého SSB](docs/siroke_ssb.md#nahrání-do-rádia).

Originální soubory si nech, budeš je potřebovat pro návrat.

## Víc informací

- **Uživatelská příručka k displeji 1.34 (PDF):** [česky](https://ok2ham.cz/FT-991A_OK2HAM_1.34_navod_cs.pdf), [anglicky](https://ok2ham.cz/FT-991A_OK2HAM_1.34_manual_en.pdf)
- **Příručka k Širokému SSB (PDF):** [česky](https://ok2ham.cz/FT-991A_OK2HAM_siroke_SSB_navod_cs.pdf), [anglicky](https://ok2ham.cz/FT-991A_OK2HAM_wide_SSB_manual_en.pdf)
- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): přehled všech úprav na webu
- Články: [1. díl, vysílač](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [2. díl, potlačení šumu](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [3. díl, displej](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [4. díl, S-metr a dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv), [5. díl, široké SSB](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v)
- [Historie verzí](CHANGELOG.md)

## Práva a upozornění

Projekt nijak nesouvisí se společností Yaesu. Yaesu, FT-991A a FTDX10 jsou označení jejich vlastníka. V repozitáři není originální ani upravený firmware Yaesu, originál si musí každý opatřit sám. Schéma je vlastní zjednodušené překreslení.

Texty, obrázky a video v repozitáři patří OK2HAM, všechna práva vyhrazena.

**Design kočky v úvodní obrazovce je výslovně majetkem OK2HAM.** Je zakázáno ho jakkoli používat, upravovat a šířit mimo tento firmware.

Do vydání Širokého SSB (27. 12. 2026) je za projektem asi 49 hodin práce.

73, OK2HAM
