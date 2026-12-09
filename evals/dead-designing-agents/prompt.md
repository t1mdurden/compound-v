---
description: Does compound-v:designing-agents fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Нужен бот, который разбирает чеки из почты. Это должен быть агент с тулами или хватит цепочки из двух вызовов модели? И как описать ему тулы, чтобы он их не путал?
