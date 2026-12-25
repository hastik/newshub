---
title: "NVIDIA NOCA (Open Computer Agent) – open-source architektura pro bezpečné ovládání počítače v izolovaném sandboxu"
url: https://docs.nvidia.com/noca/docs/how-it-works
source: NVIDIA
published: 2026-12-17
added: 2026-12-25
category: ai
tags:
  - ovladani-pocitace
  - agenti
  - kyberbezpecnost
  - nastroje
  - vydani
  - ai
related_urls:
  - https://arxiv.org/abs/2612.29645
---

NVIDIA publikovala open-source projekt NOCA (Open Computer Agent, aktuálně ve verzi v0.0.2 z 23. 12.) s doprovodnou studií, který odděluje samotného agenta běžícího v Docker/OpenShell sandboxu od cílového počítače ovládaného přes HTTPS kontrolery pro desktop, prohlížeč, shell a soubory. Operátorský host spravuje identitu, síťové politiky i směrování inference, takže agent nemůže přímo ohrozit přihlašovací klíče nebo uniknout ze schváleného rozsahu.

## Proč je to důležité

Největší překážkou nasazení computer-use agentů na reálných strojích je bezpečnost – agent čte nedůvěryhodný obsah z webu, zatímco má práva uživatele. NOCA nabízí konkrétní, otevřenou referenční architekturu, jak tuto hranici izolovat a učinit ovládání počítače bezpečně škálovatelným.
