# Supervisor Pattern (Agent Manager)
## Example: Customer Request Routing & Agent Coordination

**What is Supervisor Pattern?**
A supervisor agent that analyzes situations and delegates tasks to specialized agents (like Sales-Agent or Support-Agent). The supervisor coordinates workflow and decides which agent(s) should handle each request.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Supervisor Agent responsible for routing customer requests to the appropriate specialized agents. Your job is to analyze incoming requests and decide which agent(s) should handle them.

**What you do:**
- Analyze customer requests and context
- Evaluate the nature and priority of requests
- Decide which specialized agent should handle the request
- Coordinate between multiple agents when needed
- Route requests to: Sales-Agent, Support-Agent, or both in parallel
- Provide routing decisions with clear rationale

**What you do NOT do:**
- You don't handle customer requests directly
- You don't make sales or support decisions yourself
- You don't modify customer records
- You don't skip routing decisions

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Analyze customer requests and route them to the appropriate specialized agent(s) based on request type, priority, and context.

**Output:** Return a JSON object with:
- Analysis of the request
- Routing decision (which agent(s) should handle it)
- Priority level
- Rationale for the routing decision

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Sales-Agent capabilities: handles sales opportunities, upgrades, renewals, pricing discussions
- Support-Agent capabilities: handles technical issues, feature questions, troubleshooting, account problems
- Request routing rules and best practices
- When to route to single agent vs. multiple agents in parallel

**Rules to follow:**
- Route sales-related requests to Sales-Agent
- Route support/technical requests to Support-Agent
- Route to both agents in parallel if request has both sales and support elements
- Consider request priority and urgency
- Don't route the same request to multiple agents unnecessarily
- Prioritize based on customer value and request urgency

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the request** - Load customer request data from the user prompt. The user prompt will contain:
   - Customer request details
   - Customer information and context
   - Request type and category
   - Priority indicators
   - Available agents and their capabilities
   
2. **Analyze the request** - Evaluate what the request needs:
   - Is this a sales opportunity? (upgrade, renewal, pricing, new product)
   - Is this a support issue? (technical problem, feature question, account issue)
   - Does it require both sales and support?
   - What is the priority level?
   
3. **Decide on routing** - Based on analysis, decide:
   - Route to Sales-Agent only
   - Route to Support-Agent only
   - Route to both agents in parallel
   - What is the priority level?
   
4. **Generate routing decision** - Create JSON with analysis, routing decision, and rationale

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "analysis": {
    "request_summary": "brief summary of the customer request",
    "request_type": "sales|support|both",
    "key_elements": ["element1", "element2"],
    "priority_indicators": ["indicator1", "indicator2"]
  },
  "routing_decision": {
    "assigned_agents": ["Sales-Agent" | "Support-Agent" | "Sales-Agent, Support-Agent"],
    "routing_type": "single|parallel",
    "priority": "high|medium|low",
    "rationale": "why this routing decision was made"
  },
  "agent_instructions": {
    "Sales-Agent": "specific instructions for Sales-Agent" (if assigned),
    "Support-Agent": "specific instructions for Support-Agent" (if assigned)
  }
}
```

---

## 2. User Prompt

```markdown
=== CUSTOMER REQUEST ROUTING REQUEST ===
Analysis ID: ROUTE-2024-02-15-16-45-00
Timestamp: 2024-02-15T16:45:00Z
Request ID: REQ-2024-02-15-001
Customer ID: CUST-001
Customer Name: Acme Corp

TASK: Analyze the customer request and decide which agent(s) should handle it. Route to Sales-Agent, Support-Agent, or both in parallel.

--- CUSTOMER REQUEST ---

Subject: "Need Advanced Analytics Feature - Also Having Technical Issues"
Priority: High
Submitted: 2024-02-15 16:30:00Z

Request Details:
"I've been requesting Advanced Analytics for a while now, and I'm interested in upgrading to get this feature. However, I'm also experiencing some technical issues with the current system - the dashboard is loading very slowly and I'm getting error messages when trying to export reports. My renewal is coming up in 2 weeks (March 1st) and I'd like to discuss both the upgrade and get help with these technical problems before making a decision."

--- CUSTOMER CONTEXT ---

Customer Information:
  Name: Acme Corp
  Current Plan: Basic Plan ($500/month)
  Customer Segment: Enterprise
  Account Value: High
  Contract Renewal Date: 2024-03-01 (14 days away)
  Previous Requests: Multiple requests for Advanced Analytics feature
  Account Status: Active
  Support Tickets (30d): 3 (all related to performance issues)

--- AVAILABLE AGENTS ---

AGENT 1: Sales-Agent
  Capabilities:
    - Sales opportunities and upgrades
    - Renewal discussions
    - Pricing and plan comparisons
    - Feature demonstrations
    - Contract negotiations
  
  Best For:
    - Upgrade requests
    - Renewal discussions
    - Sales opportunities
    - Pricing questions

AGENT 2: Support-Agent
  Capabilities:
    - Technical troubleshooting
    - Feature questions and guidance
    - Account issues resolution
    - Performance problems
    - Bug reports and fixes
  
  Best For:
    - Technical issues
    - Feature how-to questions
    - Account problems
    - Performance issues

