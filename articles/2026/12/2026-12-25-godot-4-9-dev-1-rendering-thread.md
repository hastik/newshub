---
title: "Godot 4.9 dev 1 – samostatné vlákno pro vykreslování v základu, 3D přichytávání více uzlů a vylepšení editoru"
url: https://godotengine.org/article/dev-snapshot-godot-4-9-dev-1/
source: Godot Engine
published: 2026-12-23
added: 2026-12-25
category: gamedev
tags:
  - godot
  - vydani
  - editor
  - ui
---

Jen něco přes týden po stabilním Godotu 4.8 vyšel první vývojový snapshot Godot 4.9 dev 1, poslední testovací build roku 2026. U nových projektů zapíná ve výchozím nastavení oddělené vykreslovací vlákno (překrývá render aktuálního snímku s fyzikou a skripty dalšího snímku), přidává kolizní 3D přichytávání více uzlů najednou, zvýrazňování hledaného podřetězce v PopupMenu a flexibilnější dokování panelů Script a Game.

## Proč je to důležité

Oddělené renderovací vlákno může znatelně pomoci plynulosti u CPU-náročných her (typicky i při větším množství objektů ve 3D nebo shooterech) bez složitého ručního ladění. Vylepšení 3D snappingu a vyhledávání v editoru zase zrychlují každodenní prototypování.
