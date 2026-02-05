# Unrented.ai Product Document

**Date:** February 2026  
**Version:** 1.0  
**Status:** Draft  
**Owner:** Ditty

---

## 1. Product Vision

### One-Liner
**"Stop renting your CRM. Own it."**

### Vision Statement
Unrented.ai liberates mid-market companies from perpetual CRM licensing. We deliver a modern, customized CRM built on open-source technology that customers own forever. No per-seat fees. No vendor lock-in. No price hikes.

### Why Now
1. **AI has collapsed build times** — What took 6 months now takes 6 weeks
2. **Open-source CRM is mature** — Twenty, SuiteCRM, and others are production-ready
3. **SaaS fatigue is real** — CFOs are questioning every subscription
4. **PE firms want margin** — Portfolio company software spend is a target

### The Insight
> "You're paying $100K/year to rent software. What if you just bought it once?"

---

## 2. Product Definition

### What Unrented Is
A **CRM product** built on open-source technology (Twenty CRM) that is:
- Configured for your specific business needs
- Deployed to your infrastructure (or ours)
- Handed over with full source code
- Yours forever

### What Unrented Is Not
- ❌ A Salesforce implementation consultancy
- ❌ A custom software development shop
- ❌ Another SaaS CRM
- ❌ A generic IT services firm

### Business Model
```
┌─────────────────────────────────────────────────────────────┐
│                    UNRENTED REVENUE MODEL                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. ONE-TIME SETUP ($15K-$40K)                              │
│     • Discovery & requirements                               │
│     • Twenty deployment & configuration                      │
│     • Custom objects & fields                                │
│     • Workflow automation                                    │
│     • Data migration                                         │
│     • Training & documentation                               │
│     • Source code handover                                   │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  2. OPTIONAL: MANAGED HOSTING ($500-$1,500/mo)              │
│     • Infrastructure management                              │
│     • Monitoring & uptime SLA                                │
│     • Backups & disaster recovery                            │
│     • Security updates                                       │
│     • SSL certificate management                             │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  3. OPTIONAL: AI SUPPORT SUITE ($500-$1,500/mo)             │
│     • AI-powered help desk                                   │
│     • Automatic simple change implementation                 │
│     • Complex change quoting & scheduling                    │
│     • Slack/Teams/email integration                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### The Customer Promise
1. **You own the code** — It's yours. Forever. Even if Unrented disappears.
2. **No per-seat fees** — 50 users or 500 users, same price.
3. **No vendor lock-in** — Your data, your infrastructure, your choice.
4. **Modern UX** — Not your father's CRM. Built like Notion, not SAP.

---

## 3. Technical Architecture

### Foundation: Twenty CRM
- **License:** AGPL-3.0 (open source)
- **Stack:** TypeScript, NestJS, React, PostgreSQL, Redis
- **Deployment:** Docker Compose or Kubernetes
- **Customization:** Apps SDK, custom objects, workflows

### Deployment Architecture
```
┌────────────────────────────────────────────────────────────────┐
│                    CUSTOMER DEPLOYMENT                          │
│                                                                 │
│  Option A: Self-Hosted              Option B: Unrented Managed │
│  ┌────────────────────┐            ┌────────────────────────┐  │
│  │ Customer's Cloud   │            │ Unrented Cloud         │  │
│  │ (AWS/GCP/Azure)    │            │ (Dedicated tenant)     │  │
│  │                    │            │                        │  │
│  │ • Twenty Server    │            │ • Twenty Server        │  │
│  │ • PostgreSQL       │            │ • PostgreSQL           │  │
│  │ • Redis            │            │ • Redis                │  │
│  │ • Backups → S3     │            │ • AI Support Agent     │  │
│  └────────────────────┘            └────────────────────────┘  │
│                                                                 │
│  Customer owns & maintains          Unrented manages            │
│  Code handed over                   Code accessible on request  │
└────────────────────────────────────────────────────────────────┘
```

### Integration Patterns
| Integration | Method | Effort |
|-------------|--------|--------|
| Email (Gmail/O365) | Native Twenty integration | 2-4 hours |
| Calendar | Native Twenty integration | 2-4 hours |
| Slack notifications | Webhook | 4-8 hours |
| External systems | Twenty API + Zapier | 4-16 hours |
| Data warehouse | Direct PostgreSQL read replica | 8-16 hours |
| Custom integrations | Twenty Apps SDK | 16-40 hours |

---

## 4. Target Customer

### Ideal Customer Profile (ICP)
| Attribute | Target |
|-----------|--------|
| **Company size** | 50-500 employees |
| **Revenue** | $20M-$500M |
| **Funding stage** | PE-backed, profitable, or growth-funded |
| **Current CRM spend** | $50K-$300K/year |
| **CRM platform** | Salesforce or HubSpot |
| **Pain intensity** | High (renewal coming, board pressure, frustration) |

### Buyer Personas

#### Primary: CFO / VP Finance
- **Motivation:** Reduce SaaS spend, improve margins
- **Objection:** "Is this proven? Who else uses it?"
- **Unlock:** ROI model, case studies, 5-year TCO comparison

#### Secondary: VP Sales / RevOps
- **Motivation:** Better UX, faster changes, less admin overhead
- **Objection:** "Will reps actually use this?"
- **Unlock:** Demo, UX comparison to Salesforce, implementation support

#### Influencer: CTO / VP Engineering
- **Motivation:** Control, security, no black boxes
- **Objection:** "Who maintains this long-term?"
- **Unlock:** Open source, full code access, optional support

### Anti-Personas (Don't Target)
- ❌ Companies under 50 people (not enough CRM spend)
- ❌ Companies over 1,000 people (too complex, political)
- ❌ Happy Salesforce customers (no pain)
- ❌ Vertical-specific CRM needs (real estate, healthcare with compliance)

---

## 5. Competitive Positioning

### Competitor Landscape
```
                      High Customization
                            │
                            │
           Salesforce ●     │     ● Unrented
                            │
    ─────────────────────────────────────────── Own vs Rent
                            │
          HubSpot ●         │     ● Self-Deploy OSS
                            │
                            │
                      Low Customization
