---
title: "NVIDIA Nemotron 3.5 Decision – otevřený 8B rozhodovací model pro rychlé volby agentů bez generování zdlouhavého textu"
url: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
source: NVIDIA Technical Blog
published: 2026-12-15
added: 2026-12-18
category: ai
tags:
  - modely
  - agenti
  - lokalni-ai
  - workflow
  - vydani
---

NVIDIA vydala otevřený a přizpůsobitelný 8B model Nemotron 3.5 Decision určený speciálně pro rychlá rozhodnutí z omezeného seznamu možností – výběr nástroje, kontrolu bezpečnosti akce, vyhodnocení relevance RAG kontextu nebo směrování požadavku na větší model či člověka. Podle NVIDIA už „decision“ modely tvoří přes 20 % všech požadavků na OpenRouteru a Nemotron 3.5 Decision vede v rychlosti v kategorii 5B–10B na Decision Indexu i lokálním benchmarku EXO Labs.

## Proč je to důležité

Většina kroků v agentním workflow nepotřebuje velký konverzační model, ale spolehlivou a bleskovou klasifikaci s pravděpodobnostním skóre pro eskalaci nejistých případů. Nasazení malého lokálního decision modelu před drahým LLM dokáže dramaticky zlevnit a zrychlit vlastní AI automatizace i firemní agenti.
