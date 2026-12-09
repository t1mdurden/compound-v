---
description: Does compound-v:searching-patterns fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Напиши обработчик Stripe webhooks под нашу версию библиотеки — только по-настоящему правильно, по исходникам, а не по памяти.
