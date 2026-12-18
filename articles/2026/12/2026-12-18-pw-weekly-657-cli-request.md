---
title: "ProcessWire Weekly #657 – nový CLI příkaz request pro simulaci webových požadavků a opravy v dev větvi"
url: https://weekly.pw/issue/657/
source: ProcessWire Weekly
published: 2026-12-12
added: 2026-12-18
category: processwire
tags:
  - weekly
  - dev
---

Vydání ProcessWire Weekly #657 shrnuje novinky v GitHub dev větvi jádra, v čele s novým příkazem `php index.php request` pro spuštění libovolné URL nebo ID stránky přes ProcessWire jako reálného webového požadavku přímo z příkazové řádky bez webového serveru (včetně voleb `--user`, `--follow` a `--json`). Přehled zmiňuje i drobné opravy v jádru (odstranění varování při bootstrap/CLI skriptech bez `$page`, přesnější timeouty ve WireHttp, CMYK→sRGB v ImageSizerEngineIMagick) a připomíná, že modul FieldtypeFlex už autor označuje za feature-complete pro produkci.

## Proč je to důležité

Příkaz `request` v CLI je šikovný nástroj pro rychlé ladění, automatizované testy i skriptování nad ProcessWire bez nutnosti spouštět prohlížeč nebo curl proti webovému serveru – zvlášť v kombinaci s `--json` výstupem a testováním pod konkrétním uživatelem (i pro případné napojení na AI kódovací agenty při údržbě klientských webů).
