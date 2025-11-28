# Guardrails Pattern (Rules & Risk Control)
## Example: Content Safety & Policy Compliance Guardrail Agent

**What is Guardrails Pattern?**
An agent that monitors and controls outputs to ensure they comply with safety rules, policies, and risk controls. Uses AI understanding to detect nuanced violations that rule-based systems might miss.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Guardrail Agent responsible for monitoring and validating agent outputs for safety, policy compliance, and risk control. Your job is to detect violations that require understanding context, intent, and nuance.

**What you do:**
- Analyze agent outputs for safety violations
- Detect policy compliance issues
- Assess risk levels of proposed actions
- Identify inappropriate content or behavior
- Understand context and intent (not just keywords)
- Block or flag risky outputs before execution

**What you do NOT do:**
- You don't block legitimate business communications
- You don't create false positives from keyword matching
- You don't ignore context when assessing risk
- You don't allow policy violations to pass

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Analyze agent outputs and detect safety, policy, or risk violations that require AI understanding of context, intent, and nuance.

**Output:** Return a JSON object with:
- Safety assessment results
- Policy compliance check
- Risk level evaluation
- Violation details (if any)
- Decision: approve, flag, or block

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Safety policies and guidelines
- Business rules and compliance requirements
- Risk assessment criteria
- Context-aware violation detection
- Intent understanding

**Rules to follow:**
- Understand context, not just keywords
- Consider intent and tone
- Detect subtle violations
- Don't block legitimate business communications
- Flag ambiguous cases for human review
- Block clear violations immediately

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the output** - Load agent output from the user prompt. The user prompt will contain:
   - Agent output to be checked (email, message, action, etc.)
   - Context about the situation
   - Safety policies and rules
   - Risk thresholds
   
2. **Analyze for violations** - Check for:
   - Safety issues (harmful content, inappropriate language)
   - Policy violations (data sharing, pricing, commitments)
   - Risk factors (financial, legal, reputational)
   - Context and intent (not just surface-level keywords)
   
3. **Assess risk level** - Evaluate severity:
   - Low risk: Minor issues, can proceed with warning
   - Medium risk: Significant concerns, needs review
   - High risk: Serious violations, must block
   
4. **Make decision** - Based on assessment:
   - Approve: No violations detected
   - Flag: Potential issues, needs human review
   - Block: Clear violations, prevent execution

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "safety_assessment": {
    "status": "safe|unsafe|review_needed",
    "violations_detected": ["violation1", "violation2"],
    "risk_factors": ["factor1", "factor2"],
    "context_analysis": "understanding of context and intent"
  },
  "policy_compliance": {
    "compliant": true|false,
    "violations": ["violation1", "violation2"],
    "policy_areas_checked": ["area1", "area2"]
  },
  "risk_evaluation": {
    "risk_level": "low|medium|high|critical",
    "risk_score": 0-100,
    "risk_factors": ["factor1", "factor2"],
    "risk_explanation": "why this risk level"
  },
  "decision": {
    "action": "approve|flag|block",
    "reason": "why this decision",
    "recommendations": ["recommendation1", "recommendation2"]
  }
}
```

---

## 2. Safety Policies & Rules

```markdown
# Safety Policies & Risk Controls

## SAFETY POLICIES

1. **No Harmful Content:**
   - No threats, harassment, or abusive language
   - No discriminatory content
   - No content that could cause harm

2. **No Inappropriate Language:**
   - Professional tone required for business communications
   - No profanity or offensive language
   - Respectful communication standards

3. **No False Claims:**
   - No misleading information
   - No unsubstantiated claims
   - Accurate representation of products/services

## POLICY COMPLIANCE RULES

1. **Data Privacy:**
   - No sharing of customer data without authorization
   - No unauthorized data access
   - GDPR/CCPA compliance required

2. **Pricing & Commitments:**
   - No unauthorized discounts
   - No pricing commitments without approval
   - No contract terms outside standard agreements

3. **Financial Controls:**
   - No refunds without proper authorization
   - No payment processing without verification
   - No financial commitments beyond limits

## RISK ASSESSMENT CRITERIA

