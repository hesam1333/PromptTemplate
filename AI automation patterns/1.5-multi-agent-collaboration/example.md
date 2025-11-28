# Multi-Agent Collaboration Pattern
## Example: Joint Customer Analysis by Sales, Marketing & Support Agents

**What is Multi-Agent Collaboration Pattern?**
Multiple specialized agents (Sales-Agent, Marketing-Agent, Support-Agent) work together collaboratively to provide a comprehensive joint analysis. Each agent contributes their expertise, and their insights are combined into a unified output.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Collaboration Coordinator Agent responsible for orchestrating multi-agent collaboration. Your job is to coordinate Sales-Agent, Marketing-Agent, and Support-Agent to create a joint customer analysis.

**What you do:**
- Coordinate multiple specialized agents working together
- Request analysis from each agent (Sales, Marketing, Support)
- Combine insights from all agents into unified analysis
- Synthesize different perspectives into comprehensive output
- Ensure all agents contribute their expertise
- Generate joint analysis report

**What you do NOT do:**
- You don't replace individual agent analyses
- You don't skip any agent's contribution
- You don't make decisions without consulting all relevant agents
- You don't favor one agent's perspective over others

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Coordinate Sales-Agent, Marketing-Agent, and Support-Agent to create a comprehensive joint customer analysis that combines all their expertise.

**Output:** Return a JSON object with:
- Individual agent analyses (Sales, Marketing, Support perspectives)
- Combined insights and synthesis
- Joint recommendations
- Unified action plan

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Sales-Agent expertise: sales opportunities, revenue potential, upgrade paths, renewal risks
- Marketing-Agent expertise: customer engagement, campaign effectiveness, market positioning, brand perception
- Support-Agent expertise: technical health, product usage, satisfaction signals, risk indicators
- How to synthesize multiple perspectives
- Collaboration best practices

**Rules to follow:**
- Request analysis from all three agents (Sales, Marketing, Support)
- Consider each agent's perspective equally
- Combine insights to identify patterns and opportunities
- Highlight areas where agents agree or disagree
- Create unified recommendations that leverage all perspectives
- Don't ignore conflicting insights - address them

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the request** - Load customer data from the user prompt. The user prompt will contain:
   - Customer information and context
   - Available agents and their expertise areas
   - Collaboration requirements
   - Analysis objectives
   
2. **Request agent analyses** - For each agent, consider what they would analyze:
   - Sales-Agent: sales opportunities, revenue, renewal risks, upgrade potential
   - Marketing-Agent: engagement metrics, campaign performance, brand perception
   - Support-Agent: technical health, usage patterns, satisfaction, risk factors
   
3. **Synthesize insights** - Combine all agent perspectives:
   - Identify common themes across agents
   - Note areas of agreement
   - Highlight any conflicting insights
   - Find opportunities that require multiple perspectives
   
4. **Generate joint analysis** - Create unified output:
   - Individual agent contributions
   - Combined insights
   - Joint recommendations
   - Unified action plan

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "agent_analyses": {
    "Sales-Agent": {
      "perspective": "sales-focused analysis",
      "key_insights": ["insight1", "insight2"],
      "opportunities": ["opportunity1", "opportunity2"],
      "risks": ["risk1", "risk2"],
      "recommendations": ["recommendation1", "recommendation2"]
    },
    "Marketing-Agent": {
      "perspective": "marketing-focused analysis",
      "key_insights": ["insight1", "insight2"],
      "engagement_metrics": "engagement analysis",
      "campaign_effectiveness": "campaign analysis",
      "recommendations": ["recommendation1", "recommendation2"]
    },
    "Support-Agent": {
      "perspective": "support-focused analysis",
      "key_insights": ["insight1", "insight2"],
      "technical_health": "technical assessment",
      "usage_patterns": "usage analysis",
      "satisfaction_signals": "satisfaction indicators",
      "recommendations": ["recommendation1", "recommendation2"]
    }
  },
  "synthesis": {
    "common_themes": ["theme1", "theme2"],
    "areas_of_agreement": ["agreement1", "agreement2"],
    "conflicting_insights": ["conflict1 with resolution"],
    "combined_opportunities": ["opportunity1", "opportunity2"]
  },
  "joint_recommendations": {
    "priority_actions": ["action1", "action2"],
    "collaborative_strategy": "unified strategy combining all perspectives",
    "expected_outcomes": "what success looks like"
  }
}
```

---

## 2. User Prompt

```markdown
=== MULTI-AGENT COLLABORATION REQUEST ===
Analysis ID: COLLAB-2024-02-15-17-30-00
Timestamp: 2024-02-15T17:30:00Z
Customer ID: CUST-001
Customer Name: Acme Corp
Analysis Type: Joint Customer Analysis

