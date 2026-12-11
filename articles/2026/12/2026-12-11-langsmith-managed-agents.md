---
title: LangSmith Managed Agents (beta) – trvalí agenti na pozadí se Slackem, Gmailem, pamětí a self-hostingem
url: https://www.langchain.com/blog/langsmith-managed-agents
source: LangChain
published: 2026-12-09
added: 2026-12-11
category: ai
tags:
  - agenti
  - workflow
  - nastroje
  - vydani
---

LangChain spustil LangSmith Managed Agents pro stavbu, nasazení a zlepšování trvalých agentů, kteří pracují na pozadí, učí se z minulé práce a komunikují ve Slacku nebo e-mailu. Služba spojuje harness Deep Agents se serverem LangSmith Agent Server a má vestavěnou paměť, plány spouštění a autentizaci. Agenta jde navrhnout v LangSmith Studiu popisem v přirozeném jazyce a pak ho exportovat do kódu v Pythonu nebo TypeScriptu. Chování agenta je z velké části v souborech `instructions.md` a ve složce `skills/`. Funguje s libovolným poskytovatelem modelů a umí vynutit deterministická pravidla pro citlivé akce. Běžet může v LangSmith Cloud, ve vlastním cloudu (BYOC) nebo self-hosted, s egress allowlistem, kill switchi a auditními logy.

## Proč je to důležité

Pro vlastní agentní rutiny (pravidelné kontroly e-mailů, sledování projektů) je to hotová infrastruktura bez stavění vlastního běhového prostředí, s možností provozovat agenta u sebe. Přístup „agent jako soubory s instrukcemi a skilly“ dobře zapadá do práce s coding agenty. Je to alternativa k Claude Managed Agents, o kterých přehled psal už dřív.
