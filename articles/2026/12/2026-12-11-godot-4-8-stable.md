---
title: Godot 4.8 vyšel – doky místo hlavních obrazovek editoru, Trail3D, streaming textur a jednodušší nastavení Androidu
url: https://godotengine.org/releases/4.8/
source: Godot Engine
published: 2026-12-10
added: 2026-12-11
category: gamedev
tags:
  - godot
  - vydani
  - editor
related_urls:
  - https://github.com/godotengine/godot/releases/tag/4.8-stable
  - https://gamefromscratch.com/godot-4-8-released/
follow_up_of: 2026/12/2026-12-04-godot-4-8-rc-1.md
---

Vyšla stabilní verze Godot 4.8, na které pracovalo 400 přispěvatelů s více než 2 000 commity. Hlavní obrazovky editoru jsou teď běžné doky: dají se odpojit do plovoucích oken, zavřít nebo přeskládat, třeba mít 2D a 3D vedle sebe. Přibyl vestavěný uzel Trail3D pro stopy za projektily a meči, zvukové efekty pro Control uzly v UI a možnost převést výběr uzlů ve VisualShaderu na znovupoužitelnou skupinu. Streaming textur podle vzdálenosti od kamery s cílovým rozpočtem paměti funguje v rendererech Forward+ a Mobile. Pro Android nový Android SDK Manager v editoru sám stáhne a nastaví Android a Java SDK. Před přechodem existujících projektů je potřeba projít migrační příručku kvůli breaking changes.

## Proč je to důležité

Navazuje na RC 1 z minulého týdne. Stabilní 4.8 je teď verze, na které má smysl zakládat nové idle i FPS prototypy. Upravitelný editor a snazší export na Android usnadní práci začátečníkovi. Trail3D se hodí na efekty střelby a zásahů ve shooterech bez pluginů. Starší projekty před upgradem zazálohuj a zkontroluj migrační příručku.
