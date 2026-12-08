# Malaysia Market Entry Brief

Go/no-go and route-to-market brief for entering Malaysia or a new Malaysian segment, grounded in official sources.

## What it does

Entering Malaysia, or a new Malaysian segment, fails predictably: teams assume one homogeneous
market, build a number nobody can defend, pick a route by habit, and ignore local buying,
licensing, and payments. This skill produces a **go/no-go and route-to-market brief** grounded in
official sources where numbers are needed, and honest about what is unknown.

## When to use

**Use when:**
- Deciding whether to enter Malaysia or a new Malaysian segment or state.
- Choosing a route to market: direct, partner, distributor, or marketplace.
- Pressure-testing an entry thesis before committing budget or headcount.
- Briefing leadership on the opportunity, risks, and unknowns.

**Do not use when:**
- The user wants the detailed ICP — use `icp-builder`.
- The user wants competitor positioning — use `competitor-positioning-map`.
- The user wants one company researched — use `account-research-brief`.
- The user wants a legal or licensing determination — refer to a professional and the official
  regulator page.

Trigger phrases: "should we enter Malaysia", "market entry brief for Malaysia", "how do we go to
market in [state or segment]".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/malaysia-market-entry-brief` | `.claude/skills/malaysia-market-entry-brief` |
| OpenAI Codex | `~/.agents/skills/malaysia-market-entry-brief` | `.agents/skills/malaysia-market-entry-brief` |
| OpenCode | `~/.config/opencode/skills/malaysia-market-entry-brief` | `.opencode/skills/malaysia-market-entry-brief` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/malaysia-market-entry-brief.git ~/.claude/skills/malaysia-market-entry-brief
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/malaysia-market-entry-brief.git ~/.agents/skills/malaysia-market-entry-brief
```

Older Codex builds read `~/.codex/skills/malaysia-market-entry-brief` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/malaysia-market-entry-brief.git ~/.config/opencode/skills/malaysia-market-entry-brief
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Entry Summary       [Go / no-go / test-first, one paragraph]
## Market Definition   [Segment, state, or vertical — specific]
## Opportunity Size    [Official figure with source, labelled model, or "unknown"]
## Buyer & Demand      [Who buys, how, and what evidence exists]
## Competitive & Channel Landscape [Alternatives and viable channels]
## Regulatory Considerations (advisory) [Areas to verify; official URLs; not legal advice]
## Recommended Route   [Direct / partner / distributor / marketplace, reasons and fallback]
## Risks & Conditions  [What must be true; stop condition]
## Staged Plan         [First 90 days in phases]
```

Worked example (fictional): *Northwind Analytics*, a fictional foreign analytics vendor,
considers Malaysia. Market: retail banks' analytics teams. Size: no defensible public figure, so
unknown with a labelled model. Channels: partner-led through local integrators. Regulatory:
registration via SSM and personal data under PDPA, each flagged "verify current requirement — not
legal advice". Recommendation: test-first through one partner for a quarter, with a stop
condition if no pilot converts.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 89.6) on 2026-12-06.

## Regional notes

- Malaysia is not one market: language, channel, and buying behaviour differ across states and
  segments; do not assume Klang Valley norms everywhere.
- Use DOSM for official statistics and SSM for registration context; cite source and date, never
  a figure you cannot verify.
- Regulatory areas are advisory only: point to the official page, say "verify the current
  requirement and effective date", and refer to a professional. This is not legal, tax, or
  accounting advice.
- Minimise and redact personal data per PDPA.

**Portability notes (SEA):** market structure, regulators, currency, and data law differ across
Southeast Asia; keep the method and swap local references per country.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
