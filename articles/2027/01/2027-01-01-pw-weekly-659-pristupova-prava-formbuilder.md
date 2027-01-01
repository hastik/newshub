---
title: "ProcessWire Weekly #659 – zpřísnění přístupových kontrol v dev větvi a dva nové FormBuilder moduly proti spamu (Blacklist, ALTCHA)"
url: https://weekly.pw/issue/659/
source: ProcessWire Weekly
published: 2026-12-26
added: 2027-01-01
category: processwire
tags:
  - weekly
  - dev
  - modul
---

Bez nové verze jádra, ale s pěti commity do dev větve zaměřenými na bezpečnost: kontrola rolí i při ajaxovém uložení jediného pole, vyžadování hesla při změně e-mailu či 2FA, přísnější práva ve filtrech Listeru a kontrola přístupu k souborům nezávislá na velikosti písmen. Philipp Michaelis navíc vydal moduly FormBuilder Blacklist (filtrování spamu podle klíčových slov, jednorázových e-mailů a odkazů) a FormBuilder ALTCHA (self-hosted proof-of-work ochrana bez cookies a API klíčů).

## Proč je to důležité

Bezpečnostní úpravy se týkají hlavně webů, kde do administrace chodí víc rolí, takže až vyjdou ve verzi, vyplatí se klientské weby aktualizovat. Dvojice FormBuilder modulů je praktické řešení spamu ve formulářích bez reCAPTCHA a souhlasů s cookies, což se hodí přesně pro menší české firemní weby.