```

### Positioning vs Alternatives

#### vs Salesforce/HubSpot
- **Their model:** Rent forever, pay per seat, they own your data
- **Our model:** Buy once, unlimited seats, you own everything
- **Why switch:** 5-year savings of $300K-$1M+

#### vs Self-Deploying Twenty
- **DIY:** Free but you figure it out
- **Unrented:** We configure, customize, migrate, train, and optionally support
- **Why us:** Time-to-value. Most companies don't have bandwidth to DIY.

#### vs Custom Development
- **Custom:** 6-12 months, $200K-$500K, single vendor risk
- **Unrented:** 4-8 weeks, $15K-$40K, open source base
- **Why us:** Faster, cheaper, less risk, maintainable

---

## 6. Product Roadmap

### MVP (Current)
**Objective:** Prove the model with first 3 customers

| Feature | Status |
|---------|--------|
| Twenty deployment | ✅ Ready |
| Custom objects & fields | ✅ Ready |
| Basic workflow automation | ✅ Ready |
| Email integration | ✅ Ready |
| Data migration (CSV/Excel) | ✅ Ready |
| Training & documentation | ✅ Ready |
| Managed hosting | 🟡 In Progress |

### V1 (Q2 2026)
**Objective:** Repeatable delivery process, 10 customers

| Feature | Status |
|---------|--------|
| Industry templates (3 verticals) | 🔴 Planned |
| White-label toolkit | 🔴 Planned |
| AI Support Suite MVP | 🔴 Planned |
| Partner/referral program | 🔴 Planned |
| Self-service onboarding portal | 🔴 Planned |

### V2 (Q4 2026)
**Objective:** Scale operations, 30+ customers

| Feature | Status |
|---------|--------|
| AI Support Suite full release | 🔴 Planned |
| Multi-instance management dashboard | 🔴 Planned |
| Marketplace for add-ons | 🔴 Planned |
| Automated migration from Salesforce | 🔴 Planned |
| SOC 2 certification | 🔴 Planned |

### Long-Term Vision (2027+)
- **CRM as infrastructure:** Every mid-market company runs on CRM they own
- **Network effects:** Customers share customizations, integrations, best practices
- **Adjacent products:** Other SaaS replacement (HRIS, helpdesk, etc.)

---

## 7. Go-to-Market Strategy

### Phase 1: Founder-Led Sales (Now)
- Target: Personal network, PE contacts
- Motion: Direct outreach → Discovery call → Proposal → Close
- Goal: 3-5 design partners

### Phase 2: Partner Channel (Q2 2026)
- Target: Fractional CFOs, PE operating partners, IT consultants
- Motion: Partner brings lead → Unrented delivers → Revenue share
- Goal: 5 active partners

### Phase 3: Inbound Marketing (Q3 2026)
- Content: "SaaS escape" thought leadership, ROI calculators
- SEO: "Salesforce alternative", "own your CRM", "CRM TCO"
- Goal: 10+ inbound leads/month

### Pricing Summary
| Package | Price | Target Customer |
|---------|-------|-----------------|
| **Standard Setup** | $15,000 | Simple needs, <100 users |
| **Custom Setup** | $25,000 | Moderate complexity |
| **Enterprise Setup** | $40,000 | Complex integrations, migration |
| **Managed Hosting** | $500-1,500/mo | Customers who don't want to self-host |
| **AI Support Suite** | $500-1,500/mo | Customers who want managed support |

---

## 8. Success Metrics

### Business Metrics
| Metric | Target (Y1) |
|--------|-------------|
| Customers | 10 |
| Revenue | $250K |
| MRR (hosting + support) | $15K |
| Gross margin | 70%+ |

### Product Metrics
| Metric | Target |
|--------|--------|
| Time to deploy | <4 weeks |
| Customer satisfaction (NPS) | >50 |
| Support ticket resolution | <24 hours |
| Customer retention (12mo) | >90% |

### Leading Indicators
| Indicator | Target |
|-----------|--------|
| Discovery calls/month | 10+ |
| Proposal-to-close rate | 40%+ |
| Referral rate | 30%+ |

---

## 9. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Twenty project dies/pivots | Low | High | Fork & maintain; OSS can't disappear |
| Customer can't self-maintain | Medium | Medium | Offer managed support tier |
| Sales cycle too long | Medium | High | Target customers with renewal pressure |
| Competitive response from SF/HS | Low | Low | Different market segment, different model |
| Technical complexity underestimated | Medium | High | Build templates, document patterns |

---

## 10. Open Questions

### Product
- [ ] How to handle Salesforce → Twenty data migration at scale?
- [ ] What vertical templates to build first?
- [ ] Pricing: flat vs tiered by company size?

### Technical
- [ ] How to keep up with Twenty upstream changes?
- [ ] Multi-tenant AI Support vs dedicated per customer?
- [ ] SOC 2 timeline and cost?

### Business
- [ ] Partner commission structure?
- [ ] Should we pursue Twenty partnership/certification?
- [ ] Exit strategy: acqui-hire, strategic, or grow forever?

---

## Appendix: Key Links

- **Twenty CRM:** https://twenty.com | https://github.com/twentyhq/twenty
- **Twenty Docs:** https://docs.twenty.com
- **Competitor Pricing:** See pricing-analysis.md
- **AI Suite Details:** See ai-suite-architecture.md
- **ICP Research:** See icp-research.md
