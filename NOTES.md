# Unrented.ai Site — Build Notes

## Status: ✅ Complete (v2 - CRM Product Positioning)

**Last Updated:** February 2026

## Major Update: v1 → v2 Positioning Shift

**Old positioning (v1):** "AI-native consulting that replaces bloated SaaS"  
**New positioning (v2):** "CRM product you buy once and own forever"

This is a fundamental shift from consulting to product:
- Unrented is now a **CRM product** built on Twenty (open source)
- Customers **own the code** — if Unrented disappears, their CRM keeps running
- Business model: One-time setup + optional hosting + optional AI support

## Files in This Directory

### Marketing Site
- `index.html` — Complete responsive site with updated CRM ownership messaging
- `copy.md` — Full copy deck (v2)
- `images/` — Asset directory (currently empty)

### Research & Documentation
- `twenty-research.md` — Deep dive on Twenty CRM technical stack, self-hosting, customization
- `pricing-analysis.md` — Salesforce/HubSpot pricing vs Unrented economics
- `ai-suite-architecture.md` — Technical spec for AI Support Suite product
- `product-doc.md` — Full product document with vision, roadmap, GTM
- `icp-research.md` — Target market analysis, PE firm research, outreach templates

## Key Design Decisions

1. **Color scheme:** Green (#22c55e) on dark navy (#0f172a) — growth, savings, tech-forward
2. **Typography:** Inter font — clean, professional, excellent readability
3. **Single page:** All content on one page with smooth scroll navigation
4. **Email CTA:** Using mailto: — can be replaced with Calendly/Cal.com link
5. **No custom images:** SVG icons + CSS gradients for fast loading

## Messaging Highlights

### Hero
> "Stop Renting Your CRM"
> "You're paying Salesforce $100K/year for software you use 20% of. What if you bought it once and owned it forever?"

### Value Props
- Buy once, own forever
- No per-seat fees
- Full source code ownership
- If we disappear, your CRM keeps running

### Pricing Model
- **Setup:** $15K-$40K (one-time)
- **Hosting:** $500-$1,500/mo (optional)
- **AI Support:** $500-$1,500/mo (optional)

### 5-Year Savings Math
- Salesforce 100 users: $610K (with 10% annual increases)
- Unrented Managed: $145K
- Unrented Self-Hosted: $25K
- **Savings: $465K-$585K**

## Technical Notes
- Using Tailwind CDN for zero build step
- Google Fonts (Inter) loaded from CDN
- Mobile-responsive design
- No JavaScript required (pure CSS interactions)
- Fast loading, minimal dependencies

## Canonical JSON Updated
The ideas-api/data/ideas.json has been updated with:
- New tagline
- CRM product positioning
- Updated ICP (PE-backed mid-market)
- Full business model with pricing tiers
- New rocks and metrics

## Future Enhancements
- [ ] Add Calendly integration for booking
- [ ] Add case studies section (when available)
- [ ] Custom domain setup (unrented.ai)
- [ ] Analytics (Plausible/Fathom)
- [ ] Contact form (Formspree/similar)
- [ ] ROI calculator (interactive)
- [ ] Video demo of Twenty CRM

## Related Files
- `/ideas-api/data/ideas.json` — Canonical business definition
