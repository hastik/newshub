---
title: "Shallot po 0.11.0-next.4: sdílení multiplayeru na další zařízení a odstranění vignette aliasů"
url: https://github.com/dylanebert/shallot/compare/v0.11.0-next.4...main
source: GitHub – dylanebert/shallot
published: 2026-12-26
added: 2026-12-26
category: gemdevspec
tags:
  - shallot
  - funkcionalita
  - breaking-change
  - priklad
---

Po vydání 0.11.0-next.4 přibyly commity, které ještě nejsou v nové verzi. Příkaz `shallot share` sestaví multiplayerovou hru a zpřístupní ji jinému zařízení. Odstraněny jsou aliasy `@dylanebert/shallot/vignette` a `VignettePlugin`, jejichž zrušení bylo ohlášené pro 0.11; migrační průvodce je řadí k připravované 0.11.0-next.5. Nová aplikace na Fly dostane stroj `shared-cpu-4x` s 1 GB, dimenzovaný na čtyři hráče (asi 8,78 USD měsíčně, pokud nikdy nespí). Už publikovaná aplikace si svou velikost ponechá.

## Proč je to důležité

`shallot share` umožní vyzkoušet multiplayer s někým dalším bez nasazení na server. Odstranění vignette aliasů je breaking change jen tehdy, když bys používal starý import. Větší výchozí server na Fly se týká až publikování multiplayeru a má měsíční cenu.
