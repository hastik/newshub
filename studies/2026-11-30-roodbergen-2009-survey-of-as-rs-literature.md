---
title: "A survey of literature on automated storage and retrieval systems"
url: https://doi.org/10.1016/j.ejor.2008.01.038
authors: "K. J. Roodbergen, I. F. A. Vis"
year: 2009
venue: "European Journal of Operational Research 194(2), 343–362"
added: 2026-11-30
category: studie
tags: [studie, as-rs, automatizace-skladu, goods-to-person, slotting, produktivita]
queue_n: 11
---

# Studie týdne: A survey of literature on automated storage and retrieval systems
**K. J. Roodbergen, I. F. A. Vis, 2009, European Journal of Operational Research 194(2), 343–362** (položka #11 z fronty)

Znovu jsem přeskočil #2, #4, #6, #7, #8 a #9. U nich jsem v minulých týdnech volný plný text nenašel (paywall, nebo repozitáře jen se záznamem bez PDF) a nic se nezměnilo, takže zůstávají jako `todo`. #11 je volně v repozitáři Erasmus University (EUR Pure, verze „article in press“) a přečetl jsem ji celou.

## Co studie zkoumá a v jakém prostředí
Jde o přehledový článek (invited review), ne o experiment. Shrnuje asi 30 let výzkumu automatizovaných regálových systémů (AS/RS) ve výrobě i v distribuci. Autoři o něm píšou jako o prvním přehledu za víc než 10 let, který se věnuje jen AS/RS, a o prvním, který pokrývá všechna rozhodnutí o návrhu i řízení. Za základ AS/RS považují regály, jeřáby (S/R machine) v uličkách, I/O body a případně pickovací místa. Studie nemá vlastní data. Čísla v ní pocházejí z citovaných prací.

**Typy systémů (klasifikace z Fig. 1):**
- jeřáb vázaný na uličku (aisle-captive), nebo jeřáb, který může uličku měnit;
- jeřáb s jedním místem (single shuttle), nebo se dvěma a více (dual/multi-shuttle);
- regál jednohloubkový nebo dvouhloubkový, pevný, pojízdný nebo rotační (karusel);
- unit-load (palety) nebo bedny (miniload);
- picking s člověkem na jeřábu (person-on-board), nebo **end-of-aisle**, kdy jeřáb přiveze bednu k pracovišti, picker vezme kusy a bedna se vrátí do regálu (to je princip goods-to-person);
- zmíněny jsou i autonomous vehicle S/R systémy, kde vozíky jezdí vodorovně a výtahy svisle (předchůdce dnešních shuttle systémů).

## Metoda: jak strukturovat rozhodování o AS/RS
Hlavní přínos je **mapa rozhodnutí** (Table 1). Dá se použít jako checklist při výběru a konfiguraci automatizace:
1. **Volba typu systému.** Autoři konstatují, že výzkumu, který by pomohl vybrat nejlepší typ, je málo.
2. **Konfigurace:** počet uliček, výška a délka regálů, stejně velké nebo modulární pozice, počet a umístění I/O bodů, buffer na I/O, počet jeřábů na uličku, počet pickerů na uličku.
3. **Storage assignment:** pravidlo ukládání, počet tříd a jejich umístění.
4. **Batching:** statický nebo dynamický, velikost dávky (podle kapacity nebo času), pravidlo přiřazení objednávek, omezení (due dates).
5. **Sekvencování:** single nebo dual command, blokové nebo dynamické plánování, metoda sekvencování.
6. **Dwell point:** kde parkuje nečinný jeřáb, staticky nebo dynamicky.
7. **Měření výkonu** napříč tím vším: čas jízdy na požadavek, počet požadavků za hodinu, celkový čas na sadu požadavků, čekání jeřábů, čekání zboží a délka front.

**Klíčové mechanismy:**
- **Doba jízdy = max(vodorovná, svislá).** Jeřáb jede oběma směry naráz (Chebyshevova metrika). Regál „square-in-time“ má stejný čas na nejvyšší patro jako do nejvzdálenějšího sloupce. Bozer a White (1984) zavádějí tvarový faktor b = min(t_h/T, t_v/T), kde T = max(t_h, t_v). Při dané kapacitě je počet uliček × výška × délka konstantní: víc uliček znamená kratší a nižší regály, rychlejší odezvu, ale víc jeřábů a vyšší investici.
- **Single vs. dual command.** Single cycle je jedno uskladnění nebo jeden výdej a návrat na I/O. Dual cycle spojí uskladnění a výdej do jedné jízdy (cesta naprázdno mezi nimi je „interleaving“), takže celkový čas klesá. Hybrid „dual, kdykoli to jde, jinak single“ dává podle Eben-Chaime a Pliskina stabilnější fronty a vystačí s méně jeřáby.
- **Pět pravidel ukládání:** dedicated, random, closest open location, full-turnover (podle obrátky) a class-based (ABC). **COI (cube-per-order index)** = potřebný prostor / počet požadavků za období. Nejnižší COI jde nejblíž k I/O. Class-based je kompromis: rychloobrátkové zboží je blízko I/O, uvnitř třídy se ukládá náhodně, takže je menší nárok na prostor i na přeskladňování.
- **Batching (Fig. 4):** vyber seed objednávku, přidávej podobné objednávky (nejvíc společných lokací nebo geometrická podobnost) a zastav, až narazíš na kapacitu nebo čas. Objednávka se mezi dávky nedělí. Problém je NP-těžký, proto se používají heuristiky.
- **Sekvencování výdejů:** blokové (vezmi blok nejurgentnějších, seřaď, odbav) je jednodušší a průhlednější. Dynamické přeplánovává celou frontu při každém novém požadavku. Nearest-neighbour páruje uskladnění a výdej s nejkratší cestou mezi nimi. U miniloadu se každý výdej později mění v uskladnění (bedna se vrací), takže stačí plánovat frontu výdejů tak, aby po sobě šly blízké lokace.

## Klíčová čísla a závěry (vše z textu studie, převzato z citovaných prací)
- Investice: přibližně **$634 000 za jednouličkový AS/RS** a přibližně **$103 000 za řídicí systém** (Zollinger 1999).
- Rychlosti jeřábu: vodorovně **až 3**, svisle **až 0,75** (Tompkins a kol. 2003; v textu je jednotka chybně uvedena jako „m2“, zjevně jde o m/s).
- Class-based storage: **méně než 10 tříd** stačí na většinu úspory času jízdy oproti full-turnover. V praxi se často používají **3 třídy** (Rosenblatt a Eynan 1989, Eynan a Rosenblatt 1994).
- Zóny ve tvaru L s hranicemi square-in-time jsou **optimální** pro single command ve square-in-time regálu (Hausman a kol. 1976) a **blízko optima** pro dual command (Graves a kol. 1977).
- Parkování u vstupu (input station) je optimální dwell point, pokud je pravděpodobnost, že první požadavek po nečinnosti bude uskladnění, **alespoň 1/2** (Park 1991).
- Optimální návrh podle Rosenblatta a kol. (1993) potřebuje **méně jeřábů než uliček**. Jeřáb pro víc uliček se vyplatí při nízkém počtu požadavků (Hwang a Ko 1988).
- I/O bod **uprostřed uličky** místo na konci dal vyšší propustnost (Randhawa a Shroff 1995, šest layoutů, omezený počet experimentů). Dva I/O body na uličku zkrátily round-trip i průběžné časy (Randhawa a kol. 1991).
- Nearest-neighbour dává nižší průměrný cyklus než FCFS a dlouhodobě vychází lépe než shortest leg (Han a kol. 1987). V kombinaci s class-based storage výrazně šetří interleaving (Eynan a Rosenblatt 1993).
- Srovnání batchingových heuristik (Pan a Liu 1995): **42 experimentů po 30 objednávkách**. Výběr pravidla ovlivňuje hlavně kapacita jeřábu. Doporučena je heuristika Hwang a Lee (1988).
- Dynamická storage policy podle predikce sortimentu, korelované poptávky a forecastu porazila statický COI (Sadiq a kol. 1996). Tři třídy porazily duration-of-stay jen při malém počtu druhů zboží (Kulturel a kol. 1999).
- Varování z praxe: deterministické modely v náhodném prostředí platí, ale **předpovídané zlepšení bývá větší než skutečné** (Schwarz a kol. 1978). Informace o nadcházejících objednávkách zvýší propustnost **méně, než by člověk čekal** (Hwang a Ha 1991, karusely).
- Propustnost = převrácená hodnota očekávaného času jízdy. Proto jsou modely času jízdy základem návrhu.

## Co je přenositelné do Notina a jak to otestovat
- **Checklist pro RFP a hodnocení dodavatelů.** Table 1 a seznam metrik ze sekce 9 jsou hotová osnova otázek: kolik uliček, jeřábů nebo shuttlů a I/O bodů, jak velké buffery na pracovištích, jaká storage policy a kolik tříd, jestli systém dělá dual command, jak sekvencuje výdeje k pickovací stanici, kam parkuje nečinné stroje. U každého dodavatele chtít doložit čas cyklu a propustnost **včetně akcelerace a decelerace**, ne jen při max rychlosti.
- **Miniload / end-of-aisle je nejbližší analogie pro malé SKU kosmetiky.** Bedna jede k pickerovi a vrací se. Plyne z toho, že picker a stroj na sobě vzájemně závisí: zpoždění jednoho brzdí druhého. Pracovní stanici, frontu beden a buffer je proto potřeba dimenzovat spolu se strojem.
- **ABC uvnitř automatu.** Pro tisíce SKU s dlouhým chvostem: 2–3 třídy podle COI (objem / počet výdejů) a umístění A blízko portu. Test: z historie WMS spočítat COI na SKU, nasimulovat čas jízdy pro random vs. 3 třídy se zjednodušeným Chebyshev modelem (max(vodorovně, svisle), rychlosti od dodavatele) a podívat se, kolik z rozdílu pokryjí už 2–3 třídy.
- **Přeskladnění a pre-positioning v klidových hodinách** (Jaikumar a Solomon 1990; Sadiq a kol. 1996). U sezónních špiček a akcí (Black Friday, Vánoce) se vyplatí podle forecastu přesunout zboží blíž k portům ještě před vlnou. Test: A/B na dvou týdnech s nočním re-slottingem a bez něj, metrika = výdeje za hodinu na port.
- **Sekvencování výdejů a batching** pro konsolidaci e-commerce objednávek. Seed-and-add (Fig. 4) je jednoduchá heuristika, kterou jde prototypovat nad daty objednávek a porovnat s tím, co dělá WMS nebo WCS dodavatele.
- **Realistická očekávání.** Studie připomíná, že modelované úspory bývají v praxi menší. Business case automatizace tedy počítat s rezervou a ověřovat ho simulací na vlastním order profilu, ne na průměrech.

## Limity a výhrady
- Článek je z roku 2009 (přijat v lednu 2008). Moderní shuttle systémy, kompaktní úložiště typu AutoStore a roboty (RMFS) v něm prakticky nejsou. Na ně navazuje přehled Azadeh, de Koster a Roy (2019, #5 z fronty, už zpracovaný).
- Je to přehled: nemá vlastní data a čísla pocházejí z citovaných studií s vlastními předpoklady. Například investiční náklady jsou z roku 1999 a v USD.
- Autoři sami říkají, že většina modelů je **statická** (známé objednávky, pevná poptávka), i když e-commerce s malými internetovými objednávkami a těsnými termíny potřebuje dynamické a stochastické přístupy. Většina prací řeší jednu uličku, jeden I/O bod a jedno nebo dvě rozhodnutí izolovaně. Návaznost na dopravníky a pickovací zónu je skoro neprozkoumaná.
- Chybí modely pro výběr typu AS/RS a statisticky robustní simulace dwell-point pravidel.

**Odkaz:** https://doi.org/10.1016/j.ejor.2008.01.038 · volné PDF (EUR Pure): https://pure.eur.nl/ws/files/46742163/ASurveyofLiterature_2008.pdf
