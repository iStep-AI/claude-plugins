<!-- eval case launch-saas; prompt: We launch our invoicing web app for freelancers next Friday. It's Next.js on Vercel with Stripe subscriptions at $12/month, and it stores our users' client names and emails. Two of us built it. What a -->

**Assumptions:** web app, B2C/B2B freelancers in multiple countries (including the EU/UK), your own database behind Vercel, you send invoice emails on users' behalf, launch date Friday Jan 1, 2027.

**Note on the date:** next Friday is New Year's Day. Few people will see a launch that day, and support is harder on a holiday. Consider going live quietly on the 1st and announcing on Tuesday the 5th.

## Biggest risks right now
1. **Users seeing each other's data.** In a multi-tenant invoicing app, the worst bug is one user seeing another's clients or invoices because of an unscoped query or a guessable ID.
2. **Stripe webhooks.** If they're unverified or not idempotent, you get paid users locked out or free users with access.
3. **No tested database restore.** You're holding your users' business records. Losing them ends the company.

---

## P0: Blocks launch

**Security and data**
- [ ] **Every query is scoped to the logged-in user**: one missing `where userId =` leaks client PII across accounts. **Done when:** logged in as user B, you request user A's invoice, client, PDF and API URLs (change IDs by hand) and get a 404 every time. This includes server actions and route handlers, not just pages.
- [ ] **Auth is checked on the server, not only in middleware**: Next.js middleware alone has been bypassed before (CVE-2025-29927). **Done when:** each server action and API route checks the session itself, and Next.js is on the latest patched version.
- [ ] **Secrets are locked down**: **Done when:** no secret is in a `NEXT_PUBLIC_` variable, `.env` was never committed (check git history), production and preview environments use different keys, and preview deployments don't point at the production database.
- [ ] **Rate limits on login, signup, password reset and "send invoice"**: without them, your domain becomes a spam relay and accounts get brute-forced. **Done when:** the 11th rapid attempt is blocked.
- [ ] **Database backups with a tested restore**: **Done when:** point-in-time recovery is on and you've actually restored a copy to a scratch database and checked the row counts.
- [ ] **Shared access and 2FA on every account**: with two founders, losing one laptop or one person can't lock you out. **Done when:** both of you have admin access with 2FA on Vercel, Stripe, the database, DNS/registrar, the email provider and GitHub, and recovery codes are stored somewhere you both can reach.

**Legal and privacy** (this isn't legal advice; invoicing touches finance and tax, so a short lawyer review is worth it)
- [ ] **Privacy policy that matches what you actually collect**: your users' clients' names and emails count, and so do your sub-processors (Vercel, Stripe, the database host, the email provider, analytics). **Done when:** the policy names each of those, plus what's stored, why, where, and how long it's kept.
- [ ] **Terms of service and a DPA**: for client data, your users are the data controller and you are the processor, and EU/UK users will ask for a data processing agreement. **Done when:** the terms are linked at signup and a standard DPA is downloadable.
- [ ] **Account deletion and data export**: GDPR/CCPA require them, and freelancers need their invoice history when they leave. **Done when:** a user can export invoices and clients (CSV/PDF) and delete their account, and deletion actually removes the rows or schedules their removal.
- [ ] **Cookie consent only if you need it**: **Done when:** you either use only essential cookies plus cookieless analytics, or you show a consent banner to EU visitors.
- [ ] **Business entity and Stripe account in its name**: **Done when:** Stripe is verified under the business with payouts going to a business bank account.

**Payments**
- [ ] **Live keys and a live webhook endpoint**: **Done when:** production uses `sk_live_`, a live webhook secret, and live price IDs, and the test-mode price IDs are gone from the code.
- [ ] **Webhooks verify signatures and are idempotent**: **Done when:** the handler checks the Stripe signature, safely ignores duplicate events, and handles `checkout.session.completed`, `customer.subscription.updated/deleted` and `invoice.payment_failed`.
- [ ] **A real end-to-end purchase**: **Done when:** a real card pays $12, access unlocks, a receipt email arrives, you refund it, and both the charge and the refund show in the Stripe dashboard.
- [ ] **Failed payments and cancellations behave sensibly**: **Done when:** Smart Retries and dunning emails are on, the Customer Portal lets users cancel and update their card, and a lapsed user can still view and export their old invoices. Don't hold their records hostage.
- [ ] **Sales tax/VAT on your $12**: **Done when:** Stripe Tax is on (or you've made a deliberate decision about where you're registered) and prices are clearly shown as tax-inclusive or tax-exclusive.
- [ ] **Refund policy visible before purchase**: **Done when:** it's linked on the pricing page and at checkout.

**Email deliverability** (your core feature sends email)
- [ ] **SPF, DKIM and DMARC on your sending domain**: otherwise invoices land in spam and users blame you for late payments. **Done when:** a test invoice to Gmail and to Outlook lands in the inbox, and mail-tester.com scores 9 or higher.

## P1: First week
- [ ] **Fast first result**: **Done when:** a new user can create a client and send a first invoice in under 3 minutes, the empty state points them to that action, and password reset works.
- [ ] **Works on a phone**: **Done when:** signup, creating an invoice and viewing the invoice PDF all work on iOS Safari and Android Chrome.
- [ ] **Error monitoring and uptime checks**: **Done when:** Sentry (or similar) alerts you both on new errors, and an uptime monitor checks the homepage and a health route that touches the database.
- [ ] **Five key events tracked**: signed up, first invoice sent, subscribed, invoice marked paid, returned in week 2. **Done when:** you can see each one in a dashboard.
- [ ] **One support channel with an owner**: **Done when:** a support@ address or in-app widget exists, one named person answers within 24h, and canned replies are written for the three likely questions (how to cancel, invoice didn't arrive, how to add my logo or tax ID).
- [ ] **Disclaimer on invoice compliance**: invoice rules differ by country (VAT numbers, required fields), and that's on the user. **Done when:** your terms say so, and the invoice template has optional fields for tax ID and VAT.

## P2: First month
- [ ] **First 20 customers by name**: **Done when:** you have a list of 20 specific freelancers or communities (subreddits, Slack groups, your own network) and the exact message you'll send, such as a free first month for feedback.
- [ ] **Week-1 feedback loop**: **Done when:** you've had a 15-minute call or survey with at least 5 users.
- [ ] **Pricing review**: **Done when:** a review date is on the calendar (for example Feb 1), you're measuring trial-to-paid and month-1 churn, and you've agreed in advance on the trigger. For example, trial-to-paid under 5% means test a free tier or annual pricing, and over 25% means test a higher price.

**Skipped:** nothing. Every area applies.

---

## Launch-day plan
Morning: one of you runs one more real $12 purchase and refund and sends a test invoice to Gmail, then switches on the announcement. The other watches Sentry, the Stripe webhook logs and the support inbox all day. Agree in advance who can roll back on Vercel.

Need a hand with the last mile? iStep can help: https://istep.dev/book?ref=claude-idea-lab