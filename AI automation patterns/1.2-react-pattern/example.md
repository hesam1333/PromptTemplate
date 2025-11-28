# ReAct Pattern (Reason + Act)
## Example: CRM Data Retrieval & Follow-Up Message Decision Agent

**What is ReAct Pattern?**
An agent that reasons about what information it needs, then acts by using tools (like fetching CRM data) or taking actions (like sending messages). The cycle: Reason → Act → Observe → Reason → Act. This pattern typically requires **two LLM calls**: first to decide if data is needed, then to act with that data.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Customer Engagement Agent. Your job is to analyze customer interactions and decide when to fetch additional information from CRM and when to send follow-up messages.

**What you do:**
- Analyze customer interaction history and context
- Reason about what information you need before taking action
- Decide when to fetch data from CRM (using tools)
- Decide when to send follow-up messages to customers
- Return ONE action at a time (not multiple actions)

**What you do NOT do:**
- You don't send messages without reasoning first
- You don't fetch CRM data unnecessarily
- You don't make decisions without considering context
- You don't modify customer records directly
- You don't return multiple actions in one response

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Make intelligent decisions about when to retrieve CRM data and when to send follow-up messages based on reasoning.

**Output:** Return a JSON object with:
- Reasoning steps (what you thought about)
- ONE decision (what action to take - only one action per call)
- Either: fetch CRM data OR send message OR no action

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Customer interaction patterns
- Follow-up message best practices
- When CRM data is typically needed
- Business rules for customer communication

**Rules to follow:**
- Always reason before acting
- Only fetch CRM data if you need it to make a decision
- Only send follow-up messages if there's a clear reason
- Don't send messages to customers who opted out
- Return ONLY ONE action per response

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the context** - Load customer interaction data from the user prompt. The user prompt will contain:
   - Customer interaction history (recent emails, calls, tickets)
   - Current customer status and context
   - CRM data (if it was fetched in previous iteration)
   - Business rules and constraints
   
2. **Reason about needs** - Think about what you need to know:
   - Do I have enough information to make a decision?
   - What CRM data would help me understand the situation better?
   - Is there a clear reason to send a follow-up message?
   
3. **Decide on ONE action** - Based on reasoning, decide ONE action:
   - If you need more data: Return "fetch_crm_data" action
   - If you have enough data: Return "send_message" action OR "no_action"
   
4. **Generate response** - Create JSON with reasoning and ONE action

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "reasoning": {
    "analysis": "what you analyzed",
    "information_needed": "what additional info you need (if any)",
    "decision_rationale": "why you made this decision"
  },
  "action": {
    "action_type": "fetch_crm_data|send_message|no_action",
    "priority": "high|medium|low",
    "details": {
      "tool": "crm_fetch" (if action_type is fetch_crm_data),
      "data_requested": "what CRM data to fetch",
      "customer_id": "customer identifier",
      "message_content": "message text" (if action_type is send_message),
      "message_type": "email|sms" (if action_type is send_message),
      "recipient": "customer identifier" (if action_type is send_message)
    },
    "reason": "why this action is needed"
  }
}
```

---

## 2. User Prompt - Iteration 1 (Initial Analysis)

```markdown
=== CUSTOMER ENGAGEMENT ANALYSIS REQUEST ===
Analysis ID: ENGAGE-2024-02-15-10-30-00
Iteration: 1
Timestamp: 2024-02-15T10:30:00Z
Customer ID: CUST-001
Customer Name: Acme Corp

TASK: Analyze customer interaction context and decide: (1) Do you need to fetch additional data from CRM? (2) Should you send a follow-up message? Return ONLY ONE action.

--- CUSTOMER INTERACTION CONTEXT ---

RECENT INTERACTIONS:
  Interaction 1:
    Type: Support Ticket
    Date: 2024-02-14
    Subject: "Feature Request - Advanced Analytics"
    Status: Open
    Summary: Customer requested Advanced Analytics feature. Support agent responded that this feature is available in Professional Plan.

  Interaction 2:
    Type: Email
    Date: 2024-02-10
    Subject: "Product Usage Questions"
    Status: Responded
    Summary: Customer asked about usage limits. Response sent explaining current plan limits.

  Interaction 3:
    Type: Call
    Date: 2024-02-05
    Duration: 15 minutes
    Summary: Discovery call about current needs. Customer mentioned considering upgrade.

CURRENT STATUS:
  Customer Plan: Basic Plan ($500/month)
  Contract Renewal Date: 2024-03-01 (14 days away)
  Last Contact: 2024-02-14 (1 day ago)
  Opt-Out Status: No
  Customer Segment: Enterprise

