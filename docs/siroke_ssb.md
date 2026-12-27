# Široké SSB do 4 kHz

*[English version](siroke_ssb.en.md) · [Zpět na přehled](../README.md)*

Se sestavou OK2HAM 2.1 umí FT-991A vysílat SSB zhruba od 100 Hz do 4 kHz a přijímat s WIDTH až 4000 Hz. Původní nejširší volba `100-3000` má změřenou šířku asi 3,0 kHz.

**Zapíná se v menu.** Podle kódu má rádio po nahrání a resetu běžnou šířku SSB. Kdo širší pásmo nechce, nemusí nic nastavovat.

> [!IMPORTANT]
> **Potřebuješ v rádiu všechny tři části sestavy:** DSP má širší filtry, MAIN nové volby v menu a TFT displej je k nim ve stejné verzi. [Jak je získat a nahrát](nahrani.md)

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

### Dvojtónová zkouška

Tóny 700 + 1900 Hz přes USB do zátěže, `USB 4000` v sestavě 2.1. Čísla jsou v dB pod silnějším tónem, pod pásmem / nad pásmem, s přesností asi 1 dB. Výkon je špička spočtená z úrovně tónů.

| Rádio na | Vysílání | Výkon | IMD3 | IMD5 | IMD7 |
|---|---|---|---|---|---|
| 10 W | původní | 6,5 W | 31 / 33 | 42 / 44 | 59 / 59 |
| 10 W | `USB 4000` | 9 W | 32 / 33 | 40 / 42 | 54 / 55 |
| 50 W | původní | 35 W | 33 / 37 | 34 / 37 | 44 / 47 |
| 50 W | `USB 4000` | 33 W | 31 / 33 | 35 / 37 | 45 / 48 |
| 100 W | původní | 82 W | 31 / 31 | 32 / 36 | 36 / 40 |
| 100 W | `USB 4000` | 108 W | 28 / 29 | 31 / 35 | 35 / 39 |

![Dvojtón 700 + 1900 Hz: vlevo původní vysílání, vpravo USB 4000](obrazky/ssb_dvojton.png)

*Rádio na 50 W: vlevo původní vysílání, asi 35 W, vpravo `USB 4000`, asi 33 W. Stupnice vpravo začíná o 8,5 dB výš.*

- **Proti původnímu vysílání** má `USB 4000` na 50 a 100 W IMD3 o 2 až 4 dB horší, na 10 W skoro stejné. Výkon ale nebyl pokaždé stejný.
- **S tóny dál od sebe zkreslení roste.** S 1000 + 3900 Hz vyšlo IMD3 na 32 W 26 / 31 dB a na 104 W 27 / 32 dB.
- **Nepřebuzuj.** Při 146 W ve špičce spadlo IMD3 na 18 / 19 dB. Pomůže ubrat výkon a úroveň zvuku.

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
- názvy OK2HAM u všech tří částí na obrazovce verzí.

Kromě dvojtónu to bylo měřeno a zkoušeno se sestavou TFT displej 1.36, MAIN a DSP OK2HAM 1.3. DSP je ve verzi 2.1 stejné a MAIN 2.1 se liší jen číslem verze.

**Zatím nevyzkoušeno na rádiu:**
- volba `MIC 4000` a hlas z mikrofonu,
- jestli se při zaklíčování neuřízne první slabika,
- potlačení druhého postranního pásma na nejhlubších tónech,
- harmonické s konečnou sestavou,
- provoz DATA,
- jiný profil DNR než SSB optimized s širokými filtry.

## Zpátky na běžnou šířku

V menu 110 vyber některou z původních voleb a dej WIDTH na 3200 Hz nebo míň. Nic se kvůli tomu nenahrává. Návrat na originální firmware je v [postupu nahrání](nahrani.md#zpátky-na-originál).

S jiným DSP pustí MAIN 2.1 široké volby jen v běžné šířce 100 až 3000 Hz a WIDTH nejvýš na 3200 Hz. Je to pojistka v kódu, na rádiu nezkoušená, ne náhrada za chybějící část.

## Než to začneš upravovat po svém

> [!WARNING]
> **Bez laboratorní výbavy nesahej do firmwaru naslepo, hlavně ne do DSP.** Rádio pak může rušit mimo svůj kanál a z vlastního poslechu to nepoznáš. Ukáže to až spektrální analyzátor.

Dorovnání výšek, nosná i druhý filtr patří k sobě a k MAINu, čísla nejdou přenášet po kouskách. Tady se měřilo analyzátorem Siglent SSA3075X-R a generátorem SSG3032X, do zátěže Bird 8922 přes útlumové články 40 a 30 dB.

Víc je v článku [Experimentální FW pro FT991A V](https://ok2ham.cz/novinky/80-experimentalni-fw-pro-ft991a-v) a v [příručce (PDF)](https://ok2ham.cz/FT-991A_OK2HAM_siroke_SSB_navod_cs.pdf).
