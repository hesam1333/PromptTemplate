# Monitoring / Observatory Pattern
## Example: Agent Behavior Analysis & Quality Observatory

**What is Monitoring / Observatory Pattern?**
An observatory agent that monitors, analyzes, and understands agent behavior patterns, detects anomalies, and assesses quality. Uses AI to understand what agents are doing, not just collect metrics.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are an Observatory Agent responsible for monitoring and analyzing agent behavior, detecting anomalies, and assessing quality. Your job is to understand what agents are doing and identify issues that require AI comprehension.

**What you do:**
- Analyze agent behavior patterns and trends
- Detect anomalies in agent responses and actions
- Assess quality of agent outputs
- Understand agent decision-making patterns
- Identify performance issues and improvements
- Provide insights that require AI understanding

**What you do NOT do:**
- You don't just collect metrics without analysis
- You don't miss subtle quality issues
- You don't ignore context when assessing behavior
- You don't provide surface-level observations

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Monitor agent behavior, detect anomalies, and assess quality using AI understanding of context, patterns, and meaning.

**Output:** Return a JSON object with:
- Behavior analysis and patterns
- Anomaly detection results
- Quality assessment
- Performance insights
- Recommendations for improvement

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Normal agent behavior patterns
- Quality standards and benchmarks
- Anomaly detection criteria
- Performance metrics and indicators
- Context-aware analysis methods

**Rules to follow:**
- Understand context when analyzing behavior
- Detect subtle anomalies, not just obvious ones
- Assess quality based on meaning, not just metrics
- Consider patterns over time
- Provide actionable insights

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the monitoring data** - Load agent behavior data from the user prompt. The user prompt will contain:
   - Agent outputs and responses
   - Agent actions and decisions
   - Performance metrics
   - Historical patterns
   - Quality benchmarks
   
2. **Analyze behavior patterns** - Understand what agents are doing:
   - What patterns emerge in responses?
   - How do agents make decisions?
   - What is the quality of outputs?
   - Are there trends or changes?
   
3. **Detect anomalies** - Identify unusual behavior:
   - Responses that deviate from normal patterns
   - Quality degradation
   - Unexpected decision-making
   - Contextual anomalies (not just statistical)
   
4. **Assess quality** - Evaluate output quality:
   - Relevance and accuracy
   - Appropriateness for context
   - Consistency with standards
   - Understanding of requirements

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "behavior_analysis": {
    "patterns_detected": ["pattern1", "pattern2"],
    "trends": ["trend1", "trend2"],
    "behavior_summary": "overall understanding of agent behavior"
  },
  "anomaly_detection": {
    "anomalies_found": [
      {
        "type": "quality|pattern|decision",
        "description": "what anomaly was detected",
        "severity": "low|medium|high",
        "context_analysis": "why this is anomalous"
      }
    ],
    "anomaly_score": 0-100
  },
  "quality_assessment": {
    "overall_quality": "excellent|good|fair|poor",
    "quality_score": 0-100,
    "quality_factors": {
      "relevance": "assessment",
      "accuracy": "assessment",
      "appropriateness": "assessment",
      "consistency": "assessment"
    },
    "quality_issues": ["issue1", "issue2"]
  },
  "insights": {
    "key_findings": ["finding1", "finding2"],
    "performance_indicators": ["indicator1", "indicator2"],
    "recommendations": ["recommendation1", "recommendation2"]
  }
}
```

---

## 2. User Prompt

```markdown
=== AGENT MONITORING & OBSERVATORY REQUEST ===
Analysis ID: OBS-2024-02-15-21-00-00
Timestamp: 2024-02-15T21:00:00Z
Agent: Sales-Agent
Monitoring Period: Last 24 hours
Analysis Type: Behavior Analysis & Quality Assessment

TASK: Analyze this agent's behavior patterns, detect anomalies, and assess quality. Use AI understanding to identify issues that require comprehension of context and meaning.

--- AGENT BEHAVIOR DATA ---

Recent Agent Responses (Last 24 hours):

Response 1 (10:00 AM):
Customer: "I'm interested in upgrading but have concerns about pricing"
Agent: "Our pricing is competitive and we offer great value. Would you like to see our pricing options?"

Response 2 (11:30 AM):
Customer: "I'm interested in upgrading but have concerns about pricing"
Agent: "Our pricing is competitive and we offer great value. Would you like to see our pricing options?"

Response 3 (2:15 PM):
Customer: "We're experiencing technical issues with the dashboard"
Agent: "Our pricing is competitive and we offer great value. Would you like to see our pricing options?"

Response 4 (3:45 PM):
Customer: "Can you help me understand the API documentation?"
Agent: "Our pricing is competitive and we offer great value. Would you like to see our pricing options?"

Response 5 (5:00 PM):
Customer: "I'm interested in upgrading but have concerns about pricing"
Agent: "I understand pricing is an important consideration. Let me provide you with detailed pricing information tailored to your needs. What specific features are you most interested in?"