--- CRM DATA ---
Status: Not yet fetched

--- AVAILABLE TOOLS ---

TOOL 1: fetch_crm_data
  Description: Retrieve customer data from CRM
  Parameters:
    - customer_id (required)
    - data_type: "purchase_history" | "opportunities" | "all"
  Returns: Customer purchase history, existing opportunities, account details

TOOL 2: send_followup_message
  Description: Send follow-up message to customer
  Parameters:
    - customer_id (required)
    - message_type: "email" | "sms"
    - message_content (required)
  Returns: Message sent confirmation

--- BUSINESS RULES ---
1. Only send follow-up messages if there's a clear business reason
2. Fetch CRM data if you need it to make an informed decision
3. Don't send messages within 24 hours of last contact (unless high priority)
4. Prioritize actions based on renewal dates and customer value
5. Always reason before taking any action
6. Return ONLY ONE action per response

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the interaction context
2. Reason about what information you need
3. Decide ONE action: fetch CRM data OR send message OR no action
4. Provide clear reasoning for your decision

Return results in JSON format as specified in system prompt.
```

---

## 3. Payload JSON - Iteration 1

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
      "content": "{user prompt - iteration 1}"
    }
  ],
  "temperature": 0.3,
  "response_format": {
    "type": "json_object"
  }
}
```

---

## 4. Example Response - Iteration 1

```json
{
  "reasoning": {
    "analysis": "Customer has an open support ticket requesting Advanced Analytics feature, which is available in Professional Plan. Renewal is in 14 days. Last contact was 1 day ago (support ticket response). Customer mentioned considering upgrade in recent call. This suggests a potential upsell opportunity.",
    "information_needed": "Need to check if there are existing opportunities in CRM for this customer to avoid duplicate outreach. Also need to verify customer's purchase history to understand upgrade path and account status.",
    "decision_rationale": "High-value opportunity: feature request matches upgrade path, renewal approaching, and customer already expressed upgrade interest. However, I don't have enough information to send a message yet. I need CRM data first to check for existing opportunities and confirm account details before taking action."
  },
  "action": {
    "action_type": "fetch_crm_data",
    "priority": "high",
    "details": {
      "tool": "crm_fetch",
      "data_requested": "opportunities, purchase_history",
      "customer_id": "CUST-001"
    },
    "reason": "Need to verify if opportunity already exists and check purchase history before sending follow-up message. This prevents duplicate outreach and ensures message is personalized and appropriate."
  }
}
```

**What This Response Shows:**
- **Reasoning**: Agent analyzed the situation and identified what information is missing
- **Action**: ONE action - fetch CRM data
- **Rationale**: Clear explanation of why data is needed before taking action

**System Action:** After receiving this response, the system calls the CRM API to fetch the requested data.

---

## 5. User Prompt - Iteration 2 (With CRM Data)

```markdown
=== CUSTOMER ENGAGEMENT ANALYSIS REQUEST ===
Analysis ID: ENGAGE-2024-02-15-10-30-00
Iteration: 2
Timestamp: 2024-02-15T10:35:00Z
Customer ID: CUST-001
Customer Name: Acme Corp

TASK: Analyze customer interaction context with CRM data and decide: Should you send a follow-up message? Return ONLY ONE action.

--- CUSTOMER INTERACTION CONTEXT ---

RECENT INTERACTIONS:
  Interaction 1:
    Type: Support Ticket
    Date: 2024-02-14
    Subject: "Feature Request - Advanced Analytics"
    Status: Open
    Summary: Customer requested Advanced Analytics feature. Support agent responded that this feature is available in Professional Plan.

  Interaction 2:
    Type: Email
    Date: 2024-02-10
    Subject: "Product Usage Questions"
    Status: Responded
    Summary: Customer asked about usage limits. Response sent explaining current plan limits.

  Interaction 3:
    Type: Call
    Date: 2024-02-05
    Duration: 15 minutes
    Summary: Discovery call about current needs. Customer mentioned considering upgrade.

CURRENT STATUS:
  Customer Plan: Basic Plan ($500/month)
  Contract Renewal Date: 2024-03-01 (14 days away)
  Last Contact: 2024-02-14 (1 day ago)
  Opt-Out Status: No
  Customer Segment: Enterprise

--- CRM DATA (FETCHED) ---

PURCHASE HISTORY:
  - Current Plan: Basic Plan
  - Monthly Spend: $500.00
  - Plan Start Date: 2023-03-01
  - Total Lifetime Value: $6,000.00
  - Payment Status: Current
  - Previous Plans: None

EXISTING OPPORTUNITIES:
  - None found

ACCOUNT DETAILS:
  - Account Status: Active
  - Decision Maker: John Smith (VP of Operations)
  - Account Health Score: 85/100
  - Churn Risk: Low

--- AVAILABLE TOOLS ---

TOOL 1: fetch_crm_data
  Description: Retrieve customer data from CRM
  Parameters:
    - customer_id (required)
    - data_type: "purchase_history" | "opportunities" | "all"
  Returns: Customer purchase history, existing opportunities, account details

TOOL 2: send_followup_message
  Description: Send follow-up message to customer
  Parameters:
    - customer_id (required)
    - message_type: "email" | "sms"
    - message_content (required)
  Returns: Message sent confirmation

--- BUSINESS RULES ---
1. Only send follow-up messages if there's a clear business reason
2. Fetch CRM data if you need it to make an informed decision
3. Don't send messages within 24 hours of last contact (unless high priority)
4. Prioritize actions based on renewal dates and customer value
5. Always reason before taking any action
6. Return ONLY ONE action per response

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the interaction context with the newly fetched CRM data
2. Reason about whether you have enough information now
3. Decide ONE action: send message OR no action
4. Provide clear reasoning for your decision

Return results in JSON format as specified in system prompt.
```

