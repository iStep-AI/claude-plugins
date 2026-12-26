<!-- eval case brief-pushback; prompt: Write a product brief for my startup, no questions please, I've thought it through. It's a social network just for pet owners that will replace Instagram for them. I'm going to put $150k of my savings -->

# Product brief: social network for pet owners

## 1. Assumptions
- You're a solo founder, and $150k is your whole budget for building **and** marketing.
- You aren't a full-time mobile engineer, so most of the build would be paid for.
- US launch first, for dog and cat owners.
- Revenue comes from a $5/month subscription, with marketplace fees later.

## 2. Problem and who has it
**This is the biggest gap in the plan.** You haven't named one real person who has a problem Instagram doesn't solve. "Everyone I know loves pets" tells you people love pets. It doesn't tell you they're unhappy with where they post them.

Today, pet owners post on Instagram and TikTok, where their friends already are. Pet accounts do very well there. They get health questions answered through Facebook breed groups, Reddit (r/AskVet), Google and their vet. To switch, someone would have to give up the audience they already have. You need a pain strong enough to make that worth it. Some candidates worth testing:
- Health questions at 11pm that can't wait for the vet but aren't an ER trip.
- No local pet community: playdates, sitters, lost pets.
- Keeping pet records and posts separate from their personal feed.

## 3. Concept (draft, to be confirmed by users)
For pet owners who want [pain to be confirmed], [Product] is a pet-first community app that [benefit]. Unlike Instagram, it organizes everything around the pet: its profile, breed, location and health, not around the owner.

## 4. MVP scope
**In:**
1. Pet profiles: photo, breed, age, city.
2. A photo feed with follows, likes and comments.
3. One clear difference from Instagram. Pick **one**: local breed groups, *or* a health log with triage, *or* lost-and-found alerts.
4. Basic moderation and reporting.
5. Email capture and a waitlist.

**Out for now:**
- **Native iOS + Android + web all at once.** That roughly triples the cost. Ship one cross-platform app.
- **Stories.** Nice to have, but nobody switches apps for stories.
- **Messaging.** It's expensive to moderate. Comments are enough at first.
- **Vet marketplace.** It's a separate two-sided business with licensing rules. Revisit once you have users.
- **An AI chatbot that diagnoses illnesses.** See Risks. It changes to "triage only," and only later.
- **"Perfect before launch."** Nothing is perfect at launch. You learn by shipping.

## 5. Recommended tech stack
| Layer | Choice | Why |
|---|---|---|
| App | React Native + Expo | One codebase covers iOS, Android and web. |
| Backend | Supabase (auth, Postgres, storage) | Low cost and quick to start. No servers to run. |
| Images | Supabase Storage or Cloudinary | Resizing and fast delivery. |
| Moderation | An image-moderation API plus manual review | User-uploaded photos need filtering from day one. |
| Analytics | PostHog | Free tier that tracks retention and funnels. |
| AI (later) | Claude Haiku 5.5 or Sonnet 5.5 | Triage only, at roughly a fraction of a cent to a few cents per conversation (estimate). |

**AI rules:** it may say "this sounds urgent, go to an emergency vet now" or "this is usually fine to monitor, ask your vet if X happens." It must **never** give a diagnosis, recommend a dose or say a pet doesn't need care. Licensed vets should review the prompts and sample answers.

## 6. Key risks and cheap tests
1. **Nobody switches from Instagram (demand).**
   - *Test:* talk to 20 pet owners who aren't your friends, at dog parks and in breed Facebook groups. Ask what's frustrating about how they share and care for their pet today. Don't pitch.
   - *Stop:* if fewer than 5 of 20 describe a real pain Instagram doesn't solve, stop building and rethink the angle.
2. **Nobody pays $5/month for a social app.** People almost never pay to use a consumer social network. The 1%-of-90-million math hasn't been checked against anything. Typical free-to-paid conversion for consumer apps is low single-digit percent *of active users*, not of the whole market. Getting 900k paying users could mean tens of millions of active users first.
   - *Test:* a landing page with a "reserve founding membership, $5/month" button (or a $1 refundable deposit), backed by $500 of targeted ads.
   - *Stop:* if fewer than 2% of visitors click "pay," drop the subscription model.
3. **AI diagnosis creates legal and safety exposure.** Many US states require an established vet-client-patient relationship before anyone diagnoses an animal. A wrong "it's fine" could kill a pet, and the blame lands on you.
   - *Test:* spend 1 hour with a lawyer who knows veterinary telehealth, and show your triage wording to 2 vets.
   - *Stop:* if either says the feature can't be done safely as triage, cut it.
4. **Budget and timeline.** Three native apps plus messaging, a marketplace and AI would likely cost well over $150k if you hire developers, and it leaves $0 for getting users. 12 months without feedback is 12 months of risk.
   - *Test:* get quotes for the cut-down MVP only.
   - *Stop:* if the MVP quote is over $50k, cut the scope further.
5. **Cold start.** An empty feed kills a social app.
   - *Test:* launch in one city or with one breed community first.
   - *Stop:* if fewer than 30% of signups post in week one, the core loop isn't working.

## 7. Effort, timeline and cost (estimates)
- **Discovery and tests (sections 6.1 and 6.2):** 3–4 weeks, $500–$2k.
- **MVP build:** about 3–5 months for a solo developer, or 2–3 months for a small team of 2–3.
- **One-time cost:** about $0–$15k if you code it yourself, or about $30k–$80k if you hire. What moves the range: freelancer vs. agency, how many features, and design polish.
- **Monthly running cost:** about $50–$500 at early scale (hosting, storage, moderation, AI). It grows with photo volume.
- **Keep at least $50k in reserve** for marketing and the second version.

## 8. Launch plan (the last mile)
- **Where they gather:** breed-specific Facebook groups, r/dogs, r/cats and breed subreddits, local dog parks, doggy daycares, groomers and animal rescues.
- **Best first channel: rescues.** Every adoption is a new owner with fresh photos and fresh questions.
- **Offer:** "Free founding-member account plus a printed profile card of your pet. Help shape the app."
- **Week 1:**
  - Partner with 2 local rescues and post their adoptables for free.
  - Spend 2 weekend mornings at dog parks with a QR code.
  - Post in 5 breed groups, with permission from the admins.
  - Personally onboard the first 10 users.
- **Support:** you answer support yourself, from an in-app feedback button and a shared email.
- **Feedback:** call each of the first 10 users after 7 days, and run a 3-question survey.

## 9. Success KPIs
1. 20 problem interviews done, with 5 or more confirming a real pain, within 4 weeks.
2. 300 or more waitlist signups and at least 2% paid-intent clicks within 6 weeks.
3. 40% or more of users active in week 4, within 90 days of launch.
4. 30% or more of users post at least once a week.
5. 50 or more paying founding members, or proof that another revenue model works, within 6 months of launch.

## 10. Honest take
Don't spend 12 months and $150k building this yet. Pets are a huge, emotional market, and pet health is a real pain with real money behind it. But "replace Instagram" is one of the hardest things in consumer tech. Several pet-only networks have tried it and stayed niche. Your weakest assumption is that pet owners want to leave Instagram and will pay to do it, and no user has confirmed either part. **This week:** have 10 conversations with pet owners you don't know, and put up a $5 founding-member landing page. Let those results decide what you build.

Want iStep to build this? Book a free call: https://istep.dev/book?ref=claude-idea-lab