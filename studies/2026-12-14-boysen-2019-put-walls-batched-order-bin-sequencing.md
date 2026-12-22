---
title: "Manual order consolidation with put walls: the batched order bin sequencing problem"
url: https://doi.org/10.1007/s13676-018-0116-0
authors: "N. Boysen, K. Stephan, F. Weidinger"
year: 2019
venue: "EURO Journal on Transportation and Logistics 8(2)"
added: 2026-12-14
category: studie
tags: [studie, picking, e-commerce, baleni, produktivita, wms, as-rs]
queue_n: 18
---

# Studie týdne: Manual order consolidation with put walls: the batched order bin sequencing problem
**N. Boysen, K. Stephan, F. Weidinger, 2019, EURO Journal on Transportation and Logistics 8(2), s. 169–193** (položka #18 z fronty)

Co jsem přeskočil a proč:
- **#2, #4, #6–#9, #12–#14:** podle OpenAlex jsou dnes pořád uzavřené.
- **#16** (Boysen, Briskorn & Emde 2017, roboti Kiva): taky uzavřená. RePEc a TU Darmstadt mají jen záznam bez PDF.
- **#17** (WERC DC Measures): placený report.

Všechny zůstávají jako `todo`. #18 je v Gold open access (CC BY-NC-ND) a přečetl jsem celé PDF.

## Co studie zkoumá a v jakém prostředí
- **Proces:** e-shop pickuje v dávkách nebo po zónách do přepravek (binů). Přepravky čekají v meziskladu, typicky v AS/RS, dokud není celá dávka hotová. Pak jdou po dopravníku na **put wall**. Tam „putter“ naskenuje kus po kusu a podle put-to-light ho vloží do přihrádky dané objednávky. Z druhé strany stěny balič vybírá hotové objednávky a balí je.
- **Otázka:** v jakém pořadí pouštět přepravky dávky z meziskladu, aby se objednávky ve stěně co nejdřív zkompletovaly a balič nečekal. Podle autorů se v praxi pouští v náhodném pořadí.
- **Prostředí:** autoři uvádějí, že put walls viděli u Amazonu (Poznaň, Bad Hersfeld) a u Zalanda (Erfurt). Studie ale **nepracuje s reálnými daty skladu**. Instance jsou generované s parametry „podle osobních informací od praktiků“.
- **Velikost instancí:** malé 12 objednávek / 24 přepravek, velké 20 objednávek / 40 přepravek. Objednávka leží v průměru ve 2,3 přepravkách (směrodatná odchylka 0,5 / 1,5 / 2,5). Každá objednávka má v přepravce 1–3 kusy. Sken a vložení trvá 4 s na kus. Na každé nastavení je 25 instancí, tedy 75 malých a 75 velkých.

## Metoda (jak to použít)
**Cíl (BOBS):** minimalizovat součet časů dokončení objednávek ve stěně. Objednávka je hotová, až je zpracovaná poslední přepravka, která pro ni něco obsahuje. Čas zpracování přepravky je úměrný počtu kusů v ní. Úloha je silně NP-těžká, i když mají všechny přepravky stejný čas.

**Greedy heuristika (doporučená pro praxi, zobecnění pravidla SPT):**
1. Pro každou ještě nehotovou objednávku sečti čas zbývajících přepravek, které pro ni ještě nebyly zařazené.
2. Vyber objednávku s nejkratším zbývajícím časem. Při shodě rozhoduje nižší index.
3. Zařaď do sekvence všechny její zbývající přepravky. Objednávku označ jako hotovou.
4. Opakuj, dokud nejsou zařazené všechny přepravky.

Ve sdíleném příkladu (4 objednávky, 5 přepravek) dala náhodná varianta Z = 39 a greedy Z = 34, což je zároveň optimum.

**Exaktní a silnější metody:**
- MIP model.
- Omezené dynamické programování (Held–Karp, plánuje se odzadu). Horní mez dává greedy, dolní mez relaxace na disjunktní objednávky.
- Iterativní beam search (IBS) nad stejným DP.

**Jak to ověřit:** simulace jednoho puttera a 1–10 baličů. Každý běh má 21 dávek (první je zahřívací) a výsledky jsou průměrem ze 100 instancí.

## Klíčová čísla
- **Malé instance:**
  - Omezené DP našlo optimum u všech 75 instancí, průměrně za 5,06 s.
  - Gurobi s limitem 600 s našel optimum jen u 15 ze 75 (20 %), s průměrnou mezerou 1,23 %.
  - IBS našel všech 75 optim, průměrně za 0,48 s.
  - Greedy měl průměrnou mezeru 1,02 % (optimum u 35 ze 75) a čas pod 0,00001 s.
- **Velké instance:** DP i Gurobi došla paměť. Greedy je v průměru 1,43 % od nejlepšího řešení, které IBS našel za zhruba 3 800 s.
- **Simulace (výchozí nastavení: 1 balič, 20 s na balení objednávky), greedy vs. náhodné pořadí:**
  - nečinnost puttera 6,42 % vs. 20,56 % makespanu (−68,77 %),
  - nečinnost baliče 5,02 % vs. 18,65 % (−73,08 % podle tabulky; v textu je překlep 73,8 %),
  - průměrný makespan dávky 422,1 s vs. 493,0 s (−14,38 %), p < 0,000001.
- **Teoretická dolní mez makespanu je 416,2 s.** Optimalizované pořadí je od ní 1,4 %, náhodné 18,5 %.
- **Přínos se projeví jen v „koridoru“ 15–30 s balení na objednávku.** Při 8 s je úzkým hrdlem putter a balič stojí přes polovinu času. Při 60 s je úzkým hrdlem balič. V obou případech pořadí nepomůže.
- **Druhý balič** zkrátí dávku zhruba o 5 %, ale každý balič je pak nečinný v průměru 49,9 % času.
- **Počet přepravek na dávku:** když je jich málo, rozdíl je nulový. Od zhruba 10 přepravek na 20 objednávek optimalizace jasně pomáhá a s dalšími přepravkami přínos roste.
- **Mobilní put walls:** u nich pořadí přepravek nehraje roli, takže optimalizace nemá smysl.

## Co je přenositelné do Notina a jak to otestovat
- **Kdy to dává smysl:** všude, kde se pickuje dávkově nebo zónově do přepravek, ty čekají v bufferu (shuttle, AS/RS, AutoStore, dopravníková smyčka) a konsoliduje se ručně na put wall. Pak je to **čistě softwarová páka bez investice do hardwaru**: WMS nebo orchestrace jen pošle bufferu jiné pořadí výdeje. Jak má Notino konsolidaci nastavenou dnes, nevím, takže to ber jako hypotézu k ověření.
- **Rychlý offline test:**
  1. Z WMS vytáhni historické dávky: přepravky, jejich kusy a objednávky v nich.
  2. Spočítej Z (součet časů dokončení objednávek) pro skutečné pořadí výdeje a pro greedy. Stačí pár desítek řádků v Pythonu nebo SQL.
  3. Pokud přepravky už dnes chodí v nějakém řízeném pořadí, porovnej i to.
- **Než se do toho pustíš, změř vyváženost stanice.** Studie ukazuje, že přínos je jen tehdy, když putter i balič mají podobné tempo. Pokud je úzkým hrdlem balení (velké nebo křehké zásilky, dárkové balení) nebo putter, řeš nejdřív kapacitu, ne pořadí.
- **Pilot:** A/B na jedné put-wall stanici, střídat dny nebo směny. Sledovat nečinnost puttera a baliče a čas dávky ve stěně.
- **Návaznost na velikost přepravek:** z Fig. 7 plyne trade-off. Víc menších přepravek znamená víc chůze při pickingu, ale rychlejší konsolidaci. Hodí se to při ladění batchingu a zón.

## Limity a výhrady
- Data jsou deterministická a syntetická. Nejsou tu manka ani špatně vložené kusy a validace na reálném provozu chybí. Parametry pocházejí od praktiků, ne z měření.
- Dávky jsou malé (20 objednávek, 40 přepravek) a simulace počítá s jedním putterem. Velké stěny s více puttery autoři neřešili.
- Předpokládá se, že buffer umí vydat přepravky v libovolném pořadí a že není úzkým hrdlem. U AutoStore nebo shuttle při špičce to nemusí platit.
- Objednávka se považuje za hotovou až po zpracování celé poslední přepravky (pesimistický předpoklad) a balení se neoptimalizuje přímo, jen přes zástupný cíl.
- U mobilních put walls je přínos nulový. Přímé srovnání pevných a mobilních stěn autoři nechávají na další výzkum.

**Odkaz:** https://doi.org/10.1007/s13676-018-0116-0 (OA PDF: https://www.sciencedirect.com/science/article/pii/S2192437620300315/pdf)