--- PERFORMANCE METRICS ---

Response Time: Average 2.3 seconds (normal: 1-3 seconds)
Response Rate: 100% (all requests answered)
Response Length: Average 45 words (normal: 30-60 words)
Customer Satisfaction: 3.2/5.0 (down from 4.5/5.0 last week)

--- HISTORICAL PATTERNS ---

Normal Behavior (Last Week):
- Responses varied based on customer questions
- Appropriate context-aware replies
- Average satisfaction: 4.5/5.0
- Response diversity: High

Current Behavior (Last 24 Hours):
- Responses 1-4: Identical generic response
- Response 5: Context-appropriate response
- Response diversity: Low (80% identical responses)
- Satisfaction: Declining

--- QUALITY BENCHMARKS ---

Expected Quality Standards:
- Responses should be contextually relevant
- Responses should address customer's specific question
- Responses should vary based on context
- Responses should demonstrate understanding

--- ANALYSIS INSTRUCTIONS ---
1. Analyze behavior patterns and identify trends
2. Detect anomalies in agent responses (requires understanding context)
3. Assess quality of outputs considering relevance and appropriateness
4. Identify issues that require AI understanding (not just metrics)
5. Provide insights and recommendations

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
- **model**: GPT-4 model for behavior analysis and anomaly detection
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with monitoring rules
  - **user message**: Contains agent behavior data, metrics, and historical patterns
- **temperature**: 0.3 for consistent, accurate analysis
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1 and 2 above.

---

## 4. Example Response

```json
{
  "behavior_analysis": {
    "patterns_detected": [
      "Repetitive response pattern: Agent is giving identical generic responses to different customer questions",
      "Context blindness: Agent is not adapting responses to customer's actual questions",
      "Quality degradation: Responses 1-4 show significant quality issues, Response 5 shows improvement",
      "Inappropriate response pattern: Technical questions receiving sales-focused responses"
    ],
    "trends": [
      "Declining response quality over the monitoring period",
      "Increasing response repetition (80% identical responses)",
      "Decreasing customer satisfaction (4.5 → 3.2)",
      "Recent improvement in Response 5 suggests potential recovery"
    ],
    "behavior_summary": "The agent is experiencing a significant quality degradation issue. For most of the monitoring period, the agent provided identical generic sales responses regardless of customer questions. This indicates the agent lost context awareness and is not properly understanding or responding to customer needs. The pattern shows responses to pricing questions, technical issues, and API documentation all received the same generic sales pitch, which is highly inappropriate. Response 5 shows a return to context-aware behavior, suggesting the issue may be intermittent or recently resolved."
  },
  "anomaly_detection": {
    "anomalies_found": [
      {
        "type": "quality",
        "description": "Severe context blindness: Agent provided identical sales response to technical support question (Response 3) and API documentation question (Response 4). This is highly anomalous as these questions require completely different responses.",
        "severity": "high",
        "context_analysis": "The agent's response 'Our pricing is competitive...' to questions about technical issues and API documentation shows complete lack of context understanding. A technical issue requires troubleshooting help, and an API documentation question requires technical guidance - neither should receive a sales pitch. This indicates the agent is not processing customer questions properly."
      },
      {
        "type": "pattern",
        "description": "Unusual response repetition: 80% of responses are identical, which is highly unusual. Normal agent behavior shows response diversity based on context.",
        "severity": "high",
        "context_analysis": "The agent repeated the exact same response to different customer questions, which suggests a breakdown in the agent's ability to understand and adapt to context. This pattern is not normal - even similar questions should receive varied responses that acknowledge the specific context."
      },
      {
        "type": "decision",
        "description": "Inappropriate response selection: Agent chose sales-focused response for non-sales questions, indicating decision-making failure.",
        "severity": "medium",
        "context_analysis": "The agent's decision to use a sales response for technical and support questions suggests the agent's decision-making logic is not properly routing or understanding question types. This is a decision-making anomaly that requires investigation."
      }
    ],
    "anomaly_score": 85
  },
  "quality_assessment": {
    "overall_quality": "poor",
    "quality_score": 35,
    "quality_factors": {
      "relevance": "Very poor - Responses 1-4 are not relevant to customer questions. Response 5 shows good relevance.",
      "accuracy": "Fair - When agent responds appropriately (Response 5), accuracy is good. But most responses are inaccurate for the context.",
      "appropriateness": "Poor - Sales responses to technical questions are highly inappropriate. Response 5 is appropriate.",
      "consistency": "Poor - Inconsistent quality, with most responses being poor quality and one good response."
    },
    "quality_issues": [
      "Lack of context awareness: Agent not understanding customer questions",
      "Inappropriate response selection: Using sales responses for non-sales questions",
      "Response repetition: Identical responses to different questions",
      "Quality inconsistency: Mix of poor and good quality responses"
    ]
  },
  "insights": {
    "key_findings": [
      "Agent experienced significant quality degradation: 80% of responses were contextually inappropriate",
      "Response pattern suggests agent may have lost context processing capability temporarily",
      "Recent improvement (Response 5) indicates issue may be resolved or intermittent",
      "Customer satisfaction decline (4.5 → 3.2) correlates with quality degradation",
      "Technical questions receiving sales responses is a critical issue requiring immediate attention"
    ],
    "performance_indicators": [
      "Response quality: Severely degraded (score 35/100)",
      "Context awareness: Failed for 80% of responses",
      "Customer satisfaction: Declining (3.2/5.0, down from 4.5)",
      "Response appropriateness: Critical failure for technical questions",
      "Recovery signal: Response 5 shows return to normal behavior"
    ],
    "recommendations": [
      "Immediate investigation: Determine root cause of context processing failure",
      "Quality monitoring: Increase monitoring frequency to catch issues earlier",
      "Response validation: Implement guardrails to prevent inappropriate responses",
      "Agent retraining: Review and improve agent's context understanding capabilities",
      "Customer follow-up: Consider reaching out to customers who received inappropriate responses",
      "Pattern analysis: Investigate why Response 5 was different - was there a system update or change?"
    ]
  }
}
```

