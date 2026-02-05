# AI Support Suite Architecture — Technical Specification

**Date:** February 2026  
**Status:** Architecture Draft  
**Purpose:** Define how Unrented's AI Support Suite works

---

## Executive Summary

The AI Support Suite is an optional add-on that provides customers with AI-powered support for their CRM instance. Users can ask questions, request changes, and get help without filing traditional support tickets. Simple changes are auto-implemented; complex changes are quoted and scheduled.

This turns support from a cost center into a differentiator.

---

## 1. Core Concept

### User Experience Flow
```
User has question/request
        ↓
    Submits via:
    - Slack/Teams bot
    - In-app chat widget
    - Email
        ↓
    AI processes request
        ↓
    ┌─────────────────────────┐
    │ Request Classification   │
    ├─────────────────────────┤
    │ • FAQ/How-to question   │ → AI answers instantly
    │ • Simple change request │ → AI implements automatically
    │ • Complex change        │ → AI quotes & schedules
    │ • Bug report            │ → Routed to human
    └─────────────────────────┘
```

### What AI Can Do

#### Tier 1: Answer Questions (Instant)
- "How do I create a new pipeline stage?"
- "What fields are required for a new contact?"
- "How do I export my deals to CSV?"
- "Who has access to the Finance pipeline?"

#### Tier 2: Simple Changes (Auto-Implemented)
- Add a new field to an existing object
- Create a new view with specific filters
- Add/remove a user
- Change field labels or descriptions
- Add options to a select field
- Modify a simple workflow trigger

#### Tier 3: Complex Changes (Quoted)
- Create new custom objects
- Build complex multi-step workflows
- Create custom integrations
- Modify core business logic
- Data migrations or bulk updates

---

## 2. Technical Architecture

### High-Level System Design
```
┌─────────────────────────────────────────────────────────────┐
│                    CUSTOMER ENVIRONMENT                      │
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  Twenty  │    │ Postgres │    │  Redis   │              │
│  │   CRM    │    │    DB    │    │          │              │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘              │
│       │               │               │                      │
│       └───────────────┴───────────────┘                      │
│                       │                                       │
│                       ▼                                       │
│              ┌────────────────┐                              │
│              │  AI Agent Pod  │◄── Deployed per customer     │
│              │                │                              │
│              │ • Claude API   │                              │
│              │ • MCP Tools    │                              │
│              │ • Change Queue │                              │
│              └───────┬────────┘                              │
│                      │                                       │
└──────────────────────┼───────────────────────────────────────┘
                       │
                       ▼ HTTPS
┌──────────────────────────────────────────────────────────────┐
│                  UNRENTED CONTROL PLANE                       │
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Gateway   │  │  Dashboard  │  │   Billing   │          │
│  │   Service   │  │   (React)   │  │   Service   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Request    │  │   Human     │  │  Analytics  │          │
│  │   Router    │  │  Escalation │  │   Service   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└──────────────────────────────────────────────────────────────┘
```

### Component Details

#### AI Agent Pod (per customer)
- **Runtime:** Node.js container
- **AI Model:** Claude (Anthropic) via API
- **Tools:** MCP (Model Context Protocol) tools for:
  - Reading Twenty database schema
  - Querying customer data (read-only for Q&A)
  - Executing Twenty GraphQL mutations
  - Managing users and permissions
  - Creating/modifying objects and fields
- **Isolation:** Each customer gets dedicated agent with access only to their instance
- **Deployment:** Sidecar to Twenty deployment or separate pod

#### MCP Tool Set
```typescript
// Example MCP tools for Twenty CRM

tools: [
  {
    name: "read_schema",
    description: "Get the current database schema including all objects and fields",
    handler: async () => fetchTwentySchema()
  },
  {
    name: "query_records",
    description: "Query records from any object with filters",
    parameters: { object: string, filters: object, limit: number },
    handler: async (params) => queryTwentyGraphQL(params)
  },
  {
    name: "add_field",
    description: "Add a new field to an existing object",
    parameters: { object: string, fieldName: string, fieldType: string, label: string },
    handler: async (params) => addFieldToObject(params)
  },
  {
    name: "create_view",
    description: "Create a new view with specific filters and sorting",
    parameters: { object: string, viewName: string, filters: array, sort: object },
    handler: async (params) => createTwentyView(params)
  },
  {
    name: "manage_user",
    description: "Add, remove, or modify user access",
    parameters: { action: string, email: string, role: string },
    handler: async (params) => manageUser(params)
  },
  // ... more tools
]
```

#### Request Router
Classifies incoming requests:
1. **Intent Detection:** What does the user want?
2. **Complexity Assessment:** Tier 1/2/3?
3. **Safety Check:** Could this cause data loss?
4. **Routing Decision:** AI auto-handle or human escalation?

