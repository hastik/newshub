---
title: "ProcessWire Weekly #658 – nativní PHP schema soubory pro verzování polí a šablon v 3.0.279 a modul Scheduled Page Actions"
url: https://weekly.pw/issue/658/
source: ProcessWire Weekly
published: 2026-12-19
added: 2026-12-25
category: processwire
tags:
  - weekly
  - dev
  - modul
  - vydani
---

Vydání ProcessWire Weekly #658 představuje experimentální novinku v dev verzi 3.0.279: nativní schema soubory v `/site/schema/`, díky nimž lze definice polí a šablon (včetně Repeaterů, FieldsetPage a vlastních polí u souborů/obrázků) ukládat jako PHP soubory v Gitu a nasazovat přes CLI (`schema export/status/apply`). Vydání navíc představuje nový modul Scheduled Page Actions od Neue Rituale pro plánování publikace, skrytí nebo smazání stránek dopředu.

## Proč je to důležité

Verzování struktury polí a šablon v kódu patří k nejdéle žádaným funkcím v ProcessWire – výrazně usnadní nasazování klientských webů mezi lokálem, stagingem a produkcí bez ručního naklikávání (a zpřístupní schéma i AI kódovacím agentům přímo v repozitáři). Scheduled Page Actions pak elegantně řeší častý redakční požadavek u kampaní a akcí.
