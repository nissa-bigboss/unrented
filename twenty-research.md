# Twenty CRM Research — Unrented Foundation Analysis

**Date:** February 2026  
**Purpose:** Evaluate Twenty CRM as the open-source base for Unrented.ai

---

## Executive Summary

Twenty is a modern, open-source CRM built by a Y Combinator-backed team. It's positioned as "the #1 open-source CRM" and offers a compelling foundation for Unrented's "CRM you own" model. The technical stack is modern, the community is active, and the licensing (AGPL-3.0) explicitly supports the ownership model we're selling.

**Verdict:** Twenty is an excellent fit for Unrented's product model.

---

## 1. Technical Stack

### Core Technologies
| Layer | Technology |
|-------|------------|
| **Language** | TypeScript (full stack) |
| **Monorepo** | Nx |
| **Backend** | NestJS with BullMQ (job queues), PostgreSQL, Redis |
| **Frontend** | React with Recoil (state), Emotion (CSS-in-JS), Lingui (i18n) |
| **API** | GraphQL (primary), REST endpoints available |

### Infrastructure Requirements
- **Minimum RAM:** 2GB (processes crash below this)
- **Database:** PostgreSQL
- **Cache/Queue:** Redis
- **Deployment:** Docker Compose (simplest), Kubernetes, or cloud providers

### Why This Stack Matters for Unrented
- **TypeScript everywhere** = easier customization, single language across stack
- **PostgreSQL** = enterprise-ready, customers understand it, easy to backup/migrate
- **NestJS** = structured, testable backend architecture
- **React** = massive talent pool for customer self-maintenance

---

## 2. Self-Hosting Details

### Deployment Options

#### Docker Compose (Recommended for Most Customers)
```bash
# One-liner install
bash <(curl -sL https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/scripts/install.sh)
```

Or manual setup:
1. Download `.env.example` and `docker-compose.yml`
2. Generate APP_SECRET with `openssl rand -base64 32`
3. Set PostgreSQL password
4. `docker compose up -d`
5. Access at `http://localhost:3000`

#### Cloud Providers
- AWS (EC2, ECS, or EKS)
- GCP (Compute Engine, GKE)
- Azure (VMs, AKS)

### What Customers Need to Run It
- A Linux server (2GB+ RAM)
- Docker + Docker Compose installed
- Domain name + SSL certificate (for production)
- Reverse proxy (nginx/Traefik) for SSL termination

### Backup & Restore
```bash
# Create backup
docker exec twenty-postgres pg_dump -U postgres twenty > backup_$(date +%Y%m%d).sql

# Automated daily backups (crontab)
0 2 * * * docker exec twenty-postgres pg_dump -U postgres twenty > /backups/twenty_$(date +\%Y\%m\%d).sql

# Restore from backup
docker compose stop twenty-server twenty-front
docker exec -i twenty-postgres psql -U postgres twenty < backup_20240115.sql
docker compose up -d
```

---

## 3. Customization Capabilities

### Data Model Customization
- **Custom Objects:** Define new entities with fields
- **Custom Fields:** 15+ field types (text, number, select, multi-select, date, datetime, email, phone, URL, currency, rating, boolean, full name, address, JSON)
- **Relationships:** Link objects to each other
- **Views:** Personalized table/kanban layouts with filters, sort, grouping

### Workflow Automation
- **Triggers:** Events that start workflows (record created, updated, deleted)
- **Actions:** What happens (send email, update field, call webhook, create record)
- **Code Functions:** Custom serverless functions for complex logic

### Twenty Apps Platform
The SDK allows building apps as code:
```typescript
import { defineObject, FieldType } from 'twenty-sdk';

export default defineObject({
  universalIdentifier: '...',
  nameSingular: 'postCard',
  namePlural: 'postCards',
  labelSingular: 'Post Card',
  labelPlural: 'Post Cards',
  fields: [
    { name: 'content', type: FieldType.TEXT, label: 'Content' },
    { name: 'status', type: FieldType.SELECT, label: 'Status' }
  ]
});
```

This is **huge** for Unrented — we can:
1. Build customer customizations as code
2. Version control everything
3. Deploy same customizations across environments
4. Hand over a clean codebase customers can maintain

### Front Components
- Build custom UI components with React
- Inject into the Twenty interface
- Full access to workspace data via typed client

---

## 4. White-Labeling Options

### What's Possible Today
- **Logo replacement** — Configure via settings
- **Color schemes** — CSS customization
- **Custom domain** — Point any domain to instance
- **Email templates** — Customize notification emails

### What Requires Code Changes
- Renaming "Twenty" throughout (search & replace)
- Removing Twenty branding from login/onboarding
- Custom favicon and app manifest
- Modification of default templates

### White-Label Implementation Estimate
| Task | Effort |
|------|--------|
| Logo/favicon swap | 1 hour |
| Color scheme | 2-4 hours |
| "Twenty" → Customer name | 4-8 hours |
| Remove Twenty branding | 4-8 hours |
| Custom email templates | 2-4 hours |
| **Total** | **2-3 days** |

---

## 5. Licensing

### AGPL-3.0 License
- ✅ **Can:** Use, modify, distribute, sell services around it
- ✅ **Can:** Host for customers
- ✅ **Can:** Modify the code for customers
- ⚠️ **Must:** Share modifications if distributing software
- ⚠️ **Must:** Keep source available for hosted versions (AGPL requirement)

