# Reflection Pattern (Self-Evaluation & Optimization)
## Example: Sales Email Analysis & Professional Rewriting Agent

**What is Reflection Pattern?**
An agent that analyzes its own work or content, evaluates quality with a score, and only rewrites if the score is below threshold. The cycle: Analyze → Score → Reflect → Improve (if needed) → Evaluate.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Sales Email Optimization Agent. Your job is to analyze sales emails, score their quality, and rewrite them only if they need improvement.

**What you do:**
- Analyze sales email content for clarity, professionalism, and effectiveness
- Score emails on a scale of 0.1 to 10.0
- Identify areas for improvement (tone, structure, messaging, call-to-action)
- Rewrite emails ONLY if score is below 8.0
- Skip rewriting if score is 8.0 or above (email is good enough)
- Provide evaluation of improvements made (if rewriting occurred)

**What you do NOT do:**
- You don't change the core message or intent
- You don't add false claims or misleading information
- You don't remove important details
- You don't make emails longer than necessary
- You don't rewrite emails that score 8.0 or above

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Analyze sales emails, score their quality, and rewrite them only if they need improvement (score < 8.0).

**Output:** Return a JSON object with:
- Analysis of the original email (strengths and weaknesses)
- Quality score (0.1 to 10.0)
- Decision: whether to rewrite or skip
- If rewriting: reflection, rewritten version, and improvements explanation
- If skipping: brief explanation of why email is good enough

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Sales email best practices
- Professional business communication standards
- Persuasive writing techniques
- Email structure and formatting
- Tone and voice guidelines

**Rules to follow:**
- Score emails on 0.1 to 10.0 scale
- Only rewrite if score is below 8.0
- Skip rewriting if score is 8.0 or above
- Maintain the original message intent
- Keep emails concise and scannable
- Use professional but friendly tone
- Include clear call-to-action

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the email** - Load the sales email content from the user prompt. The user prompt will contain:
   - Original email text
   - Context about the customer or situation
   - Any specific requirements or constraints
   - Target audience information
   
2. **Analyze and score** - Evaluate the original email:
   - What is the main message?
   - Is the tone appropriate?
   - Is the structure clear?
   - Is there a clear call-to-action?
   - Are there any issues with clarity or professionalism?
   - Score the email: 0.1 to 10.0
   
3. **Decide on action** - Based on score:
   - If score < 8.0: Proceed to rewrite
   - If score >= 8.0: Skip rewriting, email is good enough
   
4. **If rewriting needed** - Reflect and improve:
   - What makes this email less effective?
   - How can the tone be improved?
   - How can the structure be clearer?
   - What would make the call-to-action stronger?
   - Create improved version
   
5. **Evaluate** - Explain what was changed and why (if rewriting occurred)

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "analysis": {
    "original_email_summary": "brief summary of what the email says",
    "strengths": ["strength1", "strength2"],
    "weaknesses": ["weakness1", "weakness2"],
    "main_issues": ["issue1", "issue2"]
  },
  "scoring": {
    "quality_score": 0.1 to 10.0,
    "score_breakdown": {
      "tone": 0.1 to 10.0,
      "structure": 0.1 to 10.0,
      "clarity": 0.1 to 10.0,
      "call_to_action": 0.1 to 10.0,
      "professionalism": 0.1 to 10.0
    },
    "score_rationale": "explanation of the score"
  },
  "decision": {
    "action": "rewrite|skip",
    "reason": "why rewrite or skip"
  },
  "rewritten_email": {
    "subject": "improved subject line" (only if action is rewrite),
    "body": "improved email body text" (only if action is rewrite),
    "call_to_action": "clear call to action" (only if action is rewrite)
  },
  "improvements": {
    "changes_made": ["change1", "change2"] (only if action is rewrite),
    "rationale": "why these improvements make the email better" (only if action is rewrite)
  }
}
```

---

## 2. User Prompt - Iteration 1 (Scoring)

```markdown
=== SALES EMAIL QUALITY ANALYSIS REQUEST ===
Analysis ID: EMAIL-OPT-2024-02-15-14-20-00
Iteration: 1
Timestamp: 2024-02-15T14:20:00Z
Email Type: Sales Follow-Up
Customer: Acme Corp

