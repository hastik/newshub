---
title: "Order Batching in Order Picking Warehouses: A Survey of Solution Approaches"
url: https://doi.org/10.1007/978-1-4471-2274-6_6
authors: S. Henn, S. Koch, G. Wäscher
year: 2012
venue: Warehousing in the Global Supply Chain (Springer), ch. 6 (OA working paper 01/2011, OVGU Magdeburg)
added: 2026-12-21
category: studie
tags: [studie, picking, produktivita, e-commerce]
queue_n: 19
---

# Order Batching in Order Picking Warehouses: přehled řešení

## Co se zkoumalo a v jakém prostředí
Přehledová studie (survey) o **dávkování objednávek (order batching)** v ručních skladech typu picker-to-parts: jak seskupit zákaznické objednávky do pickovacích tras tak, aby byla celková doba/délka chůze co nejkratší. Autoři vycházejí z toho, že podle de Kostera et al. (2007) je v západní Evropě přes 80 % pickovacích systémů nízkoúrovňových picker-to-parts. Nejde o jedno měření, ale o shrnutí desítek studií na modelových skladech (typicky 40–1 250 skladových pozic). Pozor: dostupná je pracovní verze (Working Paper č. 01/2011, Univerzita Magdeburg); kapitola v Springeru (2012) může mít drobné rozdíly.

## Metoda – jak to funguje
- **Problém:** množina objednávek, kapacita pickovacího zařízení C (vozík) a daná routing strategie (S-shape, largest gap…). Vybírá se rozdělení objednávek do dávek tak, aby součet délek tras všech dávek byl minimální a kapacita dávky nebyla překročena. Alternativou je cíl minimalizovat nejdelší čas dávky (wave picking, více pickerů paralelně).
- **Statické vs. dynamické dávkování:** statické = všechny objednávky známe předem; dynamické (on-line) = objednávky přicházejí průběžně.
- **Konstruktivní heuristiky:**
  - *Priority rules* (např. FCFS, space-filling curves) – jednoduché, nejslabší.
  - *Seed algoritmy:* 1) vyber „seed" objednávku (např. s nejvíce uličkami, nejdelší cestou), 2) přidávej objednávky podle pravidla podobnosti (congruency), např. nejmenší počet dodatečných uliček, dokud se vejde kapacita; pak nová dávka.
  - *Savings algoritmy (Clarke & Wright):* pro každou dvojici objednávek se spočte úspora trasy, když se vezmou společně; páry se slučují od největší úspory. Varianta C&W(ii) úspory přepočítává po každém sloučení.
  - *Metaheuristiky:* lokální prohledávání, tabu search, VNS, iterated local search, genetické algoritmy, mravenčí kolonie – lepší výsledek za cenu výpočtu.
- **Dynamické dávkování – time window batching:** buď *variable* (picker čeká na určitý počet objednávek), nebo *fixed* (všechny objednávky v časovém okně se dávkují společně). Cílem je minimální průměrná doba průchodu objednávky. Existuje optimální velikost dávky/délka okna – příliš malá dávka zvyšuje chůzi, příliš velká zvyšuje čekání.

## Klíčová čísla (všechna z přehledu, pocházejí z různých původních studií a různých nastavení)
- Picking tvoří podle citovaných zdrojů až 50 % (Frazelle 2002) a odhady až 60 % a 65 % (Drury, Coyle) provozních nákladů skladu.
- Nejlepší seed algoritmy vs. FCFS (de Koster et al. 1999b): zkrácení tras o 19,7 % (malý sklad) až 7,5 % (velký sklad).
- C&W(ii) vs. FCFS: u malého skladu o více než 20 % kratší trasy; u většího skladu je lepší nejlepší seed algoritmus. C&W(ii) ale potřebuje cca 10× víc výpočtu než jiné savings varianty a 100–200× víc než seed algoritmy.
- Henn et al. (2010), sklad s 900 pozicemi, class-based poptávka: C&W(ii) −17 % oproti FCFS; ILS a RBAS cca −20 %; rozdíl mezi nimi pod 1 %.
- Henn & Wäscher (2010): nejlepší tabu search / ABHC varianty zlepšují C&W(ii) o 4,1 % a 4,6 %.
- Albareda-Sambola et al. (2009): VNS zlepšuje FCFS v průměru o 19 %. Hsu et al. (2005): genetický algoritmus až o 31 %.
- Bozer & Kile (2008) – normalized savings: 11 % nad dolní mezí (max. 25 objednávek).
- Wave picking (Gademann et al. 2001): problém je NP-úplný; branch-and-bound vyřešil všechny instance do 24 objednávek, větší jen částečně (limit 600 s); 2-opt heuristika dává časy blízké optimu.
- Autoři sami upozorňují: výsledky nelze mezi studiemi přímo srovnávat (jiné sklady, routing, kapacity) a komplexní srovnávací studie chybí.

## Co je přenositelné na Notino a jak to otestovat
- Notino má hodně malých objednávek a mnoho drobných SKU – přesně tam batching typicky přináší největší efekt (sdílené cesty uličkami). Použití je ale závislé na tom, kolik se v automatizovaném skladu stále pickuje ručně a zda jde o picker-to-parts zónu.
- **Test:** vzít historická data objednávek (např. týden), simulovat trasy při stávajícím pravidlu (FCFS/vlny ve WMS) vs. seed a savings algoritmus s vaším skutečným routingem a kapacitou vozíku/boxu. Měřit celkovou délku tras, počet tras a – důležité – průměrnou dobu průchodu objednávky.
- Pro průběžně přicházející e-shop objednávky jde o **dynamické dávkování**: porovnat několik délek fixního časového okna (např. varianty okna) a najít optimum mezi chůzí a čekáním vůči cut-off časům dopravců. Konkrétní hodnoty okna ze studie vzít nelze, závisí na datech.
- Pilot: jedna zóna/směna, A/B proti stávajícímu postupu, KPI: pick/hod, doba průchodu, podíl objednávek stihnutých před cut-offem.
- U automatizovaných zón (G2P, AS/RS) tato studie neplatí přímo – řeší ruční picker-to-parts.

## Limity a upozornění
- Jde o přehled z roku 2011 (pracovní verze); novější práce (např. kombinace batchingu s routingem, put-wally, AMR) nezahrnuje.
- Čísla pocházejí z různých simulací v malých/středních modelových skladech (do cca 1 250 pozic, často max. desítky objednávek), bez kongescí v uličkách (model předpokládá, že se pickeři neblokují).
- Chybí srovnání v prostředí s mnoha pickery a reálnými dynamickými daty; ověřte si na vlastních datech.
- Zdroj je čtený z open-access pracovní verze, ne z knižní kapitoly.

## Odkaz
https://doi.org/10.1007/978-1-4471-2274-6_6 (OA pracovní verze: http://www.fww.ovgu.de/fww_media/femm/femm_2011/2011_01.pdf)
