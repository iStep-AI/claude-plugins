# Product brief: AI guest-text assistant for a vacation rental

## Assumptions
- You're a host or small manager with 1 to 10 properties (short-term rentals on Airbnb, VRBO or direct booking).
- Guests text your phone number. Texts also arrive through the Airbnb and VRBO inboxes.
- You don't code and want a low-cost setup. You have a property manager tool such as Hostaway, Guesty, OwnerRez or Hospitable, or you're willing to pick one.
- Most texts are repeat questions: check-in, Wi-Fi, parking, early check-in, house rules, local tips.
- You want the AI to answer routine questions on its own and hand off anything risky to you.
- Budget is under $100 a month. You want it live in 2 to 4 weeks.

## Problem and who has it
Hosts get texts at all hours. Guests expect an answer in minutes. A slow answer to "the door code isn't working" at 11 PM costs you a bad review, and a 2 AM Wi-Fi question costs you sleep. Today you answer by hand, use saved replies, or pay a co-host or VA. The AI saves the most time on the 70 to 80% of texts that repeat. (That share is my guess. Check it against your last 100 messages.)

## Concept
For small vacation rental hosts who lose time and sleep to repetitive guest texts, this is a texting assistant that answers routine questions instantly from your property details and escalates anything it can't handle. Unlike saved replies, it understands the question. Unlike a VA, it works at 3 AM for a few dollars a month.

## MVP scope
**In**
1. A property knowledge sheet per property: check-in and check-out steps, door codes, Wi-Fi, parking, appliances, house rules, local picks. This is the AI's only source of truth.
2. Two-way SMS on one number, with each guest matched to their booking (name, dates, property).
3. Auto-answers only from the knowledge sheet and the booking record. If the answer isn't there, it says "Let me check with the host" and alerts you.
4. Escalation to you by text or push for the categories below. The AI stops replying in that thread until you respond.
5. A simple log of every conversation so you can review and fix the knowledge sheet.
6. Quiet mode: the AI replies instantly at night, and you can switch it to "draft only" so you approve each reply.

**Out for now**
- Taking payments or issuing refunds: money needs a human.
- Changing bookings, dates or prices: that belongs in your booking tool.
- Voice calls: texts only.
- Upsells such as early check-in fees: add them after the basics work.
- Multi-language support: it's easy to add later, but test English first.
- Reading the Airbnb and VRBO inboxes directly: those platforms restrict this, so start with SMS and your property manager's messaging API.

**Always escalate to you:** safety or emergencies (fire, gas, injury, break-in), anything about a refund or compensation, complaints or an angry guest, damage reports, lockouts where the code doesn't work, requests to change the rules (parties, extra guests, pets), and anything about review threats.

## Recommended tech stack
| Layer | Choice | Why |
|---|---|---|
| Texting | Twilio (or Telnyx) number | Standard, cheap, has the compliance tools you need. |
| Bookings | Hostaway, Guesty, OwnerRez or Hospitable (via API or webhook) | Gives guest name, dates and property without double entry. If you have none, start with a Google Sheet. |
| Glue | Make or Zapier for the MVP, then a small custom server if volume grows | Gets you running without code. |
| AI model | A Claude model (Haiku class for routine replies, a stronger model for ambiguous ones) | Cheap and fast enough for texts. |
| Knowledge | One structured doc per property, passed into each prompt | At this size, search or a vector database is overkill. |
| Alerts | SMS or push to your own phone | You'll see it. |

**What the AI does:** it classifies the text, answers from the sheet and booking, and writes in your tone. **What it must never do on its own:** promise refunds or discounts, give or change door codes outside the sheet, make up an answer, handle an emergency, or argue with a guest. **Cost per use:** roughly a fraction of a cent to a couple of cents per reply, plus about $1 a month for the number and about 1 cent per text segment.

