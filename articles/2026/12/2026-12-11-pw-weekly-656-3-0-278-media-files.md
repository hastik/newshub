---
title: ProcessWire Weekly #656 – dev 3.0.278 s 58 commity a nula otevřenými issues, modul Media Files pro videa v image fieldu
url: https://weekly.pw/issue/656/
source: ProcessWire Weekly
published: 2026-12-05
added: 2026-12-11
category: processwire
tags:
  - weekly
  - dev
  - modul
related_urls:
  - https://processwire.com/talk/topic/32165-processwire-30278-%E2%80%93-core-updates/
  - https://processwire.com/talk/topic/32164-mediafiles-videos-in-image-fields/
  - https://processwire.com/modules/media-files/
---

Dev větev ProcessWire se dostala na 3.0.278 s 58 commity za týden, většinou opravami a úklidem, často i s novými testy. Ryan zároveň hlásí milník: v repozitáři processwire-issues nezůstala žádná otevřená issue (mezitím už pár nových přibylo). Opravy: autojoin a `findJoin()` teď správně fungují pro multi-value pole, a to i na PostgreSQL. Několikanásobné přesunutí, přejmenování nebo změna šablony stránky v jednom requestu funguje, výřezy s focus pointem jsou správné u EXIF-rotovaných obrázků a přibyly opravy vícejazyčnosti i ovládání adminu na dotykových zařízeních. Novinky: `relativeTimeStr()` umí porovnávat s předaným datem, textarea má volbu omezení výšky needitovatelných hodnot, volba `noHooks` u `$page->save()` přeskočí všechny save hooky a ovládání položek repeateru jde používat klávesnicí. Nový modul Media Files od KONKAT Studio (Diogo) ukládá videa do nativního image fieldu: video je uložené jako poster obrázek (ve výchozím stavu první snímek, editor může vybrat jiný) a videosoubor leží vedle něj, takže fotky i videa jdou řadit dohromady. Po odinstalaci se web nerozbije. Site of the week je resort Paradise Point postavený na Uikit, Alpine.js a htmx.

## Proč je to důležité

Opravy autojoin/findJoin pro multi-value pole a PostgreSQL se hodí při ladění výkonu výpisů a do budoucna pro weby mimo MySQL. Pozor na změnu `noHooks`: pokud nějaký kód na klientském webu spoléhal, že některé save hooky proběhnou i s `noHooks`, po upgradu se to změní. Media Files řeší častý požadavek klientů na galerie s fotkami i krátkými videi v jednom pořadí bez repeaterů a bez YouTube embedů. Použití Alpine.js na site of the week je sympatická shoda s tvým postupem prototypování.
