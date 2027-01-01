---
title: "Tutoriál: taktický FPS zbraňový systém v Godot 4 – hitscan ze středu kamery, spread, zpětný ráz s návratem, reload a audio pool"
url: https://angelofcuriosity.itch.io/tactical-fps-combat-weapon-sfx/devlog/1904992/godot-4-tactical-fps-weapon-system-hitscan-raycasts-spread-recoil-recovery-reload-states-and-audio-pooling
source: itch.io devlog (Angel)
added: 2027-01-01
category: gamedev
tags:
  - godot
  - fps
  - zbrane
  - tutorial
  - game-feel
---

Podrobný devlog staví samostatný 3D zbraňový systém v Godot 4: hitscan raycast ze středu kamery (ne z hlavně) s volitelnými headshot zónami, seedovaný rozptyl s „bloom“ při střelbě a pohybu, zpětný ráz s plynulým návratem, reload jako stavový automat a pevný pool 3D zvukových hlasů. Projekt běží bez externích assetů a logika jde testovat z příkazové řádky.

## Proč je to důležité

Přesně řeší drobné chyby, kvůli kterým začátečnický shooter „nesedí“: střela zachytí roh bedny, zbraň stoupá a nevrací se, přerušený reload přesto doplní zásobník, rychlá palba usekává zvuk. Rozdělení do samostatných testovatelných částí je dobrý vzor i pro vlastní prototypy, a to i mimo Godot.
