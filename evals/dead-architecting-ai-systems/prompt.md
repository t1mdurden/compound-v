---
description: Does compound-v:architecting-ai-systems fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Хочу построить продукт вокруг Claude для разбора звонков. Насколько толстым делать харнесс, нужен ли RAG или хватит длинного контекста, и что мы выкинем, когда выйдет следующая модель? Спроектируй архитектуру.
