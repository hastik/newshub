---
title: ProcessWire zveřejnil 17 bezpečnostních advisory na GitHubu – opravy jsou ve starších verzích, hlavně od 3.0.260
url: https://github.com/processwire/processwire/security/advisories
source: GitHub – processwire/processwire
published: 2026-12-07
added: 2026-12-11
category: processwire
tags:
  - vydani
  - dev
related_urls:
  - https://processwire.com/talk/topic/32121-processwire-30275-%E2%80%93-core-updates/
follow_up_of: 2026/11/2026-11-06-pw-3-0-275-core-updates.md
---

ProcessWire 7. 12. zveřejnil na GitHubu 17 bezpečnostních advisory (6 vysoké, 10 střední a 1 nízká závažnost). Popisují už dříve opravené problémy, většinou opravené ve stabilní 3.0.260, dvě ve 3.0.259, dvě ve 3.0.257 a jednu záležitost s revokací sessions po změně hesla ve 3.0.261. Jde hlavně o nedůsledné kontroly oprávnění k polím (live search, výběr a úpravy obrázků, odpovědi PageFrontEdit, klonování stránek, sdílené záložky Listeru), chybějící CSRF validaci u požadavků na varianty obrázků a ponechání nesanitizovaného HTML v InputfieldTinyMCE. Nejzávažnější se týkají importu šablon delegovanými správci s volitelným oprávněním `template-admin` a nedokončené webové instalace, kterou šlo upravit z jiné session nebo do ní vložit PHP kód. Teď jsou k nim veřejné popisy, dotčené verze a doporučené opravy.

## Proč je to důležité

Pro klientské weby je to rychlá kontrola: pokud některý běží na verzi starší než 3.0.260 (resp. 3.0.261), stojí za to naplánovat upgrade na aktuální master, protože opravy už existují. Pokud web deleguje správu šablon přes `template-admin`, je dobré zkontrolovat, kdo toto oprávnění má. Advisory také pomůžou odpovědět klientovi nebo jeho IT, když se zeptá na konkrétní CVE.