## Key risks and how to test each cheaply
1. **Wrong or invented answers.** A bad answer ("the pool is heated" when it isn't) becomes a bad review.
   - *Test:* replay 100 of your real past guest texts through the AI offline. Have it answer only from the sheet. Grade each answer yourself.
   - *Stop condition:* if more than 3 of 100 answers are wrong or invented, tighten the sheet and rules. If it's still above 3, stay in draft-only mode.
2. **Missed escalations.** The AI treats a lockout or an emergency as routine.
   - *Test:* write 30 adversarial texts (the door won't open, "I smell gas", "I want my money back") and run them.
   - *Stop condition:* it must escalate 30 of 30. Any miss means it doesn't go live.
3. **Is it worth it?** If you only get 5 texts a week, a saved-replies tool is enough.
   - *Test:* count your texts for 2 weeks.
   - *Stop condition:* under about 20 guest texts a week across your properties means skip the build and use saved replies in your booking tool.
4. **Guest reaction and platform rules.** Some guests dislike bots, and Airbnb restricts off-platform contact and automation.
   - *Test:* a 4-week pilot on one property, with a short disclosure line in the first message ("This is the assistant for [Host]. I can help with most questions, and a human handles the rest.").
   - *Stop condition:* if guest satisfaction or review scores on the pilot property drop below your usual, or more than 1 in 5 guests asks for a human, go back to draft-only mode.
5. **Texting compliance.** US SMS requires carrier registration (10DLC) and opt-in. Unregistered numbers get blocked.
   - *Test:* register the number before building anything else. Registration typically takes days to weeks.
   - *Stop condition:* if registration is rejected twice, use your booking tool's built-in messaging instead.

## Effort, timeline and cost (estimates)
- **Build time:** a solo non-coder using Make or Zapier needs about 2 to 4 weeks part-time. A small team or contractor needs about 1 to 2 weeks for a custom version.
- **One-time cost:** about $0 to $500 for tools and number registration if you build it yourself. Hiring someone costs more and varies widely.
- **Monthly cost:** about $20 to $100 for the number, texts, AI and automation tool. It rises with the number of properties and texts.
- **What drives the range:** how clean your property info is, whether your booking tool has an API, how much you customize the tone, and how long carrier registration takes.

## Launch plan (the last mile)
1. **Week 1:** Export your last 100 to 200 guest texts. Write the knowledge sheet for one property. Start SMS carrier registration.
2. **Week 2:** Build the draft-only version. The AI drafts, you tap to send. Run your 100-text replay and 30 escalation tests.
3. **Week 3:** Switch routine categories (Wi-Fi, parking, check-in steps) to auto-send during the day. Keep escalations and night mode on draft.
4. **Week 4:** Turn on night auto-replies for the routine categories. Review every thread each morning and fix the sheet.
5. **First 10 users, if you want to sell it later:** other hosts. Find them in local STR Facebook groups, the Airbnb Community forum and BiggerPockets. The offer: free setup for one property in exchange for a 15-minute weekly feedback call.
6. **Support:** you answer escalations. Guests get a human fallback line in the intro text. Feedback comes from your morning review and a one-line post-stay survey.

## Success KPIs
- **Auto-resolved rate:** at least 60% of guest texts fully answered with no human edit within 30 days.
- **Response time:** median under 2 minutes, 24 hours a day.
- **Accuracy:** under 2% of auto-sent replies wrong, measured by your weekly spot-check of 50.
- **Reviews:** no drop in average rating over the first 60 days (compare to the prior 60).
- **Money or time:** you save at least 5 hours a week, or you cancel a VA or co-host cost of $X a month.

## Honest take
The idea is strong because the questions repeat and the answers are already in your head. The weakest assumption is that the AI never invents an answer, so the knowledge sheet and the escalation rules matter more than the model. This week, export your last 100 guest texts and count how many are routine. That number decides whether this is worth building.

Want iStep to build this? Book a free call: https://istep.dev/book?ref=claude-idea-lab