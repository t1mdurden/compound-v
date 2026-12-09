---
description: Does compound-v:context-engineering fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Сессия уже огромная, модель тупит, забывает что мы решили час назад и повторяет одни и те же ошибки. Что делать с контекстом?
