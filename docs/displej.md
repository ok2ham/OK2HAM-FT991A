# TFT displej, OK2HAM 2.3

*[English version](displej.en.md) · [Zpět na přehled](../README.md)*

Vodopád vysoký až 151 řádků, 64 barev, malý S-metr i se stupnicí podle IARU, síla signálu v dBm, při vysílání SWR a výkon číslem, číslice v barvě podle tebe a nastavení, které přežije vypnutí. Vychází z originálu TFT V02-00.

![Největší vodopád na FT-991A](obrazky/nejvetsi_vodopad.gif)

*Animace je ze simulátoru TFT displeje 1.36, signály jsou umělé.*

TFT displej se nahrává spolu s DSP a MAIN jako jedna sestava. Soubory, tlačítka i kontrolní součty jsou na stránce [Jak sestavu získat a nahrát](nahrani.md).

## Porovnání s originálem

Vlevo původní displej Yaesu V02-00, vpravo TFT displej OK2HAM se stejným signálem i hodnotami. U největší výšky a SWR má TFT displej OK2HAM velký S-metr vypnutý a zůstává jen malý nahoře, který originál nemá.

![Původní displej Yaesu a TFT displej OK2HAM vedle sebe](obrazky/porovnani.png)

*Náhledy a animace jsou ze simulátoru, většinou s TFT displejem 1.34 nebo 1.36. Číslo v dBm, SWR nebo wattech je na nich ještě nahoře vedle VFO, ve verzi 2.3 je většinou [dole](#kde-je-číslo). Obrázky REF a GAIN jsou z verze 1.23 nebo starší: malý S-metr na nich není vždycky, čísla +20, +40 a +60 má modrá a chybí dBm i písmeno stupnice.*

## Co umí

- Čtyři výšky vodopádu, přepínají se klepnutím.
- 64 barev místo 29, počet jde snížit na 32, 16, 8 nebo 4.
- WF REF a WF GAIN přímo na displeji. Změna přebarví hned celý vodopád, nejen nové řádky.
- Malý S-metr nahoře je vidět pořád, i s velkým a v menu. Při vysílání se stupnice změní podle METER.
- S-metr ve třech stupnicích: Yaesu, IARU a IARU se ziskem předzesilovače.
- Síla přijímaného signálu číslem v dBm.
- Při vysílání SWR, výkon, napětí nebo proud číslem. Barva SWR hned ukáže, jestli je v pořádku.
- [Číslo je velké ve spodním řádku](#kde-je-číslo), ve VFO i v pamětech a ve všech druzích provozu.
- Červená frekvence při vysokém SWR.
- Popisky pro rozsahy spektra 5, 10 a 20 kHz, spolu s MAIN OK2HAM.
- REF, GAIN, počet barev, druh číslic a stupnice S-metru se pamatují i po vypnutí.
- Frekvence v sedmisegmentových číslicích, jantarových nebo v [barvě, kterou si vybereš](#barva-číslic), nebo v originálních číslicích Yaesu. Přepneš klepnutím. Stejné číslice má i frekvence VFO-B a posun CLAR pod ní. Na úvodní obrazovce je kočka a číslo verze.

![Tekoucí vodopád a čtyři výšky](obrazky/animace_vysky_vodopadu.gif)

*Animace a obrázky označené SIMULACE vykreslil kód firmwaru v simulátoru, signály a hodnoty jsou umělé. Rychlost vodopádu je zvolená, na rádiu se liší.*

Všechny čtyři výšky vedle sebe:

![Čtyři výšky vodopádu](obrazky/vysky.png)

| Zobrazení | Vodopád se spektrem | Jen vodopád |
|---|---|---|
| Originál | 29 řádků | |
| 1. Velký S-metr i tlačítka | 39 | 68 |
| 2. Jen malý S-metr, s tlačítky | 87 | 116 |
| 3. Velký S-metr, bez tlačítek | 74 | 103 |
| 4. Jen malý S-metr, bez tlačítek | 122 | 151 |

Malý S-metr nahoře zůstává ve všech čtyřech výškách.

![Režimy SPECTRUM, WATER FALL a F.WATERFALL](obrazky/animace_rezimy.gif)

## Ovládání

| Co uděláš | Co se stane |
|---|---|
| Klepneš na vodopád nebo spektrum | Další výška |
| Klepneš na číslice frekvence | Sedmisegmentové nebo originální číslice Yaesu, i u VFO-B a CLAR |
| Podržíš frekvenci 2 s | Další stupnice S-metru, dokola Y, I a P |
| Podržíš vodopád 0,6 s | Otevře nebo zavře se žlutý panel |
| Klepneš na vodopád při otevřeném panelu | Panel se zavře a vodopád se zvětší |
| WF REF a − / + | Posune barvy vodopádu i spektrum, −20 až +20 po 0,5 |
| Klepneš na vybraný WF REF | Vrátí REF na 0 |
| WF GAIN a − / + | Zesílení barev, 0.1 až 2.0 po 0,1 |
| Podržíš − nebo + | Hodnota běží sama |
| Podržíš WF GAIN | Počet barev 64, 32, 16, 8, 4 a zase 64 |
| Menu 115, klepnutí na hodnotu | WATER FALL (se spektrem) nebo F.WATERFALL (bez něj, platí do vypnutí) |

![Žlutý panel WF REF a WF GAIN](obrazky/zluty_panel.png)

Pod 64 barev jsou kroky hrubší, GAIN od 0.4 po 0,2 a REF po 4, jinak by se nastavení nevešlo do paměti. Druh číslic se uloží 2 sekundy po klepnutí, výchozí jsou sedmisegmentové. Stejně se uloží stupnice S-metru Y nebo I. Na P už v paměti nezbylo místo, po zapnutí je z něj I. Výška vodopádu ani F.WATERFALL se neukládá, po zapnutí je vždy vidět velký S-metr, tlačítka a vodopád se spektrem.

**Přechod ze starší verze:** REF, GAIN a počet barev zůstanou. Kdo měl uložený F.WATERFALL, tomu po nahrání naskočí bílé originální číslice. Stačí jednou klepnout na frekvenci a sedmisegmentové už zůstanou.

### Barva číslic

Barvu sedmisegmentových číslic si vybereš v [patcheru](https://ok2ham.cz/ft991a_patcher.html) před stažením: jantarovou, zelenou `#00FF00` nebo vlastní odstín. Stejnou barvu má i spodní frekvence, posun CLAR, číslo v dBm a písmeno stupnice. Klepnutí na frekvenci přepíná mezi touhle barvou a bílými číslicemi Yaesu.

Barva je napevno v nahraném souboru. Když chceš jinou, stáhni nový ZIP a nahraj znovu jen TFT displej, bez resetu. Příliš tmavou barvu patcher odmítne a u červené upozorní, že nepoznáš [varování před vysokým SWR](#swr).

![Jantarové, zelené a originální číslice](obrazky/cislice.png)

### Co dělá REF a co GAIN

REF barevnou škálu posouvá, GAIN ji stlačuje nebo roztahuje. Pod 1.0 není číslo přesný násobek: stupně 0.1 až 0.9 odpovídají zesílení 0,50 až 0,94.

![REF a GAIN na škále barev](obrazky/ref_gain_skala.png)
![REF a GAIN na displeji](obrazky/ref_gain_displej.png)
![GAIN 0.1, 0.5, 1.0 a 2.0](obrazky/gain.png)

*Poslední dva obrázky vykreslil kód firmwaru v simulátoru, signály jsou umělé.*

## Rozsahy spektra 5, 10 a 20 kHz

Originál jde zúžit nejvýš na 50 kHz. Na FM to stačí, na KV je to moc hrubé. V menu 116 (SCP SPAN FREQ) teď jdou vybrat i rozsahy 5, 10 a 20 kHz.

> [!IMPORTANT]
> **Potřebují MAIN i TFT displej OK2HAM.** [MAIN](vysilac.md) nové rozsahy v menu zapne a TFT displej k nim kreslí popisky v rozích. Se samotným TFT displejem se v menu neobjeví, se samotným MAIN budou bez popisků.

![Rozsahy 5, 10, 20 a 50 kHz s popisky](obrazky/rozsahy.png)

Popisky nových rozsahů jsou jantarové, od 50 kHz výš zůstaly bílé od Yaesu. Užší rozsah obraz hlavně zvětší: blízké signály víc neoddělí, protože to určuje filtr v rádiu.

MAIN OK2HAM má také jako výchozí vodopád se spektrem. S originálním MAIN naskočí po resetu jen spektrum, vodopád pak zapneš v menu 115 volbou WATER FALL.

## S-metr Y, I, P a síla signálu v dBm

Yaesu ukazuje se zapnutým předzesilovačem víc a na každém pásmu a druhu provozu jinak. Displej to umí přepočítat na stupnici podle IARU a rovnou píše úroveň v dBm.

**Stupnici přepneš podržením frekvence na 2 sekundy.** Jakmile se změní písmeno vlevo od hodin, pusť. Přepíná se dokola Y, I a P, pro malý i velký S-metr.

![Stejný signál ve stupnicích Y, I a P](obrazky/smetr_stupnice.png)

| Písmeno | Co ukazuje ručka | Číslo v dBm |
|---|---|---|
| **Y** (výchozí) | stupnice Yaesu, beze změny | úroveň na anténním konektoru |
| **I** | IARU, předzesilovač a ATT se odečtou, stejný signál má stejný údaj | úroveň na anténním konektoru |
| **P** | IARU, ale AMP1, AMP2 a ATT ručkou hýbou | úroveň za předzesilovačem a ATT |

Proč se údaje Yaesu liší a jak se měřilo, popisuje [článek o S-metru](https://ok2ham.cz/novinky/79-experimentalni-fw-pro-ft991a-iv).

Podle IARU je S9 −73 dBm do 30 MHz a −93 dBm nad 30 MHz, jeden S-stupeň je 6 dB.

**Kde to platí:** KV a 6 m, 2 m a 70 cm v SSB, CW, digitálních provozech i FM, KV i v AM a letecké pásmo 118 až 137 MHz v AM. Jinde zůstává stupnice Yaesu bez čísla. Na 2 m, 70 cm a v leteckém pásmu jsou I a P totéž, protože rádio tam předzesilovač displeji nehlásí.

**Na co myslet:**

- Přepočet vychází z měření generátorem na jednom FT-991A. Na tvém se může o pár decibelů lišit, měřicí přístroj to není.
- Stažený RF GAIN displej nezná a číslo pak ukazuje víc, než přichází. Na KV s ním ve stupnicích I a P údaj skočí nahoru, protože rádio nižší úroveň displeji nepošle. Práh RF GAIN proto nastavuj ve stupnici Y, tam jde jemně.
- Pod S1 podle Yaesu pokračuje ručka v I a P stejným sklonem jako nad S1. Přesný je údaj asi jen 1 až 3 dB pod tuhle hranici, níž je jen orientační a v dBm je před ním `<`.
- `<` před číslem znamená signál pod rozsahem S-metru, `>` nad ním. Na 2 m FM ručka nad −78 dBm už neroste.
- Číslo je průměr, aby neposkakovalo, ručka ukazuje okamžitou hodnotu. Když signál naskočí nebo zmizí, číslo se změří hned znovu.
- Ve WIRES-X se dBm neukáže, stupnice fungují i tam.
- S bílými číslicemi frekvence je bílé i dBm a písmeno.

## Malý S-metr a číslo při vysílání

Malý S-metr je mezi nápisem VFO a hodinami. Zůstává i s velkým S-metrem, v menu, v nabídce F a při výběru pásma. Při vysílání ukazuje veličinu, kterou máš zvolenou tlačítkem METER, a u čtyř z nich i číslo na místě dBm:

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
- Když má paměť jméno, zabírá stejné místo a malý S-metr se nekreslí. V paměti beze jména vidět je. Není ani na klávesnicích.

### Kde je číslo

dBm, SWR, výkon, napětí i proud jsou ve spodním řádku, velkým písmem, ve VFO i v pamětech a ve všech druzích provozu.

![Číslo ve VFO na 2 m a na KV](obrazky/vfo_cislo.png)

V pamětech tam zůstanou i po otočení knoflíkem (MT), v menu a v dalších nabídkách:

![Čísla v pamětech na KV a na 2 m](obrazky/pameti.png)

| Pásmo | Kde číslo je |
|---|---|
| KV a 6 m | ve spodním řádku mezi IPO/AMP a údajem CLAR nebo spodní frekvencí |
| 2 m a 70 cm | vlevo dole pod rámečkem s druhem provozu, i se SPLIT |
| KV a 6 m s VFO-B ve spodním řádku, nebo se SPLIT a CLAR zároveň | dole není místo, číslo je menší nahoře: ve VFO vedle nápisu VFO, v pamětech vedle druhu provozu |

### SWR

Stupnice malého S-metru je roztažená mezi 1 a 2, kde na tom při ladění záleží. Číslo i proužek mají stejnou barvu: do 1.5 zelenou, do 2 jantarovou, do 3 oranžovou a od 3 červenou.

![Barvy SWR](obrazky/swr.png)

Celá obrazovka při ladění tunerem na 3,773 MHz:

![Ladění tunerem, SWR klesá](obrazky/ladeni_tunerem.gif)

*Animace je ze simulátoru TFT displeje 1.36, hodnoty jsou umělé. Na rádiu je číslo průměr za 0,4 s, proto se při rychlém ladění na okamžik liší od proužku.*

S METER na SWR od hodnoty 3.2 **zčervená i frekvence**. Vrátí se pod 3.0 nebo po puštění PTT. Funguje to i s velkým S-metrem a v režimu SPECTRUM. S jinou volbou METER displej SWR nezná, takže frekvence nezčervená.

![Červená frekvence při vysokém SWR](obrazky/cervena_frekvence.png)

## Co je vyzkoušené

Na rádiu funguje vodopád, WF REF a WF GAIN, uložení nastavení po vypnutí a zapnutí rádia, vysílání s otevřeným panelem, režim SPECTRUM (menu 115) i hodiny. Hodiny i nastavení displeje vydržely také celou noc s vypnutým zdrojem 13,8 V. To všechno je ověřené na TFT displeji v16, ze kterého novější vycházejí.

Na TFT displeji 1.23 je na rádiu ověřené ladění tunerem, přepínání číslic, přepínání stupnice malého S-metru při vysílání, číslo SWR i s barvami, červená frekvence při vysokém SWR, výkon ve wattech a čísla VDD a ID. Od TFT displeje 1.26 malý S-metr při změně minuty neproblikává. Na TFT displeji 1.29 je na rádiu ověřené, že se druh číslic, REF a GAIN pamatují i po vypnutí, a jantarové číslo u CLAR i při SPLIT. S TFT displejem 1.30 fungují na rádiu rozsahy spektra 5, 10 a 20 kHz.

Na TFT displeji 1.34 je na rádiu ověřené, že malý S-metr svítí bez problikávání i při vysílání v SSB, že je dBm i ve stupnici Y a že se po vysílání skoro hned vrátí.

Stupnice a dBm jsou ověřené generátorem na verzích 1.32 a 1.33, ze kterých 1.34 vychází: stupnice I na 20 m, 2 m a 70 cm v SSB, na 2 m, 70 cm a 6 m ve FM a na 125 MHz v AM, stupnice P na 20 m. Údaj seděl do 2 dB, jen na 6 m FM s AMP2 byl o 3 dB vyšší a TFT displej 1.34 to opravuje. Na rádiu je ověřené i to, že se stupnice I pamatuje po vypnutí a že se dBm při klíčování vymění za údaj METER.

Na verzi 1.37 je na rádiu ověřený malý S-metr v paměti beze jména. Na verzi 1.42 je ověřené, že se volba číslic pamatuje, že číslo na 2 m FM zůstane dole v paměti i po otočení knoflíkem a s nabídkou F(M-LIST), a zobrazení paměti na CB se SPLIT.

Na TFT displeji 2.1 je na rádiu ověřené, že obrazovka verzí ukazuje OK2HAM 2.1 u všech tří částí a že číslo v pamětech sedí na svém místě při příjmu na 2 m ve FM a na 20 m v USB i FM. Ověřené jsou i zelené číslice z patcheru: klepnutí je přepíná s původními bílými a volba vydrží i po novém zapnutí.

TFT displej 2.3 na rádiu běží a číslo v dBm naskakuje rychleji. V paměti na 7 MHz v AM je číslo na svém místě i s tunerem, ATT, AMP1 a CLAR zároveň. Další umístění čísla jsou ověřená s předchozím sestavením, které je má stejná: na 2 m ve FM ve VFO, se SPLIT i v paměti, tam i při vysílání, a na 7 MHz v AM s tunerem, AMP1 a CLAR dole a se SPLIT a VFO-B nahoře.

**Zatím nevyzkoušeno na rádiu:** číslo dole ve VFO při vysílání, v SSB a s ATT, číslo a malý S-metr při vysílání CW, stupnice I a P na KV mimo 20 m a na 6 m v SSB, oprava údaje na 6 m FM s AMP2, chod hodin přes noc na TFT displeji 1.34 a novějším, číslo v pamětech při vysílání mimo 2 m a na KV se SPLIT, údaj I a P pod S1 a vlastní barva číslic.

## Jak to funguje

Displej má vlastní procesor SH-2A. Sám měří úroveň signálu, kterou mu při rozmítání posílá zbytek rádia, a ukládá ji do historie v plných 10 bitech. Barva se přiřadí až při kreslení.

![Cesta signálu displejem](obrazky/cesta_signalu.png)

Nastavení se ukládá do 13 volných bitů hodinového obvodu S-35190A na desce displeje. Bez zdroje je drží stejný záložní článek jako hodiny.

![Hodinový obvod a jeho napájení](obrazky/schema_rtc.png)

Historie verzí je v [CHANGELOG.md](../CHANGELOG.md).

Podrobný popis s pozadím celé úpravy je v článku [Experimentální FW pro FT991A III](https://ok2ham.cz/novinky/75-experimentalni-fw-pro-ft991a-iii).
