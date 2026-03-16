# Autopilot Agency — $97/mo Campaign Plan

> Target 1,000 home service businesses across 10 US Sun Belt metros with a $97/month demo website offer. All targeting data, metro rankings, and scraping queries in one folder.

## Architecture

```
OpenClaw (VPS) → Google Maps API → Lead Scraping → Website Audit → Demo Build (Astro) → Outreach → Stripe → Postgres CTM
```

**Stack:** OpenClaw + n8n | Astro (static sites) | Cal.com (booking) | Twilio (SMS) | Postmark/Gmail (email) | Stripe (billing) | Postgres (data lake)

---

## Target Market

| Attribute | Detail |
|---|---|
| **Primary Niche** | Home Services (HVAC, Plumbing, Electrical, Roofing, Landscaping) |
| **Why** | 30-40% have no website, $350 avg customer acquisition cost (makes $97/mo trivial), $23K customer LTV (HVAC avg), only category with growth in 2024 (+11% YoY), 2.5M businesses in US |
| **Secondary Niche** | Salons & Barbershops |
| **Tertiary Niche** | Med Spas |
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

---

## Files

| File | Description |
|---|---|
| [`metros.md`](metros.md) | 10 ranked metro areas with rationale |
| [`zipcodes.csv`](zipcodes.csv) | All 100 target ZIP codes with metadata |
| [`scraping-queries.md`](scraping-queries.md) | Google Maps API queries and lead filtering criteria |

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
- [Network Solutions Small Business Website Statistics](https://www.networksolutions.com/blog/small-business-website-statistics/)
