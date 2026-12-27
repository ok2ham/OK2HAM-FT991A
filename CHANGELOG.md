# Historie verzí

*[English version](CHANGELOG.en.md)*

Rádio má tři firmwary. [Nahrávají se společně](docs/nahrani.md), každý má svoje číslo:

| Firmware | Co dělá | Verze teď |
|---|---|---|
| **TFT displej** | obrazovka, vodopád, S-metr | OK2HAM 2.3 |
| **Vysílač (MAIN)** | vysílání, rozsahy spektra a široké SSB v menu | OK2HAM 2.1 |
| **Potlačení šumu a filtry (DSP)** | profily DNR, filtry SSB | OK2HAM 2.1 |

Všechno, co je u starších verzí, má i ta dnešní, pokud to novější verze nezměnila.

## TFT displej 2.3 (27. 12. 2026)
- Číslo v dBm a při vysílání SWR, výkon, napětí nebo proud je velkým písmem dole i ve VFO, nejen v pamětech. Na KV a 6 m zůstává nahoře, když je ve spodním řádku VFO-B nebo svítí SPLIT a CLAR zároveň.
- Číslo v dBm rychleji zareaguje, když signál naskočí nebo zmizí.
- Vysílač (MAIN) ani DSP se nemění, zůstávají OK2HAM 2.1. Nahrávají se všechny tři části a po MAINu se dělá reset.

## Sestava OK2HAM 2.1: TFT displej 2.1, vysílač (MAIN) OK2HAM 2.1 a DSP OK2HAM 2.1 (27. 12. 2026)

**Jedna sestava, nahrávají se všechny tři části.** Široké SSB se zapíná v menu, podle kódu má rádio po resetu běžnou šířku.

TFT displej 2.1:
- V pamětech jsou dBm, SWR, výkon, napětí i proud vidět ve všech druzích provozu, dole velkým písmem.
- Obrazovka verzí ukazuje OK2HAM 2.1 u všech tří částí.

Vysílač (MAIN) OK2HAM 2.1:
- Stejný jako MAIN OK2HAM 1.3, nové je číslo verze. Po nahrání udělej reset, paměti a nastavení si předem opiš.

DSP OK2HAM 2.1:
- Stejný soubor jako DSP OK2HAM 1.3. Samo hlásí V01-15, číslo 2.1 k němu dopíše TFT displej.

## TFT displej 1.42 (27. 12. 2026)
- Barvu číslic frekvence si vybereš v patcheru: jantarovou, zelenou nebo vlastní. Stejnou barvu má spodní frekvence, posun CLAR, dBm a písmeno stupnice.
- Klepnutí na frekvenci přepíná mezi vybranou barvou a originálními číslicemi Yaesu.

## TFT displej 1.41 (27. 12. 2026)
- Číslo v pamětech ve FM zůstane na svém místě i v nabídce F(M-LIST), v MENU, v seznamu pamětí, v CW TEXT, v GPS a při výběru pásma a provozu.

## TFT displej 1.40 (27. 12. 2026)
- Po otočení knoflíkem v paměti (přechod z MEM do MT) zůstane číslo ve FM dole a neskočí nahoru.

## TFT displej 1.39 (27. 12. 2026)
- V pamětech ve FM na KV, i na CB, a na 6 m je číslo velké i s jednotkou ve spodním řádku a nezmizí ani s ATT nebo tunerem.

## TFT displej 1.38 (27. 12. 2026)
- V pamětech ve FM je vidět dBm a při vysílání SWR, výkon, napětí nebo proud, vlevo dole pod rámečkem FM.
- Ve stupnicích I a P jde S-metr plynule i kousek pod S1 podle Yaesu.

## TFT displej 1.37 (27. 12. 2026)
- Malý S-metr je vidět i v paměti, která nemá jméno.

## Široké SSB: TFT displej 1.36, vysílač (MAIN) OK2HAM 1.3 a DSP OK2HAM 1.3 (27. 12. 2026)

Podrobnosti jsou na stránce [Široké SSB](docs/siroke_ssb.md).

Vysílač (MAIN) OK2HAM 1.3:
- V menu 110 přibyly volby MIC 4000 a USB 4000 pro vysílání SSB zhruba od 100 Hz do 4 kHz. USB 4000 je změřená, asi 4,1 kHz. MIC 4000 je jen spočítaná.
- WIDTH v SSB jde až do 4000 Hz. Nad 3200 Hz se roofing filtr přepne na 15 kHz.
- Pojistka: bez správného DSP vysílají nové volby jen v běžné šířce.

DSP OK2HAM 1.3:
- Širší filtry pro vysílání i příjem SSB a dorovnání výšek, které uberou analogové filtry v rádiu.
- DNR při WIDTH nad 3200 Hz propustí zvuk do 4 kHz.

TFT displej 1.36:
- Obrazovka verzí ukazuje název OK2HAM i u DSP.

## TFT displej 1.35 (26. 12. 2026)
- Obrazovka verzí ukazuje u TFT displeje číslo OK2HAM místo V02-00.

## TFT displej 1.34 (25. 12. 2026)
- dBm je vidět i ve výchozí stupnici Y.
- Po vysílání, změně pásma nebo předzesilovače se dBm vrátí do 0,2 s.
- Přesnější údaj nad S9 na 6 m ve FM.

