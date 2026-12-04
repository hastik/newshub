---
title: ProcessWire Weekly #655 – session handler připravený na PHP 8.6/9 a modul Native Forum
url: https://weekly.pw/issue/655/
source: ProcessWire Weekly
published: 2026-11-28
added: 2026-12-04
category: processwire
tags:
  - weekly
  - dev
  - modul
---

Týden byl v jádru klidný: jediný commit do dev větve připravuje session handler na PHP 8.6, které depreciuje vlastní handlery bez callbacků pro vytvoření a validaci session ID (PHP 9 je bude vyžadovat). Nová ID teď generuje PHP a validace podporuje strict session mode. SessionHandlerDB umí ověřit session bez zamykání a stávající handlery by měly fungovat beze změn. Nový modul Native Forum od Roych (nástupce SimpleForum) přináší kompletní fórum postavené na nativních funkcích PW: skupiny, kategorie, vlákna, soukromé zprávy, moderaci, antispam a SEO/GEO, dvě témata, šest presetů a Design Studio.

## Proč je to důležité

Úprava sessions se týká všech klientských webů při budoucím přechodu na PHP 8.6/9, a díky ní by měl proběhnout bez překvapení. Native Forum je hotové řešení, když klient chce komunitní sekci přímo v PW bez externího fóra. Šablony jdou upravit a označit tak, aby je aktualizace nepřepsaly.
