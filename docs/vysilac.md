# Vysílač (MAIN), širší rozsahy

*[English version](vysilac.en.md) · [Zpět na přehled](../README.md)*

Úprava hlavního firmwaru MAIN V02-07 odemkne vysílání mimo rozsahy dané regionem a na displeji změní verzi z `V02-07` na `OK2HAM`.

> [!CAUTION]
> **Odemčený vysílač neznamená oprávnění vysílat.** Vysílání mimo pásma a podmínky tvého oprávnění je v ČR protiprávní, jinde platí místní předpisy. Rozšířené rozsahy používej jen tam, kde k tomu máš oprávnění. Experimenty dělej do umělé zátěže a s nízkým výkonem.

## Co se změní

| Pásmo | Originál (EU) | Po úpravě |
|---|---|---|
| KV a 6 m | amatérská pásma v rozsahu 1,8–54 MHz | souvisle 1,8–56 MHz |
| 30–50 MHz | nelze | odemčeno |
| VHF (2 m) | 144–146 MHz | 137–164 MHz |
| UHF (70 cm) | 430–440 MHz | 420–470 MHz |

Rozsahy příjmu ani kalibrace rádia se nemění. Vysílání odemyká 10 bajtů: dva přepsané skoky vyřadí kontrolu regionu a zbytek upraví hranice pásem. Dalších 8 bajtů je zobrazená verze.

## Pozor na 30–50 MHz

Rádio tu používá výstupní filtr pro 6 m. Ten druhou harmonickou u 30 MHz skoro nepotlačí, dobré je to až zhruba od 42 MHz.

![Propustnost výstupního filtru pro 30–60 MHz](obrazky/filtr_30_60.png)

- **30–42 MHz:** bez externího filtru hrozí překročení limitů nežádoucího vyzařování.
- **Výkon a ochrana:** mimo amatérská pásma nejsou kalibrační body, takže výkon nemusí odpovídat nastavení. Měření odraženého výkonu může být nepřesné a ochrana nemusí zareagovat včas.
- **Vestavěný tuner** tu spolehlivě nenaladí.

*Křivka je vypočtená z hodnot součástek filtru, není změřená.*

## Jak ji získat

Soubor `AH067_V0207.SFL` ti z balíku `FT-991A_MAIN_V0207.zip` složí [web patcher](https://ok2ham.cz/ft991a_patcher.html), postup je v [přehledu](../README.md#jak-úpravy-získat).

| Soubor | [FIRM Version] | [CHECK SUM] |
|---|---|---|
| Originál | `V0207` | `036D3CAE` |
| Upravený | `OK2HAM` | `036D3CC1` |

SHA-256 upraveného souboru se neuvádí, protože patcher do hlavičky zapisuje dnešní datum. Program YFSW024 dole ukazuje ještě součet přes celou paměť, u upraveného je to `056B3CC1`.

### Nahrání do rádia

Nejdřív si zálohuj nebo opiš paměti i nastavení rádia, reset na konci je smaže.

1. Upravený soubor musí mít přesný název `AH067_V0207.SFL`, jiný program odmítne. Originál se jmenuje stejně, tak si ho ulož do jiné složky.
2. Vypni rádio i napájecí zdroj a připoj USB.
3. Drž `TXW` + `SPLIT` pod VFO a zapni napájecí zdroj. Na `[POWER]` nesahej. Rádio zůstane zhasnuté, to je správně.
4. V programu `YFSW024.exe` z balíku Yaesu vyber přes Configure COM port a přes Browse soubor `AH067_V0207.SFL`.
5. Zkontroluj PRODUCT NAME `FT-991A` a [CHECK SUM] `036D3CC1`, stiskni WRITE a počkej na dokončení. Zápis nepřerušuj.
6. Vypni rádio a zapni ho podržením `[POWER]` + `F(M-LIST)`. Tím se resetuje.
7. Verzi zkontroluješ tak, že rádio vypneš a zapneš ho s podrženými `A=B` + `A/B`. U MAIN má být `OK2HAM`.

Zpátky se vrátíš stejně, jen nahraješ originální `AH067_V0207.SFL`.

Podrobný popis včetně propojek, filtrů a kalibrace výkonu je v článku [Experimentální FW pro FT991A](https://ok2ham.cz/novinky/73-experimentalni-fw-pro-ft991a).
