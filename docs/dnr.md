# Potlačení šumu (DSP), DNR podle FTDX10

*[English version](dnr.en.md) · [Zpět na přehled](../README.md)*

Tahle stránka je o potlačení šumu. Filtry pro široké SSB, které jsou ve stejném DSP, popisuje stránka [Široké SSB](siroke_ssb.md).

DNR ve FT-991A je dost agresivní a s šumem ubírá i užitečný signál. Novější FTDX10 má pro totéž jemněji odstupňovanou tabulku a oba přístroje ji ukládají ve stejném formátu. Úprava proto přepíše koeficienty DNR v DSP V01-12 hodnotami z FTDX10. Týká se jen příjmu. Při WIDTH nad 3200 Hz navíc DNR propustí zvuk až do 4 kHz.

![Koeficienty DNR: originál a FTDX10](obrazky/dnr_koeficienty.png)

DNR má 15 voleb a každou řídí dvě čísla:

- **vyhlazení** (bank A, `0x16C40`): vyšší je hladší a pomalejší, nižší rychlejší a vhodnější pro CW,
- **hloubka potlačení** (bank B, `0x16C88`): vyšší ubírá víc šumu.

Liší se volby 1 až 8 u vyhlazení a 1 až 4 u hloubky, zbytek mají obě rádia shodný. Význam čísel je odvozený z hodnot a chování rádia, ne z rozboru kódu.

## Profily

| Profil v patcheru | Co dělá | Kontrolní součet |
|---|---|---|
| SSB optimized | Celá tabulka z FTDX10, silné a hladké potlačení, nejlepší na hlas | `0x00A62F4A` |
| CW friendly | FTDX10, ale volby 2 a 6 zůstávají rychlé pro CW | `0x00A62EC2` |
| CW optimized | Vyhlazení z originálu, hloubka z FTDX10 | `0x00A62C52` |
| Stock | Původní hodnoty DNR od Yaesu | `0x00A62D16` |
| Vlastní | Každou volbu si nastavíš posuvníky | podle nastavení |

Kontrolní součet ukáže patcher, takže si snadno ověříš, že vyšel správný profil.

**Co je vyzkoušené:** SSB optimized je na rádiu ověřený, i s filtry pro široké SSB. Oba CW profily jsou vyzkoušené jen v dřívějším DSP bez širokých filtrů a jejich přínos pro příjem telegrafie zatím nikdo neposoudil. Jestli jezdíš CW, budu rád za [zkušenost v Issues](https://github.com/ok2ham/OK2HAM-FT991A/issues).

## Jak ji získat

Profil si vybereš v [patcheru](https://ok2ham.cz/ft991a_patcher.html) a dostaneš ho v ZIPu s celou sestavou. Tlačítka a postup jsou na stránce [Jak sestavu získat a nahrát](nahrani.md#1-dsp).

Když chceš později jiný profil, nahraj jen nové DSP. Reset kvůli tomu potřeba není. **Na rádiu nepoznáš, který profil v něm je,** tak si ho poznamenej.

Podrobný popis s tabulkou koeficientů je v článku [Experimentální FW pro FT991A II](https://ok2ham.cz/novinky/74-experimentalni-fw-pro-ft991a-ii).
