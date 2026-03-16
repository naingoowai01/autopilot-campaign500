# Autopilot Agency — $97/mo Website Offer Campaign Plan

> A fully agent-run micro-SaaS agency that autonomously scrapes leads, audits websites, builds demo sites, and runs outreach to convert 1,000 home service businesses into $97/month subscribers.

## Architecture

```
OpenClaw (VPS) → Google Maps API → Lead Scraping → Website Audit → Demo Build (Astro) → Outreach (Gmail/Twilio) → Stripe Payment → Postgres CTM
```

**Stack:** OpenClaw + n8n | Astro (static sites) | Cal.com (booking) | Twilio (SMS) | Postmark/Gmail (email) | Stripe (billing) | Postgres (data lake)

**No GHL.** Fully open-source fulfillment. The customer never sees a dashboard — they get SMS/chat notifications when leads come in. Autopilot, not copilot.

---

## Target Market

| Attribute | Detail |
|---|---|
| **Primary Niche** | Home Services (HVAC, Plumbing, Electrical, Roofing, Landscaping) |
| **Why** | 30-40% have no website, $350 avg customer acquisition cost (makes $97/mo a no-brainer), $23K customer LTV (HVAC avg), only category with growth in 2024 (+11% YoY), 2.5M businesses in US |
| **Secondary Niche** | Salons & Barbershops (layer after validating home services) |
| **Tertiary Niche** | Med Spas (smaller pool, highest willingness to pay) |
| **Geography** | US Sun Belt suburbs — highest business formation, lowest digital maturity |

---

## Campaign Math

| Metric | Value |
|---|---|
| Total target zip codes | 100 |
| Est. home service businesses per zip | ~150 avg |
| Total addressable businesses | ~15,000 |
| Target customers | 1,000 |
| Required conversion rate | 6.7% |
| Revenue at 1,000 customers | $97,000/month |
| Est. outreach needed (3% reply, 30% close) | ~111,111 emails total |

---

## Files in This Repo

| File | Description |
|---|---|
| [`targeting/metros.md`](targeting/metros.md) | 10 ranked metro areas with rationale |
| [`targeting/zipcodes.csv`](targeting/zipcodes.csv) | All 100 target ZIP codes with metadata |
| [`outreach/sequence.md`](outreach/sequence.md) | 8-step outreach sequence |
| [`templates/website-spec.md`](templates/website-spec.md) | Website template specification for home services |
| [`config/scraping-queries.md`](config/scraping-queries.md) | Google Maps API queries by niche and zip |

---

## Quick Start for Coding Agents

1. **Lead Scraping:** Use `targeting/zipcodes.csv` → feed each ZIP into Google Places API with queries from `config/scraping-queries.md`
2. **Website Audit:** For each lead, run Lighthouse/Selenium audit on their current website (if exists)
3. **Demo Build:** Use `templates/website-spec.md` to generate Astro static site per lead
4. **Outreach:** Follow `outreach/sequence.md` — email Day 2, follow-up Day 5, SMS Day 7, social proof Day 10, break-up Day 14
5. **Data Storage:** Log everything to Postgres for CTM training

---

## Sources

- [Yelp State of Services 2024](https://trends.yelp.com/state-of-services-2024.html)
- [SBA Office of Advocacy 2025](https://advocacy.sba.gov/wp-content/uploads/2025/06/United_States_2025-State-Profile.pdf)
- [Housecall Pro HVAC Statistics](https://www.housecallpro.com/resources/hvac-industry-statistics/)
- [ServiceTitan Home Services Statistics](https://www.servicetitan.com/blog/home-services-industry-statistics)
- [Valve+Meter Research](https://valveandmeter.com/blog/marketing/how-many-home-services-professionals-us/)
- [Forbes/CoStar Metro Rankings 2025](https://www.forbes.com/sites/markfaithfull/2025/12/17/sunbelt-states-dominate-store-growth-as-southern-retail-metros-heat-up/)
- [Opendoor Hottest ZIP Codes 2024](https://www.opendoor.com/articles/opendoor-2024-hottest-zip-codes)
- [Bush Center Metro Growth Rankings](https://www.bushcenter.org/publications/people-and-businesses-are-still-moving-to-americas-most-growth-friendly-metro-areas-mostly-in-the-sun-belt)
- [Square Beauty & Wellness Trends 2023](https://squareup.com/us/en/press/wellness-trends)
- [Network Solutions Small Business Website Statistics](https://www.networksolutions.com/blog/small-business-website-statistics/)
