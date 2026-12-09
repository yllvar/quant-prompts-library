---
name: quant-prompts-library
description: A library of 100 categorised copy-paste Claude prompts for quant work — learning (15), strategy research (15), Python coding (15), backtesting & validation (15), risk & sizing (10), data (10), crypto & on-chain (10), journaling & psychology (5), interview prep (5). Use when someone wants a ready-made prompt, asks what to ask Claude for a quant task, or wants prompts adapted to their market/level.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Quant prompts library

## When to use / when not

- Use when: the user needs a prompt for a quant task, or wants an existing prompt tailored (market, account size, coding/maths level, time horizon).
- Do not use for: doing the task itself when a dedicated skill fits better (e.g. build the backtest → `honest-backtest`; quiz me → `learning-coach`). This skill finds/adapts the prompt; the matched skill does the work.

## Workflow

1. **Classify the request** into one of the 9 sections in `references/prompts.md` (counts in the description).
2. **Return the exact prompt** (1–3 best matches), verbatim from the library, with its section label — no paraphrase drift.
3. **Adapt:** fill the prompt's bracketed/context slots with what the user told you (market, size, level, horizon). If they gave nothing, add the standard context line: *"Add context for better answers: your market, account size, coding level and time horizon."*
4. **"I'll paste…" prompts** wait for user input — say what to paste (data, code file, paper) and stop there.

## Rules

- Prompts are starting points, not answers: remind the user to read, tweak, then send — and to verify numbers the model returns.
- Never present a library prompt as financial advice; educational only.
- If no library prompt fits, say so and draft one in the same style (context slots + explicit honesty constraints: next-bar, costs, hold-out) instead of forcing a near match.

## Worked example

Adaptation excerpt: 'Prompt #47 (backtesting) + your context inserted: market=US stocks, account=$10k, level=beginner Python, horizon=weekly swing -> ready to paste into Claude, with the honesty constraints already in the prompt.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Paraphrase drift when returning library prompts; sending unadapted prompts with blank context slots; treating prompt output as advice.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/quant-prompts-library` directly; check it is installed at `~/.claude/skills/quant-prompts-library/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/prompts.md` — all 100 prompts with section numbering (1–100).
- `references/glossary.md` — plain-English terms, when present.
