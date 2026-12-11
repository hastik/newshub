---
title: Anthropic „Unhobbling agent harnesses“ – zastaralé instrukce a kontroly v agentech zdražují práci až o 89 %
url: https://claude.dev/blog/unhobbling-agent-harnesses/
source: Anthropic
published: 2026-12-08
added: 2026-12-11
category: ai
tags:
  - agenti
  - workflow
  - multiagent
  - nastroje
---

Anthropic (Lance Martin) vydal praktický návod, jak z agentních harnessů odstranit strukturu, kterou schopnější modely už nepotřebují. Na testovacím benchmarku podpory příkaz typu „zkontroluj si práci znovu“ zvýšil náklady asi o 23 % bez zlepšení výsledku, kontrolor hodnotící každé volání nástroje asi o 89 %, povinné delegování na specialistu asi o 55 % a zesilovače jako „buď extra pečlivý“ asi o 11 %. Příliš malý tokenový rozpočet vedl k tomu, že Claude práci předčasně ukončil: na konci směny vyřešil jen 41 % tiketů, zatímco s větším rozpočtem 100 %. Doporučení: dát agentovi cíl, důvody a kritéria dokončení místo pevného postupu, používat obecné nástroje (shell, SQL), nevynucovat delegování na subagenty a ukázat agentovi skutečné časové a tokenové limity. K tomu přibyly příkazy `/claude-api prompt-audit` a `/claude-api harness-audit` (a `/doctor prompt-audit` pro CLAUDE.md v Claude Code), které takové vzorce najdou.

## Proč je to důležité

Kdo staví agenty a workflow, často má v promptech a pravidlech staré „pojistky“, které dnes jen prodražují a zpomalují práci. Auditovací příkazy se dají spustit na vlastních instrukcích a skillech během pár minut. Platí to i pro práci v Cursoru/Grok Build a pro agentní rutiny, i když konkrétní čísla pocházejí z umělého benchmarku, kam autoři vzorce sami zasadili.