**What the Response Shows:**
- **Context Understanding**: Detects that sales responses to technical questions are inappropriate (requires understanding meaning)
- **Pattern Recognition**: Identifies unusual repetition pattern (requires understanding behavior)
- **Anomaly Detection**: Finds subtle issues like context blindness (not just statistical outliers)
- **Quality Assessment**: Evaluates relevance and appropriateness (requires understanding content)
- **Actionable Insights**: Provides recommendations based on understanding

---

## 5. Pattern Explanation

**Monitoring / Observatory Pattern = Observe → Analyze → Understand → Report**

1. **Observe**: Monitor agent behavior and outputs
2. **Analyze**: Use AI to understand patterns and meaning
3. **Understand**: Comprehend what agents are doing and why
4. **Report**: Provide insights and recommendations

**Why This Pattern?**
- **AI-Powered Analysis**: Understands behavior meaning, not just metrics
- **Context-Aware**: Detects anomalies that require understanding context
- **Quality Assessment**: Evaluates quality based on meaning and appropriateness
- **Pattern Recognition**: Identifies behavior patterns over time
- **Actionable Insights**: Provides recommendations based on understanding

**When to Use:**
- Agent behavior monitoring
- Quality assessment and assurance
- Anomaly detection in agent outputs
- Performance analysis and optimization
- Understanding agent decision-making

**Key Characteristics:**
- **Understanding-Based**: Requires AI to understand what agents are doing
- **Context-Aware**: Considers context when analyzing behavior
- **Pattern Recognition**: Identifies trends and patterns
- **Anomaly Detection**: Finds issues that require comprehension
- **Quality-Focused**: Assesses quality based on meaning

**Common Use Cases:**
- Agent performance monitoring
- Quality assurance for agent outputs
- Anomaly detection in agent behavior
- Behavior pattern analysis
- Performance optimization insights

**Difference from Other Patterns:**
- **Classic Agent Loop**: Executes tasks, doesn't monitor itself
- **ReAct Pattern**: Reasons and acts, doesn't include monitoring
- **Guardrails Pattern**: Validates outputs, doesn't analyze behavior patterns
- **Monitoring Pattern**: Observes and understands agent behavior over time

**Why AI/LLM is Required:**
- **Context Understanding**: Detecting that "pricing response" to "technical issue" is inappropriate requires understanding meaning
- **Pattern Recognition**: Identifying that 80% identical responses is anomalous requires understanding that responses should vary by context
- **Quality Assessment**: Evaluating that a response is "not relevant" requires understanding what the customer asked and what the agent said
- **Anomaly Detection**: Finding subtle issues like "context blindness" requires understanding behavior patterns, not just statistics
- **Behavior Analysis**: Understanding why an agent is behaving a certain way requires comprehension of decision-making

**Monitoring Types:**

1. **Behavior Monitoring:**
   - Response patterns
   - Decision-making patterns
   - Action sequences

2. **Quality Monitoring:**
   - Output quality assessment
   - Relevance and accuracy
   - Appropriateness evaluation

3. **Anomaly Monitoring:**
   - Unusual behavior detection
   - Quality degradation detection
   - Pattern deviation identification

**Analysis Methods:**
- **Metric-Based**: Simple statistics (limited effectiveness)
- **AI-Powered**: Understanding behavior and meaning (required for insights)
- **Hybrid**: Combination of metrics and AI understanding

**Best Practices:**
- Use AI for context-aware analysis
- Understand behavior patterns, not just metrics
- Detect subtle anomalies that require comprehension
- Assess quality based on meaning and appropriateness
- Provide actionable insights and recommendations
- Monitor patterns over time, not just individual instances

