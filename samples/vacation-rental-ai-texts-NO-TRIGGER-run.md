# Product Brief: AI Guest Messaging Assistant for Vacation Rentals

## Summary
A text-message assistant that answers guests for a small vacation rental host, 24/7. It handles routine questions instantly, such as check-in, Wi-Fi, parking and local tips. It hands anything risky or unusual to the host, with a summary and a suggested reply. The goal is that guests feel looked after and the host stops being the front desk.

## Assumptions
- Host with 1 to 10 properties, self-managing, no staff.
- Guests text one number (SMS, plus WhatsApp later). Bookings come from Airbnb, VRBO and direct.
- Host keeps final say on money, safety and exceptions.
- US market, English first, Spanish second.

## Problem
Guests text at all hours: "What's the door code?", "Where do I park?", "The Wi-Fi isn't working." The host answers from a phone at dinner or at 2 AM. Slow replies lead to bad reviews. Most questions repeat from guest to guest.

## Goals
1. Answer 80% or more of guest texts with no host involvement.
2. Reply in under 30 seconds, any hour.
3. No wrong answers on codes, prices or policies. When unsure, escalate.
4. Cut host time on guest messaging by 80%.
5. Keep or raise average review scores.

## Non-goals (v1)
- Taking payments or issuing refunds.
- Negotiating price or approving discounts.
- Handling booking changes inside Airbnb or VRBO.
- Voice calls.

## Users
- **Guest:** wants a quick, friendly, correct answer by text. No app, no login.
- **Host:** wants fewer interruptions and wants to trust what is being said in their name.

## Core Features

**1. Guest Q&A from a property knowledge base**
- Host fills in a guided setup: check-in/out times, access instructions, Wi-Fi, parking, appliances, house rules, trash day, nearby restaurants and activities.
- The assistant answers only from that knowledge base and the booking record. It never invents facts.

**2. Booking awareness**
- Syncs reservations by calendar feed (iCal) at minimum, and by channel manager or API where available.
- Knows the guest's name, dates and property. It sends the door code only inside the check-in window, and only to the booked guest's number.

**3. Proactive messages**
- Booking confirmation and a pre-arrival message with directions, 2 days before.
- Check-in day instructions.
- A mid-stay check-in on day 2.
- Checkout reminder and a review request after the stay.
- Host can edit all templates.

**4. Escalation to the host**
Triggers an instant alert (text or push) with a summary and a drafted reply:
- Emergencies (fire, gas, injury, flooding, break-in): immediate alert to the host, plus emergency numbers to the guest.
- Anything about refunds, compensation, damage or complaints.
- Requests for early check-in, late checkout, extra guests or pets.
- Maintenance problems the guest can't fix with the troubleshooting steps.
- Low-confidence or angry messages.

**5. Host controls**
- Modes: Auto-reply, Draft-only (host approves each reply), or Off.
- Quiet hours for alerts and a backup contact, such as a cleaner or co-host.
- Full conversation log, with a button to correct a wrong answer and update the knowledge base.

**6. Maintenance triage**
Walks guests through basic fixes (breaker, thermostat, router restart). If that fails, it logs the issue and alerts the host or a preset vendor.

## Tone
Warm, brief, plain language, no emojis unless the guest uses them first. It says it is the host's virtual assistant if asked directly, and never claims to be human.

## Guardrails
- Never share the address or door code before the booking is confirmed and the check-in window opens.
- Never promise anything not in the knowledge base, such as discounts, extras or exceptions.
- Never give medical, legal or safety advice beyond "call 911" and the property's posted instructions.
- Verify the sender's number against the booking. Unknown numbers get a generic reply and no access info.
- Store guest data minimally, and honor STOP/opt-out for SMS.

## Success Metrics
| Metric | Target |
|---|---|
| Auto-resolved conversations | 80%+ |
| Median first reply time | under 30 seconds |
| Wrong-answer rate (host-flagged) | under 1% |
| Escalations answered by host within 15 min | 90% |
| Host time on messaging | down 80% |
| Review score | flat or up |
| Host weekly active use after 60 days | 80%+ |

## Rollout
- **Phase 1 (weeks 1-4):** One property, Draft-only mode, SMS, iCal sync. Prove accuracy.
- **Phase 2 (weeks 5-8):** Auto-reply mode, proactive messages, escalation alerts.
- **Phase 3 (weeks 9-12):** Multiple properties, Spanish, WhatsApp, channel manager integrations, review requests.

## Risks and Mitigations
- **Wrong or made-up answer:** answer only from the knowledge base, show a confidence check, escalate when unsure, and start in Draft-only mode.
- **Door code leak:** time-gate codes and verify the sender against the booking.
- **Missed emergency:** keyword and sentiment triggers go to a loud alert with a backup contact.
- **Guest dislikes talking to AI:** disclose it honestly and make "text me a human" always work.
- **Platform limits:** Airbnb and VRBO restrict messaging access, so v1 uses SMS to the guest's own number. Channel-inbox integration comes later via partners.

## Open Items (assumed above, easy to change)
Channel is SMS first. Pricing is a flat monthly fee per property. Host approves anything involving money. Say the word and I'll turn this into a spec, a pitch one-pager or a build plan.
