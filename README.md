# OK2HAM FT-991A

*[English version](README.en.md)*

[![Video na YouTube: FT-991A s firmwarem OK2HAM](docs/obrazky/video_youtube.jpg)](https://youtu.be/oZaFq5l4S7A)

**▶ [Pusť si video na YouTube](https://youtu.be/oZaFq5l4S7A)**: prohlídka úprav i širokého SSB za 20 minut, anglicky s českými titulky. Natočené je ještě s předchozí sestavou, TFT displejem 1.36.

Neoficiální úpravy firmwaru transceiveru Yaesu **FT-991A**. Rádio má uvnitř tři firmwary a sestava **OK2HAM** upravuje všechny tři.

| Část | Co přinese | Základ Yaesu | Verze |
|---|---|---|---|
| **[TFT displej](docs/displej.md)** | Vodopád až 151 řádků, 64 barev, S-metr podle IARU, síla signálu v dBm, SWR a výkon číslem při vysílání, ve VFO i v pamětech, číslice v barvě podle tebe | TFT V02-00 | **OK2HAM 2.3** |
| **[Potlačení šumu a filtry (DSP)](docs/dnr.md)** | DNR podle FTDX10 s profily pro SSB a CW, filtry pro SSB do 4 kHz | DSP V01-12 | **OK2HAM 2.1** |
| **[Vysílač (MAIN)](docs/vysilac.md)** | Vysílání souvisle 1,8–56 MHz, 137–164 a 420–470 MHz, rozsahy spektra 5, 10 a 20 kHz, volby pro široké SSB | MAIN V02-07 | **OK2HAM 2.1** |

> [!IMPORTANT]
> **Nahrávají se všechny tři části.** Patří k sobě a jedna bez druhé neumí všechno, co je tu popsané. Jen když už máš v rádiu sestavu 2.1, stačí nahrát TFT displej 2.3, bez resetu, a paměti zůstanou. [Jak je získat a nahrát](docs/nahrani.md)

## Široké SSB do 4 kHz

Kdo chce, může vysílat SSB zhruba od 100 Hz do 4 kHz a přijímat s WIDTH až 4000 Hz. Na vysílači je změřená šířka asi 4,1 kHz místo 3,0 kHz, a to s volbou pro zvuk přes USB. Volba pro mikrofon je zatím jen spočítaná. Zapíná se v menu, po resetu má rádio běžnou šířku. [Víc o širokém SSB](docs/siroke_ssb.md)

![Změřené vysílání: volba 100-3000 a nová USB 4000](docs/obrazky/ssb_porovnani.png)

> [!WARNING]
> Úpravy jsou experimentální, nejsou od Yaesu a používáš je **na vlastní riziko**. Neoficiální firmware může rádio nenávratně poškodit a zaniká tím záruka. Jsou **jen pro FT-991A**, do FT-991 bez áčka nepatří.
>
> **Odemčený vysílač neznamená oprávnění vysílat.** Drž se podmínek své koncese.

![Největší vodopád na FT-991A](docs/obrazky/nejvetsi_vodopad.gif)

*Animace je ze simulátoru TFT displeje 1.36, signály jsou umělé.*

Ladění antény s TFT displejem OK2HAM (simulace):

![SWR při ladění klesá a barvy se mění z červené na zelenou](docs/obrazky/animace_ladeni_swr.gif)

## Jak úpravy získat

Hotový firmware tu není, protože obsahuje data Yaesu. Složí ti ho **[patcher na ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html)** z originálů:

![Patcher zvládne všechny tři firmwary](docs/obrazky/patcher.png)

1. Stáhni z yaesu.com všechny tři balíky. Odkazy jsou v patcheru.
2. Přetáhni je do [patcheru](https://ok2ham.cz/ft991a_patcher.html), rozbalovat je nemusíš. Vše běží v prohlížeči, soubory nikam neodcházejí.
3. Vyber [profil DNR](docs/dnr.md#profily) a [barvu číslic](docs/displej.md#barva-číslic).
4. Stáhni jeden ZIP se všemi soubory, programy a návodem.
5. Nahraj do rádia DSP, TFT displej a MAIN, v tomhle pořadí, a nakonec udělej reset. [Celý postup krok za krokem](docs/nahrani.md#nahrání-do-rádia)

| Co | Drž | A k tomu |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | zapni `[POWER]` |
| 2. TFT displej | `F(M-LIST)` + `BAND` + `MODE` | podrž `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | zapni napájecí zdroj, ne `[POWER]` |
| Reset, vždycky po MAINu | `F(M-LIST)` | podrž `[POWER]` |
| Kontrola verzí | `A=B` + `A/B` | podrž `[POWER]` |

Reset smaže paměti i nastavení, předem si je opiš. Originální soubory si nech, budeš je potřebovat pro návrat.

## Víc informací

- **Uživatelská příručka (PDF):** [česky](https://ok2ham.cz/FT-991A_OK2HAM_siroke_SSB_navod_cs.pdf), [anglicky](https://ok2ham.cz/FT-991A_OK2HAM_wide_SSB_manual_en.pdf)
- [ok2ham.cz/ft991a](https://ok2ham.cz/ft991a): přehled všech úprav na webu
- Články: [1. díl, vysílač](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a), [2. díl, potlačení šumu](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii), [3. díl, displej](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii), [4. díl, S-metr a dBm](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv), [5. díl, široké SSB](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v)
- [Historie verzí](CHANGELOG.md)

## Práva a upozornění

Projekt nijak nesouvisí se společností Yaesu. Yaesu, FT-991A a FTDX10 jsou označení jejich vlastníka. V repozitáři není originální ani upravený firmware Yaesu, originál si musí každý opatřit sám. Schéma je vlastní zjednodušené překreslení.

Texty a obrázky v repozitáři patří OK2HAM, všechna práva vyhrazena.

**Design kočky v úvodní obrazovce je výslovně majetkem OK2HAM.** Je zakázáno ho jakkoli používat, upravovat a šířit mimo tento firmware.

K 27. 12. 2026 je za projektem asi 68 hodin práce.

73, OK2HAM
