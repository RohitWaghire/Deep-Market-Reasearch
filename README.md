# market-research

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) that runs deep market research and validation on any app, product, SaaS, or startup idea — and returns a structured markdown report with an honest **GO / PIVOT / KILL** verdict.

## What it does

Given an idea in one line, the skill runs a timeboxed research sprint (~15–30 web searches) through six phases:

1. **Pain point discovery** — mines Reddit, Quora, X, and Hacker News for real people complaining about the problem
2. **Demand quantification** — search trends, keyword volume signals, content velocity
3. **Competitor & gap analysis** — finds 3–7 competitors, then mines their 1-star reviews and "alternative to" searches for exploitable gaps
4. **Market data & monetization** — market size, funding activity, competitor pricing, willingness-to-pay evidence
5. **TAM/SAM/SOM sizing** — lightweight bottoms-up estimate with the arithmetic shown
6. **Distribution check** — can you actually reach users? SEO difficulty, communities, app-store keyword competition

It then scores the idea on 6 weighted dimensions (Pain Intensity 25%, Competition Gap 20%, Demand/Monetization/Distribution 15% each, Market Size 10%) against defined anchors, applies override rules (no pain = automatic KILL), and writes a report ending with a human validation plan: landing-page smoke test copy, behavior-based survey questions, and specific communities to post in.

Designed to be honest, not encouraging: the verdict must steelman the opposing case, and thin evidence gets flagged as low-confidence.

## Structure

```
market-research/
├── SKILL.md                    # workflow + phase instructions
└── references/
    ├── query-recipes.md        # concrete search query patterns per phase
    ├── scoring-rubric.md       # scoring anchors, weights, verdict mapping, overrides
    └── report-template.md      # standard report format
```

## Installation

**Claude Code:** copy this folder into `.claude/skills/` in your project (or `~/.claude/skills/` for global use).

**Claude.ai / Claude Desktop:** package the folder as a `.skill` file and upload it, or paste SKILL.md as a capability.

The skill auto-adapts to available tools: it prefers Tavily / Firecrawl MCP servers when connected, and falls back to built-in web search otherwise.

## Usage

Just ask things like:

- "Research this idea: a Chrome extension that extracts structured data from any page locally"
- "Is there demand for a local-first meeting assistant?"
- "Should I build X? Who are the competitors?"

You'll get `market-research-<idea>.md` with the full report and a short verdict in chat.

## License

MIT
