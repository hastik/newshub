---
title: "Development of a framework for the design of autonomous vehicle storage and retrieval systems"
url: https://doi.org/10.1080/00207543.2013.778430
authors: G. Marchet, M. Melacini, S. Perotti, E. Tappia
year: 2013
venue: International Journal of Production Research 51(14) (OA accepted manuscript, POLIMI re.public)
added: 2026-12-28
category: studie
tags: [studie, as-rs, automatizace-skladu, produktivita]
queue_n: 21
---

# Marchet et al. (2013): Jak navrhnout shuttle sklad na bedny (AVS/RS „tier captive")

## Co se zkoumalo a v jakém prostředí
- **Systém:** AVS/RS (autonomous vehicle storage and retrieval system) – shuttle systém, kde se vozíky pohybují vodorovně po kolejnicích v regálu a svislý pohyb zajišťuje výtah na čele uličky. Studie se zaměřuje na konfiguraci **„tier captive"** (každý vozík je trvale v jednom patře jedné uličky, jeden výtah na uličku) s **bednou (tote)** jako manipulační jednotkou. Autoři ji volí, protože je častější ve skladech s malými jednotkami a vysokou propustností; dosavadní literatura řešila hlavně „tier to tier" s paletami.
- **Cíl:** pochopit hlavní kompromisy návrhu (počet uliček A, pater T, sloupců C) a dát návrhářům **postup, jak najít nejlevnější konfiguraci regálu**, která splní kapacitu, propustnost a servis (průběžný čas).
- **Data a měřítko:**
  - Simulace v Arena 13.0: 10 000 skladových pozic, 9 konfigurací regálu (T = 8/10/12 × A = 4/8/16), 5 úrovní poptávky na uličku (100–1 000 vyskladnění/h) → 45 experimentů; každý běh 48 h, 20 replikací, warm-up v průměru 3 h.
  - Ověření na reálném provozu: distribuční centrum oděvního retailera ve Velké Británii, systém dodal Knapp; AVS/RS tam slouží jako **buffer hotových zákaznických krabic před expedicí**. 64 konfigurací × 9 scénářů = 576 experimentů.

## Metoda – jak to funguje
**1) KPI.** Průběžný čas (flow time) = čekání na vozík + doba cyklu; doba cyklu zahrnuje jízdu vozíku, odložení do „buffer out", čekání na výtah a jízdu výtahu k I/O bodu. Propustnost nejde u tier-captive spočítat jako 1/doba cyklu, protože jsou tu dva zdroje – **úzké hrdlo je buď výtah, nebo vozíky**.

**2) Odhad propustnosti uličky (analyticky).** Doba cyklu vozíku = jízda do středu uličky a zpět průměrnou rychlostí + pevné časy (rozjezd/brzdění, naložení/vyložení). Kapacita vozíků v uličce ≈ T × 3600 / cyklus vozíku; kapacita výtahu ≈ 3600 / cyklus výtahu (k průměrnému patru a zpět). **Propustnost uličky = minimum z obou**, propustnost systému = A × propustnost uličky. (Rovnice 4–9; ve volně dostupném preprintu jsou vzorce v textu částečně rozbité, logika je ale jasná a sedí s tabulkou 2.)

**3) Nákladový model (roční náklad AC).** AC = (náklad výtahu + náklad vozíku × T) × A + náklad pozice × (2·T·A·C) + cena plochy × plocha. Závěr: při dané kapacitě je nejdražší proměnná **počet uliček** → nejdřív minimalizovat A, pak maximalizovat délku uličky, aby bylo méně vozíků.

**4) Návrhový postup (framework, 6 kroků):**
1. Velikost pozice podle produktu a technologie vozíku.
2. Výchozí řešení = nejlevnější splňující kapacitu: Tmax = výška/výška pozice, Cmax = délka/šířka pozice, Amin = ⌈n / (2·Tmax·Cmax)⌉, pak T a C dopočítat tak, aby se nepředimenzovalo.
3. Spočítat očekávanou propustnost a porovnat s **cílem = požadavek / 0,9** (rezerva na vytížení zdrojů max. 90 %).
4. Pokud vyhovuje → konec: spočítat AC a průběžný čas simulací.
5. Pokud ne a **úzkým hrdlem je výtah → přidat uličku** (A+1), přepočítat T a C, zpět na krok 3.
6. Pokud jsou **úzkým hrdlem vozíky → přidat patro** (T+1, kratší ulička, víc vozíků); je-li už T = Tmax, jít na krok 5.

Po nalezení konfigurace se doladí simulací (např. jiné řídicí politiky).

