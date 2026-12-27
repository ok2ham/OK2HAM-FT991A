# Široké SSB do 4 kHz

*[English version](siroke_ssb.en.md) · [Zpět na přehled](../README.md)*

Sestava tří firmwarů, se kterou FT-991A vysílá SSB zhruba od 100 Hz do 4 kHz a přijímá s WIDTH až 4000 Hz. Původní nejširší volba `100-3000` má změřenou šířku asi 3,0 kHz.

| Firmware | Verze | Co v sestavě dělá |
|---|---|---|
| Potlačení šumu a filtry (DSP) | **DSP OK2HAM 1.3** | širší filtry pro vysílání a příjem, DNR až do 4 kHz |
| Displej (TFT) | **displej 1.36** | jako displej 1.34 a navíc názvy OK2HAM na obrazovce verzí |
| Vysílač (MAIN) | **MAIN OK2HAM 1.3** | volby `MIC 4000` a `USB 4000` v menu 110, WIDTH do 4000 Hz, jinak jako MAIN 1.2 |

> [!IMPORTANT]
> **Nahraj všechny tři části.** Široké SSB funguje správně, jen když je v rádiu DSP, displej i MAIN ze stejné sestavy. Kdo širší pásmo nechce, zůstane u [Standardu](../README.md#dvě-sestavy) a nahraje si jen to, co potřebuje.

![Změřené vysílání: volba 100-3000 a nová USB 4000](obrazky/ssb_porovnani.png)

## Vysílání

Šířku určuje menu **110 SSB TX BPF**. Pět původních voleb zůstává a za nimi jsou dvě nové:

![Volby MIC 4000 a USB 4000 v menu 110](obrazky/ssb_menu.png)

- **`USB 4000`** je pro zvuk z počítače přes kabel USB. **Na rádiu změřená**, šířka vychází asi 4,1 kHz.
- **`MIC 4000`** je pro mikrofon. **Je jen spočítaná** podle schématu a charakteristik součástek, na rádiu změřená není.

**Volby nepřepínají vstup.** Určují jen šířku a to, o kolik se zvednou výšky: na 4 kHz o 14 dB pro USB a o 6,5 dB pro mikrofon. Odkud jde zvuk, nastavuje dál menu 106 a 109. „USB“ tu znamená kabel, ne postranní pásmo, obě volby fungují v LSB i USB.

| Menu | Mikrofon | Zvuk z počítače přes USB |
|---|---|---|
| 110 SSB TX BPF | `MIC 4000` | `USB 4000` |
| 106 SSB MIC SELECT | `MIC` | `REAR` |
| 109 SSB PORT SELECT | nerozhoduje | `USB` |
| 108 SSB PTT SELECT | `DAKY` | `RTS` nebo `DTR`, podle programu |
| Přepínač TONE na mikrofonu MH-31 | 1 | nerozhoduje |

- Když klíčuješ tlačítkem PTT na mikrofonu, bere rádio zvuk vždycky z mikrofonu.
- S `USB 4000` nemluv do mikrofonu, zvuk by byl nepříjemně ostrý. Naopak zvuku z počítače by s `MIC 4000` výšky chyběly.
- Kompresor (PROC) vypni, s parametrickým ekvalizérem začni na OFF a ALC ať se sotva hýbe.
- S menu 108 na `RTS` nebo `DTR` může rádio krátce zaklíčovat, když program v počítači otevře port.
- Menu 110 rychle otevřeš tlačítkem `C.S`: v MENU najeď na 110 a stiskni `C.S` a `MENU`.
- První zkoušku udělej do umělé zátěže a s malým výkonem.

Provozu DATA, třeba FT8, ani AM se menu 110 netýká. Podle kódu se jejich vysílání nemění.

**Doporučená šířka:** bandplán IARU pro 1. oblast doporučuje na KV fonii širokou nejvýš 2,7 kHz. Je to pouze doporučení a je na svědomí každého amatéra, jak s ním naloží. Protistanice bez dost širokých filtrů výšky navíc prostě neuslyší.

## Příjem

1. V menu **104 SSB HCUT FREQ** nastav `OFF`. Z výroby je tam 3000 Hz a výšky by se dál řezaly.
2. Tlačítkem `NAR/WIDE` přepni na WIDE.
3. Přidej **WIDTH**. Za 3200 Hz jsou nově 3400, 3600, 3800 a 4000 Hz.

- **Nad 3200 Hz** se roofing filtr přepne z 3 na 15 kHz. Silné stanice těsně vedle pak ruší víc, na plném pásmu se vrať na 3200 Hz nebo míň.
- **DNR** původně ořízne zvuk na 2,8 kHz. V téhle sestavě při WIDTH nad 3200 Hz propustí celé pásmo do 4 kHz, do 3200 Hz se jeho šířka nemění.
- **Reproduktor** zahraje nejvyšší tóny tišeji. Filtry za DSP uberou podle výpočtu na 4 kHz asi 12 dB.

## Co je změřené

Šum přes USB, vysílač do umělé zátěže, analyzátor za útlumem. Šířka je v bodech −10 dB, odečet asi na 0,1 kHz.

| Menu 110 | Provoz a nosná | Vysílané pásmo | Šířka |
|---|---|---|---|
| `100-3000`, konečná sestava | USB, 14 108,83 kHz | 14 108,9 až 14 111,9 kHz | 3,0 kHz |
| `USB 4000`, konečná sestava | USB, 14 108,83 kHz | 14 108,9 až 14 113,0 kHz | 4,1 kHz |
| `USB 4000` | USB, 14 109,4 kHz | 14 109,5 až 14 113,6 kHz | 4,1 kHz |
| `USB 4000` | LSB, 14 110,8 kHz | 14 106,6 až 14 110,7 kHz | 4,1 kHz |
| `USB 4000`, konečná sestava, 10 W | LSB, 14 109,0 kHz | 14 104,8 až 14 108,9 kHz | 4,1 kHz |

První dva řádky jsou i v grafu nahoře, měřené s průměrováním a při malé úrovni. Hrb vlevo od nosné u volby `100-3000` je druhé postranní pásmo basů, u `USB 4000` vidět není. Prostřední dva řádky jsou z pracovní verze MAINu a DSP. Na 10 W se v konečné sestavě vršek od 300 Hz do 4 kHz vejde do 3 dB a boky hned vedle pásma jsou asi 28 dB pod ním. Nosná sedí na VFO v LSB i USB.

Dvojtónová zkouška je jen z pracovního DSP se stejným dorovnáním výšek: na 50 i 100 W se IMD3 až IMD7 lišily od původního vysílání nejvýš o 3 dB. S tóny dál od sebe zkreslení roste, u 1000 + 3900 Hz byl spodní IMD3 na 50 W o 7 dB horší než u 1000 + 1900 Hz. Pomůže ubrat výkon.

## Jak to funguje

![Cesta signálu při vysílání a příjmu](obrazky/ssb_cesta.png)

Vysílané SSB ořezávají v DSP dva filtry za sebou: volba z menu 110 a pevný filtr za modulátorem. Rozšířit jen jeden nestačí, proto se mění oba. Výšky navíc ubírají analogové filtry zvuku ještě před DSP. Ty firmware nezmění, ale DSP může předem přidat, co seberou.

![Dorovnání výšek, výpočet a měření](obrazky/ssb_dorovnani.png)

| Proti 1 kHz, v dB | 3 kHz | 3,5 kHz | 4 kHz | Odkud |
|---|---|---|---|---|
| Filtry uberou, zvuk z USB | −6 | −12 | −18 | výpočet |
| Filtry uberou, mikrofon | −3 | −5 | −8 | výpočet |
| DSP přidá, `USB 4000` | +5 | +9 | +14 | výpočet |
| DSP přidá, `MIC 4000` | +2 | +4 | +6,5 | výpočet |
| Vysílač bez dorovnání, USB | −4 | −9 | −15 | změřeno |
| Vysílač s `USB 4000` | 0 | +1 | −1 | změřeno |

Aby širší filtr nepustil i druhé postranní pásmo, posouvají široké volby vnitřní nosnou z 1500 na 2100 Hz a MAIN o stejný kus doladí oscilátor. Na pásmu se kmitočet nezmění.

![Druhý filtr v DSP a posun nosné](obrazky/ssb_nosna.png)

U tónu 100 Hz vychází druhé pásmo asi 55 dB pod tónem, u původní volby `100-3000` asi 16 dB. Obojí je výpočet.

## Co je vyzkoušené

Na rádiu je vyzkoušené:
- šířka vysílání s `USB 4000` v LSB i USB a dorovnání výšek,
- klíčování s `USB 4000`,
- příjem s WIDTH do 4000 Hz a DNR na šumu, i při rychlém přetáčení WIDTH,
- názvy všech tří částí na obrazovce verzí.

**Zatím nevyzkoušeno na rádiu:**
- volba `MIC 4000` a hlas z mikrofonu,
- jestli se při zaklíčování neuřízne první slabika,
- potlačení druhého postranního pásma na nejhlubších tónech,
- dvojtónová zkouška a harmonické s konečnou sestavou,
- provoz DATA,
- jiný profil DNR než SSB optimized v téhle sestavě.

## Jak ji získat

1. Stáhni z yaesu.com všechny tři balíky: `FT-991A DSP Firmware Version 01-12.zip`, `FT-991A_TFW_V0200.zip` a `FT-991A_MAIN_V0207.zip`.
2. Otevři [patcher s volbou Široké SSB 4 kHz](https://ok2ham.cz/ft991a_patcher.html?ssb=4k) a balíky do něj přetáhni, rozbalovat je nemusíš.
3. Vyber profil DNR. Výchozí je SSB optimized, na výběr jsou i ostatní [profily](dnr.md#profily) a vlastní nastavení posuvníky.
4. Stáhni ZIP a celý ho rozbal. Soubory nepřejmenovávej.

| Složka v ZIPu | Soubor do rádia | Program |
|---|---|---|
| `1_DSP` | `AH067_V112X.dat` | `FW-DSP.exe` |
| `2_DISPLEJ` | `TFT_OK2HAM_1.36.bin` | `TFW.exe` |
| `3_MAIN` | `AH067_V0207.SFL` | `YFSW024.exe` |
| `NAVRAT_NA_ORIGINAL` | tvoje původní soubory | stejné programy |

Některé upravené a původní soubory se jmenují stejně. Rozlišuj je podle složky.

## Nahrání do rádia

Reset na konci smaže paměti i nastavení menu, **předem si je zálohuj nebo opiš**. Nahrávej v tomhle pořadí, reset pak stačí jednou.

| Krok | Drž | A k tomu |
|---|---|---|
| 1. DSP | `F(M-LIST)` + `MENU(SETUP)` + `BAND` | zapni `[POWER]` |
| 2. Displej | `F(M-LIST)` + `BAND` + `MODE` | podrž `[POWER]` |
| 3. MAIN | `TXW` + `SPLIT` | zapni napájecí zdroj, ne `[POWER]` |
| Reset po MAINu | `F(M-LIST)` | podrž `[POWER]` |
| Kontrola verzí | `A=B` + `A/B` | podrž `[POWER]` |

### 1. DSP

1. Vypni rádio, odpoj anténu i všechny ostatní kabely kromě napájení. Připoj USB, zdroj nech zapnutý.
2. Drž `F(M-LIST)` + `MENU(SETUP)` + `BAND` a zapni rádio tlačítkem `[POWER]`.
3. V `FW-DSP.exe` vyber přes Configure Enhanced COM port, přes Browse soubor `AH067_V112X.dat` a stiskni WRITE. Zápis nepřerušuj.
4. Po OK vypni rádio podržením `[POWER]` a program zavři. Reset tu potřeba není.

### 2. Displej

1. Drž `F(M-LIST)` + `BAND` + `MODE` a k tomu podrž `[POWER]`. Displej zůstane prázdný a pruh vpravo u VFO-A svítí **červeně**. Když svítí zeleně nebo naběhne normální obrazovka, nepokračuj.
2. V `TFW.exe` vyber Enhanced COM port, přes FileSelect soubor `TFT_OK2HAM_1.36.bin` a jednou stiskni Update.
3. Počkej na hlášku **TFT firmware update complete.** Do té doby nic nevypínej ani neodpojuj. Obnovu displeje po přerušeném zápisu nikdo neověřil a oprava může znamenat otevřít rádio.
4. Dej OK, vypni rádio podržením `[POWER]` a v TFW dej End.

### 3. MAIN a reset

1. Vypni rádio i napájecí zdroj a odpoj napájecí kabel. Připoj USB a při vypnutém zdroji zapoj napájecí kabel zpátky.
2. Drž `TXW` + `SPLIT` pod VFO a zapni napájecí zdroj. Na `[POWER]` nesahej. Rádio zůstane zhasnuté, to je správně.
3. V `YFSW024.exe` vyber přes Configure Enhanced COM port a přes Browse soubor `AH067_V0207.SFL`. Zkontroluj PRODUCT NAME `FT-991A` a [CHECK SUM] `036D2F3D`.
4. Stiskni WRITE a počkej na hlášku **OK?** Zápis nepřerušuj.
5. Dej OK, vypni napájecí zdroj, odpoj USB a zdroj zase zapni.
6. **Reset:** drž `F(M-LIST)` a podržením `[POWER]` rádio zapni. Pak ho vypni a normálně zapni.

### Kontrola verzí

Vypni rádio, drž `A=B` + `A/B` a podržením `[POWER]` ho zapni. Má se ukázat tohle:

![Obrazovka verzí: Main OK2HAM 1.3, DSP OK2HAM 1.3, TFT OK2HAM 1.36](obrazky/ssb_verze.png)

| Řádek | Ukazuje | Co s tím |
|---|---|---|
| Main | `V02-07`, `OK2HAM` nebo `OK2HAM 1.2` | v rádiu je jiný MAIN, nahraj ho a udělej reset |
| DSP | `V01-12` | DSP bez širokého SSB, nahraj ho |
| DSP | `V01-15` | DSP je správné, ale displej je starší, nahraj displej |
| DSP | `V00-00` | DSP se neozvalo, nahraj ho znovu; když to nepomůže, nahraj originál |
| TFT | `V02-00` nebo nižší číslo OK2HAM | nahraj displej |

Upravené DSP samo hlásí `V01-15`, název `OK2HAM 1.3` k němu dopíše displej 1.36. Na C4FM nezáleží, to úprava nemění.

S jiným DSP pustí MAIN 1.3 široké volby jen v běžné šířce 100 až 3000 Hz a WIDTH nejvýš na 3200 Hz. Je to pojistka v kódu, na rádiu nezkoušená, ne náhrada za chybějící část.

### Kontrolní součty

| Soubor | Součet |
|---|---|
| `TFT_OK2HAM_1.36.bin` | SHA-256 `1306705bb27ad930bcde23bb3d50b7dd0ca95e40adc5444a031a4ceb146cfc0d` |
| `AH067_V0207.SFL`, MAIN OK2HAM 1.3 | [CHECK SUM] `036D2F3D`, přes celou paměť `056B2F3D` |
| `AH067_V112X.dat`, profil SSB optimized | `0x00A62F4A` |
| `AH067_V112X.dat`, profil CW friendly | `0x00A62EC2` |
| `AH067_V112X.dat`, profil CW optimized | `0x00A62C52` |
| `AH067_V112X.dat`, profil Stock | `0x00A62D16` |

Stock tu znamená původní hodnoty DNR od Yaesu, filtry pro široké SSB v DSP zůstávají.

### Zpátky

Na běžnou šířku stačí v menu 110 vybrat některou z původních voleb a dát WIDTH na 3200 Hz nebo míň. Na originál se vrátíš nahráním všech tří souborů ze složky `NAVRAT_NA_ORIGINAL` se stejnými tlačítky a resetem po MAINu.

## Než to začneš upravovat po svém

> [!WARNING]
> **Bez laboratorní výbavy nesahej do firmwaru naslepo, hlavně ne do DSP.** Rádio pak může rušit mimo svůj kanál a z vlastního poslechu to nepoznáš. Ukáže to až spektrální analyzátor.

Dorovnání výšek, nosná i druhý filtr patří k sobě a k MAINu, čísla nejdou přenášet po kouskách. Tady se měřilo analyzátorem Siglent SSA3075X-R a generátorem SSG3032X, do zátěže Bird 8922 přes útlumové články 40 a 30 dB.

Víc je v článku [Experimentální FW pro FT991A V](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v) a v [příručce k Širokému SSB (PDF)](https://ok2ham.cz/FT-991A_OK2HAM_siroke_SSB_navod_cs.pdf).
