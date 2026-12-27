# iStep Claude Plugins

**innovative Solutions To Everyday Problems.** Free plugins for Claude Code from [iStep](https://istep.dev), the Charleston, SC team that builds AI agents that do real work, from idea to launch.

This repo is a Claude Code plugin marketplace with two plugins.

## iStep Idea Lab (`istep-idea-lab`)

Three skills that take you from "I have an idea" to "people are paying for it". They're honest on purpose: they push back on weak assumptions, give estimates as ranges, and tell you when to test before you build.

| Skill | What it does |
|---|---|
| `idea-to-brief` | Asks up to 5 sharp questions (or none, if your idea is already detailed), then writes a one-page product brief: problem and who has it, concept, MVP scope in and out, recommended tech stack and why, key risks with a cheap test and a stop condition for each, effort / timeline / cost ranges, a launch plan for your first 10 users, and success KPIs. |
| `launch-checklist` | For a product that's built or nearly built: a prioritized last-mile checklist (P0 blocks launch, P1 first week, P2 first month) covering legal and privacy basics, payments, onboarding, support, analytics, first customers and a pricing test. Every item has a why and a "done when" check. |
| `ai-readiness` | A small-business AI readiness check: about 8 quick questions, then a scorecard across Assess / Strategize / Build / Deploy / Govern / Optimize, the one best process to automate first, data and approval rules, and a 30-day plan. |

Claude picks the right skill from what you type. You can also call one directly, e.g. `/istep-idea-lab:idea-to-brief`.

## iStep Tax Planner (`istep-tax-planner`)

Give Claude last year's tax return and answer a few questions about this year. You get a one-page interactive calculator for your 2026 federal + state refund, with sliders for 401(k), HSA, IRA, business spending, Roth conversion, selling investments, charity and pay changes, plus what it would take to drop a tax bracket (and what that would really cost you). It re-creates last year's return first and shows how closely it matches, so you know the math is right.

```
/plugin install istep-tax-planner@istep
```

Try: "Here's my 2025 return. How much will I get back for 2026?"

An estimate to plan with, not tax advice. The calculator page makes no network calls.

## Install

In Claude Code:

```
/plugin marketplace add iStep-AI/claude-plugins
/plugin install istep-idea-lab@istep
/plugin install istep-tax-planner@istep
```

Or from a terminal:

```bash
claude plugin marketplace add iStep-AI/claude-plugins
claude plugin install istep-idea-lab@istep
claude plugin install istep-tax-planner@istep
```

## Try it

- "I want to build a booking app for my mobile dog grooming business."
- "Write a brief for an AI that answers my vacation rental guests' texts. No questions, just go."
- "We launch our invoicing tool for freelancers next Friday. What are we missing?"
- "I run a 12-person HVAC company. Where should we start with AI?"

## Privacy

The skills run inside your own Claude session. The Idea Lab skills never ask for personal data. The Tax Planner reads the tax return you choose to share, inside your own session, and never asks for Social Security or account numbers. None of them call any outside service or send anything anywhere. You own your setup.

## License

MIT. See [LICENSE](LICENSE).

---

**Built by [iStep](https://istep.dev)**, founded by Jeff Calabro in Charleston, SC. Want us to build your idea? [Book a free call](https://istep.dev/book?ref=claude-idea-lab).