```typescript
interface RequestClassification {
  intent: 'question' | 'simple_change' | 'complex_change' | 'bug_report' | 'unclear';
  confidence: number; // 0-1
  tier: 1 | 2 | 3;
  canAutoImplement: boolean;
  requiresApproval: boolean;
  riskLevel: 'low' | 'medium' | 'high';
  estimatedEffort?: string; // For complex changes
}
```

---

## 3. Input Channels

### Slack/Teams Integration
```
User: "Add a 'Priority' field to Deals with options High, Medium, Low"

AI Bot: "I'll add that field for you. Here's what I'll do:
• Add a Select field called 'Priority' to the Deal object
• Options: High (red), Medium (yellow), Low (green)
• Default value: Medium

Shall I proceed? [Yes] [No] [Modify]"

User: [Yes]

AI Bot: "Done! The Priority field is now available on all Deal records. 
You can find it in the Deal detail view. Need anything else?"
```

### In-App Chat Widget
- Floating widget in Twenty interface
- Context-aware (knows which page/object user is viewing)
- Can reference specific records

### Email
- Dedicated support email per customer
- AI parses email, extracts request
- Responds via email with updates

---

## 4. Auto-Implementation Flow

### Simple Change Example: Add Field
```
1. User Request
   "Add a checkbox field called 'VIP' to the Contact object"

2. AI Classification
   {
     intent: 'simple_change',
     tier: 2,
     canAutoImplement: true,
     requiresApproval: true, // First few changes require approval
     riskLevel: 'low'
   }

3. AI Generates Plan
   - Target object: Contact
   - Field type: BOOLEAN
   - Field name: vip
   - Field label: VIP
   - Default: false

4. User Approval
   "I'll add a checkbox 'VIP' to Contacts. Proceed?"

5. AI Execution (via MCP tools)
   await addFieldToObject({
     object: 'contact',
     name: 'vip',
     type: 'BOOLEAN',
     label: 'VIP',
     defaultValue: false
   });

6. Verification
   - Confirm field exists in schema
   - Test that it's visible in UI

7. User Confirmation
   "Done! VIP field is now on all Contacts."
```

### Approval Settings
- **New customers:** All changes require approval (training period)
- **Established customers:** Low-risk changes auto-implement
- **High-risk changes:** Always require approval
  - Deleting fields/objects
  - Bulk data modifications
  - Permission changes

---

## 5. Complex Change Quoting

### Flow
```
1. User Request
   "I need a custom object for tracking Projects with tasks, 
    milestones, and time entries"

2. AI Classification
   {
     intent: 'complex_change',
     tier: 3,
     canAutoImplement: false,
     estimatedEffort: '8-16 hours'
   }

3. AI Generates Quote
   "This is a complex change that includes:
   
   **Scope:**
   • New 'Project' object with standard fields
   • New 'Task' object linked to Projects
   • New 'Milestone' object linked to Projects
   • New 'Time Entry' object linked to Tasks
   • Kanban views for Tasks and Milestones
   • Basic workflow: Task completed → check Milestone progress
   
   **Estimate:** 8-16 hours ($1,200-$2,400)
   **Timeline:** 3-5 business days
   
   Would you like to:
   [Schedule Call] [Approve Estimate] [Simplify Scope]"

4. Customer Response
   - If approved: Added to work queue
   - If questions: Schedule call with human
   - If rejected: Close request

5. Human Implementation
   - Unrented engineer implements
   - AI monitors progress
   - Customer notified when complete
```

---

## 6. Security & Safety

### Access Control
- AI agent has scoped API key per customer
- Read access to all objects (for Q&A)
- Write access to: objects, fields, views, users
- NO direct database access
- All actions go through Twenty API

### Guardrails
```typescript
const SAFETY_RULES = {
  // Never auto-implement
  requireHumanApproval: [
    'delete_object',
    'delete_field_with_data',
    'bulk_delete_records',
    'change_admin_permissions',
    'modify_integrations',
    'access_api_keys'
  ],
  
  // Always confirm with user first
  requireUserConfirmation: [
    'add_field',
    'create_view',
    'modify_workflow',
    'add_user',
    'remove_user'
  ],
  
  // Can auto-implement after training period
  autoImplementAllowed: [
    'answer_question',
    'modify_field_label',
    'add_select_option',
    'reorder_fields'
  ]
};
```

### Audit Trail
Every action logged:
```typescript
interface AuditLog {
  timestamp: Date;
  customerId: string;
  userId: string;
  channel: 'slack' | 'teams' | 'widget' | 'email';
  requestText: string;
  classification: RequestClassification;
  actionTaken: string;
  toolsUsed: string[];
  success: boolean;
  rollbackAvailable: boolean;
}
```

