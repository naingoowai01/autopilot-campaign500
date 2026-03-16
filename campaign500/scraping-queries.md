# Google Maps API Scraping Queries

## API Endpoint

Use Google Places Text Search API:
```
https://maps.googleapis.com/maps/api/place/textsearch/json?query={query}&key={API_KEY}
```

Or Places API (New) for better results:
```
POST https://places.googleapis.com/v1/places:searchText
```

---

## Queries by Niche

### HVAC (Priority — Sun Belt metros)
```
HVAC contractor in {zip_code}
AC repair in {zip_code}
air conditioning repair {zip_code}
heating and cooling {zip_code}
HVAC repair near {zip_code}
air conditioning installation {zip_code}
furnace repair {zip_code}
duct cleaning {zip_code}
```

### Plumbing
```
plumber in {zip_code}
plumbing repair {zip_code}
emergency plumber near {zip_code}
drain cleaning {zip_code}
water heater repair {zip_code}
plumbing contractor {zip_code}
```

### Electrical
```
electrician in {zip_code}
electrical contractor {zip_code}
electrical repair near {zip_code}
emergency electrician {zip_code}
```

### Roofing
```
roofing contractor {zip_code}
roof repair {zip_code}
roofer near {zip_code}
```

### Landscaping
```
landscaping {zip_code}
lawn care {zip_code}
landscaper near {zip_code}
tree service {zip_code}
```

### General Home Services (catch-all)
```
home repair {zip_code}
handyman {zip_code}
general contractor {zip_code}
home improvement {zip_code}
```

---

## Lead Filtering Criteria

After scraping, filter leads into tiers:

### Tier 1 — Hot (Contact First)
- No website at all
- Rating < 4.0
- Fewer than 10 reviews
- Business listed but minimal Google presence

### Tier 2 — Warm
- Has website but scores < 50 on Lighthouse mobile
- Website is not mobile-friendly
- No booking/contact form on website
- No SSL certificate (http only)
- Website looks dated (Bootstrap 3, table layouts, Flash references)

### Tier 3 — Cool (Contact Last)
- Has decent website but no online booking
- Website loads slowly (> 3 seconds)
- Missing key pages (no service area page, no reviews page)

### Skip — Do Not Contact
- Rating > 4.8 with > 200 reviews (already winning)
- Website scores > 80 on Lighthouse (they're fine)
- Part of a national franchise (ServiceMaster, Roto-Rooter, etc.)
- Already using a known website platform (Housecall Pro site, ServiceTitan, etc.)

---

## Deduplication

- Deduplicate by phone number (primary key)
- Same business may appear in multiple query results
- Store all leads in Postgres with unique constraint on phone number
- Track which query and ZIP code sourced each lead

---

## Rate Limiting

- Google Places API free tier: ~5,000 requests/month
- At 8 queries per ZIP × 100 ZIPs = 800 requests per full scrape cycle
- Leaves room for ~5 full cycles per month on free tier
- Budget $10/month cap for overages
- Stagger scraping: 10 ZIPs per day over 10 days

---

## Expected Yield

| Metric | Estimate |
|---|---|
| Leads per ZIP per query | 10-20 |
| Unique leads per ZIP (deduplicated) | 100-250 |
| Tier 1 (hot) leads per ZIP | 30-80 (30% of total) |
| Tier 2 (warm) leads per ZIP | 40-100 (40% of total) |
| Total Tier 1+2 across 100 ZIPs | 7,000-18,000 |
