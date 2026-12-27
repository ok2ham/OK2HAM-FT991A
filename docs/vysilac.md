# Vysílač (MAIN), OK2HAM 2.1

*[English version](vysilac.en.md) · [Zpět na přehled](../README.md)*

Úprava hlavního firmwaru MAIN V02-07 odemkne vysílání mimo rozsahy dané regionem, přidá rozsahy spektra 5, 10 a 20 kHz a volby pro SSB do 4 kHz a po resetu zapne vodopád se spektrem. Na obrazovce verzí je místo `V02-07` nápis `OK2HAM 2.1`.

> [!CAUTION]
> **Odemčený vysílač neznamená oprávnění vysílat.** Vysílání mimo pásma a podmínky tvého oprávnění je v ČR protiprávní, jinde platí místní předpisy. Rozšířené rozsahy používej jen tam, kde k tomu máš oprávnění. Experimenty dělej do umělé zátěže a s nízkým výkonem.

## Co se změní

| Pásmo | Originál (EU) | Po úpravě |
|---|---|---|
| KV a 6 m | amatérská pásma v rozsahu 1,8–54 MHz | souvisle 1,8–56 MHz |
| 30–50 MHz | nelze | odemčeno |
| VHF (2 m) | 144–146 MHz | 137–164 MHz |
| UHF (70 cm) | 430–440 MHz | 420–470 MHz |

Rozsahy příjmu ani kalibrace rádia se nemění. Vysílání odemyká 10 bajtů: dva přepsané skoky vyřadí kontrolu regionu a zbytek upraví hranice pásem.

Další změny:

- **Menu 116 (SCP SPAN FREQ):** rozsahy spektra 5, 10 a 20 kHz. Popisky k nim kreslí [TFT displej](displej.md#rozsahy-spektra-5-10-a-20-khz).
- **Menu 115 (SCP DISPLAY MODE):** výchozí je WATER FALL místo SPECTRUM, takže po resetu naskočí vodopád se spektrem.
- **Menu 110 (SSB TX BPF) a WIDTH:** volby `MIC 4000` a `USB 4000` a příjem do 4000 Hz, víc na stránce [Široké SSB](siroke_ssb.md).

MAIN 2.1 je stejný jako předchozí OK2HAM 1.3, změnilo se jen číslo verze.

## Pozor na 30–50 MHz

Rádio tu používá výstupní filtr pro 6 m. Ten druhou harmonickou u 30 MHz skoro nepotlačí, dobré je to až zhruba od 42 MHz.

![Propustnost výstupního filtru pro 30–60 MHz](obrazky/filtr_30_60.png)

- **30–42 MHz:** bez externího filtru hrozí překročení limitů nežádoucího vyzařování.
- **Výkon a ochrana:** mimo amatérská pásma nejsou kalibrační body, takže výkon nemusí odpovídat nastavení. Měření odraženého výkonu může být nepřesné a ochrana nemusí zareagovat včas.
- **Vestavěný tuner** tu spolehlivě nenaladí.

*Křivka je vypočtená z hodnot součástek filtru, není změřená.*

## Jak ji získat

Soubor `AH067_V0207.SFL` dostaneš z [patcheru](https://ok2ham.cz/ft991a_patcher.html) v ZIPu s celou sestavou. Tlačítka, postup a reset jsou na stránce [Jak sestavu získat a nahrát](nahrani.md#3-main-a-reset). **Reset po MAINu je nutný a smaže paměti i nastavení,** předem si je opiš.

Před zápisem zkontroluj v YFSW024 [CHECK SUM]:

| Soubor | [FIRM Version] | [CHECK SUM] |
|---|---|---|
| Originál | `V0207` | `036D3CAE` |
| **OK2HAM 2.1** | `OK2HAM` | `036D2F3C` |
| OK2HAM 1.3 | `OK2HAM` | `036D2F3D` |
| OK2HAM 1.2 | `OK2HAM` | `036D3CC5` |
| OK2HAM 1.1 | `OK2HAM` | `036D3CC1` |

V hlavičce souboru je u všech úprav jen `OK2HAM`, číslo ukáže až rádio. Součty se podobají: 2.1 končí na `F3C`, 1.3 na `F3D`.

Podrobný popis včetně propojek, filtrů a kalibrace výkonu je v článku [Experimentální FW pro FT991A](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a).
