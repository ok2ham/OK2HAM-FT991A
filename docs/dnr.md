# Potlačení šumu (DSP), DNR podle FTDX10

*[English version](dnr.en.md) · [Zpět na přehled](../README.md)*

> Tahle stránka popisuje DSP ze sestavy Standard. DSP OK2HAM 1.3 ze sestavy [Široké SSB](siroke_ssb.md) má stejné profily DNR, širší filtry a jiné [kontrolní součty](siroke_ssb.md#kontrolní-součty). Nahrává se vždycky spolu s displejem 1.36 a MAIN OK2HAM 1.3.

DNR ve FT-991A je dost agresivní a s šumem ubírá i užitečný signál. Novější FTDX10 má pro totéž jemněji odstupňovanou tabulku a oba přístroje ji ukládají ve stejném formátu. Úprava proto přepíše koeficienty DNR v DSP V01-12 hodnotami z FTDX10 a přepočítá kontrolní součet. Nic jiného nemění a týká se jen příjmu.

![Koeficienty DNR: originál a FTDX10](obrazky/dnr_koeficienty.png)

DNR má 15 voleb a každou řídí dvě čísla:

- **vyhlazení** (bank A, `0x16C40`): vyšší je hladší a pomalejší, nižší rychlejší a vhodnější pro CW,
- **hloubka potlačení** (bank B, `0x16C88`): vyšší ubírá víc šumu.

Liší se volby 1 až 8 u vyhlazení a 1 až 4 u hloubky, zbytek mají obě rádia shodný. Význam čísel je odvozený z hodnot a chování rádia, ne z rozboru kódu.

## Profily

| Profil v patcheru | Co dělá | Kontrolní součet |
|---|---|---|
| SSB optimized | Celá tabulka z FTDX10, silné a hladké potlačení, nejlepší na hlas | `0x00A60AFB` |
| CW friendly | FTDX10, ale volby 2 a 6 zůstávají rychlé pro CW | `0x00A60A73` |
| CW optimized | Vyhlazení z originálu, hloubka z FTDX10 | `0x00A60803` |
| Stock | Původní hodnoty Yaesu, pro návrat | `0x00A608C7` |
| Vlastní | Každou volbu si nastavíš posuvníky | podle nastavení |

Kontrolní součet ukáže patcher, takže si snadno ověříš, že vyšel správný profil.

**Co je vyzkoušené:** SSB optimized je na rádiu ověřený. Oba CW profily jsou na rádiu vyzkoušené také, ale jejich přínos pro příjem telegrafie zatím nikdo neposoudil. Jestli jezdíš CW, budu rád za [zkušenost v Issues](https://github.com/ok2ham/OK2HAM-FT991A/issues).

## Jak ji získat

Soubor `AH067_V112X.dat` ti z balíku `FT-991A DSP Firmware Version 01-12.zip` složí [web patcher](https://ok2ham.cz/ft991a_patcher.html), postup je v [přehledu](../README.md#jak-úpravy-získat). Před stažením vyber profil.

**Na rádiu nepoznáš, že je DSP upravený.** V menu verzí bude dál svítit `DSP V01-12`. Upravený soubor poznáš jen podle „X“ v názvu a profil si poznamenej.

### Nahrání do rádia

1. Výstup nech pod názvem `AH067_V112X.dat`, delší název program FW-DSP nebere.
2. Vypni rádio, odpoj anténu i ostatní kabely, připoj USB a zapni externí zdroj.
3. Drž `F(M-LIST)` + `MENU(SETUP)` + `BAND` a zapni `[POWER]`. Rádio naběhne v režimu zápisu DSP.
4. V programu `FW-DSP.exe` z balíku Yaesu vyber přes Configure Enhanced COM port, přes Browse soubor `AH067_V112X.dat` a stiskni WRITE. Zápis nepřerušuj.
5. Po OK vypni rádio, zavři FW-DSP, odpoj USB a zapni rádio normálně.

Zpátky se vrátíš stejně, jen nahraješ originální `AH067_V0112.dat` nebo výstup profilu Stock.

Podrobný popis s tabulkou koeficientů je v článku [Experimentální FW pro FT991A II](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii).
