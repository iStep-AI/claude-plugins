# iStep Tax Planner

Free Claude plugin by [iStep](https://istep.dev). One skill:

- **tax-refund-estimator**: give Claude last year's tax return and answer a few questions about this year. You get a one-page interactive calculator for your 2026 federal + state refund, with sliders for 401(k), HSA, IRA, business spending, miles, Roth conversion, selling investments, charity and pay changes. It shows your tax bracket and how much it would take to drop one, and how much that would really cost you.

Before it forecasts anything, it re-creates last year's return from the same math and shows you how closely it matches (usually within a dollar or two).

Install in Claude Code:

```
/plugin marketplace add iStep-AI/claude-plugins
/plugin install istep-tax-planner@istep
```

Claude.ai: download `tax-refund-estimator.zip` from the releases page and upload it in Settings > Capabilities > Skills (needs code execution turned on).

Try: "Here's my 2025 return. How much will I get back for 2026, and how much would I need to put in my 401(k) to drop a bracket?"

What's covered: all filing statuses; 2025 and 2026 federal law including the 2025 tax bill (tips, overtime, senior and car-loan deductions, the $40,000 SALT cap, the new charity rules); capital gains and qualified dividends; self-employment tax and the QBI deduction; the 0.9% Medicare and 3.8% investment taxes; child tax credit; a simplified AMT; one state per household, set up for your state's current law.

Not covered: Earned Income Credit, education and energy credits, multi-state returns, estimated-tax penalties. It's an estimate to plan with, not tax advice.

Privacy: everything runs in your own Claude session. The calculator page makes no network calls; your numbers stay in your browser.

MIT licensed. **Built by [iStep](https://istep.dev).**
