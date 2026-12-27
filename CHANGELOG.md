# Historie verzí

*[English version](CHANGELOG.en.md)*

Rádio má tři firmwary a každý má vlastní číslování:

| Firmware | Co dělá | Standard | Široké SSB |
|---|---|---|---|
| **Displej (TFT)** | obrazovka, vodopád, S-metr | 1.34 | 1.36 |
| **Vysílač (MAIN)** | vysílání, rozsahy spektra v menu | OK2HAM 1.2 | OK2HAM 1.3 |
| **Potlačení šumu (DSP)** | profily DNR, filtry SSB | bez čísla, mění se jen [profily](docs/dnr.md#profily) | OK2HAM 1.3 |

U Standardu si vybereš, co nahraješ. [Široké SSB](docs/siroke_ssb.md) potřebuje všechny tři části.

Displeje před v11 byly pokusné a tady popsané nejsou. Po displeji v16 následuje 1.23, displeje v17 až v22 byly pracovní a nevyšly.

## Široké SSB: displej (TFT) 1.36, vysílač (MAIN) OK2HAM 1.3 a DSP OK2HAM 1.3 (27. 12. 2026)

**Nová sestava, nahrávají se všechny tři firmwary.** Standard s displejem (TFT) 1.34 a vysílačem (MAIN) OK2HAM 1.2 zůstává beze změny. Podrobnosti jsou na stránce [Široké SSB](docs/siroke_ssb.md).

Vysílač (MAIN) OK2HAM 1.3, k displeji (TFT) 1.36:
- V menu 110 přibyly volby MIC 4000 a USB 4000 pro vysílání SSB zhruba od 100 Hz do 4 kHz. USB 4000 je změřená, asi 4,1 kHz. MIC 4000 je jen spočítaná.
- WIDTH v SSB jde až do 4000 Hz. Nad 3200 Hz se roofing filtr přepne na 15 kHz.
- Pojistka: bez správného DSP vysílají nové volby jen v běžné šířce.
- Rozsahy spektra i odemčení vysílače jsou stejné jako v MAIN OK2HAM 1.2. Po nahrání je potřeba reset.

DSP OK2HAM 1.3:
- Širší filtry pro vysílání i příjem SSB a dorovnání výšek, které uberou analogové filtry v rádiu.
- DNR při WIDTH nad 3200 Hz propustí zvuk do 4 kHz. Profil DNR jde vybrat stejně jako u Standardu.
- Samo hlásí V01-15, název OK2HAM 1.3 ukáže displej 1.36.

Displej (TFT) 1.36:
- Na obrazovce verzí ukazuje OK2HAM 1.36 a u správného DSP OK2HAM 1.3.
- Jinak stejný jako displej 1.34.

Displej 1.35 byl pracovní a nevyšel.

## Displej (TFT) 1.34 (25. 12. 2026)
- S-metr má tři stupnice: Y (Yaesu, výchozí), I (IARU) a P (IARU se ziskem předzesilovače). Přepneš je podržením frekvence na 2 sekundy, písmeno je vlevo od hodin. Y a I se pamatují i po vypnutí.
- Při příjmu je vedle VFO síla signálu v dBm.
- Malý S-metr nahoře je vidět pořád, i s velkým S-metrem a v menu.
- Čísla +20, +40 a +60 na malém S-metru jsou červená, modrá se špatně četla.
- Stupnice IARU a dBm fungují i v leteckém pásmu 118 až 137 MHz v AM.
- S bílými číslicemi frekvence je bílé i dBm a písmeno stupnice.
- Tajné překvapení zůstává.

Vysílač (MAIN) se nemění, dál platí OK2HAM 1.2. Displeje 1.31 až 1.33 byly pracovní a nevyšly.

## Displej (TFT) 1.30 a vysílač (MAIN) OK2HAM 1.2 (25. 12. 2026)

**Nové rozsahy spektra potřebují oba firmwary.** MAIN OK2HAM 1.2 je zapne v menu, displej 1.30 k nim kreslí popisky.

Displej (TFT) 1.30:
- Jantarové popisky v rozích pro rozsahy 5, 10 a 20 kHz, ve vodopádu i ve SPECTRU.

Vysílač (MAIN) OK2HAM 1.2:
- V menu 116 přibyly rozsahy spektra 5, 10 a 20 kHz.
- Po resetu je výchozí vodopád se spektrem (menu 115).
- Úprava vysílače se nemění. Po nahrání je potřeba reset jako dřív.
- V rádiu se hlásí jako OK2HAM 1.2, předchozí MAIN (1.1, odemčení vysílače) jen jako OK2HAM.

## Displej (TFT) 1.29 (24. 12. 2026)
- Posun CLAR a frekvence VFO-B pod hlavní frekvencí mají stejné číslice jako VFO a přepínají se spolu s ním.
- Volba číslic se pamatuje i po vypnutí. Výchozí jsou jantarové.
- Po zapnutí je vždy vodopád se spektrem. F.WATERFALL v menu 115 zůstává, ale platí jen do vypnutí.
- Kdo měl F.WATERFALL uložený, tomu po nahrání naskočí bílé číslice. Stačí jednou klepnout na frekvenci.

Displej 1.28 byl pracovní a nevyšel.

## Displej (TFT) 1.27 (24. 12. 2026)
- Na úvodní obrazovce je vedle podpisu OK2HAM číslo verze.

## Displej (TFT) 1.26 (24. 12. 2026)
- Oprava: malý S-metr už při změně minuty neproblikne.
- Tajné překvapení.

Displeje 1.24 a 1.25 byly pracovní a nevyšly.

## Displej (TFT) 1.23 (24. 12. 2026)
Novinky proti displeji v16:
- Malý S-metr nad frekvencí, když je velký schovaný. Při vysílání se stupnice, název i barvy změní podle METER.
- Při vysílání číslo vedle VFO: SWR po 0,1, výkon ve wattech, napětí a proud.
- Stupnice SWR na malém S-metru roztažená mezi 1 a 2, barvy podle hodnoty od zelené po červenou.
- Frekvence zčervená od SWR 3.2, když je METER na SWR.
- Klepnutím na frekvenci se přepnou sedmisegmentové a originální číslice Yaesu.

## Displej (TFT) v16 (22. 12. 2026)
- GAIN od 0.1 do 2.0 po 0,1. Stupně 0.1 až 0.9 jsou jemně rozložené mezi zesílení 0,50 a 0,94.
- Pod 64 barev GAIN od 0.4 do 2.0 po 0,2 a REF po 4.
- Nastavení uložené z v14 a v15 se při 64 barvách načte se stejným REF a stejným nebo nejbližším zesílením.

## Displej (TFT) v15 (22. 12. 2026)
- GAIN i pod 1.0, od 0.5 do 2.0 po 0,1.

## Displej (TFT) v14 (22. 12. 2026)
- Změna GAIN, REF, počtu barev i palety přebarví hned celý vodopád.
- Rychlejší změna GAIN při podržení − a +.

## Displej (TFT) v13 (22. 12. 2026)
- GAIN po 0,1.
- Sytější barvy, bílá zůstala jen nejsilnějším signálům.
- Podpis OK2HAM na úvodní obrazovce.

## Displej (TFT) v12 (22. 12. 2026)
- Všechna nastavení se ukládají přesně tak, jak jsou na displeji.
- Jemnější kroky GAIN a nové palety.

## Displej (TFT) v11 (22. 12. 2026)
- Vlastní vodopád s historií 160 řádků, čtyři výšky, panel WF REF a WF GAIN, zobrazení bez spektra.
- Ukládání nastavení do hodinového obvodu.