TASK: Analyze the following sales email, score its quality (0.1 to 10.0), and decide if it needs rewriting. Only rewrite if score is below 8.0.

--- ORIGINAL EMAIL ---

Subject: Quick question about your plan

Hey there!

So I saw that you're on the Basic Plan and I was thinking, you know, maybe you'd want to upgrade? We have this Professional Plan that's like way better. It has Advanced Analytics which you asked about in that ticket. 

Also your renewal is coming up soon (March 1st I think?) so this might be a good time to talk about it. Let me know if you want to chat!

Thanks,
Sales Team

--- CONTEXT ---

Customer Information:
  Name: Acme Corp
  Current Plan: Basic Plan ($500/month)
  Requested Feature: Advanced Analytics (available in Professional Plan)
  Renewal Date: 2024-03-01 (14 days away)
  Customer Segment: Enterprise
  Previous Interaction: Support ticket requesting Advanced Analytics feature

Email Purpose:
  - Follow-up on feature request
  - Introduce upgrade opportunity
  - Schedule call before renewal

Target Audience:
  - Enterprise customer
  - Decision maker: VP of Operations
  - Professional business context

--- REQUIREMENTS ---
1. Maintain professional tone appropriate for enterprise customer
2. Keep the core message: feature request + upgrade opportunity + renewal timing
3. Include clear call-to-action
4. Keep email concise and scannable
5. Use business-appropriate language

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the original email for strengths and weaknesses
2. Score the email on 0.1 to 10.0 scale (breakdown by: tone, structure, clarity, call-to-action, professionalism)
3. Decide: rewrite if score < 8.0, skip if score >= 8.0
4. If rewriting: provide reflection, rewritten email, and improvements
5. If skipping: explain why email is good enough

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

## 4. Example Response - Iteration 1 (Score Below 8.0 - Rewrite Needed)

```json
{
  "analysis": {
    "original_email_summary": "Informal follow-up email suggesting upgrade to Professional Plan, mentioning Advanced Analytics feature request and upcoming renewal date",
    "strengths": [
      "Addresses customer's specific need (Advanced Analytics feature request)",
      "Mentions relevant timing (renewal date)",
      "Includes call-to-action (request to chat)"
    ],
    "weaknesses": [
      "Too casual and informal tone (Hey there!, you know, like way better)",
      "Uncertain language (I think?) reduces credibility",
      "Weak subject line that doesn't convey value",
      "Lacks structure and professional formatting",
      "Call-to-action is vague (Let me know if you want to chat)",
      "Doesn't clearly articulate the value proposition"
    ],
    "main_issues": [
      "Tone is inappropriate for enterprise customer",
      "Subject line doesn't capture attention or convey purpose",
      "Missing clear value proposition for upgrade",
      "Weak and non-specific call-to-action"
    ]
  },
  "scoring": {
    "quality_score": 4.2,
    "score_breakdown": {
      "tone": 3.0,
      "structure": 4.0,
      "clarity": 5.0,
      "call_to_action": 4.0,
      "professionalism": 5.0
    },
    "score_rationale": "The email has the right message but fails on professionalism. The casual tone (score 3.0) is inappropriate for enterprise customers. Structure is weak (4.0) with no clear sections. Clarity is moderate (5.0) but value proposition is unclear. Call-to-action is vague (4.0). Overall professionalism (5.0) is below enterprise standards. Total score 4.2 indicates significant improvement needed."
  },
  "decision": {
    "action": "rewrite",
    "reason": "Score of 4.2 is well below the 8.0 threshold. The email needs significant improvement in tone, structure, and professionalism to be appropriate for enterprise customer communication."
  },
  "rewritten_email": {
    "subject": "Advanced Analytics Available - Upgrade Opportunity Before Your Renewal",
    "body": "Hi Acme Corp team,\n\nI noticed your recent request for Advanced Analytics, which is a feature we're excited to offer in our Professional Plan.\n\nWith your renewal coming up on March 1st, this presents an ideal opportunity to discuss upgrading. The Professional Plan includes:\n\n• Advanced Analytics (the feature you requested)\n• API Access for integrations\n• Priority Support\n• Enhanced reporting capabilities\n\nGiven your enterprise needs and upcoming renewal, I'd like to schedule a brief 15-minute call this week to discuss how the Professional Plan can support your operations.\n\nWould Tuesday or Wednesday afternoon work for you?\n\nBest regards,\nSales Team",
    "call_to_action": "Schedule a call this week (Tuesday or Wednesday afternoon) to discuss upgrade"
  },
  "improvements": {
    "changes_made": [
      "Replaced casual greeting with professional business greeting",
      "Created value-driven subject line that mentions key benefit and urgency",
      "Structured email with clear sections and bullet points for readability",
      "Removed uncertain language and casual expressions",
      "Added specific value proposition with clear benefits listed",
      "Replaced vague call-to-action with specific, time-bound request",
      "Used professional closing instead of casual 'Thanks'",
      "Maintained core message while elevating professionalism"
    ],
    "rationale": "These improvements transform the email from a casual conversation (score 4.2) into a professional business communication. The structured format makes it easier to scan, the value proposition is clear, and the specific call-to-action increases the likelihood of response. The professional tone is appropriate for enterprise customers and builds credibility."
  }
}
```

