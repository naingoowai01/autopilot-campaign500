# Outreach Sequence — 8 Steps Over 14 Days

## Overview

Each lead gets a personalized demo website built BEFORE outreach begins. The demo IS the pitch — no slide decks, no discovery calls, no proposals. "Here's your new website. Want to keep it for $97/month?"

---

## Sequence

### Step 1: Scrape Leads from Google Maps
- **Timing:** Day 1
- **Channel:** Google Places API
- **Action:** Query each target ZIP code for home service businesses (HVAC, plumbing, electrical, roofing, landscaping). Extract: business name, phone, website URL, rating, review count, address.
- **Filter criteria:** Rating < 4.5, review count < 100, website missing OR website scores < 70 on Lighthouse.

### Step 2: Audit Current Website
- **Timing:** Day 1
- **Channel:** Automated (Lighthouse/Selenium)
- **Action:** For each lead with a website, run automated audit scoring: mobile-friendliness, page speed, SEO basics, booking form presence, SSL, design age.
- **Output:** Audit score 1-10. Leads with no website = automatic 0. Leads with score < 5 = high priority.

### Step 3: Auto-Build Demo Website
- **Timing:** Day 1–2
- **Channel:** Agent (Astro static site generator)
- **Action:** Generate a personalized 5-page demo website using the lead's actual business name, phone, address, services, and Google reviews. Deploy to a demo subdomain (e.g., `demo-smithplumbing.yourdomain.com`).
- **Template:** See [`templates/website-spec.md`](../templates/website-spec.md)

### Step 4: Cold Email #1 — The Demo
- **Timing:** Day 2
- **Channel:** Gmail or Postmark
- **Subject:** `I built {business_name} a new website`
- **Theme:** "We built you a new website — take a look"
- **Body:** Short. Link to their live demo site. No selling. Just "we noticed your business could use a better online presence, so we built this for you. Take a look: [demo link]"

### Step 5: Follow-up Email #2 — Competition Angle
- **Timing:** Day 5
- **Channel:** Gmail or Postmark
- **Subject:** `{business_name} vs. your competitors in {zip_code}`
- **Theme:** "Your competitors in [zip] are getting found online"
- **Body:** Show how many competing businesses in their zip code have modern websites. "There are 47 plumbers in 77493. The ones getting calls have websites that rank on Google. Here's yours: [demo link]"

### Step 6: SMS Follow-up
- **Timing:** Day 7
- **Channel:** Twilio
- **Message:** `Hey {owner_first_name}, did you see the website we built for {business_name}? Check it out: {demo_link} — it's yours to keep for $97/mo if you want it. Reply STOP to opt out.`

### Step 7: Follow-up Email #3 — Social Proof
- **Timing:** Day 10
- **Channel:** Gmail or Postmark
- **Subject:** `How {similar_business} in {city} got 3x more calls`
- **Theme:** Social proof / case study
- **Body:** "[Similar business type] in [nearby city] went from 2 calls/week to 8 calls/week after launching their website. Your demo is still live: [demo link]. $97/month, cancel anytime."

### Step 8: Break-up Email
- **Timing:** Day 14
- **Channel:** Gmail or Postmark
- **Subject:** `Should I take down your demo site?`
- **Theme:** Scarcity / loss aversion
- **Body:** "We built a free demo website for {business_name} two weeks ago. We're cleaning up unused demos this Friday. If you want to keep yours live, reply to this email or visit [demo link]. Otherwise, no hard feelings — we'll take it down."

---

## Key Metrics to Track

| Metric | Target | Action if Below Target |
|---|---|---|
| Email open rate | > 40% | Improve subject lines |
| Reply rate | > 10% | Improve email body / demo quality |
| SMS response rate | > 5% | Adjust timing / message |
| Demo → Close rate | > 30% | Improve demo site quality |
| Close rate by metro | Compare across 10 | Shift budget to best-performing metros |
| Close rate by ZIP | Compare within metros | Deprioritize low-performing ZIPs |

## Compliance Notes

- CAN-SPAM: Include physical address and unsubscribe link in all emails
- TCPA: Include opt-out language in all SMS ("Reply STOP to opt out")
- Only contact business email addresses (not personal)
- Do not send more than 50 emails/day per sending domain initially (warm up)
