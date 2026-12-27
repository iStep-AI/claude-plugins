# iStep Claude Plugins

**innovative Solutions To Everyday Problems.** Free plugins for Claude Code from [iStep](https://istep.dev), the Charleston, SC team that builds AI agents that do real work, from idea to launch.

This repo is a Claude Code plugin marketplace with seven plugins. Every skill also works in OpenClaw and is listed on ClawHub.

## For people who run AI agents

Five skills built from what we learned running our own crew of agents every night. Each one came out of a real failure.

### Spend Watchdog (`istep-spend-watchdog`)
Reads your Claude Code, Codex or generic agent logs and shows where the money went: tokens and estimated cost by model and day, plus loops, retried errors, cache misses, big models doing small jobs and runaway sessions, each with what to change. It never prints your prompts or file contents.

![Spend Watchdog report](plugins/istep-spend-watchdog/docs/demo.png)

### Secret Guard (`istep-secret-guard`)
Agents copy API keys and passwords into memory files and logs. Secret Guard finds them, moves each one into your OS secret store (macOS Keychain, Linux libsecret or 1Password) and leaves a pointer. Dry run by default, and safe to run twice.

![Secret Guard before and after](plugins/istep-secret-guard/docs/demo.png)

### Prove It (`istep-prove-it`)
Your agent can't say "done" until it shows proof: the real test results, the live page on iPhone, iPad, Android and desktop, console and link checks, and a PROOF.md that marks every claim VERIFIED, NOT VERIFIED or FAILED.

![Prove It device contact sheet](plugins/istep-prove-it/docs/demo.png)

### Logo to PCB (`istep-pcb-art`)
Turn any logo into a real, orderable circuit-board artwork: gold ENIG art, colored solder mask, silkscreen and decorative traces. You get fab-ready Gerbers, previews rendered from those files, a built-in design-rule check and the exact JLCPCB/PCBWay order settings. It's art, not a working circuit.

![Logo to PCB boards](plugins/istep-pcb-art/docs/demo.png)

### Crew Manager (`istep-crew-manager`)
Run several AI agents like a small company: a file-based task ledger, a sweep that tells the lead exactly what to act on (unanswered questions, loops, duplicates, unproven "done" claims, over-budget agents), a linter for worker briefs, and the ten management rules behind them.

![Crew Manager sweep](plugins/istep-crew-manager/docs/demo.png)

```
/plugin install istep-spend-watchdog@istep
/plugin install istep-secret-guard@istep
/plugin install istep-prove-it@istep
/plugin install istep-pcb-art@istep
/plugin install istep-crew-manager@istep
```

OpenClaw: `clawhub install <skill>` (spend-watchdog, secret-guard, prove-it, logo-to-pcb, crew-manager). Each plugin's README covers setup and requirements.

## For founders and small businesses

### iStep Idea Lab (`istep-idea-lab`)

Three skills that take you from "I have an idea" to "people are paying for it". They're honest on purpose: they push back on weak assumptions, give estimates as ranges, and tell you when to test before you build.

| Skill | What it does |
|---|---|
| `idea-to-brief` | Asks up to 5 sharp questions (or none, if your idea is already detailed), then writes a one-page product brief: problem and who has it, concept, MVP scope in and out, recommended tech stack and why, key risks with a cheap test and a stop condition for each, effort / timeline / cost ranges, a launch plan for your first 10 users, and success KPIs. |
| `launch-checklist` | For a product that's built or nearly built: a prioritized last-mile checklist (P0 blocks launch, P1 first week, P2 first month) covering legal and privacy basics, payments, onboarding, support, analytics, first customers and a pricing test. Every item has a why and a "done when" check. |
| `ai-readiness` | A small-business AI readiness check: about 8 quick questions, then a scorecard across Assess / Strategize / Build / Deploy / Govern / Optimize, the one best process to automate first, data and approval rules, and a 30-day plan. |

Claude picks the right skill from what you type. You can also call one directly, e.g. `/istep-idea-lab:idea-to-brief`.

### iStep Tax Planner (`istep-tax-planner`)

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

The skills run inside your own agent session. The Idea Lab skills never ask for personal data. The Tax Planner reads the tax return you choose to share, inside your own session, and never asks for Social Security or account numbers. Spend Watchdog, Secret Guard, Crew Manager and Logo to PCB work only on your own machine and send nothing anywhere. Prove It opens only the pages you point it at. None of them send your data to iStep. You own your setup.

## License

MIT. See [LICENSE](LICENSE).

---

**Built by [iStep](https://istep.dev)**, founded by Jeff Calabro in Charleston, SC. Want us to build your idea? [Book a free call](https://istep.dev/book?ref=claude-idea-lab).
