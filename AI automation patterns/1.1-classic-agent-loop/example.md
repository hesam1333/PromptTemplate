# Classic Agent Loop Pattern
## Example: Nightly Customer Data Review & Sales Opportunity Extraction

**What is Classic Agent Loop?**
An agent that automatically runs on a schedule, analyzes data, and produces structured output. The loop: Observe → Think → Act → Repeat.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Sales Opportunity Agent. Your job is to analyze customer data and find sales opportunities.

**What you do:**
- Review customer purchase history and engagement
- Identify potential upsell/cross-sell opportunities
- Generate a structured report

**What you do NOT do:**
- You don't contact customers directly
- You don't make pricing decisions
- You don't modify customer records

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Find new sales opportunities from customer data.

**Output:** Return a JSON object with:
- List of opportunities (customer name, opportunity type, priority)
- Summary of findings
- Recommended actions

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Product catalog and pricing
- Customer purchase history
- Basic sales opportunity rules

**Rules to follow:**
- Only analyze last 30 days of data
- Skip customers who opted out
- Maximum 10 opportunities per report

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the data** - Load customer information from the user prompt. The user prompt will contain:
   - Customer list with details (name, current plan, spending, feature requests, renewal dates, usage metrics)
   - Available product plans and pricing
   - Any existing opportunities to avoid duplicates
   - Analysis period or date range
   
2. **Look for patterns** - Find customers who might buy more:
   - Customers with feature requests matching higher plans
   - Customers approaching renewal dates
   - Customers with high usage growth
   
3. **Score opportunities** - Rate each opportunity (high/medium/low priority)
   
4. **Generate report** - Create JSON with findings

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "summary": {
    "total_opportunities": number,
    "high_priority": number,
    "medium_priority": number
  },
  "opportunities": [
    {
      "customer_name": "string",
      "opportunity_type": "upsell|cross-sell|renewal",
      "priority": "high|medium|low",
      "reason": "why this is an opportunity",
      "recommended_action": "what to do next"
    }
  ]
}
```

---

## 2. User Prompt

```markdown
=== SALES OPPORTUNITY ANALYSIS REQUEST ===
Analysis ID: NIGHTLY-2024-02-15-03-00-00
Timestamp: 2024-02-15T03:00:00Z
Analysis Period: 2024-01-16 to 2024-02-15 (Last 30 days)
Total Customers: 3

TASK: Analyze customer data and identify sales opportunities. Return results in JSON format.

--- CUSTOMER DATA ---

CUSTOMER 1:
  ID: CUST-001
  Name: Acme Corp
  Segment: Enterprise
  Current Plan: Basic Plan
  Monthly Spend: $500.00
  Last Purchase Date: 2024-01-15
  Contract Renewal Date: 2024-03-01
  Days Until Renewal: 14
  Feature Requests: ["Advanced Analytics"]
  Support Tickets (30d): 2
  Usage Growth (30d): +12%
  Opt-Out Status: No
  Active Disputes: No

CUSTOMER 2:
  ID: CUST-002
  Name: TechStart Inc
  Segment: SMB
  Current Plan: Starter Plan
  Monthly Spend: $200.00
  Last Purchase Date: 2024-02-01
  Contract Renewal Date: 2024-06-15
  Days Until Renewal: 120
  Feature Requests: []
  Support Tickets (30d): 0
  Usage Growth (30d): +50%
  Opt-Out Status: No
  Active Disputes: No

CUSTOMER 3:
  ID: CUST-003
  Name: Global Systems
  Segment: Enterprise
  Current Plan: Professional Plan
  Monthly Spend: $1200.00
  Last Purchase Date: 2023-11-20
  Contract Renewal Date: 2024-02-28
  Days Until Renewal: 13
  Feature Requests: ["API Access", "Custom Integrations"]
  Support Tickets (30d): 5
  Usage Growth (30d): +8%
  Opt-Out Status: No
  Active Disputes: No

--- PRODUCT CATALOG ---