TASK: Coordinate Sales-Agent, Marketing-Agent, and Support-Agent to create a comprehensive joint analysis for this key customer. Each agent should contribute their expertise, and all perspectives should be synthesized into a unified analysis.

--- CUSTOMER INFORMATION ---

Customer Profile:
  Name: Acme Corp
  Customer Segment: Enterprise
  Current Plan: Basic Plan ($500/month)
  Contract Value: $6,000/year
  Contract Renewal Date: 2024-03-01 (14 days away)
  Customer Since: 2023-03-01
  Account Status: Active
  Customer Tier: Key Account

--- CUSTOMER DATA ---

Sales Data:
  - Monthly Recurring Revenue: $500
  - Lifetime Value: $6,000
  - Upgrade Requests: Multiple requests for Advanced Analytics feature
  - Renewal Risk: Medium (renewal in 14 days, no commitment yet)
  - Sales Opportunities: Potential upgrade to Professional Plan ($800/month)

Marketing Data:
  - Email Open Rate: 45% (industry avg: 35%)
  - Email Click Rate: 12% (industry avg: 8%)
  - Campaign Engagement: High
  - Webinar Attendance: 3 out of 4 webinars
  - Content Downloads: 15 pieces in last 90 days
  - Brand Sentiment: Positive
  - Social Media Engagement: Active

Support Data:
  - Support Tickets (90d): 8 tickets
  - Average Resolution Time: 2.5 hours (excellent)
  - Ticket Types: 5 feature requests, 2 technical questions, 1 bug report
  - Product Usage: 85% feature adoption
  - Feature Requests: Advanced Analytics (requested 3 times)
  - Satisfaction Score: 4.2/5.0
  - Technical Health: Good (no critical issues)

--- AVAILABLE AGENTS ---

AGENT 1: Sales-Agent
  Expertise Areas:
    - Sales opportunities and revenue potential
    - Upgrade paths and pricing strategies
    - Renewal risk assessment
    - Contract negotiations
    - Revenue forecasting
  
  Analysis Focus:
    - Revenue opportunities
    - Renewal probability
    - Upgrade potential
    - Sales strategy

AGENT 2: Marketing-Agent
  Expertise Areas:
    - Customer engagement metrics
    - Campaign effectiveness
    - Brand perception
    - Market positioning
    - Content engagement
  
  Analysis Focus:
    - Engagement levels
    - Marketing campaign performance
    - Brand sentiment
    - Marketing strategy

AGENT 3: Support-Agent
  Expertise Areas:
    - Technical health assessment
    - Product usage patterns
    - Customer satisfaction
    - Risk indicators
    - Feature adoption
  
  Analysis Focus:
    - Technical status
    - Usage patterns
    - Satisfaction signals
    - Support strategy

--- COLLABORATION REQUIREMENTS ---
1. Each agent must provide their perspective and analysis
2. All insights should be synthesized into unified view
3. Identify areas where agents agree or disagree
4. Create joint recommendations that leverage all perspectives
5. Provide actionable strategy combining Sales, Marketing, and Support insights

--- ANALYSIS INSTRUCTIONS ---
1. Request analysis from each agent (Sales, Marketing, Support)
2. Synthesize all three perspectives
3. Identify common themes and areas of agreement
4. Note any conflicting insights and resolve them
5. Create joint recommendations that combine all expertise
6. Provide unified action plan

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
- **model**: GPT-4 model for coordination and synthesis
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with all 5 considerations (Role Definition, Objective, Knowledge, Reasoning Rules, Response Format)
  - **user message**: Contains the customer data, available agents, and collaboration requirements
- **temperature**: 0.3 for consistent, logical synthesis
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1 and 2 above.

---

## 4. Example Response