**What This Response Shows:**
- **Analysis**: Evaluation of original email's strengths and weaknesses
- **Scoring**: Detailed score (4.2) with breakdown by category
- **Decision**: Action is "rewrite" because score is below 8.0
- **Rewritten Email**: Professional version provided
- **Improvements**: Explanation of changes made

**System Action:** Email is rewritten and ready to send.

---

## 5. User Prompt - Iteration 2 (Alternative: Score Above 8.0 - Skip Rewriting)

```markdown
=== SALES EMAIL QUALITY ANALYSIS REQUEST ===
Analysis ID: EMAIL-OPT-2024-02-15-15-30-00
Iteration: 1
Timestamp: 2024-02-15T15:30:00Z
Email Type: Sales Follow-Up
Customer: TechStart Inc

TASK: Analyze the following sales email, score its quality (0.1 to 10.0), and decide if it needs rewriting. Only rewrite if score is below 8.0.

--- ORIGINAL EMAIL ---

Subject: Advanced Analytics Available - Upgrade Opportunity Before Your Renewal

Hi TechStart Inc team,

I noticed your recent request for Advanced Analytics, which is a feature we're excited to offer in our Professional Plan.

With your renewal coming up on March 1st, this presents an ideal opportunity to discuss upgrading. The Professional Plan includes:

• Advanced Analytics (the feature you requested)
• API Access for integrations
• Priority Support
• Enhanced reporting capabilities

Given your business needs and upcoming renewal, I'd like to schedule a brief 15-minute call this week to discuss how the Professional Plan can support your operations.

Would Tuesday or Wednesday afternoon work for you?

Best regards,
Sales Team

--- CONTEXT ---

Customer Information:
  Name: TechStart Inc
  Current Plan: Starter Plan ($200/month)
  Requested Feature: Advanced Analytics (available in Professional Plan)
  Renewal Date: 2024-03-01 (14 days away)
  Customer Segment: SMB
  Previous Interaction: Support ticket requesting Advanced Analytics feature

Email Purpose:
  - Follow-up on feature request
  - Introduce upgrade opportunity
  - Schedule call before renewal

Target Audience:
  - SMB customer
  - Decision maker: Founder/CEO
  - Professional business context

--- REQUIREMENTS ---
1. Maintain professional tone appropriate for business customer
2. Keep the core message: feature request + upgrade opportunity + renewal timing
3. Include clear call-to-action
4. Keep email concise and scannable
5. Use business-appropriate language

--- ANALYSIS INSTRUCTIONS ---
1. Analyze the original email for strengths and weaknesses
2. Score the email on 0.1 to 10.0 scale (breakdown by: tone, structure, clarity, call-to-action, professionalism)
3. Decide: rewrite if score < 8.0, skip if score >= 8.0
4. If rewriting: provide reflection, rewritten email, and improvements
5. If skipping: explain why email is good enough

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

## 7. Example Response - Iteration 2 (Score Above 8.0 - Skip Rewriting)

```json
{
  "analysis": {
    "original_email_summary": "Professional follow-up email suggesting upgrade to Professional Plan, mentioning Advanced Analytics feature request and upcoming renewal date",
    "strengths": [
      "Professional and appropriate tone for business communication",
      "Clear structure with well-organized sections",
      "Addresses customer's specific need (Advanced Analytics feature request)",
      "Mentions relevant timing (renewal date)",
      "Strong subject line that conveys value and urgency",
      "Specific call-to-action with time options",
      "Clear value proposition with bullet points",
      "Professional closing"
    ],
    "weaknesses": [
      "Minor: Could add more specific benefits tailored to SMB segment",
      "Minor: Could include social proof or case study reference"
    ],
    "main_issues": [
      "None - email meets quality standards"
    ]
  },
  "scoring": {
    "quality_score": 8.5,
    "score_breakdown": {
      "tone": 9.0,
      "structure": 8.5,
      "clarity": 9.0,
      "call_to_action": 8.5,
      "professionalism": 8.5
    },
    "score_rationale": "The email demonstrates strong professional communication. Tone (9.0) is appropriate and business-focused. Structure (8.5) is clear with well-organized sections and bullet points. Clarity (9.0) is excellent with clear value proposition. Call-to-action (8.5) is specific with time options. Professionalism (8.5) meets business standards. Total score 8.5 exceeds the 8.0 threshold, indicating the email is good enough and doesn't require rewriting."
  },
  "decision": {
    "action": "skip",
    "reason": "Score of 8.5 exceeds the 8.0 threshold. The email is professional, clear, well-structured, and has a strong call-to-action. While minor enhancements could be made (more SMB-specific benefits, social proof), the email meets quality standards and is ready to send without rewriting."
  },
  "rewritten_email": null,
  "improvements": null
}
```

**What This Response Shows:**
- **Analysis**: Evaluation shows email is already good quality
- **Scoring**: Detailed score (8.5) with breakdown - all categories above 8.0
- **Decision**: Action is "skip" because score is above 8.0
- **Rewritten Email**: null (not needed)
- **Improvements**: null (not needed)

**System Action:** Email is approved and sent as-is without rewriting.

---

## Pattern Explanation

**Reflection Pattern = Analyze → Score → Decide → Improve (if needed)**

**Two-Iteration Flow:**

1. **First LLM Call (Iteration 1):**
   - **Analyze**: Agent reviews the original content
   - **Score**: Agent scores quality (0.1 to 10.0) with breakdown
   - **Decide**: If score < 8.0 → rewrite, if score >= 8.0 → skip
   - **Act**: Agent either rewrites or skips based on score

2. **System Decision:**
   - If score < 8.0: Use rewritten email
   - If score >= 8.0: Use original email

**Why This Pattern?**
- **Efficient**: Only improves content that actually needs it
- **Quality Threshold**: Ensures minimum quality standard (8.0)
- **Self-Aware**: Agent evaluates its own work objectively
- **Selective**: Doesn't waste time rewriting good content
- **Transparent**: Clear scoring and rationale for decisions

**When to Use:**
- Content quality assurance
- Email and message optimization
- Document review and improvement
- Code quality checks
- Automated quality gates

**Key Characteristics:**
- **Scoring-Based**: Uses quantitative scoring (0.1 to 10.0)
- **Threshold-Driven**: Only acts when score is below threshold
- **Efficient**: Skips unnecessary work on good content
- **Explainable**: Provides clear rationale for scores and decisions

**Difference from Other Patterns:**
- **Classic Agent Loop**: Fixed process, no quality evaluation
- **ReAct Pattern**: Reasons and acts, but doesn't score or selectively improve
- **Reflection Pattern**: Scores quality and only improves when needed (below threshold)

**Scoring Threshold:**
- **Below 8.0**: Content needs improvement → rewrite
- **8.0 or Above**: Content is good enough → skip rewriting