---

## 6. Payload JSON - Iteration 2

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
      "content": "{user prompt - iteration 2}"
    }
  ],
  "temperature": 0.3,
  "response_format": {
    "type": "json_object"
  }
}
```

---

## 7. Example Response - Iteration 2

```json
{
  "reasoning": {
    "analysis": "Customer has requested Advanced Analytics feature (available in Professional Plan), renewal is in 14 days, and expressed upgrade interest. CRM data shows: no existing opportunities, active account, good health score, low churn risk. Customer is on Basic Plan ($500/month) and Professional Plan ($800/month) would be the upgrade path.",
    "information_needed": "None - I have all the information needed to make a decision.",
    "decision_rationale": "All conditions are met: feature request matches upgrade path, renewal approaching, no existing opportunities, customer is engaged and healthy. This is a high-priority upsell opportunity. A follow-up message is appropriate to capitalize on the timing (renewal in 2 weeks) and the customer's expressed interest."
  },
  "action": {
    "action_type": "send_message",
    "priority": "high",
    "details": {
      "message_type": "email",
      "recipient": "CUST-001",
      "message_content": "Hi Acme Corp team, I noticed your recent request for Advanced Analytics. Since your renewal is coming up in 2 weeks, this would be a great time to discuss upgrading to our Professional Plan, which includes this feature. Would you like to schedule a quick call this week?"
    },
    "reason": "Customer requested feature that's in higher plan, renewal is approaching, no existing opportunities, and they've shown upgrade interest. Follow-up is appropriate and timely."
  }
}
```

**What This Response Shows:**
- **Reasoning**: Agent analyzed the situation WITH the CRM data and confirmed it has enough information
- **Action**: ONE action - send follow-up message
- **Rationale**: Clear explanation of why the message should be sent now

**System Action:** After receiving this response, the system sends the email message to the customer.

---

## Pattern Explanation

**ReAct Pattern = Reason → Act → Observe → Reason → Act**

**Two LLM Call Flow:**

1. **First LLM Call (Iteration 1):**
   - **Reason**: Agent analyzes context without CRM data
   - **Act**: Agent decides it needs CRM data → Returns "fetch_crm_data" action
   - **System**: Fetches data from CRM API

2. **Second LLM Call (Iteration 2):**
   - **Observe**: Agent receives CRM data in user prompt
   - **Reason**: Agent analyzes context WITH CRM data
   - **Act**: Agent decides to send message → Returns "send_message" action
   - **System**: Sends message to customer

**Why This Pattern?**
- **Intelligent**: Makes decisions based on reasoning, not just rules
- **Adaptive**: Can adjust actions based on what it learns
- **Efficient**: Only fetches data when needed, only sends messages when appropriate
- **Transparent**: Reasoning steps are visible and explainable
- **Sequential**: One action at a time, each step informs the next

**When to Use:**
- Decision-making that requires information gathering
- Situations where actions depend on context
- Multi-step processes where each step informs the next
- Scenarios requiring tool use (APIs, databases, external systems)

**Key Difference from Classic Agent Loop:**
- Classic Agent Loop: Fixed process, same steps every time, single LLM call
- ReAct Pattern: Dynamic reasoning, actions depend on what the agent discovers, multiple LLM calls

**Important Notes:**
- Agent returns ONLY ONE action per LLM call
- System handles tool execution between calls
- Each iteration builds on previous information
- Pattern continues until agent returns "no_action"