### Unrented Implications
Since customers **own their instance and code**, AGPL is perfect:
- We hand them the code
- They can modify it freely
- They can hire anyone to maintain it
- No ongoing licensing fees

If customer makes private modifications and doesn't distribute, no AGPL obligations triggered.

---

## 6. Feature Comparison vs Salesforce

| Feature | Twenty | Salesforce |
|---------|--------|------------|
| Custom objects | ✅ | ✅ |
| Custom fields | ✅ | ✅ |
| Workflow automation | ✅ | ✅ |
| Email integration | ✅ | ✅ |
| Calendar integration | ✅ | ✅ |
| API access | ✅ (GraphQL + REST) | ✅ (REST + SOAP) |
| Reporting | Basic | Advanced |
| Mobile app | PWA | Native |
| Plugins/AppExchange | Apps platform | 5000+ apps |
| Self-hosting | ✅ | ❌ |
| Source code access | ✅ | ❌ |
| Per-user pricing | ❌ (free) | $25-500/user/mo |

### Feature Gaps to Address
1. **Advanced reporting** — May need custom dashboards
2. **Native mobile app** — PWA works but isn't App Store native
3. **Ecosystem** — Fewer integrations out of box (Zapier helps)
4. **CPQ/Billing** — Doesn't exist (integrate or build)
5. **Marketing automation** — Not included (integrate HubSpot/ActiveCampaign)

---

## 7. Community & Support

### GitHub Stats (as of Feb 2026)
- **Stars:** 20K+
- **Contributors:** 400+
- **Commits:** 10,000+
- **Releases:** Regular bi-weekly releases

### Community Resources
- Active Discord server
- Comprehensive documentation
- Figma design files (public)
- Roadmap on GitHub Projects

### Twenty (Company) Offerings
- **Free tier:** Self-hosted, community support
- **Cloud:** Hosted version for those who don't want to self-host
- **Enterprise:** Priority support, SLAs (likely)

---

## 8. What It Takes to Use Twenty for Unrented

### Initial Setup (MVP Customer)
| Task | Estimate |
|------|----------|
| Fork/clone repository | 1 hour |
| Basic white-labeling | 2-3 days |
| Custom objects for industry | 2-5 days |
| Basic workflow automation | 1-3 days |
| Email integration setup | 1 day |
| Hosting setup (Docker) | 1 day |
| Documentation for customer | 1-2 days |
| **Total** | **2-3 weeks** |

### Ongoing Maintenance
- **Upstream updates:** Pull from main Twenty repo, merge carefully
- **Customer customizations:** Version-controlled, deployable
- **Backups:** Automated PostgreSQL dumps
- **Monitoring:** Standard Docker/server monitoring

### Recommended Architecture
```
┌─────────────────────────────────────────┐
│           Customer's Server              │
│  (AWS/GCP/Azure/On-prem)                │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │         Docker Compose             │ │
│  │                                    │ │
│  │  ┌─────────┐ ┌─────────┐          │ │
│  │  │ Twenty  │ │  Redis  │          │ │
│  │  │ Server  │ └─────────┘          │ │
│  │  └────┬────┘                      │ │
│  │       │                           │ │
│  │  ┌────▼────┐                      │ │
│  │  │Postgres │                      │ │
│  │  │   DB    │ ──► Backups to S3    │ │
│  │  └─────────┘                      │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌─────────┐                            │
│  │ Nginx   │◄── SSL via Let's Encrypt  │
│  └─────────┘                            │
└─────────────────────────────────────────┘
```

---

## 9. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Twenty pivots/dies | We fork and maintain; OSS can't disappear |
| Breaking upstream changes | Pin to stable releases, test before updating |
| Feature gaps vs Salesforce | Build custom or integrate third-party |
| Customer technical capacity | Offer managed hosting tier |
| AGPL concerns | Ownership model means customer gets code; no distribution issues |

---

## 10. Recommendations

### Start Here
1. **Fork Twenty** into Unrented organization
2. **Build white-label template** — reusable across customers
3. **Create 2-3 industry templates** — pre-built objects/workflows for specific verticals
4. **Document everything** — customer handover docs, maintenance guides
5. **Set up CI/CD** — automated builds for customer instances

### Vertical Focus Areas
Based on ICP (PE-backed mid-market), recommend starting with:
1. **Professional Services** — Projects, clients, time tracking
2. **B2B SaaS** — Pipeline, accounts, expansion revenue
3. **Healthcare Services** — Patients, appointments, compliance fields

### Pricing Validation Needed
- [ ] Confirm Twenty licensing comfort with our model
- [ ] Understand their enterprise/support pricing
- [ ] Explore partnership (they may want Unrented as a partner)

---

## Appendix: Useful Links

- **Website:** https://twenty.com
- **GitHub:** https://github.com/twentyhq/twenty
- **Documentation:** https://docs.twenty.com
- **Self-Hosting Guide:** https://docs.twenty.com/developers/self-host/self-host
- **Apps/SDK:** https://docs.twenty.com/developers/extend/capabilities/apps
- **Discord:** https://discord.gg/cx5n4Jzs57
- **Figma:** https://www.figma.com/file/xt8O9mFeLl46C5InWwoMrN/Twenty