## TFT displej 1.33 (25. 12. 2026)
- Malý S-metr nahoře je vidět pořád, i s velkým S-metrem, v menu a v nabídkách.
- Čísla +20, +40 a +60 na malém S-metru jsou červená, modrá se špatně četla.
- Stupnice IARU a dBm fungují i v leteckém pásmu 118 až 137 MHz v AM.
- S bílými číslicemi frekvence je bílé i dBm a písmeno stupnice.

## TFT displej 1.32 (25. 12. 2026)
- Při příjmu je vedle VFO síla signálu v dBm. `<` a `>` ukazují, že je signál mimo rozsah S-metru.

## TFT displej 1.31 (25. 12. 2026)
- S-metr má tři stupnice: Y (Yaesu, výchozí), I (IARU) a P (IARU se ziskem předzesilovače). Přepneš je podržením frekvence na 2 sekundy, písmeno je vlevo od hodin.
- Stupnice Y a I se pamatují i po vypnutí.

## TFT displej 1.30 a vysílač (MAIN) OK2HAM 1.2 (25. 12. 2026)

**Nové rozsahy spektra potřebují oba firmwary.** MAIN OK2HAM 1.2 je zapne v menu, TFT displej 1.30 k nim kreslí popisky.

TFT displej 1.30:
- Jantarové popisky v rozích pro rozsahy 5, 10 a 20 kHz, ve vodopádu i ve SPECTRU.

Vysílač (MAIN) OK2HAM 1.2:
- V menu 116 přibyly rozsahy spektra 5, 10 a 20 kHz.
- Po resetu je výchozí vodopád se spektrem (menu 115).
- Úprava vysílače se nemění. Po nahrání je potřeba reset jako dřív.
- V rádiu se hlásí jako OK2HAM 1.2.

## TFT displej 1.29 (24. 12. 2026)
- Volba číslic se pamatuje i po vypnutí. Výchozí jsou jantarové.
- Po zapnutí je vždy vodopád se spektrem. F.WATERFALL v menu 115 zůstává, ale platí jen do vypnutí.
- Kdo měl F.WATERFALL uložený, tomu po nahrání naskočí bílé číslice. Stačí jednou klepnout na frekvenci.

## TFT displej 1.28 (24. 12. 2026)
- Posun CLAR a frekvence VFO-B pod hlavní frekvencí mají stejné číslice jako VFO a přepínají se spolu s ním.

## TFT displej 1.27 (24. 12. 2026)
- Na úvodní obrazovce je vedle podpisu OK2HAM číslo verze.

## TFT displej 1.24 až 1.26 (24. 12. 2026)
- Oprava: malý S-metr už při změně minuty neproblikne.
- Tajné překvapení.

## TFT displej 1.23 (24. 12. 2026)
Novinky proti TFT displeji v16:
- Malý S-metr nad frekvencí, když je velký schovaný. Při vysílání se stupnice, název i barvy změní podle METER.
- Při vysílání číslo vedle VFO: SWR po 0,1, výkon ve wattech, napětí a proud.
- Stupnice SWR na malém S-metru roztažená mezi 1 a 2, barvy podle hodnoty od zelené po červenou.
- Frekvence zčervená od SWR 3.2, když je METER na SWR.
- Klepnutím na frekvenci se přepnou sedmisegmentové a originální číslice Yaesu.

## TFT displej v16 (22. 12. 2026)
- GAIN od 0.1 do 2.0 po 0,1. Stupně 0.1 až 0.9 jsou jemně rozložené mezi zesílení 0,50 a 0,94.
- Pod 64 barev GAIN od 0.4 do 2.0 po 0,2 a REF po 4.
- Nastavení uložené z v14 a v15 se při 64 barvách načte se stejným REF a stejným nebo nejbližším zesílením.

## TFT displej v15 (22. 12. 2026)
- GAIN i pod 1.0, od 0.5 do 2.0 po 0,1.

## TFT displej v14 (22. 12. 2026)
- Změna GAIN, REF, počtu barev i palety přebarví hned celý vodopád.
- Rychlejší změna GAIN při podržení − a +.

## TFT displej v13 (22. 12. 2026)
- GAIN po 0,1.
- Sytější barvy, bílá zůstala jen nejsilnějším signálům.
- Podpis OK2HAM na úvodní obrazovce.

## TFT displej v12 (22. 12. 2026)
- Všechna nastavení se ukládají přesně tak, jak jsou na displeji.
- Jemnější kroky GAIN a nové palety.

## TFT displej v11 (22. 12. 2026)
- Vlastní vodopád s historií 160 řádků, čtyři výšky, panel WF REF a WF GAIN, zobrazení bez spektra.
- Ukládání nastavení do hodinového obvodu.

## Vysílač (MAIN) OK2HAM 1.1 (prosinec 2026)
- Souvislé vysílání 1,8 až 56 MHz, 137 až 164 MHz a 420 až 470 MHz.
- Na obrazovce verzí je OK2HAM místo V02-07.

## Potlačení šumu (DSP), profily DNR (prosinec 2026)
- DNR podle FTDX10 s profily pro SSB a CW a s vlastním nastavením všech 15 stupňů.