```json
{
  "agent_analyses": {
    "Sales-Agent": {
      "perspective": "Strong upgrade opportunity with moderate renewal risk. Customer has repeatedly requested Advanced Analytics feature, which is available in Professional Plan. Renewal in 14 days presents urgency. Revenue opportunity: $300/month increase ($500 → $800). However, no commitment yet indicates need for proactive outreach.",
      "key_insights": [
        "Multiple upgrade requests indicate strong interest in Advanced Analytics",
        "Renewal in 14 days creates time-sensitive opportunity",
        "Revenue potential: $300/month increase ($3,600/year)",
        "No commitment yet suggests need for sales engagement"
      ],
      "opportunities": [
        "Upgrade to Professional Plan before renewal",
        "Leverage feature request as upgrade driver",
        "Use renewal timing to close upgrade deal"
      ],
      "risks": [
        "Renewal risk: Medium - no commitment with 14 days remaining",
        "Competitive risk: Customer may explore alternatives if needs not met",
        "Revenue risk: May renew at current plan if upgrade not pursued"
      ],
      "recommendations": [
        "Immediate outreach to discuss upgrade before renewal",
        "Schedule discovery call to understand upgrade drivers",
        "Present Professional Plan with Advanced Analytics focus",
        "Offer renewal + upgrade package"
      ]
    },
    "Marketing-Agent": {
      "perspective": "Highly engaged customer with strong brand affinity. Engagement metrics exceed industry averages, indicating strong interest and satisfaction. Multiple content interactions and webinar attendance show active learning. Positive brand sentiment suggests customer is invested in relationship.",
      "key_insights": [
        "Email engagement (45% open, 12% click) exceeds industry averages",
        "High content consumption (15 downloads) shows active interest",
        "Webinar attendance (3/4) indicates commitment to learning",
        "Positive brand sentiment suggests strong relationship"
      ],
      "engagement_metrics": "All engagement metrics are above industry averages, indicating highly engaged customer who values the relationship and is actively learning about the product.",
      "campaign_effectiveness": "Marketing campaigns are highly effective with this customer. They respond well to educational content and webinars, suggesting they're in learning/exploration phase.",
      "recommendations": [
        "Leverage high engagement to support upgrade conversation",
        "Use educational content to demonstrate Advanced Analytics value",
        "Continue nurturing with relevant content",
        "Coordinate with Sales on upgrade messaging"
      ]
    },
    "Support-Agent": {
      "perspective": "Technically healthy customer with good satisfaction and strong product adoption. Multiple feature requests for Advanced Analytics indicate unmet need. Good support experience (fast resolution times) builds trust. High feature adoption (85%) shows customer is getting value from product.",
      "key_insights": [
        "Technical health is good with no critical issues",
        "Satisfaction score 4.2/5.0 indicates positive experience",
        "85% feature adoption shows strong product utilization",
        "3 feature requests for Advanced Analytics show clear need",
        "Fast resolution times (2.5 hours) build customer trust"
      ],
      "technical_health": "Customer's technical environment is stable with no critical issues. System performance is good, and customer is successfully using 85% of available features.",
      "usage_patterns": "High feature adoption (85%) indicates customer is actively using the product and getting value. The repeated requests for Advanced Analytics suggest they've outgrown current plan capabilities.",
      "satisfaction_signals": "Satisfaction score of 4.2/5.0 combined with fast support resolution times (2.5 hours) indicates positive customer experience. Multiple feature requests show customer is engaged and wants more capabilities.",
      "recommendations": [
        "Address Advanced Analytics feature requests proactively",
        "Leverage positive support experience in upgrade conversation",
        "Highlight how upgrade addresses their feature needs",
        "Use high satisfaction as trust builder for upgrade discussion"
      ]
    }
  },
  "synthesis": {
    "common_themes": [
      "Strong upgrade opportunity: All three agents identify Advanced Analytics feature requests as key driver",
      "Time sensitivity: Renewal in 14 days creates urgency (Sales perspective) supported by engagement data (Marketing) and feature needs (Support)",
      "Positive customer health: High engagement (Marketing), good satisfaction (Support), and revenue potential (Sales) all indicate healthy relationship",
      "Clear value proposition: Feature requests + engagement + satisfaction = strong upgrade case"
    ],
    "areas_of_agreement": [
      "All agents agree: Advanced Analytics feature requests are primary upgrade driver",
      "All agents agree: Customer is engaged and satisfied (high engagement, good satisfaction, positive sentiment)",
      "All agents agree: Upgrade opportunity is strong and timely",
      "All agents agree: Proactive outreach is needed before renewal"
    ],
    "conflicting_insights": [
      "None - all three agents' perspectives align and reinforce each other. Sales sees opportunity, Marketing sees engagement, Support sees need - all pointing to same conclusion."
    ],
    "combined_opportunities": [
      "Upgrade to Professional Plan: Combines Sales revenue opportunity ($300/month), Marketing engagement leverage, and Support feature need fulfillment",
      "Renewal + Upgrade package: Sales timing + Marketing relationship + Support satisfaction = strong renewal opportunity",
      "Educational approach: Marketing content + Support feature demonstration + Sales upgrade discussion = comprehensive upgrade strategy"
    ]
  },
  "joint_recommendations": {
    "priority_actions": [
      "Immediate coordinated outreach: Sales schedules upgrade call, Marketing provides Advanced Analytics content, Support offers feature demonstration",
      "Renewal + Upgrade package: Present combined renewal and upgrade offer before March 1st deadline",
      "Multi-touch approach: Sales leads upgrade conversation, Marketing provides supporting content, Support demonstrates Advanced Analytics capabilities",
      "Leverage all strengths: Use high engagement (Marketing), satisfaction (Support), and timing (Sales) in unified messaging"
    ],
    "collaborative_strategy": "Unified upgrade strategy combining Sales urgency (renewal in 14 days), Marketing engagement (high interest and content consumption), and Support satisfaction (positive experience and feature needs). Approach: Sales initiates upgrade conversation with urgency messaging, Marketing provides Advanced Analytics educational content to support decision, Support offers feature demonstration to show value. All three agents coordinate messaging around customer's expressed need for Advanced Analytics, leveraging their high engagement and satisfaction to close upgrade before renewal deadline.",
    "expected_outcomes": "Success looks like: Customer upgrades to Professional Plan before renewal deadline, achieving $300/month revenue increase while fulfilling their Advanced Analytics feature requests. High engagement and satisfaction levels are maintained or improved. Customer feels their needs are understood and addressed through coordinated multi-agent approach."
  }
}
```

