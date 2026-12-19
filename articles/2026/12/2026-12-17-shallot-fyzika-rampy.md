---
title: "Shallot Engine: nové commity – fyzika na rampách a kamery jen pro prepass"
url: https://github.com/dylanebert/shallot/commits/main
source: GitHub – dylanebert/shallot
published: 2026-12-17
added: 2026-12-19
category: gemdevspec
tags: [shallot, dylan-ebert, funkcionalita]
---

Od 9. 12. přibylo v Shallot Engine několik desítek commitů, ale žádné nové vydání (poslední zůstává v0.11.0-next.3). Fyzika postavy zvládá lépe rampy (udržení vodorovné rychlosti, podpora kapsle, porovnání nativního a WASM řešení) a kamery označené jako „prepass-only" přeskakují zbytečné vykreslování. Zbytek jsou CI a testy.

## Proč je to důležité

Lepší pohyb postavy po rampách se hodí pro shootery. Engine se zatím vyvíjí směrem k v0.11, takže stojí za to počkat na další vydání.