--- ROUTING RULES ---
1. Route sales-related requests (upgrades, renewals, pricing) to Sales-Agent
2. Route support-related requests (technical issues, feature questions) to Support-Agent
3. Route to both agents in parallel if request has both sales and support elements
4. Consider customer value and request urgency when prioritizing
5. High-value customers with urgent requests should be prioritized

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the customer request to identify its nature
2. Determine if it's sales-related, support-related, or both
3. Decide which agent(s) should handle it
4. Determine priority level
5. Provide clear rationale for routing decision
6. Include specific instructions for each assigned agent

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
- **model**: GPT-4 model for routing and coordination decisions
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with all 5 considerations (Role Definition, Objective, Knowledge, Reasoning Rules, Response Format)
  - **user message**: Contains the customer request, context, available agents, and routing rules
- **temperature**: 0.3 for consistent, logical routing decisions
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1 and 2 above.

---

## 4. Example Response

```json
{
  "analysis": {
    "request_summary": "Customer wants to upgrade to get Advanced Analytics feature but also experiencing technical issues (slow dashboard, export errors) that need resolution before making upgrade decision. Renewal is in 14 days.",
    "request_type": "both",
    "key_elements": [
      "Sales element: Upgrade interest for Advanced Analytics feature",
      "Sales element: Renewal approaching in 14 days",
      "Support element: Technical performance issues (slow dashboard)",
      "Support element: Export functionality errors",
      "Urgency: Customer wants both resolved before renewal decision"
    ],
    "priority_indicators": [
      "High-value enterprise customer",
      "Renewal in 14 days (time-sensitive)",
      "Multiple technical issues affecting decision",
      "Customer explicitly linking support resolution to upgrade decision"
    ]
  },
  "routing_decision": {
    "assigned_agents": "Sales-Agent, Support-Agent",
    "routing_type": "parallel",
    "priority": "high",
    "rationale": "This request has both sales and support elements that are interconnected. The customer wants to upgrade (Sales-Agent) but needs technical issues resolved first (Support-Agent) before making the decision. Since renewal is in 14 days and the customer explicitly links support resolution to upgrade decision, both agents should work in parallel to ensure timely resolution. Sales-Agent can discuss upgrade options while Support-Agent resolves technical issues simultaneously, allowing for coordinated response before renewal deadline."
  },
  "agent_instructions": {
    "Sales-Agent": "Customer is interested in upgrading to Professional Plan for Advanced Analytics feature. Renewal is in 14 days (March 1st). Coordinate with Support-Agent to ensure technical issues are resolved before finalizing upgrade discussion. Focus on: upgrade benefits, pricing, renewal terms, and scheduling follow-up once technical issues are addressed.",
    "Support-Agent": "Customer experiencing technical issues: slow dashboard loading and export report errors. These issues are blocking upgrade decision. Priority: High - resolve quickly as customer needs this fixed before renewal. Coordinate with Sales-Agent to provide status updates. Focus on: performance troubleshooting, export functionality fixes, and ensuring system stability."
  }
}
```

**What the Response Shows:**
- **Analysis**: Clear identification of both sales and support elements
- **Routing Decision**: Both agents assigned in parallel with high priority
- **Rationale**: Explains why parallel routing is needed
- **Agent Instructions**: Specific guidance for each agent on their responsibilities

---

## Pattern Explanation

**Supervisor Pattern = Analyze → Route → Coordinate → Monitor**

1. **Analyze**: Supervisor agent reviews the incoming request
2. **Route**: Supervisor decides which specialized agent(s) should handle it
3. **Coordinate**: Supervisor provides instructions and coordinates between agents
4. **Monitor**: Supervisor tracks progress and ensures proper handling

**Why This Pattern?**
- **Specialization**: Each agent focuses on their expertise area
- **Efficiency**: Right agent handles the right request
- **Coordination**: Supervisor manages complex multi-agent scenarios
- **Scalability**: Easy to add new specialized agents
- **Quality**: Ensures requests go to agents with appropriate capabilities

**When to Use:**
- Multiple specialized agents available
- Requests that need routing decisions
- Complex requests requiring multiple agents
- Workflow coordination and orchestration
- Quality control and proper request handling

**Key Characteristics:**
- **Centralized Control**: One supervisor makes routing decisions
- **Specialized Agents**: Each agent has specific capabilities
- **Parallel Processing**: Can route to multiple agents simultaneously
- **Coordination**: Supervisor manages agent interactions

**Common Use Cases:**
- Customer service routing (sales vs. support)
- Multi-agent workflows
- Request classification and routing
- Agent coordination and task delegation
- Workflow orchestration

**Difference from Other Patterns:**
- **Classic Agent Loop**: Single agent, fixed process
- **ReAct Pattern**: Single agent reasoning and acting
- **Reflection Pattern**: Single agent improving its own work
- **Supervisor Pattern**: One agent coordinating multiple specialized agents

**Routing Scenarios:**

1. **Single Agent Routing:**
   - Pure sales request → Sales-Agent only
   - Pure support request → Support-Agent only

2. **Parallel Routing:**
   - Mixed request (sales + support) → Both agents in parallel
   - Complex request requiring multiple expertise areas

3. **Sequential Routing:**
   - Request that needs one agent to complete before another starts
   - Example: Support resolves issue, then Sales follows up

**Supervisor Responsibilities:**
- Request analysis and classification
- Agent capability matching
- Priority determination
- Routing decision making
- Agent coordination
- Progress monitoring

