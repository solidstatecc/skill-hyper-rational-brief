---
name: hyper-rational-brief
description: Solid State's signature voice applied to research briefs. Anti-buzzword filter, evidence-graded claims, no corporate residue. Use when writing a competitive brief, market sizing, decision memo, or any moment you'd otherwise reach for a generic research tool that pads thin findings with confident prose. Triggers on "research brief", "competitive brief", "market sizing", "decision memo", "write a brief on", "give me a hyper-rational take".
license: MIT
author: Solid State (Visionaire Labs)
version: 0.1.0
homepage: https://solidstate.cc/skills/hyper-rational-brief
---

# Hyper-Rational Brief

The brief format Solid State actually uses internally, productized. Strips marketing-speak and AI-writing tells. Grades every claim. Calls out what it doesn't know.

## When to use this skill

Trigger when the user asks for:

- A competitive brief on a company, product, or category
- A market sizing or opportunity assessment
- A decision memo (build vs. buy, vendor selection, strategic option)
- A "rational take" or "honest take" on anything
- A brief in Solid State / Visionaire voice

Do NOT use this skill for: marketing copy (different skill), creative writing, anything where the user wants persuasion over accuracy.

## Inputs

Required:

- `question` — the question the brief answers, in one sentence

Optional:

- `context` — links, attached docs, or pasted material. Default: search the web.
- `length` — `tight` (500w), `standard` (1200w), `deep` (3000w+). Default: `standard`.
- `audience` — who's reading. Default: "operator who's read the news but not the docs".
- `recency_floor` — cutoff date for sources. Default: 18 months ago.

## Output

Single artifact: `brief.md`. Structure is non-negotiable:

```
# [Question stated as a title]

## Answer
One paragraph. The answer to the question. No setup, no hedging that
isn't load-bearing. Confidence: [high | medium | low].

## Evidence
The case for the answer. Each major claim graded:
- **observed** — primary source, link inline
- **inferred** — reasoning chain shown, premises sourced
- **opinion** — "in our view" or equivalent, labeled

## Caveats
What could change the answer. What we couldn't verify. What's outside scope.

## Open threads
Questions surfaced during research that the user might want to chase.
Not padding — only items with real downstream impact.

## Sources
List, with dates and access dates. No shadow citations.
```

## Voice rules

Inherits from Solid State's `voice-profile.md` and `anti-ai-writing-style.md`. Critical filters:

**Banned phrasings** (will trigger a rewrite pass):

- "delve into", "navigate the landscape", "in today's fast-paced world"
- "comprehensive", "robust", "leverage", "unlock", "seamless"
- "It's important to note that...", "It's worth mentioning..."
- Em-dashes used as a tic (allowed in moderation)
- Tricolons in every other sentence
- "In summary" or "In conclusion" closers

**Required behaviors:**

- Lead with the answer. Context comes after, only if needed.
- Short sentences for the answer. Longer ones only when complexity demands.
- No headers shorter than the section they introduce.
- Numbers concrete: "$2.4M ARR" not "significant revenue".
- Confidence stated, not implied: "high confidence" or "low confidence" or "we don't know".

**Honesty rules:**

- If the brief is 80% inferred, say so in the Confidence line.
- If a source is paywalled or behind a login, mark it; don't pretend you read it.
- If the question is unanswerable in the time/sources allowed, the brief says that and stops. It does not pad.

## Files in this skill

- `SKILL.md` — this file
- `scripts/run.py` — runner that does research, drafts, then runs the voice filter
- `references/voice-profile.md` — full voice spec
- `references/banned-phrases.md` — exhaustive ban list with explanations
- `references/structure.md` — the brief structure as a strict schema
- `templates/brief.md.j2` — Jinja2 template

## Example

```
> hyper-rational-brief --question "Should a 4-person team adopt Linear or Jira in 2026?"

→ brief.md
  ## Answer
  Linear, unless you're already in the Atlassian ecosystem. Confidence: medium.

  ## Evidence
  - **observed** Linear's pricing for ≤10 seats is $0/seat (free tier)
    vs. Jira's $7.53/user/mo Standard. [source]
  - **inferred** Migration cost from "no tracker" to Linear is ~3 hours
    based on standard import patterns. Migration to Jira is ~3 days
    based on user reports of project/role configuration.
  - **opinion** Linear's product opinion penalizes over-process, which
    suits 4-person teams more than enterprise needs.

  ## Caveats
  - If the team will grow past 25 in 12 months, re-evaluate.
  - Atlassian ecosystem lock-in (Confluence, BitBucket) flips the answer.

  ## Open threads
  - Plane (open-source) is worth a quick look if self-hosting matters.

  ## Sources [...]
```

## Limitations

- The voice filter is opinionated. Some users will hate it. This is a feature.
- The brief refuses to bullshit. If the question is bad or unanswerable, the output says so. Some users will read this as the skill "not working."
- Length is a target, not a contract. The brief will be shorter than requested if there isn't enough to say.
