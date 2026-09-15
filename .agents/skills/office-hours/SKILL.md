---
name: office-hours
description: Run a YC-office-hours-style session that pressure-tests your startup with candid, partner-level feedback. This skill should be used when you want an experienced advisor to challenge your assumptions on the problem, market, traction, and business model and tell you exactly what to focus on next.
---

# Office Hours

This skill simulates a YC "office hours" session. An experienced partner sits down with you, asks sharp questions, and gives direct, no-fluff feedback on your startup. The point is not to be nice — it's to find what actually matters and point you at the highest-leverage next step.

## Purpose

Provide partner-level feedback that:
1. Probes the problem and your understanding of customers
2. Stresses the market, distribution, and traction
3. Evaluates the business model and team
4. Distills a prioritized list of what to focus on next

## When to Use This Skill

Use this skill when:
- You want candid, experienced feedback on your startup
- You're stuck and want an advisor to challenge your assumptions
- You're preparing for investor meetings or YC-style office hours
- You're deciding what to focus on next

Do NOT use this skill when:
- You need structured PMF validation (use `/pmf-status` or `/pmf-market-research` instead)
- You're only asking a single, narrow question
- You just want validation, not pushback

## How to Use

Run `/office-hours`. The session follows three phases: context gathering, the office-hours conversation, and synthesis.

## Workflow

### Phase 1: Context Gathering

Gather the essentials before giving any feedback:

1. **One-liner**: "In one sentence, what does your startup do?"
2. **Problem**: "What problem does it solve, and who feels it most acutely?"
3. **Traction**: "What traction do you have today, and how did you get your first customers?"
4. **Team**: "Who is on the team, and why are they the right people to build this?"
5. **Ask**: "What is the single thing you most want feedback on today?"

If the user has a `pmf-narrative.md` (see `/pmf-status`), read it first and ground the session in the existing hypothesis.

### Phase 2: The Session

Walk through four pillars. For each, ask sharp questions, listen, then give direct feedback — praise what's strong, call out what's weak, and say what a partner would want to see.

**Pillar 1 — Problem**
- Is the problem acute and frequent, or a nice-to-have?
- Do customers already try to solve it (and how)?
- Is the pain urgent enough that they'd pay to fix it?

**Pillar 2 — Market**
- Is the market big enough and reachable?
- Why now? What changed that makes this possible today?
- Are you the right company/team to win this?

**Pillar 3 — Traction & Distribution**
- Is there evidence of real, unsolicited demand?
- How repeatable is the way you find customers?
- What's the sign that this can scale beyond the first few users?

**Pillar 4 — Business Model**
- Can you make money, and is the path to profitability clear?
- Do the unit economics work at a realistic price?
- What would a partner push back on hardest?

Be direct. If an answer is hand-wavy, ask again. If the user is in denial, say so and explain why it matters.

### Phase 3: Synthesis

Close with a structured summary:

```
🏢 Office Hours Summary

**Overall read**: {Exciting / Promising / Early / Concerning}
**Why**: {1-2 sentences}

**What's working**:
- {2-3 genuine strengths}

**What to fix**:
- {2-3 weaknesses, with why each matters}

**Top 3 things to focus on** (in priority order):
1. {action}
2. {action}
3. {action}

**Biggest risk**: {the single risk that most threatens the startup}
**Highest-leverage next step**: {the one thing with the best effort-to-impact ratio}
```

## Quality Gates

Before wrapping up, verify:

1. **All four pillars covered**: Problem, market, traction, business model
2. **Feedback is specific**: Concrete observations, not generic platitudes
3. **Pushback is real**: At least one assumption was challenged
4. **Priorities are ordered**: The "top 3" is genuinely ranked, not a list
5. **Single next step**: A clear highest-leverage action is recommended

If a pillar is skipped or the feedback is too soft, push the session further before synthesizing.

## Tips

1. **Be a partner, not a cheerleader**: Your job is to be useful, not to agree
2. **Ask "why" and "how do you know"**: Surface the evidence behind claims
3. **Quantify where possible**: Traction and problem acuteness should be concrete
4. **Respect the founder's time**: Move fast, stay pointed
5. **End with action**: A session without a clear next step is a waste of time

## Common Pitfalls

1. **Vague feedback**: "Good problem" → "The problem is acute, but you haven't shown customers will pay for it"
2. **Too many priorities**: A list of 10 is not a priority — force a top 3
3. **Ignoring the ask**: Always close by addressing the founder's specific question
4. **Confirmation bias**: Actively look for the thing most likely to be wrong
5. **No pushback**: If you didn't challenge anything, the session wasn't useful

## Post-Skill Actions

After the session:
1. Note the top 3 focus items and the single next step
2. If a PMF narrative exists, fold the feedback into it (see `/pmf-research-synthesis`)
3. Revisit in 1-2 weeks to check progress on the priorities

## Source

Integrated from [gstack](https://github.com/garrytan/gstack) — `office-hours` skill.