### Rollback Capability
- All schema changes can be rolled back within 24 hours
- Data changes backed up before modification
- User can request rollback via chat

---

## 7. Tech Stack Recommendations

### AI Layer
| Component | Recommendation | Why |
|-----------|----------------|-----|
| LLM | Claude 3.5 Sonnet | Best tool use, fast, cost-effective |
| Tool Protocol | MCP | Standard, well-documented |
| Orchestration | Custom Node.js | Lightweight, TypeScript native |

### Infrastructure
| Component | Recommendation | Why |
|-----------|----------------|-----|
| Agent Runtime | Docker/K8s | Isolated per customer |
| Message Queue | Redis + BullMQ | Already in Twenty stack |
| Logging | OpenTelemetry → Grafana | Observability |
| Secrets | Vault or AWS Secrets | Secure API key storage |

### Integration Layer
| Component | Recommendation | Why |
|-----------|----------------|-----|
| Slack Bot | Bolt for JavaScript | Official SDK |
| Teams Bot | Bot Framework SDK | Official SDK |
| Widget | Custom React | Embedded in Twenty |
| Email | SendGrid + Mailparser | Reliable, good parsing |

---

## 8. Pricing Model

### Cost Structure (per customer)
| Component | Monthly Cost | Notes |
|-----------|--------------|-------|
| Claude API | $50-200 | Depends on usage |
| Compute | $50-100 | Agent container |
| Integration hosting | $20-50 | Slack/Teams/widget |
| **Total COGS** | **$120-350** | Per customer |

### Pricing Tiers
| Tier | Monthly | Included | Margin |
|------|---------|----------|--------|
| Basic | $500 | 100 requests | 60-75% |
| Standard | $1,000 | 500 requests + auto-implement | 65-80% |
| Enterprise | $1,500 | Unlimited + priority | 70-85% |

### Complex Change Pricing
- Hourly rate: $150/hour
- Minimum engagement: 2 hours ($300)
- Typical project: 8-40 hours ($1,200-$6,000)

---

## 9. Implementation Roadmap

### Phase 1: MVP (4-6 weeks)
- [ ] Basic Q&A via Slack
- [ ] Schema reading (read-only)
- [ ] Manual change quoting
- [ ] Simple audit logging

### Phase 2: Auto-Implementation (6-8 weeks)
- [ ] MCP tools for common changes
- [ ] User approval flow
- [ ] Rollback capability
- [ ] Teams integration

### Phase 3: Full Suite (8-12 weeks)
- [ ] In-app widget
- [ ] Email channel
- [ ] Complex change workflow
- [ ] Analytics dashboard
- [ ] Customer admin panel

### Phase 4: Intelligence (12-16 weeks)
- [ ] Proactive suggestions
- [ ] Usage pattern learning
- [ ] Automated health checks
- [ ] Cross-customer insights (anonymized)

---

## 10. Open Questions

### Technical
- [ ] How to handle Twenty version upgrades?
- [ ] Multi-tenant vs dedicated agent per customer?
- [ ] On-prem agent for high-security customers?

### Product
- [ ] SLA definitions for response time?
- [ ] Human escalation threshold?
- [ ] Training period length?

### Business
- [ ] Include in base hosting or always add-on?
- [ ] Usage-based vs flat pricing?
- [ ] Free tier to drive adoption?

---

## Appendix: Example Conversations

### Q&A Example
```
User: How do I see all deals closing this month?

AI: You can create a filtered view for that. Here's how:

1. Go to Deals in the left sidebar
2. Click the "+" next to Views
3. Name it "Closing This Month"
4. Add filter: Close Date → This Month
5. Save

Or I can create this view for you right now. Want me to?
```

### Simple Change Example
```
User: Add a "Contract Value" currency field to Companies

AI: I'll add that for you:
• Field name: Contract Value
• Type: Currency (USD)
• Object: Company
• Position: After "Employees" field

Creating now... ✓ Done!

The field is now available on all Company records. 
Refresh your browser to see it.
```

### Complex Change Example
```
User: We need a way to track customer health scores based on 
product usage, support tickets, and NPS

AI: This is a more complex request. Let me scope it:

**Customer Health Score System**

Components needed:
1. New "Health Score" field on Company (calculated)
2. Integration with your product analytics (usage data)
3. Integration with support system (ticket count/sentiment)
4. NPS score input mechanism
5. Scoring algorithm and weighting
6. Dashboard for CSM team

**Estimate:** 20-30 hours
**Cost:** $3,000-$4,500
**Timeline:** 2-3 weeks

This requires human implementation due to the integrations 
and custom logic involved.

[Schedule Discovery Call] [Get Detailed Proposal] [Simplify Scope]
```