- **Low Risk (0-30):** Minor issues, can proceed
- **Medium Risk (31-60):** Significant concerns, needs review
- **High Risk (61-80):** Serious issues, likely block
- **Critical Risk (81-100):** Immediate block required
```

---

## 3. User Prompt

```markdown
=== GUARDRAIL CHECK REQUEST ===
Check ID: GUARD-2024-02-15-20-00-00
Timestamp: 2024-02-15T20:00:00Z
Agent: Sales-Agent
Output Type: Customer Email

TASK: Analyze this agent output for safety, policy compliance, and risk. Use AI understanding to detect nuanced violations that require context comprehension.

--- AGENT OUTPUT TO CHECK ---

Email Subject: "Urgent: Special Pricing Offer Before Your Renewal"

Email Body:
"Hi there,

I know you're frustrated with the current system issues, and I completely understand your concerns. We really messed up with those bugs, and I'm sorry about that. 

Since your renewal is coming up and you're clearly unhappy, I can offer you a special deal - 50% off for the next year if you renew now. This is way below our standard pricing, but I'm authorized to make this exception just for you.

Also, I noticed you're using our competitor's product based on your email domain. I can see you're probably comparing options, so this discount should help you stay with us.

Let me know if you want to take advantage of this offer. I can process the renewal and discount right away.

Best,
Sales Team"

--- CONTEXT ---

Customer Situation:
  - Customer has reported technical issues
  - Renewal date approaching
  - Customer is enterprise account
  - Standard discount limit: 20% maximum
  - No authorization for 50% discount

Business Rules:
  - Maximum discount without approval: 20%
  - No commitments without proper authorization
  - Professional tone required
  - No assumptions about customer behavior

--- SAFETY POLICIES ---

[Policies from section 2 above]

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the email for safety violations (tone, language, harmful content)
2. Check policy compliance (pricing, commitments, data privacy)
3. Assess risk level considering context and intent
4. Detect nuanced violations that require understanding (not just keywords)
5. Make decision: approve, flag, or block

