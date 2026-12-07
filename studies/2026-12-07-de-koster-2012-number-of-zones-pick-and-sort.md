---
title: "Determining the number of zones in a pick-and-sort order picking system"
url: https://doi.org/10.1080/00207543.2010.543941
authors: "R. B. M. de Koster, T. Le-Duc, N. Zaerpour"
year: 2012
venue: "International Journal of Production Research 50(3)"
added: 2026-12-07
category: studie
tags: [studie, picking, e-commerce, produktivita, wms, baleni]
queue_n: 15
---

# Studie týdne: Determining the number of zones in a pick-and-sort order picking system
**R. de Koster, T. Le-Duc, N. Zaerpour, 2012, International Journal of Production Research 50(3)** (položka #15 z fronty)

Přeskočil jsem #2, #4 a #6–#9, protože u nich jsem volný plný text nenašel ani v minulých týdnech. Nově jsem přeskočil i tyto tři:
- **#12** (Ratliff & Rosenthal 1983): podle Unpaywall/OpenAlex je uzavřená. PDF od autora je jen na ResearchGate, který se mi nepodařilo načíst.
- **#13** (Gong & de Koster 2008): podle OpenAlex je uzavřená. EUR Pure a HAL mají jen záznam bez PDF.
- **#14** (Weidinger & Boysen 2018): podle OpenAlex je uzavřená.

Všechny tři zůstávají jako `todo`. #15 je volně na HAL jako autorský rukopis po recenzi (verze R1 z 2. 11. 2010) a přečetl jsem ho celý. Vydaná verze se v detailech může lišit.

## Co studie zkoumá a v jakém prostředí
- **Systém:** ruční pick-and-sort se synchronizovaným zónováním. Dávka objednávek se rozdělí podle zón. Každý picker pickuje jen ve své zóně a položky dává na dopravník. Na balení se objednávka sortuje a balí, až když je kompletní. Neúplné objednávky čekají v bufferu.
- **Otázka:** kolik zón (tedy kolik uliček na zónu) zvolit, aby byl celkový čas dokončení dávky (picking + balení) co nejkratší.
- **Kompromis:** víc zón znamená kratší trasy. Objednávky se ale rozpadnou do víc zón, později se kompletují a na konci se na balení nahromadí víc objednávek.
- **Data:** případová studie z DC Wehkampu (velký nizozemský online retailer):
  - asi 25 000 objednávek denně, v průměru 1,6 položky (SKU) a 2,3 kusu na objednávku,
  - dávky po zhruba 1 000 položkách,
  - 36 uliček, 18 pickerů, vozík na zhruba 40 položek, S-shape routing.
- **Parametry modelu (Table 1):**
  - délka uličky 60 s, přejezd mezi uličkami 5 s,
  - setup trasy 180 s, pick 5 s na položku,
  - rychlost balení 8 / 3 / 1 / 0,5 objednávky za minutu pro objednávky s 1,6 / 5 / 10 / 20 položkami.
- **Scénáře:** 96 (6 zónových schémat × 4 velikosti pick listu (10/20/30/40) × 4 velikosti objednávky). Každý scénář má 10 náhodně vygenerovaných dávek s rovnoměrným rozložením lokací.

## Metoda (jak ji použít)
1. **Zónová schémata:** vypíšete jen rovnoměrná dělení. U 36 uliček a 18 lidí je to 1/2/3/6/9/18 zón (36/18/12/6/4/2 uliček a 18/9/6/3/2/1 pickerů na zónu).
2. **Čas trasy T(q, a)** pro q položek v zóně s a uličkami. Při náhodném skladování a S-shape se dá spočítat uzavřeným vzorcem (Appendix A). Vzorec sčítá:
   - chůzi v uličkách: L·a·[1 − (1 − 1/a)^q], tedy pravděpodobnost, že ulička obsahuje pick,
   - chůzi napříč uličkami tam a zpět,
   - korekci, když je navštívených uliček lichý počet a picker se vrací,
   - setup a čas pickování q/rpi.

   Tabulka v Appendix C uvádí třeba pro 40 položek 48,21 min při 1 zóně a 20,17 min při 18 zónách.
3. **Přiřazení položek k trasám (MILP):** pro každé schéma se rozhodne, která položka jde do které trasy (periody). Kapacita je q × počet pickerů v zóně za periodu. Model sleduje, kolik objednávek je po každé periodě kompletních, kolik se jich zabalí (limit P = ⌊(T + tc)·rpa⌋) a kolik čeká.
   - Cíl je minimalizovat počet nezabalených kompletních objednávek po poslední periodě. Celkový čas je ψ = (τ−1)(T(q,a)+tc) + (T(qM,a)+tc) + UCO_τ/rpa.
   - Intuice: pickovat tak, aby v každé vlně dorazily na balení **celé** objednávky, ne jejich kusy.
   - Problém je silně NP-úplný (redukce na 3-partition).
4. **Výběr schématu:** spočítáte ψ pro každé schéma a vyberete minimum. Stejným výčtem se dá hledat i **nejmenší počet pickerů** pro zadaný limit ψmax. Příklad z článku: při ψmax = 120 min, 10 položkách na objednávku a pick listu 20 vyjde 6 zón po 3 pickerech.

## Klíčová čísla
- **Wehkamp dnes** (1,6 položky na objednávku, pick list 40): nejkratší čas mají **18 zón** (102,73 min), 9 zón 103,66 min, 1 zóna 116,09 min. Firma tedy už měla optimum, ke kterému došla experimentováním. Podle mého výpočtu je to o 11,5 % lépe než jedna zóna.
- **Velikost pick listu** je pro dané zóny a objednávky konvexní: nejdřív čas klesá, pak roste.
  - U malých objednávek a 18 zón dává pick list 20 čas 97,00 min oproti 102,73 min u 40. Podle mého výpočtu je to o 5,6 % méně.
  - Nejhorší je skoro vždy pick list 10: velké zdržení na konsolidaci.
- **Počet zón není konvexní.** Příklad: objednávky po 5 položkách, pick list 10 → 6 zón 106,48 / 9 zón 112,72 / 18 zón 99,71 min. Je tedy potřeba projít všechna schémata, lokální hledání nestačí.
- **Velké objednávky mění optimum.** Při 10 a 20 položkách na objednávku vychází nejlépe **6 zón** (průměr 120,14 a 124,49 min) místo 18. U 1,6 a 5 položek vede 18 zón (průměr 101,70 a 90,47 min).
- **Výpočetní náročnost:**
  - 6 zón, 1 000 položek a 4 periody se vyřešily optimálně za zhruba 15 s (LINGO 8).
  - Se 7 periodami výpočet trval přes 41 h.
  - Optima pro všech 10 běhů se našla v 72 z 96 scénářů. U zbytku se výpočet zastavil po zhruba 5 min s mezerou k dolní mezi v průměru pod 5 %, nejvýš 10 %.
- **Skladovací politika (Table 4):** při 2 uličkách na zónu a pick listech ≥ 10 nepřineslo class-based skladování (ABC 10/30/60 % místa, 60/30/10 % picků) proti náhodnému žádnou výhodu. U větších zón pomohlo jen někdy.

## Co je přenositelné do Notina a jak to otestovat
- **Hlavní myšlenka:** zóny nejsou jen otázka chůze. Rozhoduje kompromis mezi chůzí a konsolidací, tedy kolik rozpracovaných objednávek čeká na put wallu nebo sorteru. Notino má hodně malých objednávek, hodně malých SKU a sortaci, takže je to přesně jeho situace. Změna zón a velikosti pick listu přitom podle autorů nic nestojí, jde jen o nastavení WMS.
- **Test na datech (bez zásahu do provozu):**
  1. Vezměte reálné dávky nebo vlny z WMS (lokace a objednávka pro každý řádek) a parametry layoutu: délku uličky, rozteč, časy setupu a picku, rychlost balení.
  2. Spočítejte T(q,a) vzorcem z Appendix A, nebo lépe z reálných tras.
  3. Pro každé možné dělení zón a pick listy 10–40 vyřešte přiřazení k trasám. Na malé instance stačí MILP (HiGHS / OR-Tools). Na velké jednoduchá heuristika „pickuj nejdřív objednávky, které se dají dokončit“.
  4. Porovnejte ψ se současným nastavením.
- **Ověření v praxi:** A/B mezi směnami (velikost pick listu nebo počet zón). Měřte dobu dokončení vlny, frontu na put wallu a pick rate.
- **Pro automatizační projekt:** stejný problém konsolidace nastane, když se objednávka skládá z víc zdrojů (G2P/AS-RS a ruční zóna nebo víc stanic). Autoři ale počítali jen s identickými zónami, takže u nevyvážených zdrojů bude realita horší, než model ukáže.
- **Notino podle velikosti objednávky:** Notino má malé objednávky, a tam studie favorizuje jemné zóny. U velkých B2B nebo velkoobchodních objednávek může být lepší hrubší zónování. Stojí za to segmentovat vlny podle velikosti objednávky.

## Omezení
- Zóny jsou identické a stejně obsazené. U nevyvážených zón dává model podle autorů optimistický odhad.
- Model počítá s náhodným skladováním, S-shape routingem, synchronizovanými trasami a deterministickými časy. Nezahrnuje kongesci v uličkách ani limit bufferu a rychlost balení je konstantní.
- Dávky jsou náhodně generované s rovnoměrným rozložením lokací i objednávek, ne reálné objednávky Wehkampu. Jen parametry jsou z provozu.
- Neřeší se dynamické nebo průběžné uvolňování objednávek. Dávka se vždy dokončí celá.
- U větších instancí MILP rychle přestává stačit. Lagrangeovu relaxaci autoři jen navrhují, netestují ji.
- Jde o rukopis R1 z HAL, ne o finální vydanou verzi. Čísla v tabulkách se ve vydané verzi mohou drobně lišit.

## Odkaz
- DOI: https://doi.org/10.1080/00207543.2010.543941
- Volný rukopis: https://hal.science/hal-00711443