## Klíčová čísla a výsledky
- **Pravidlo 0,9:** při vytížení vozíků i výtahů pod 0,9 jsou čekací časy nízké a průběžný čas je jen o málo delší než doba cyklu; nad 0,9 výkon výrazně padá. Příklad: experiment 22 – průběžný čas 133,27 s = 74,61 s čekání na vozík + 58,66 s cyklus (z toho 2,26 s čekání na výtah).
- **Kolaps při přetížení:** čekání na vozík bylo 1,28–45,50 s při nízké poptávce (exp. 10–18), ale 8,10 s až 17 534 s při vysoké (exp. 37–45).
- **Vysoký regál ≠ nejvyšší výkon:** u vysokých regálů bývá hrdlem výtah, u nízkých (dlouhé uličky) vozíky. Při A = 4 výkon uličky s výškou roste (ETHA 459 → 692 → 769 vyskladnění/h pro T = 8/10/12), při A = 16 klesá (901 → 829 → 769), protože hrdlem je výtah.
- **Rack je drahý:** podle dodavatelů tvoří regál obvykle **více než 25 % investice** (kvůli kolejnicím pro vozíky).
- **Jednotkové náklady použité v případové studii:** vozík 10 000 €, výtah 50 000 €, pozice 30 €, plocha 50 €/m²/rok; 10 let životnosti, úrok 10 %.
- **Případová studie (Knapp, UK):** požadavek 9 500 pozic, 4 000 vyskladnění/h ve špičce (průměr 3 000 stačí), průběžný čas < 5 min; pozice 0,6 × 0,7 m, max. výška 11 m (Tmax = 15), max. délka 40 m (Cmax = 66).
  - Výchozí řešení frameworku: A = 5, T = 15, C = 64 → jen 3 678 vyskladnění/h oproti cíli 4 000/0,9 = 4 445, průběžný čas 1,95 h → nevyhovuje, hrdlem výtah.
  - Krok „přidej uličku": **A = 6, T = 12, C = 66** → 4 847 vyskladnění/h, průběžný čas 76,88 s (1,28 min), cyklus 0,81 min, vytížení vozíků 0,57 a výtahů 0,82, **AC 237 595 €**. To je přesně konfigurace, kterou dodavatel v provozu skutečně postavil.
  - Pro srovnání: 6 uliček s plnou výškou (T = 15) vychází na 262 619 €/rok, 7 uliček × 12 pater na 266 221 €/rok – plné využití výšky haly tedy není nejlevnější.
- **Ve všech 576 experimentech** framework našel optimální (nejlevnější vyhovující) konfiguraci a musel posoudit jen 1 až 8 variant (místo 64).
- **Návrhové pravidlo:** u tier-captive vychází lépe **méně delších uliček**, zatímco u tier-to-tier literatura doporučuje více krátkých.

## Co je přenositelné do Notina a jak to otestovat
- **Kontrola nabídek dodavatelů automatizace.** U shuttle / goods-to-person systémů na bedny (malé kosmetické SKU) je to rychlý „sanity check": z rychlostí vozíku a výtahu, pevných časů a rozměrů pozice si spočítáte kapacitu vozíků a výtahu na uličku, zjistíte, kde je hrdlo, a ověříte, jestli navržený počet uliček a pater dává smysl. *Test:* jednoduchá tabulka (Excel/Alpine prototyp) s rovnicemi z bodu 2 a 3; nakrmit ji parametry z nabídky a porovnat s propustností, kterou dodavatel slibuje.
- **Plánovat na 90 % vytížení, ne na 100 %.** Cílová propustnost = špičkový požadavek / 0,9. Použitelné i pro dimenzování pickovacích stanic nebo sortace. *Test:* z logů existující automatizace (pokud jsou k dispozici) vynést průběžný čas vs. vytížení zdroje po hodinách a zjistit, kde se láme křivka.
- **Logika „hrdlo rozhoduje, co přidat".** Je-li hrdlem výtah → víc uliček; jsou-li hrdlem vozíky → víc pater / kratší uličky. Dá se použít při úvahách o rozšíření systému (víc výtahů vs. víc shuttlů).
- **Shuttle jako expediční buffer.** Případová studie používá AVS/RS jako buffer hotových zásilek před nakládkou – relevantní, pokud Notino řeší sekvencování/konsolidaci zásilek podle dopravců a expedičních oken.
- **Náklady: regál a plocha nejsou drobné.** Při porovnání variant počítat i regál (>25 % investice podle dodavatelů) a plochu, ne jen roboty/vozíky.

## Omezení a výhrady
- Modelují se **jen jednoduché vyskladňovací cykly** (single retrieval). V goods-to-person pickingu se bedna po vychystání obvykle vrací zpět do skladu, takže výtah zatěžují i naskladnění – reálná kapacita bude nižší než z modelu.
- **Náhodné uskladnění a rovnoměrná poptávka** přes uličky i patra (Poissonův proces); bez ABC/velocity slottingu, který v e-commerce s dlouhým chvostem SKU hodně mění zatížení.
- Výtah i vozík nesou **jednu bednu na cyklus**, buffer out má kapacitu 1; moderní systémy mívají dvojité výtahy/vozíky a jiné parametry než v roce 2013.
- Průměrný **průběžný čas nejde spočítat analyticky** – pro něj je pořád potřeba simulace nebo frontový model.
- Nákladové údaje jsou **z rozhovorů s dodavateli (cca 2013)**; energie se kvůli chybějícím datům nezapočítává. Framework závisí na poměru ceny výtahu a vozíku.
- Validace na **jednom případu** (oděvy, UK, Knapp), detailní data firmy jsou důvěrná.
- Čerpáno z **přijatého rukopisu (preprint) v repozitáři POLIMI**, ne z finální sazby v IJPR; některé rovnice jsou v textu poškozené, tabulky jsou čitelné.

## Odkaz
- Studie: https://doi.org/10.1080/00207543.2013.778430
- Volně dostupný preprint (POLIMI): https://re.public.polimi.it/bitstream/11311/751210/5/AVSRS%20IJPR_reviewed_completo.pdf