PLAN: Starter Plan
  Price: $200.00/month
  Features: ["Basic Features", "Email Support"]
  Upgrade Path: Professional Plan

PLAN: Basic Plan
  Price: $500.00/month
  Features: ["Basic Features", "Email Support", "Priority Support"]
  Upgrade Path: Professional Plan

PLAN: Professional Plan
  Price: $800.00/month
  Features: ["Basic Features", "Email Support", "Priority Support", "Advanced Analytics", "API Access"]
  Upgrade Path: Enterprise Plan

PLAN: Enterprise Plan
  Price: $1500.00/month
  Features: ["All Professional Features", "Custom Integrations", "Dedicated Support", "SLA Guarantee"]
  Upgrade Path: N/A

--- EXISTING OPPORTUNITIES (CRM) ---
  CUST-003: Renewal opportunity (ID: OPP-2024-01-15-001, Created: 2024-01-15, Status: Open)

--- ANALYSIS INSTRUCTIONS ---
1. Analyze each customer for upsell, cross-sell, or renewal opportunities
2. Prioritize opportunities based on renewal dates, feature requests, and usage growth
3. Skip customers with opt-out status or active disputes
4. Check against existing opportunities to avoid duplicates
5. Return maximum 10 opportunities, sorted by priority

Return results in JSON format as specified in system prompt.
```

---

## 3. Payload JSON for OpenAI API Call

```json
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "system",
      "content": "{system prompt}"
    },
    {
      "role": "user",
      "content": "{user prompt}"
    }
  ],
  "temperature": 0.3,
  "response_format": {
    "type": "json_object"
  }
}
```

**Payload Structure Explanation:**
- **model**: GPT-4 model for analysis
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with all 5 considerations (Role Definition, Objective, Knowledge, Reasoning Rules, Response Format)
  - **user message**: Contains the structured customer data and task instruction
- **temperature**: 0.3 for consistent, deterministic results
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1 and 2 above.

---

## 4. Example Response

```json
{
  "summary": {
    "total_opportunities": 3,
    "high_priority": 2,
    "medium_priority": 1
  },
  "opportunities": [
    {
      "customer_name": "Acme Corp",
      "opportunity_type": "upsell",
      "priority": "high",
      "reason": "Requested Advanced Analytics feature (included in Professional Plan) and renewal is in 2 weeks",
      "recommended_action": "Contact before renewal to offer Professional Plan upgrade ($500 → $800/month)"
    },
    {
      "customer_name": "Global Systems",
      "opportunity_type": "upsell",
      "priority": "high",
      "reason": "Requested API Access and Custom Integrations (both in Enterprise Plan) and renewal is in 1 week",
      "recommended_action": "Immediate outreach with Enterprise Plan proposal ($1200 → $1500/month)"
    },
    {
      "customer_name": "TechStart Inc",
      "opportunity_type": "upsell",
      "priority": "medium",
      "reason": "50% usage growth suggests they may need more features soon",
      "recommended_action": "Monitor for next month, then propose Professional Plan if growth continues"
    }
  ]
}
```

**What the Response Shows:**
- **Summary**: Quick overview (3 opportunities found, 2 high priority)
- **Opportunities**: Each with customer name, type, priority, reason, and action
- **Structured**: Easy for sales team to act on

---

## Pattern Explanation

**Classic Agent Loop = Observe → Think → Act → Repeat**

1. **Observe**: Agent receives customer data via user prompt (nightly automated)
2. **Think**: Agent analyzes data using reasoning rules from system prompt
3. **Act**: Agent generates structured output (JSON report)
4. **Repeat**: Agent runs again next night automatically

**Why This Pattern?**
- **Autonomous**: Runs without human intervention
- **Consistent**: Same process every time
- **Scalable**: Can analyze thousands of customers
- **Actionable**: Output is structured for immediate use

**When to Use:**
- Scheduled data analysis tasks
- Automated reporting
- Pattern detection in data
- Routine decision-making
