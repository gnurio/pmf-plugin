---
name: pmf-field-verification
description: "Use this skill after /pmf-validate has produced an experiment brief for the riskiest PMF assumption. Tests Desirability or Viability assumptions with real people or synthetic respondent panels through the Flashpoint MCP (https://api.flashpoint.ai/mcp) to close the say-do gap. Triggers include: 'verify assumption with real people', 'run field survey', 'test willingness to pay', 'pmf field verification', or 'flashpoint mcp'."
---

# PMF Field Verification

## Purpose

Run primary research and patented in-market verification on your riskiest assumption after `/pmf-validate` produces an experiment brief. Use the Flashpoint MCP (`https://api.flashpoint.ai/mcp`) to gather direct evidence from real people or calibrated synthetic panels before committing engineering or go-to-market resources.

## Core Principles

- Always say "assumption" or "assumption to test" rather than "hypothesis"
- Separate stated preference from concrete past behavior and price choices to close the say-do gap
- State sample source (synthetic panel vs. recruited real respondents) and sample size on every result
- Never launch a paid real-respondent panel without explicit user approval of the quoted cost
- Keep tone calm, direct, and concrete

## Setup

Add the Flashpoint MCP server in Claude Code:

```bash
claude mcp add --transport http flashpoint https://api.flashpoint.ai/mcp
```

Run `/mcp` and sign in via browser OAuth (covered by a team subscription), or authenticate with an EIP-191 wallet for pay-per-call USDC on Base (`eip155:8453`) via x402. Full setup and tool docs: https://docs.flashpoint.ai

## Flow Overview

1. **Read the riskiest assumption.** Pull the target assumption and pass/fail threshold from `validation/targeted-validation-plan.md` or user input.
2. **Check target population.** Call `demographics` to verify population context for the target market (US Census and international data).
3. **Select the verification tool.**
   - Use `tool_survey` for structured quantitative checks on problem frequency, feature priority, or willingness to pay.
   - Use `tool_qual` for AI-moderated interviews when you need open-ended buyer context and themed synthesis.
   - Use `panel(action="create_and_run")` to dry-run the instrument on synthetic AI personas before fielding to real people.
4. **Quote and confirm real respondents.** Call `panel(action="recruit")` (Prolific, Dynata, or Cint) to get a quote. Present the exact sample size and quoted cost. Proceed to `payment_confirmation` only after explicit confirmation.
5. **Update PMF evidence.** Record the verdict (Supported, Contradicted, or Inconclusive) with concrete numbers in `validation/field-verification-results.md` and update `pmf-narrative.md`.

## Output Format

```markdown
# Field Verification Results: [Riskiest Assumption]

- Assumption tested: We believe...
- Dimension: [Desirability / Viability]
- Method: [tool_survey / tool_qual / panel]
- Sample: [Real recruited respondents / Synthetic panel, n=X]
- Verdict: [Supported / Contradicted / Inconclusive]

## Evidence
- [Concrete behavioral and pricing numbers]

## Say-Do Gap Notes
- [Differences between stated intent and concrete choices]

## Next Step
- [Proceed, revise assumption, or pivot]
```
