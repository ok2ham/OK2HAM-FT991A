# Displej (TFT), OK2HAM 1.30

*[English version](displej.en.md) · [Zpět na přehled](../README.md)*

Vodopád vysoký až 151 řádků, 64 barev, malý S-metr, při vysílání SWR a výkon číslem a nastavení, které přežije vypnutí. Vychází z originálu TFT V02-00.

![Největší vodopád na FT-991A](obrazky/nejvetsi_vodopad.jpg)

Soubor `TFT_OK2HAM_1.30.bin` ti z balíku `FT-991A_TFW_V0200.zip` složí [web patcher](https://ok2ham.cz/ft991a_patcher.html), postup je v [přehledu](../README.md#jak-úpravy-získat). Zelené **Hotovo** znamená, že výsledek sedí s vydanou verzí bajt po bajtu.

## Porovnání s originálem

Vlevo původní displej Yaesu V02-00, vpravo 1.23 se stejným signálem i hodnotami. U největší výšky a SWR je 1.23 přepnutá na malý S-metr, který originál nemá.

![Původní displej Yaesu a OK2HAM 1.23 vedle sebe](obrazky/porovnani.png)

*Obrázky, animace a video na této stránce jsou z verze 1.23 nebo starší, jen obrázek číslic je z 1.29 a obrázek rozsahů z 1.30. Ve verzi 1.30 je navíc číslo verze na úvodní obrazovce a stejné číslice jako VFO má i řádek pod hlavní frekvencí, který je na starších obrázcích bílý.*

## Co umí

- Čtyři výšky vodopádu, přepínají se klepnutím.
- 64 barev místo 29, počet jde snížit na 32, 16, 8 nebo 4.
- WF REF a WF GAIN přímo na displeji. Změna přebarví hned celý vodopád, nejen nové řádky.
- Malý S-metr nad frekvencí, když je velký schovaný. Při vysílání se stupnice změní podle METER.
- SWR, výkon, napětí nebo proud číslem vedle VFO. Barva SWR hned ukáže, jestli je v pořádku.
- Červená frekvence při vysokém SWR.
- Popisky pro rozsahy spektra 5, 10 a 20 kHz, spolu s MAIN OK2HAM 1.2.
- REF, GAIN, počet barev a druh číslic se pamatují i po vypnutí.
- Frekvence v jantarových sedmisegmentových číslicích nebo v originálních číslicích Yaesu, přepneš klepnutím. Stejné číslice má i frekvence VFO-B a posun CLAR pod ní. Na úvodní obrazovce je kočka a číslo verze.

![Tekoucí vodopád a čtyři výšky](obrazky/animace_vysky_vodopadu.gif)

*Animace a obrázky označené SIMULACE vykreslil kód firmwaru v simulátoru, signály a hodnoty jsou umělé. Rychlost vodopádu je zvolená, na rádiu se liší.*

Takhle vypadají čtyři výšky na skutečném rádiu (fotky jsou z v16, ještě bez malého S-metru):

![Čtyři výšky vodopádu](obrazky/vysky.jpg)

| Zobrazení | Vodopád se spektrem | Jen vodopád |
|---|---|---|
| Originál | 29 řádků | |
| 1. Velký S-metr i tlačítka | 39 | 68 |
| 2. Malý S-metr, s tlačítky | 87 | 116 |
| 3. Velký S-metr, bez tlačítek | 74 | 103 |
| 4. Malý S-metr, bez tlačítek | 122 | 151 |

Bez velkého S-metru se nad frekvencí ukáže malý.

![Režimy SPECTRUM, WATER FALL a F.WATERFALL](obrazky/animace_rezimy.gif)

## Ovládání

| Co uděláš | Co se stane |
|---|---|
| Klepneš na vodopád nebo spektrum | Další výška |
| Klepneš na číslice frekvence | Sedmisegmentové nebo originální číslice Yaesu, i u VFO-B a CLAR |
| Podržíš vodopád 0,6 s | Otevře nebo zavře se žlutý panel |
| Klepneš na vodopád při otevřeném panelu | Panel se zavře a vodopád se zvětší |
| WF REF a − / + | Posune barvy vodopádu i spektrum, −20 až +20 po 0,5 |
| Klepneš na vybraný WF REF | Vrátí REF na 0 |
| WF GAIN a − / + | Zesílení barev, 0.1 až 2.0 po 0,1 |
| Podržíš − nebo + | Hodnota běží sama |
| Podržíš WF GAIN | Počet barev 64, 32, 16, 8, 4 a zase 64 |
| Menu 115, klepnutí na hodnotu | WATER FALL (se spektrem) nebo F.WATERFALL (bez něj, platí do vypnutí) |

![Žlutý panel WF REF a WF GAIN](obrazky/zluty_panel.jpg)

Pod 64 barev jsou kroky hrubší, GAIN od 0.4 po 0,2 a REF po 4, jinak by se nastavení nevešlo do paměti. Druh číslic se uloží 2 sekundy po klepnutí, výchozí jsou jantarové sedmisegmentové. Výška vodopádu ani F.WATERFALL se neukládá, po zapnutí je vždy vidět velký S-metr, tlačítka a vodopád se spektrem.

**Přechod ze starší verze:** REF, GAIN a počet barev zůstanou. Kdo měl uložený F.WATERFALL, tomu po nahrání naskočí bílé originální číslice. Stačí jednou klepnout na frekvenci a jantarové už zůstanou.

![Sedmisegmentové a originální číslice](obrazky/cislice.png)

### Co dělá REF a co GAIN

REF barevnou škálu posouvá, GAIN ji stlačuje nebo roztahuje. Pod 1.0 není číslo přesný násobek: stupně 0.1 až 0.9 odpovídají zesílení 0,50 až 0,94.

![REF a GAIN na škále barev](obrazky/ref_gain_skala.png)
![REF a GAIN na displeji](obrazky/ref_gain_displej.png)
![GAIN 0.1, 0.5, 1.0 a 2.0](obrazky/gain.png)

*Poslední dva obrázky vykreslil kód firmwaru v simulátoru, signály jsou umělé.*

## Rozsahy spektra 5, 10 a 20 kHz

Originál jde zúžit nejvýš na 50 kHz. Na FM to stačí, na KV je to moc hrubé. V menu 116 (SCP SPAN FREQ) teď jdou vybrat i rozsahy 5, 10 a 20 kHz.

> [!IMPORTANT]
> **Patří k sobě dva firmwary, nahraj oba:** [MAIN OK2HAM 1.2](vysilac.md) nové rozsahy v menu zapne a displej 1.30 k nim kreslí popisky v rozích. Se samotným displejem 1.30 se v menu neobjeví, se samotným MAIN budou bez popisků. Starší MAIN OK2HAM 1.1 je neumí.

![Rozsahy 5, 10, 20 a 50 kHz s popisky](obrazky/rozsahy.png)

Popisky nových rozsahů jsou jantarové, od 50 kHz výš zůstaly bílé od Yaesu. Užší rozsah obraz hlavně zvětší: blízké signály víc neoddělí, protože to určuje filtr v rádiu.

MAIN OK2HAM 1.2 má také jako výchozí vodopád se spektrem. S originálním MAIN naskočí po resetu jen spektrum, vodopád pak zapneš v menu 115 volbou WATER FALL.

## Malý S-metr a číslo při vysílání

Malý S-metr je mezi nápisem VFO a hodinami, když je velký schovaný a běží vodopád. Při vysílání ukazuje veličinu, kterou máš zvolenou tlačítkem METER, a u čtyř z nich i číslo:

![Malý S-metr při příjmu a při vysílání](obrazky/animace_smetr.gif)

| METER | Číslo | Barva |
|---|---|---|
| PO | výkon ve wattech, špička za posledních 0,8 s | červená |
| SWR | 1.0 až 9.9 po 0,1, od 10 výš `>10` | podle hodnoty |
| VDD | napětí po 0,1 V | zelená |
| ID | proud koncového stupně v celých ampérech | červená |
| ALC, COMP | bez čísla, jen ukazatel | |

![Všechny stupnice malého S-metru](obrazky/maly_smetr.png)

- První číslo je změřené do 75 ms po zaklíčování a ukáže se při nejbližším překreslení displeje.
- Watty počítá displej z ukazatele výkonu, takže přesnost závisí na seřízení rádia. Wattmetr to nenahradí.
- Když má paměť jméno, zabírá stejné místo a malý S-metr se nekreslí. V provozu z paměti se nekreslí číslo, protože je tam číslo paměti.

### SWR

Stupnice malého S-metru je roztažená mezi 1 a 2, kde na tom při ladění záleží. Číslo i proužek mají stejnou barvu: do 1.5 zelenou, do 2 jantarovou, do 3 oranžovou a od 3 červenou.

![Barvy SWR](obrazky/swr.png)

Takhle to vypadá na skutečném rádiu při ladění tunerem na 3,773 MHz:

[![Ladění tunerem na rádiu, SWR klesá](obrazky/video_ladeni_tunerem.gif)](video/ladeni_tunerem.mp4)

*Ukázka je zkrácená, [celé video](video/ladeni_tunerem.mp4) má 19 sekund a je bez zvuku. Číslo je průměr za 0,4 s, proto se při rychlém ladění na okamžik liší od proužku.*

S METER na SWR od hodnoty 3.2 **zčervená i frekvence**. Vrátí se pod 3.0 nebo po puštění PTT. Funguje to i s velkým S-metrem a v režimu SPECTRUM. S jinou volbou METER displej SWR nezná, takže frekvence nezčervená.

![Červená frekvence při vysokém SWR](obrazky/cervena_frekvence.png)

## Nahrání do rádia

1. Vypni rádio, odpoj anténu i ostatní kabely, připoj USB a zapni externí zdroj.
2. Drž `F(M-LIST)` + `BAND` + `MODE` a k tomu stiskni a podrž `[POWER]`. Displej zůstane prázdný a pruh vpravo u VFO-A svítí **červeně**. Když svítí zeleně nebo naběhne normální obrazovka, nepokračuj.
3. V programu `TFW.exe` z balíku Yaesu vyber Enhanced COM port, přes FileSelect soubor `TFT_OK2HAM_1.30.bin` a jednou stiskni Update.
4. Počkej na hlášku **TFT firmware update complete.** Do té doby nic nevypínej ani neodpojuj.
5. Dej OK, vypni rádio podržením `[POWER]`, v TFW dej End, odpoj USB a zapni rádio normálně. Číslo 1.30 uvidíš na úvodní obrazovce. Obrazovka verzí (`A=B` + `A/B`) ukazuje u displeje dál původní číslo Yaesu.

Zpátky se vrátíš stejně, jen nahraješ originální `TFT_AH067M_V02-00.bin`. Obnovu displeje po přerušeném zápisu nikdo neověřil a oprava může znamenat otevřít rádio.

### Kontrolní součty

| Soubor | SHA-256 |
|---|---|
| Originál `TFT_AH067M_V02-00.bin` | `7df2119ce0d9b9074b1a0720bc20bf6f0189696884b2a8cc069fdf5104582fd4` |
| `TFT_OK2HAM_1.30.bin` | `a97f019f41dc0246f6822c56434b51cba089bcaf033a9dca85d84deba24584cb` |

## Co je vyzkoušené

Na rádiu funguje vodopád, WF REF a WF GAIN, uložení nastavení po vypnutí a zapnutí rádia, vysílání s otevřeným panelem, režim SPECTRUM (menu 115) i hodiny. Hodiny i nastavení displeje vydržely také celou noc s vypnutým zdrojem 13,8 V. To všechno je ověřené na v16, ze které novější verze vycházejí.

Na verzi 1.23 je na rádiu ověřené ladění tunerem, přepínání číslic, přepínání stupnice malého S-metru při vysílání, číslo SWR i s barvami, červená frekvence při vysokém SWR, výkon ve wattech a čísla VDD a ID. Od verze 1.26 malý S-metr při změně minuty neproblikává. Na verzi 1.29 je na rádiu ověřené, že se druh číslic, REF a GAIN pamatují i po vypnutí, a jantarové číslo u CLAR i při SPLIT. S displejem 1.30 fungují na rádiu rozsahy spektra 5, 10 a 20 kHz. MAIN OK2HAM 1.2 na rádiu běží.

**Zatím nevyzkoušeno na rádiu:** číslo vedle VFO a malý S-metr při vysílání CW.

## Jak to funguje

Displej má vlastní procesor SH-2A. Sám měří úroveň signálu, kterou mu při rozmítání posílá zbytek rádia, a ukládá ji do historie v plných 10 bitech. Barva se přiřadí až při kreslení.

![Cesta signálu displejem](obrazky/cesta_signalu.png)

Nastavení se ukládá do 12 volných bitů hodinového obvodu S-35190A na desce displeje. Bez zdroje je drží stejný záložní článek jako hodiny.

![Hodinový obvod a jeho napájení](obrazky/schema_rtc.png)

Historie verzí je v [CHANGELOG.md](../CHANGELOG.md).

Podrobný popis s pozadím celé úpravy je v článku [Experimentální FW pro FT991A III](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii).
