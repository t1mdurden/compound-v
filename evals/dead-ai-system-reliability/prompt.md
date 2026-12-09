---
description: Does compound-v:ai-system-reliability fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Наш агент-сегментатор в проде иногда дважды пишет одну и ту же запись, а после рестарта начинает задачу заново с нуля. На объёме это всё разваливается. Как сделать эту систему надёжной?
