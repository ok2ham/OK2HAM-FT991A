# OK2HAM FT-991A TFT

*[English version](README.en.md)*

Neoficiální úprava firmwaru **displeje** transceiveru Yaesu **FT-991A**: vodopád vysoký až 151 řádků, 64 barev a nastavení, které přežije vypnutí. Aktuální verze je **v16**. Vychází z originálu TFT V02-00, firmwary MAIN a DSP zůstávají beze změny.

> [!WARNING]
> Úprava je experimentální, není od Yaesu a používáš ji **na vlastní riziko**. Špatně nahraný firmware může rádio vyřadit z provozu. Je **jen pro FT-991A**, do FT-991 bez áčka nepatří.

![Největší vodopád na FT-991A](docs/obrazky/nejvetsi_vodopad.jpg)

## Kompletní přehled úprav FT-991A

Tenhle repozitář je jen o displeji. Všechny úpravy firmwaru OK2HAM pohromadě, tedy vysílač (MAIN), potlačení šumu (DSP) a displej (TFT), najdeš na stránce **[ok2ham.cz/ft991a](https://ok2ham.cz/ft991a)**.

Je tam i [univerzální patcher](https://ok2ham.cz/ft991a_patcher.html), který zvládne všechny tři firmwary. Podle vloženého balíku od Yaesu sám pozná, kterou úpravu má udělat. Úpravy na sobě nezávisí.

## Jak ji získat

Hotový firmware tu není, protože obsahuje data Yaesu. Složí ti ho **[web patcher na ok2ham.cz](https://ok2ham.cz/tft_patcher_v16.html)** z originálu:

1. Stáhni z yaesu.com balík `FT-991A_TFW_V0200.zip`. Odkaz je i v patcheru.
2. Otevři [patcher](https://ok2ham.cz/tft_patcher_v16.html) a balík do něj přetáhni, rozbalovat ho nemusíš. Vše běží v prohlížeči, soubor nikam neodchází.
3. Když se objeví zelené **Hotovo**, výsledek sedí s vydanou verzí bajt po bajtu. Klikni na **⬇ Stáhnout TFT_OK2HAM_v16.bin**. Jiný soubor než čistý originál patcher odmítne.

### Nahrání do rádia

1. Vypni rádio, odpoj anténu i ostatní kabely, připoj USB a zapni externí zdroj.
2. Drž `F(M-LIST)` + `BAND` + `MODE` a k tomu stiskni a podrž `[POWER]`. Displej zůstane prázdný a pruh vpravo u VFO-A svítí **červeně**. Když svítí zeleně nebo naběhne normální obrazovka, nepokračuj.
3. V programu `TFW.exe` z balíku Yaesu vyber Enhanced COM port, přes FileSelect soubor `TFT_OK2HAM_v16.bin` a jednou stiskni Update.
4. Počkej na hlášku **TFT firmware update complete.** Do té doby nic nevypínej ani neodpojuj.
5. Dej OK, vypni rádio podržením `[POWER]`, v TFW dej End, odpoj USB a zapni rádio normálně.

Zpátky se vrátíš stejně, jen nahraješ originální `TFT_AH067M_V02-00.bin`. Obnovu displeje po přerušeném zápisu nikdo neověřil a oprava může znamenat otevřít rádio.

### Kontrolní součty

| Soubor | SHA-256 |
|---|---|
| Originál `TFT_AH067M_V02-00.bin` | `7df2119ce0d9b9074b1a0720bc20bf6f0189696884b2a8cc069fdf5104582fd4` |
| `TFT_OK2HAM_v16.bin` | `8869d8ff043a32f9bc80618d3eb5a681e4832848dbc921f4104379c8661eb9b8` |

Podrobný popis s pozadím celé úpravy je v článku [Experimentální FW pro FT991A III](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii).

## Co umí

- Čtyři výšky vodopádu, přepínají se klepnutím.
- 64 barev místo 29, počet jde snížit na 32, 16, 8 nebo 4.
- WF REF a WF GAIN přímo na displeji. Změna přebarví hned celý vodopád, nejen nové řádky.
- REF, GAIN, počet barev a zobrazení spektra se pamatují i po vypnutí.
- Frekvence v jantarových sedmisegmentových číslicích na černém pozadí a kočka na úvodní obrazovce.

![Čtyři výšky vodopádu](docs/obrazky/vysky.jpg)

| Zobrazení | Vodopád se spektrem | Jen vodopád |
|---|---|---|
| Originál | 29 řádků | |
| 1. S-metr i tlačítka | 39 | 68 |
| 2. Bez S-metru, s tlačítky | 87 | 116 |
| 3. S S-metrem, bez tlačítek | 74 | 103 |
| 4. Bez obojího | 122 | 151 |

Když je S-metr schovaný, nevidíš při vysílání výkon ani SWR.

## Ovládání

| Co uděláš | Co se stane |
|---|---|
| Klepneš na vodopád nebo spektrum | Další výška |
| Podržíš vodopád 0,6 s | Otevře nebo zavře se žlutý panel |
| Klepneš na vodopád při otevřeném panelu | Panel se zavře a vodopád se zvětší |
| WF REF a − / + | Posune barvy vodopádu i spektrum, −20 až +20 po 0,5 |
| Klepneš na vybraný WF REF | Vrátí REF na 0 |
| WF GAIN a − / + | Zesílení barev, 0.1 až 2.0 po 0,1 |
| Podržíš − nebo + | Hodnota běží sama |
| Podržíš WF GAIN | Počet barev 64, 32, 16, 8, 4 a zase 64 |
| Menu 115, klepnutí na hodnotu | WATER FALL (se spektrem) nebo F.WATERFALL (bez něj) |

![Žlutý panel WF REF a WF GAIN](docs/obrazky/zluty_panel.jpg)

Pod 64 barev jsou kroky hrubší, GAIN od 0.4 po 0,2 a REF po 4, jinak by se nastavení nevešlo do paměti. Výška vodopádu se neukládá, po zapnutí jsou vždy vidět S-metr i tlačítka.

### Co dělá REF a co GAIN

REF barevnou škálu posouvá, GAIN ji stlačuje nebo roztahuje. Pod 1.0 není číslo přesný násobek: stupně 0.1 až 0.9 odpovídají zesílení 0,50 až 0,94.

![REF a GAIN na škále barev](docs/obrazky/ref_gain_skala.png)
![REF a GAIN na displeji](docs/obrazky/ref_gain_displej.png)
![GAIN 0.1, 0.5, 1.0 a 2.0](docs/obrazky/gain.png)

*Poslední dva obrázky vykreslil kód firmwaru v simulátoru, signály jsou umělé.*

## Co je vyzkoušené

Na rádiu funguje vodopád, WF REF a WF GAIN, uložení nastavení po vypnutí a zapnutí rádia, vysílání s otevřeným panelem i hodiny.

**Zatím nevyzkoušeno na rádiu:**

- jestli nastavení přežije celou noc s vypnutým zdrojem 13,8 V,
- režim SPECTRUM (v simulátoru je při REF 0 stejný jako originál).

## Jak to funguje

Displej má vlastní procesor SH-2A. Sám měří úroveň signálu, kterou mu při rozmítání posílá zbytek rádia, a ukládá ji do historie v plných 10 bitech. Barva se přiřadí až při kreslení.

![Cesta signálu displejem](docs/obrazky/cesta_signalu.png)

Nastavení se ukládá do 12 volných bitů hodinového obvodu S-35190A na desce displeje. Bez zdroje je drží stejný záložní článek jako hodiny.

![Hodinový obvod a jeho napájení](docs/obrazky/schema_rtc.png)

Historie verzí je v [CHANGELOG.md](CHANGELOG.md).

## Práva a upozornění

Projekt nijak nesouvisí se společností Yaesu. Yaesu a FT-991A jsou označení jejich vlastníka. V repozitáři není originální ani upravený firmware Yaesu, originál si musí každý opatřit sám. Schéma je vlastní zjednodušené překreslení.

Texty, fotografie a obrázky v repozitáři patří OK2HAM, všechna práva vyhrazena.

**Design kočky v úvodní obrazovce je výslovně majetkem OK2HAM.** Je zakázáno ho jakkoli používat, upravovat a šířit mimo tento firmware.

73, OK2HAM
