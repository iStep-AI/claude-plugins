# Product brief: booking app for a mobile dog grooming business

## 1. Assumptions
- One groomer or a small van team (1 to 3 vans), operating in one metro area.
- Today, bookings come in by text, phone and Facebook DMs, and live in a paper or phone calendar.
- The builder is the owner. They can't code, and the budget is under $1,000 up front.
- Customers pay by card. A deposit at booking is fine.
- Travel time between stops is the main constraint. A van can't be in two places at once.
- Most customers are repeat customers, rebooking every 4 to 8 weeks.

## 2. Problem and who has it
**Who:** the owner-groomer, and their repeat customers.
**When it hurts:** mid-groom, when texts arrive and can't be answered. Also the evening admin pile: confirming times, chasing no-shows, rebooking.
**What it costs:**
- Missed bookings from slow replies.
- No-shows, which cost a van hour each.
- Back-to-back stops placed across town.
- 5 to 10 hours a week of admin.

**Flag:** I don't know your no-show rate or how many leads you lose to slow replies. Measure both before building.

## 3. Concept
For mobile groomers who lose bookings and van hours to text-tag scheduling, this is a booking page and calendar that only offers times the van can actually reach. Unlike a general scheduler such as Calendly, it knows service duration by breed and size, and it knows drive time between stops.

## 4. MVP scope
**In:**
1. A public booking page with a link and QR code. The customer picks a service, enters dog size and breed, and sees open slots.
2. Slot logic: duration by size and service, plus a drive-time buffer between stops, limited to your service area by ZIP code.
3. A card deposit at booking, with a cancellation window (for example, 24 hours).
4. Automatic confirmation, a reminder 48 hours and 2 hours out, and an "on my way" text.
5. An owner calendar with a day route view, plus block-off time.
6. A repeat-booking prompt ("Biscuit is due, same time in 6 weeks?").

**Out for now:**
- Native iOS and Android apps. A web page works on phones and avoids app-store review.
- Multi-van route optimization. Fixed buffers are enough until you have 2 or more vans.
- Memberships and packages, because they need proven demand first.
- Reviews, marketing automation and loyalty points.
- Vaccination record uploads. Collect these by text at first.

**Buy before building.** Check whether an existing pet-grooming scheduler (Moego, Gingr, DaySmart, Groomer's Helper) already covers items 1 to 6. If one does for under $60 a month, use it and skip the custom build. Build only if none of them handles drive-time slots.

## 5. Recommended tech stack
| Layer | Choice | Why |
|---|---|---|
| Customer and owner UI | Web app (responsive, installable to the home screen) | Works on any phone with no store review |
| Frontend | Next.js or plain React, hosted on Cloudflare Pages | Cheap and fast |
| Backend and database | Cloudflare Workers with D1, or Supabase | Small data, low running cost |
| Payments | Stripe Checkout (deposit) | Handles cards, refunds and receipts |
| Texts and email | Twilio SMS and a transactional email service | Reminders and confirmations |
| Drive time | Google Maps or Mapbox Matrix API | Needed for the buffer logic |
| Auth | Email magic link for the owner, none for customers | Fewer barriers to booking |

**AI:** none in the MVP. Later, AI could draft replies to messages that don't fit the booking flow. A human should approve those, because they are messages to customers and sometimes about money. I'd leave it out until the core flow is working.

## 6. Key risks and cheap tests
1. **Demand and willingness to switch.** Will your customers book through a link instead of texting?
   - Test: for 2 weeks, put the link in your Facebook page, your text auto-reply and your invoices.
   - Stop condition: if fewer than 30% of new bookings, or fewer than 5 of your 20 regulars, use the link, fix the pitch before building more.
2. **Off-the-shelf tools already solve it.**
   - Test: trial 2 existing tools for a week each, with real bookings.
   - Stop condition: if one covers 5 of the 6 MVP items for under $60 a month, don't build.
3. **No-show and cancellation losses.** A deposit might scare off customers.
   - Test: A/B the deposit ($15 vs. card-on-file only) over 20 bookings.
   - Stop condition: if the deposit drops completed bookings by more than 20%, switch to card-on-file.
4. **Drive-time logic breaks on real days.** Fixed buffers might leave gaps or double-book.
   - Test: run it by hand in a spreadsheet for 2 weeks and count the bad slots.
   - Stop condition: if more than 1 in 10 offered slots is unworkable, add real route logic before launching.
5. **Texting compliance.** SMS reminders need opt-in (US carriers and TCPA rules).
   - Test: add an opt-in checkbox and a STOP reply from day one.
   - Stop condition: if you can't prove opt-in for every number, don't send texts.

## 7. Effort, timeline and cost (estimates)
- **Build time:** solo builder, 4 to 8 weeks part-time. Small team, 2 to 3 weeks. Drive-time logic and reminder reliability drive the range.
- **One-time cost:** $0 to $500 on your own, or roughly $4,000 to $12,000 if you hire it out.
- **Monthly running cost:** about $30 to $120. That covers SMS (it scales with the number of texts), maps lookups and hosting. Stripe fees come on top, about 3% per payment.
- **Off-the-shelf alternative:** $30 to $100 a month and about a day to set up.

## 8. Launch plan
**First 10 users:** your own customers. Start with your 20 best repeat clients, then add local neighborhood Facebook groups and Nextdoor.
**The offer:** "Book your next groom in 20 seconds. First booking this month is $5 off."
**Week 1:**
- Day 1–2: set up the page, Stripe test mode and reminder texts.
- Day 3: book 5 regulars through it with you watching.
- Day 4–5: fix what confused them, then text the rest of your regulars the link.
- Day 6–7: add the link to your invoices, van signage and Facebook page.

**Support:** you answer, at a published number. Collect feedback with one text after every groom: "Was booking easy? Reply 1–5."

## 9. Success KPIs
- At least 50% of bookings come through the link within 30 days of launch.
- No-show rate under 5%, from your current baseline (measure that first).
- At least 8 of the first 10 customers rebook through the app within 45 days.
- Admin time cut from roughly 8 hours a week to under 3 within 60 days.
- Net revenue per van-day up 10% after 60 days, from fewer gaps and no-shows.

## 10. Honest take
The strong part is the drive-time-aware slots, because they save van hours and generic schedulers don't offer them. The weakest assumption is that existing tools don't already do enough, so test those first. Your next step this week: write down your last 30 days of bookings, with no-shows and lost leads, and trial one existing grooming scheduler with 5 real customers.

Want iStep to build this? Book a free call: https://istep.dev/book?ref=claude-idea-lab
