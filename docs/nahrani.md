# Jak sestavu získat a nahrát

*[English version](nahrani.en.md) · [Zpět na přehled](../README.md)*

Sestava OK2HAM 2.1 má tři části, které k sobě patří: DSP, TFT displej a MAIN. **Nahraj vždycky všechny tři z jednoho ZIPu.** Se smíchanými verzemi nemusí fungovat všechno, co je tu popsané.

## Co stáhnout

1. Stáhni z yaesu.com všechny tři balíky, odkazy jsou v patcheru: `FT-991A DSP Firmware Version 01-12.zip`, `FT-991A_TFW_V0200.zip` a `FT-991A_MAIN_V0207.zip`.
2. Otevři [patcher na ok2ham.cz](https://ok2ham.cz/ft991a_patcher.html) a balíky do něj přetáhni. Rozbalovat je nemusíš a vše běží v prohlížeči, soubory nikam neodcházejí.
3. Vyber [profil DNR](dnr.md#profily). Když nevíš, nech SSB optimized.
4. Vyber [barvu číslic frekvence](displej.md#barva-číslic): jantarovou, zelenou nebo vlastní.
5. Stáhni ZIP a celý ho rozbal do složky na disku. Soubory nepřejmenovávej a programy nespouštěj přímo ze ZIPu.

| Složka v ZIPu | Soubor do rádia | Program |
|---|---|---|
| `1_DSP` | `AH067_V112X.dat` | `FW-DSP.exe` |
| `2_DISPLEJ` | `TFT_OK2HAM_2.1.bin` | `TFW.exe` |
| `3_MAIN` | `AH067_V0207.SFL` | `YFSW024.exe` |
| `NAVRAT_NA_ORIGINAL` | tvoje původní soubory | stejné programy |

Některé upravené a původní soubory se jmenují stejně. Rozlišuj je podle složky.

Potřebuješ počítač s Windows, kabel USB a ovladač virtuálního COM portu pro FT-991A od Yaesu. Ovladač nainstaluj dřív, než rádio připojíš.

## Tlačítka

Po MAINu se vždycky dělá reset, žádá ho Yaesu. Smaže paměti i nastavení menu, **předem si je zálohuj nebo opiš**. Maže je reset, ne samotné nahrání MAINu. Zůstane volací značka, poloha, datum a čas a texty CW. Nahrávej v tomhle pořadí, reset pak stačí jednou.

| Krok | Drž | A k tomu |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | zapni `[POWER]` |
| 2. TFT displej | `F(M-LIST)` + `BAND` + `MODE` | podrž `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | zapni napájecí zdroj, ne `[POWER]` |
| Reset po MAINu | `F(M-LIST)` | podrž `[POWER]` |
| Kontrola verzí | `A=B` + `A/B` | podrž `[POWER]` |

## Nahrání do rádia

### 1. DSP

1. Vypni rádio, odpoj anténu i všechny ostatní kabely kromě napájení. Připoj USB, zdroj nech zapnutý.
2. Drž `F(M-LIST)` + `MENU(SETUP)` + `BAND` a zapni rádio tlačítkem `[POWER]`.
3. V `FW-DSP.exe` vyber přes Configure Enhanced COM port, přes Browse soubor `AH067_V112X.dat` a stiskni WRITE. Zápis nepřerušuj.
4. Po OK vypni rádio podržením `[POWER]` a program zavři. Reset tu potřeba není.

### 2. TFT displej

1. Drž `F(M-LIST)` + `BAND` + `MODE` a k tomu podrž `[POWER]`. Displej zůstane prázdný a pruh vpravo u VFO-A svítí **červeně**. Když svítí zeleně nebo naběhne normální obrazovka, nepokračuj.
2. V `TFW.exe` vyber Enhanced COM port, přes FileSelect soubor `TFT_OK2HAM_2.1.bin` a jednou stiskni Update.
3. Počkej na hlášku **TFT firmware update complete.** Do té doby nic nevypínej ani neodpojuj. Obnovu TFT displeje po přerušeném zápisu nikdo neověřil a oprava může znamenat otevřít rádio.
4. Dej OK, vypni rádio podržením `[POWER]` a v TFW dej End.

### 3. MAIN a reset

1. Vypni rádio i napájecí zdroj a odpoj napájecí kabel. Připoj USB a při vypnutém zdroji zapoj napájecí kabel zpátky.
2. Drž `TXW` + `SPLIT` pod VFO a zapni napájecí zdroj. Na `[POWER]` nesahej. Rádio zůstane zhasnuté, to je správně.
3. V `YFSW024.exe` vyber přes Configure Enhanced COM port a přes Browse soubor `AH067_V0207.SFL`. Zkontroluj PRODUCT NAME `FT-991A` a [CHECK SUM] `036D2F3C`.
4. Stiskni WRITE a počkej na hlášku **OK?** Zápis nepřerušuj.
5. Dej OK, vypni napájecí zdroj, odpoj USB a zdroj zase zapni.
6. **Reset:** rádio musí být vypnuté a zdroj zapnutý. Stiskni a drž `F(M-LIST)`, k tomu podrž `[POWER]`, dokud se rádio nezapne, a teprve pak obě tlačítka pusť.
7. **Kontrola resetu:** v menu 110 musí být `300-2700` a z pamětí smí zbýt jen kanál 01. Když tam tvoje paměti nebo nastavení pořád jsou, reset neproběhl. Rádio vypni a zopakuj ho.

## Kontrola verzí

Vypni rádio, drž `A=B` + `A/B` a podržením `[POWER]` ho zapni. U všech tří částí má být **OK2HAM 2.1**:

![Obrazovka verzí: Main, DSP i TFT ukazují OK2HAM 2.1](obrazky/verze.png)

| Řádek | Ukazuje | Co s tím |
|---|---|---|
| Main | `V02-07` nebo nižší číslo OK2HAM | v rádiu je jiný MAIN, nahraj ho a udělej reset |
| DSP | `V01-12` | původní nebo starší DSP, nahraj ho |
| DSP | `V01-15` | DSP je správné, ale TFT displej je starý, nahraj TFT displej |
| DSP | `V00-00` | DSP se neozvalo, nahraj ho znovu; když to nepomůže, nahraj originál |
| TFT | `V02-00` nebo nižší číslo OK2HAM | nahraj TFT displej |

Upravené DSP samo hlásí `V01-15`, název `OK2HAM 2.1` k němu dopíše TFT displej. Na řádku C4FM nezáleží, to úprava nemění.

## Přechod ze starší verze

- **Ze Standardu** (TFT displej 1.34, MAIN OK2HAM 1.2) nebo ze starší verze nahraj všechny tři části.
- **Ze Širokého SSB** (TFT displej 1.36, MAIN a DSP OK2HAM 1.3) taky. Soubor DSP je stejný jako dřív, takže ho můžeš vynechat, pokud nechceš jiný profil DNR.
- Reset udělej po každém nahrání MAINu, i při přechodu ze starší verze OK2HAM. Smaže paměti i nastavení menu, takže si je opiš předem.

Samostatná sestava Standard už se nevydává. Kdo širší pásmo nechce, nemusí nic nastavovat: podle kódu má rádio po resetu běžnou šířku SSB a široké volby se zapnou, až když si je vybereš v menu.

## Kontrolní součty

| Soubor | Součet |
|---|---|
| `TFT_OK2HAM_2.1.bin`, jantarové číslice | SHA-256 `78637cab61abb40fec904a9ac3c6b33a95de026f860a67b8dc58cb05cac58990` |
| `AH067_V0207.SFL`, MAIN OK2HAM 2.1 | [CHECK SUM] `036D2F3C`, přes celou paměť `056B2F3C` |
| `AH067_V112X.dat`, profil SSB optimized | `0x00A62F4A` |
| `AH067_V112X.dat`, profil CW friendly | `0x00A62EC2` |
| `AH067_V112X.dat`, profil CW optimized | `0x00A62C52` |
| `AH067_V112X.dat`, profil Stock | `0x00A62D16` |

S jinou barvou číslic má TFT displej jiný součet, liší se dvěma bajty. Patcher nejdřív ověří soubor s jantarovou a teprve pak barvu přepíše. U MAINu se SHA-256 neuvádí, protože patcher do hlavičky zapisuje dnešní datum. Stock znamená původní hodnoty DNR od Yaesu, filtry pro široké SSB v DSP zůstávají.

| Originál Yaesu | Součet |
|---|---|
| `TFT_AH067M_V02-00.bin` | SHA-256 `7df2119ce0d9b9074b1a0720bc20bf6f0189696884b2a8cc069fdf5104582fd4` |
| `AH067_V0207.SFL` | [CHECK SUM] `036D3CAE` |

## Zpátky na originál

Nahraj všechny tři soubory ze složky `NAVRAT_NA_ORIGINAL`, se stejnými tlačítky a stejným postupem. Reset po MAINu nevynechej ani tehdy, původní MAIN některá uložená nastavení nezná.
