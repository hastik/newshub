---
title: AWS re:Invent – otevřený model Amazon Ergo pro kódování a agenty, AWS Greenlight hlídá, co agent smí
url: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
source: AWS News Blog
published: 2026-12-01
added: 2026-12-04
category: ai
tags:
  - modely
  - agenti
  - api
  - lokalni-ai
  - nastroje
related_urls:
  - https://www.aboutamazon.com/amazon-ergo
---

Amazon vydal Ergo, open-weights model pro softwarové inženýrství a agentní workflow. Je to MoE s 1,1 bil. parametrů a 55 mld. aktivních. Na DeepSWE má 74,2 bodu, víc než Opus 5.5 nebo GPT-6 Astra, a v Bedrocku stojí 1 USD za milion vstupních a 3 USD za milion výstupních tokenů při 400+ tokenech/s. AWS k tomu představilo Greenlight (preview): firemní pravidla převede na deterministická pravidla, automated reasoningem najde mezery a konflikty a vynucuje je mimo agenta, i když se agent rozhodne špatně. Přibyl i smart routing modelů v Bedrocku se shadow režimem a Bedrock Gateway s rozpočty a náklady podle uživatele, agenta i session.

## Proč je to důležité

Ergo je silný a levný otevřený model, který jde provozovat i na vlastní infrastruktuře. Je to alternativa pro agentní kódování, když jde o cenu nebo data. Greenlight řeší důležitou otázku nasazení agentů ve firmě: jak jim dát pravomoci s pevnými hranicemi (třeba „refundace do X Kč“) bez ručního schvalování každého kroku. To se týká i agentů v logistických procesech.
