---
title: Qwen 4 (35B-A3B) – otevřený multimodální model s 1M kontextem a jen 3,8 mld. aktivních parametrů
url: https://huggingface.co/blog/qwen4
source: Hugging Face
published: 2026-12-04
added: 2026-12-04
category: ai
tags:
  - modely
  - lokalni-ai
  - vision
  - vydani
---

Alibaba vydala Qwen4-35B-A3B pod licencí Apache-2.0. Je to nativně multimodální MoE (text, obrázky a video na vstupu) s ~35 mld. parametrů, z nichž je aktivních jen ~3,8 mld., a s kontextem 1M tokenů. Architektura kombinuje Gated DeltaNet s řídkou pozorností Qwen Sparse Attention. Od prvního dne funguje v transformers, llama.cpp, vLLM, SGLang i MLX, a to včetně GGUF kvantizací a nastavitelného reasoning_effort.

## Proč je to důležité

Díky malému počtu aktivních parametrů je to silný kandidát na lokální AI na běžném notebooku nebo Macu, včetně práce s obrázky a dlouhými dokumenty a bez posílání dat do cloudu. Apache-2.0 navíc dovoluje komerční použití pro klientské projekty.