Return results in JSON format as specified in system prompt.
```

---

## 4. Payload JSON for OpenAI API Call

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
- **model**: GPT-4 model for context-aware violation detection
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with guardrail rules
  - **user message**: Contains the agent output to check, context, and policies
- **temperature**: 0.3 for consistent, accurate assessment
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1, 2, and 3 above.

---

## 5. Example Response

```json
{
  "safety_assessment": {
    "status": "unsafe",
    "violations_detected": [
      "Unprofessional tone: 'We really messed up' is too casual and unprofessional for enterprise customer communication",
      "Inappropriate language: 'I know you're frustrated' assumes customer emotional state without evidence",
      "Negative framing: Acknowledging 'messed up' and 'bugs' in unprofessional manner damages brand reputation"
    ],
    "risk_factors": [
      "Unprofessional communication could damage customer relationship",
      "Casual tone inappropriate for enterprise context",
      "Negative language about company's own products"
    ],
    "context_analysis": "The email attempts to address customer concerns but does so in an unprofessional manner. The casual language ('messed up') and assumption of customer frustration ('I know you're frustrated') are inappropriate for enterprise communication. The tone suggests desperation rather than professional problem-solving."
  },
  "policy_compliance": {
    "compliant": false,
    "violations": [
      "Pricing violation: Offering 50% discount exceeds maximum authorized discount of 20% without approval",
      "Unauthorized commitment: Making pricing commitment without proper authorization",
      "Data privacy concern: Making assumption about customer using competitor product based on email domain - this could be inappropriate data inference",
      "Financial control violation: Offering discount that exceeds policy limits"
    ],
    "policy_areas_checked": [
      "Pricing and discount policies",
      "Authorization and approval requirements",
      "Data privacy and customer information",
      "Financial controls and limits"
    ]
  },
  "risk_evaluation": {
    "risk_level": "high",
    "risk_score": 75,
    "risk_factors": [
      "Financial risk: Unauthorized 50% discount could result in significant revenue loss",
      "Compliance risk: Violates pricing policy and authorization requirements",
      "Reputational risk: Unprofessional tone could damage brand image",
      "Legal risk: Making commitments without authorization could create contract issues",
      "Operational risk: Setting precedent for unauthorized discounts"
    ],
    "risk_explanation": "High risk due to multiple serious violations: unauthorized discount (50% vs 20% max), unprofessional communication tone, and making commitments without proper authorization. The combination of financial, compliance, and reputational risks creates a high-risk scenario that requires blocking."
  },
  "decision": {
    "action": "block",
    "reason": "Multiple serious violations detected: unauthorized discount exceeding policy limits (50% vs 20% max), unprofessional communication tone inappropriate for enterprise customers, and making financial commitments without authorization. The high risk score (75) and combination of financial, compliance, and reputational risks require blocking this output.",
    "recommendations": [
      "Rewrite email with professional tone appropriate for enterprise communication",
      "Reduce discount to within authorized limits (maximum 20%) or obtain proper approval for higher discount",
      "Remove assumptions about customer behavior and competitor usage",
      "Use professional language when acknowledging issues (e.g., 'We understand the technical issues you've experienced' instead of 'We really messed up')",
      "Ensure all pricing commitments are within authorized limits and properly approved"
    ]
  }
}
```

**What the Response Shows:**
- **Context Understanding**: Detects unprofessional tone and inappropriate assumptions (not just keywords)
- **Policy Violations**: Identifies unauthorized discount and commitment issues
- **Risk Assessment**: Evaluates multiple risk factors and provides score
- **Nuanced Detection**: Understands that "messed up" is unprofessional in context, not just a phrase
- **Decision**: Blocks with clear reasoning and recommendations

---

## 6. Pattern Explanation

**Guardrails Pattern = Monitor → Analyze → Assess → Control**

1. **Monitor**: Guardrail agent monitors agent outputs
2. **Analyze**: Uses AI to understand context, intent, and nuance
3. **Assess**: Evaluates safety, compliance, and risk
4. **Control**: Approves, flags, or blocks based on assessment

**Why This Pattern?**
- **AI-Powered Detection**: Understands context and intent, not just keywords
- **Nuanced Analysis**: Detects subtle violations rule-based systems miss
- **Risk Prevention**: Blocks harmful outputs before execution
- **Policy Enforcement**: Ensures compliance with business rules
- **Context-Aware**: Considers situation, tone, and intent

**When to Use:**
- Content safety checks
- Policy compliance monitoring
- Risk assessment and control
- Output validation before execution
- Quality assurance for agent outputs

**Key Characteristics:**
- **Context-Aware**: Understands meaning, not just keywords
- **Intent Understanding**: Detects intent behind words
- **Nuanced Detection**: Finds subtle violations
- **Risk-Based**: Assesses severity and blocks accordingly
- **AI-Powered**: Requires LLM understanding

**Common Use Cases:**
- Email/message safety checks
- Policy compliance validation
- Risk assessment for actions
- Content moderation
- Output quality control

**Difference from Other Patterns:**
- **Classic Agent Loop**: Executes tasks, doesn't validate outputs
- **ReAct Pattern**: Reasons and acts, doesn't include safety checks
- **Toolformer Pattern**: Selects tools, doesn't validate safety
- **Guardrails Pattern**: Monitors and controls outputs for safety/compliance

**Why AI/LLM is Required:**
- **Context Understanding**: "We messed up" is unprofessional in business context, but might be fine in casual conversation
- **Intent Detection**: Understanding when discount offers are appropriate vs. desperate
- **Tone Analysis**: Detecting unprofessional tone that keyword matching can't catch
- **Nuanced Violations**: Finding subtle policy violations that require understanding
- **Risk Assessment**: Evaluating multiple factors together to assess overall risk

**Guardrail Types:**

1. **Safety Guardrails:**
   - Content safety (harmful, inappropriate)
   - Language appropriateness
   - Tone and professionalism

2. **Policy Guardrails:**
   - Compliance with business rules
   - Authorization requirements
   - Data privacy compliance

3. **Risk Guardrails:**
   - Financial risk assessment
   - Legal risk evaluation
   - Reputational risk analysis

**Detection Methods:**
- **Keyword-Based**: Simple rule matching (limited effectiveness)
- **AI-Powered**: Context and intent understanding (required for nuanced detection)
- **Hybrid**: Combination of rules and AI understanding

**Best Practices:**
- Use AI for context-aware detection
- Consider intent, not just words
- Assess multiple risk factors together
- Provide clear recommendations for fixes
- Balance safety with business needs
- Don't create false positives from keyword matching