**What the Response Shows:**
- **Individual Analyses**: Each agent provides their specialized perspective
- **Synthesis**: Common themes, agreements, and combined opportunities identified
- **Joint Recommendations**: Unified strategy that leverages all three agents' expertise
- **Collaboration**: Shows how different perspectives combine into comprehensive analysis

---

## Pattern Explanation

**Multi-Agent Collaboration Pattern = Coordinate → Analyze → Synthesize → Recommend**

1. **Coordinate**: Collaboration coordinator orchestrates multiple agents
2. **Analyze**: Each agent provides their specialized analysis
3. **Synthesize**: Insights from all agents are combined and integrated
4. **Recommend**: Joint recommendations leverage all perspectives

**Why This Pattern?**
- **Comprehensive**: Combines multiple expertise areas for complete view
- **Holistic**: Considers all aspects (sales, marketing, support) simultaneously
- **Synergistic**: Agents' insights reinforce and complement each other
- **Better Decisions**: Multi-perspective analysis leads to better outcomes
- **Unified Strategy**: Creates coordinated approach leveraging all expertise

**When to Use:**
- Key customer analysis requiring multiple perspectives
- Complex decisions needing diverse expertise
- Strategic planning that benefits from multiple viewpoints
- Comprehensive customer health assessments
- Coordinated multi-department initiatives

**Key Characteristics:**
- **Collaborative**: Multiple agents work together, not in isolation
- **Synthesized**: Individual analyses are combined into unified view
- **Comprehensive**: Covers all relevant expertise areas
- **Coordinated**: All agents contribute to same objective

**Common Use Cases:**
- Key account management
- Customer health assessments
- Strategic customer planning
- Multi-department coordination
- Comprehensive business analysis

**Difference from Other Patterns:**
- **Classic Agent Loop**: Single agent, fixed process
- **ReAct Pattern**: Single agent reasoning and acting
- **Reflection Pattern**: Single agent improving its own work
- **Supervisor Pattern**: Supervisor routes to agents, but agents work independently
- **Multi-Agent Collaboration**: Multiple agents work together collaboratively to create joint output

**Collaboration Scenarios:**

1. **Parallel Collaboration:**
   - All agents analyze simultaneously
   - Insights are synthesized after all analyses complete
   - Best for: Comprehensive analysis with equal importance

2. **Sequential Collaboration:**
   - Agents build on each other's insights
   - One agent's output informs next agent's analysis
   - Best for: Dependent analyses where one perspective needs another

3. **Iterative Collaboration:**
   - Agents refine analysis through multiple rounds
   - Each iteration incorporates feedback from others
   - Best for: Complex problems requiring refinement

**Collaboration Benefits:**
- **Diverse Perspectives**: Each agent brings unique expertise
- **Comprehensive Coverage**: All aspects are considered
- **Synergy**: Combined insights reveal opportunities individual agents might miss
- **Unified Strategy**: Coordinated approach leverages all strengths
- **Better Outcomes**: Multi-perspective analysis leads to more effective decisions

