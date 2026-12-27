# Historie verzí

*[English version](CHANGELOG.en.md)*

Rádio má tři firmwary. Od sestavy 2.1 mají všechny stejné číslo a [nahrávají se společně](docs/nahrani.md):

| Firmware | Co dělá | Verze teď |
|---|---|---|
| **TFT displej** | obrazovka, vodopád, S-metr | OK2HAM 2.1 |
| **Vysílač (MAIN)** | vysílání, rozsahy spektra a široké SSB v menu | OK2HAM 2.1 |
| **Potlačení šumu a filtry (DSP)** | profily DNR, filtry SSB | OK2HAM 2.1 |

Dřív měl každý firmware vlastní číslo. TFT displeje před v11 byly pokusné a tady popsané nejsou. Po TFT displeji v16 následuje 1.23, v17 až v22 byly pracovní a nevyšly.

## Sestava OK2HAM 2.1: TFT displej 2.1, vysílač (MAIN) OK2HAM 2.1 a DSP OK2HAM 2.1 (27. 12. 2026)

**Jedna sestava místo dvou.** Samostatný Standard končí. Široké SSB se zapíná v menu, podle kódu má rádio po resetu běžnou šířku. Změny jsou proti TFT displeji 1.36 a MAIN OK2HAM 1.3.

TFT displej 2.1:
- Barvu číslic frekvence si vybereš v patcheru: jantarovou, zelenou nebo vlastní. Klepnutí na frekvenci dál přepíná na originální číslice Yaesu.
- dBm, SWR, výkon, napětí i proud jsou vidět i v pamětech, ve všech druzích provozu.
- Malý S-metr je vidět i v paměti, která nemá jméno.
- Ve stupnicích I a P jde S-metr plynule i pod S1 podle Yaesu. V dBm je tam před číslem `<`.
- Obrazovka verzí ukazuje OK2HAM 2.1 u všech tří částí.
- Tajné překvapení zůstává.

Vysílač (MAIN) OK2HAM 2.1:
- Stejný jako MAIN OK2HAM 1.3, změnilo se jen číslo verze. Po nahrání udělej reset.

DSP OK2HAM 2.1:
- Stejný soubor jako DSP OK2HAM 1.3. Samo hlásí V01-15, číslo 2.1 k němu dopíše TFT displej.

TFT displeje 1.37 až 1.42 byly pracovní a nevyšly.

## Široké SSB: TFT displej 1.36, vysílač (MAIN) OK2HAM 1.3 a DSP OK2HAM 1.3 (27. 12. 2026)

**Nová sestava, nahrávají se všechny tři firmwary.** Standard s displejem (TFT) 1.34 a vysílačem (MAIN) OK2HAM 1.2 zůstává beze změny. Podrobnosti jsou na stránce [Široké SSB](docs/siroke_ssb.md).

Vysílač (MAIN) OK2HAM 1.3, k displeji (TFT) 1.36:
- V menu 110 přibyly volby MIC 4000 a USB 4000 pro vysílání SSB zhruba od 100 Hz do 4 kHz. USB 4000 je změřená, asi 4,1 kHz. MIC 4000 je jen spočítaná.
- WIDTH v SSB jde až do 4000 Hz. Nad 3200 Hz se roofing filtr přepne na 15 kHz.
- Pojistka: bez správného DSP vysílají nové volby jen v běžné šířce.
- Rozsahy spektra i odemčení vysílače jsou stejné jako v MAIN OK2HAM 1.2. Po nahrání je potřeba reset.

DSP OK2HAM 1.3:
- Širší filtry pro vysílání i příjem SSB a dorovnání výšek, které uberou analogové filtry v rádiu.
- DNR při WIDTH nad 3200 Hz propustí zvuk do 4 kHz. Profil DNR jde vybrat stejně jako u Standardu.
- Samo hlásí V01-15, název OK2HAM 1.3 ukáže TFT displej 1.36.

TFT displej 1.36:
- Na obrazovce verzí ukazuje OK2HAM 1.36 a u správného DSP OK2HAM 1.3.
- Jinak stejný jako TFT displej 1.34.

TFT displej 1.35 byl pracovní a nevyšel.

## TFT displej 1.34 (25. 12. 2026)
- S-metr má tři stupnice: Y (Yaesu, výchozí), I (IARU) a P (IARU se ziskem předzesilovače). Přepneš je podržením frekvence na 2 sekundy, písmeno je vlevo od hodin. Y a I se pamatují i po vypnutí.
- Při příjmu je vedle VFO síla signálu v dBm.
- Malý S-metr nahoře je vidět pořád, i s velkým S-metrem a v menu.
- Čísla +20, +40 a +60 na malém S-metru jsou červená, modrá se špatně četla.
- Stupnice IARU a dBm fungují i v leteckém pásmu 118 až 137 MHz v AM.
- S bílými číslicemi frekvence je bílé i dBm a písmeno stupnice.
- Tajné překvapení zůstává.

Vysílač (MAIN) se nemění, dál platí OK2HAM 1.2. TFT displeje 1.31 až 1.33 byly pracovní a nevyšly.

## TFT displej 1.30 a vysílač (MAIN) OK2HAM 1.2 (25. 12. 2026)

**Nové rozsahy spektra potřebují oba firmwary.** MAIN OK2HAM 1.2 je zapne v menu, TFT displej 1.30 k nim kreslí popisky.

TFT displej 1.30:
- Jantarové popisky v rozích pro rozsahy 5, 10 a 20 kHz, ve vodopádu i ve SPECTRU.

Vysílač (MAIN) OK2HAM 1.2:
- V menu 116 přibyly rozsahy spektra 5, 10 a 20 kHz.
- Po resetu je výchozí vodopád se spektrem (menu 115).
- Úprava vysílače se nemění. Po nahrání je potřeba reset jako dřív.
- V rádiu se hlásí jako OK2HAM 1.2, předchozí MAIN (1.1, odemčení vysílače) jen jako OK2HAM.

## TFT displej 1.29 (24. 12. 2026)
- Posun CLAR a frekvence VFO-B pod hlavní frekvencí mají stejné číslice jako VFO a přepínají se spolu s ním.
- Volba číslic se pamatuje i po vypnutí. Výchozí jsou jantarové.
- Po zapnutí je vždy vodopád se spektrem. F.WATERFALL v menu 115 zůstává, ale platí jen do vypnutí.
- Kdo měl F.WATERFALL uložený, tomu po nahrání naskočí bílé číslice. Stačí jednou klepnout na frekvenci.

TFT displej 1.28 byl pracovní a nevyšel.

## TFT displej 1.27 (24. 12. 2026)
- Na úvodní obrazovce je vedle podpisu OK2HAM číslo verze.

## TFT displej 1.26 (24. 12. 2026)
- Oprava: malý S-metr už při změně minuty neproblikne.
- Tajné překvapení.

TFT displeje 1.24 a 1.25 byly pracovní a nevyšly.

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
