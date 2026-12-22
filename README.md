# executive-brief-voice

A communication skill for Claude (and other skill-compatible agents) that makes your assistant write like a sharp chief of staff: **verdict first, full sentences, ~35% fewer output tokens, zero facts dropped.**

Most token-compression skills (like the excellent [caveman](https://github.com/mattpocock/skills/tree/main/skills/productivity/caveman)) save tokens by dropping grammar. This one saves the *same* tokens by dropping decision-irrelevant content instead — so replies stay readable, forwardable, and complete.

## Benchmark

5 realistic executive-assistant scenarios (status update, completed-work report, research verdict, decision request, technical answer), identical facts, three modes, one run each. Each scenario had 3 "must-carry" facts a competent assistant cannot drop (deadlines, dollar amounts, root causes, risks).

| Mode | Avg reply | Output tokens vs baseline | Key facts preserved |
|---|---|---|---|
| **executive-brief-voice** | 74 words | **−35%** | **15/15** ✅ |
| caveman | 69 words | −35% | 13/15 ⚠️ |
| no skill (baseline) | 115 words | — | 15/15 |

Same compression as fragment-style modes, with nothing lost: in our runs, caveman dropped a negotiation lever in one scenario and a data-loss warning in another. Fragment grammar saves words; it also makes it easier to shed substance.

**Caveats, honestly:** small n (5 scenarios, 1 run each), tokens estimated at chars/4, run on Claude subagents. Your numbers will vary — savings tend to be *larger* against chattier baselines than our already-tight test setup.

## Install

**Claude Code:** copy this folder to `~/.claude/skills/executive-brief-voice/` (global) or `.claude/skills/executive-brief-voice/` in a project.

**Claude.ai / other agents:** add the folder wherever your harness loads skills, or paste SKILL.md contents as a style instruction.

## Use

Say any of: *"brief mode"*, *"executive voice"*, *"tighten this"*, *"less tokens"*, *"be more direct"*. It stays on for the whole conversation; *"normal mode"* or *"explain fully"* turns it off.

Want it always-on? Put a one-liner in your CLAUDE.md / system prompt: *"Default to the executive-brief-voice skill for all chat replies."*

## Customize

- **Length budget** — the numbers in "Length budget (hard)" are the levers. Tighten or loosen to taste.
- **Signature phrasing** — swap in lines that fit your assistant's persona.
- **Long-form delivery** — point it at your real depth channel (email, Notion, PDF, ticket).

## Changes in 1.1

- A length rule for replies that carry several items: one line each, at most five, decisions first.
- Plain words: no ticket numbers, flag names or paths unless the reader needs them to act.
- "Say otherwise, or I run with it" is limited to small, reversible choices.
- "Handled." only after the result is checked.
- The benchmark claim moved out of the skill description; it stays in this README.

## Safety by design

Brevity is suspended for security warnings, destructive operations, and legal/financial caveats — those are always delivered in full. Exact numbers, paths, IDs, and verification output are never compressed.

## Credits & license

MIT. Inspired by the executive-assistant archetype of Donna Paulsen (*Suits*) — anticipatory, direct, always three steps ahead — and by the token-compression lineage of Matt Pocock's caveman skill (MIT), which proved how much output is filler. This skill keeps caveman's savings and adds a constraint it doesn't have: complete sentences, complete facts.
