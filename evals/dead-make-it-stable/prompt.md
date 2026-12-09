---
description: Does compound-v:make-it-stable fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Парсер чеков на LLM иногда молча возвращает пустые поля, а при ретраях дублирует записи. Сделай чтобы он работал правильно каждый раз, а не только на демо.
