<!-- eval case ai-detailed; prompt: Give me an AI readiness check for my business, here are my answers so skip the questions. 1) 12-person residential HVAC company. 2) Phones: we miss calls after hours, and our office manager spends ~15 -->

# AI readiness check: 12-person residential HVAC company

I used your 8 answers as they are. Where I assumed something, I say so.

## Scorecard

| Area | Score | Why | To move up one point |
|---|---|---|---|
| **Assess** | 3 | You know your two main problems: missed after-hours calls and about 15 hrs/week of scheduling and quotes. | Count missed calls for one week (Housecall Pro or your phone provider's call log) and how long one quote takes. |
| **Strategize** | 3 | You have a clear 3-month goal: no missed leads and 10 hrs/week back. | Name one owner (I'm assuming the office manager) and give them 3 protected hours each week. |
| **Build** | 3 | Housecall Pro is a good base. Quotes in Word and requests in Gmail sit outside it. | Get quotes and new leads into Housecall Pro so everything is in one place. |
| **Deploy** | 3 | Your office manager is keen, but 3 hrs/week is tight, and techs will need to follow any new process. | Roll out one change at a time, and include one short tech briefing per change. |
| **Govern** | 1 | There are no rules yet. ChatGPT is used informally, and customer addresses and card data are involved. | Write the one-page rules in Step 4 before turning anything on. |
| **Optimize** | 2 | Your goals are measurable, but you have no baseline yet. | Record your before numbers in Week 1 and check them weekly. |

**Overall: Ready to start.** Spend Week 1 on the rules and the baseline numbers.

One thing to know up front: most of the 10 hours will come from moving quotes and booking into Housecall Pro, which is a process change rather than AI. AI's clearest job here is the phones.

## The beachhead: after-hours call capture

**Today's cost (estimate):** You don't have a missed-call count yet. In residential HVAC, one missed no-heat or no-AC call is often a job worth hundreds of dollars, and sometimes a replacement worth thousands. A few missed calls a week likely costs more than any tool you'd buy. You'll get the real count in Week 1.

**What the AI does:**
- Answers every after-hours call with a fixed greeting.
- Collects name, callback number, address, system type and the problem.
- Sorts each call as **emergency** or **routine**.
- Creates a lead or job request in Housecall Pro, or emails a summary.
- Sends the caller a fixed-wording text, such as "We got your request; we'll call by 9am."
- In phase 2, once it has proven reliable, it books routine visits into open slots.

**What humans still do:**
- The on-call tech handles emergencies.
- The office manager reviews every call transcript each morning and calls customers back.
- Staff handle all pricing, diagnosis and anything the script doesn't cover.

**Tool options (off-the-shelf first):**
1. **Housecall Pro's own AI answering add-on** (their CSR AI / AI team features). It writes straight into your job system. Check current pricing and what's included on your plan.
2. **An AI receptionist service built for home services**, such as Smith.ai (AI with live human backup) or Goodcall/Rosie (AI only). Ask whether it connects to Housecall Pro directly or through Zapier.

Either should fit well within $500/month. Confirm with a trial before you commit.

**Success number:** missed or abandoned after-hours calls per week, before vs after. The target is zero leads with no callback by 9am the next day. Also track how many after-hours leads become booked jobs.

**Runners-up:**
- **Quotes: Word → Housecall Pro estimates.** Build good/better/best templates with stored price-book items, and use optional AI to draft job descriptions. This is likely your biggest time saver (about 5–7 hrs/week, estimate) and low risk. It waits only because the phones cost you revenue and are quick to switch on. Start it in Week 3–4 if things are on track.
- **Online booking and automated reminders in Housecall Pro.** These cut back-and-forth scheduling calls and emails. They come after quotes because they depend on clean service types and time slots.

## Risks and governance

**Data leaving the building**
- **OK to send to vetted vendors** (Housecall Pro, the answering service): name, callback number, service address, problem description.
- **Never send to any AI tool**: card numbers, bank details, account logins.
- **Free/personal ChatGPT**: don't paste customer names, addresses or job histories. Use generic wording, or move to a business plan that doesn't train on your data.
- **Check each vendor's terms**: whether they use your data for training, how long they keep call recordings, and whether you can delete them.

**Card payments (PCI)**
- The AI must never take card details by phone.
- Payments go only through Housecall Pro's payment links or invoices.

**Call recording consent**
- Some states require every party's consent to record a call.
- The greeting must say the call is recorded and handled by an automated assistant.

**What the AI may do on its own:** follow the fixed script, collect details, send the fixed confirmation text, and (in phase 2) book routine visits into open slots.

**What it must hand to a person:**
- **Emergencies:** gas smell, CO alarm, no heat in freezing weather, or anyone vulnerable at home (elderly people, infants). The script tells gas or CO callers to leave the house and call 911 or the gas company first, then pages the on-call tech.
- Complaints, price questions, warranty disputes and anything off-script.

**Human approval:** no quote, price, discount, promise or marketing message goes out unless a person has approved it. This stays in place until the error rate is proven low.

**Accuracy:** the office manager reads every transcript daily for the first 30 days, then spot-checks. Log every error (wrong address, missed emergency, bad booking) and fix the script the same week. One missed emergency means pausing and reviewing before turning it back on.

**Access:** everyone gets their own login for Housecall Pro and each AI tool, with no shared passwords. Remove access the day someone leaves. Turn on two-factor login for Gmail and Housecall Pro.

**Regulations:** PCI DSS (card data), state call-recording laws, and state privacy laws on customer personal information may apply. Check with your adviser; this is not legal advice.

## 30-day plan

**Week 1: baseline and rules (owner)**
- Pull last month's missed-call count from Housecall Pro or your phone provider's call log, and time 3 quotes from start to sent.
- Write the one-page AI rules from the section above and share them with the team.
- Decide the emergency list and who is on call for each night.

**Week 2: set up (office manager, about 3 hrs)**
- Start a trial of 2 answering options and pick one.
- Write the script, the emergency handoff and the confirmation text, and connect it to Housecall Pro.
- Make 10 test calls covering a routine job, an emergency, a gas smell, a price question and an angry caller.

**Week 3: go live (office manager and on-call tech)**
- Switch on after-hours answering.
- Review every transcript each morning and call everyone back by 9am.
- In parallel, build the first 3 quote templates in Housecall Pro estimates.

**Week 4: tune and expand (office manager)**
- Fix script issues from the error log.
- Send all new quotes from Housecall Pro instead of Word, and time them again.
- Plan online booking and reminders for next month.

**Day 30 go/no-go (owner and office manager):**
- **Go** if no after-hours lead went without a callback, no emergency was mishandled, and quote time is clearly down. Then consider phase 2 booking and online scheduling.
- **No-go** on any mishandled emergency, or if the morning review takes more time than it saves. Fix the script, or switch to the human-backed option.

Want iStep to set this up with you? Book a free call: https://istep.dev/book?ref=claude-idea-lab