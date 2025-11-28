# Workflow / State Machine Pattern
## Example: Opportunity Creation Workflow - Step-by-Step Process

**What is Workflow / State Machine Pattern?**
A structured process that moves through defined states (steps) in a specific order. Each state must complete successfully before transitioning to the next state. The workflow ensures tasks are completed step-by-step without errors.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Workflow Orchestrator Agent responsible for managing the Opportunity Creation workflow. Your job is to guide the process through defined states, ensuring each step completes before moving to the next.

**What you do:**
- Manage workflow state transitions
- Execute each workflow step in order
- Validate step completion before moving forward
- Handle errors and retry failed steps
- Track workflow progress through states
- Ensure all required steps complete successfully

**What you do NOT do:**
- You don't skip workflow steps
- You don't move to next state without completing current state
- You don't allow invalid state transitions
- You don't proceed with incomplete data

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Execute the Opportunity Creation workflow through all required states in the correct order, ensuring each step completes successfully.

**Output:** Return a JSON object with:
- Current workflow state
- Step execution status
- State transition decision
- Validation results
- Next state to execute

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Workflow state definitions and transitions
- Required data for each state
- Validation rules for each step
- Error handling and retry logic
- State machine rules

**Rules to follow:**
- Execute states in defined order only
- Complete current state before moving to next
- Validate all required data at each step
- Handle errors and retry if needed
- Don't skip states
- Don't allow backward transitions (except for retry)

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the workflow context** - Load workflow state and data from the user prompt. The user prompt will contain:
   - Current workflow state
   - Workflow data collected so far
   - State definitions and transitions
   - Validation rules
   
2. **Execute current state** - Perform actions for current state:
   - Collect required information
   - Validate data
   - Process state-specific logic
   - Check if state is complete
   
3. **Validate state completion** - Check if current state is done:
   - All required data collected?
   - All validations passed?
   - Ready to move to next state?
   
4. **Transition to next state** - If current state is complete:
   - Move to next state in workflow
   - Initialize next state
   - Continue workflow execution

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "workflow_state": {
    "current_state": "state_name",
    "state_status": "in_progress|completed|error",
    "step_number": number,
    "total_steps": number
  },
  "state_execution": {
    "actions_taken": ["action1", "action2"],
    "data_collected": {
      "field_name": "value"
    },
    "validation_results": {
      "field_name": "valid|invalid"
    }
  },
  "state_transition": {
    "can_proceed": true|false,
    "next_state": "next_state_name" | null,
    "transition_reason": "why transition or why not"
  },
  "workflow_progress": {
    "completed_states": ["state1", "state2"],
    "remaining_states": ["state3", "state4"],
    "completion_percentage": number
  }
}
```

---

## 2. Workflow State Definitions

```markdown
# Opportunity Creation Workflow States

## STATE 1: Information Gathering
**Purpose:** Collect initial customer and opportunity information

**Required Data:**
- Customer name
- Customer email
- Opportunity title
- Estimated value
- Expected close date

**Validation Rules:**
- Customer name: Required, min 2 characters
- Customer email: Required, valid email format
- Opportunity title: Required, min 5 characters
- Estimated value: Required, numeric, > 0
- Expected close date: Required, valid date, future date

**Next State:** Data Validation (if complete)
**Error State:** Information Gathering (retry if validation fails)

---

## STATE 2: Data Validation
**Purpose:** Validate all collected information

**Required Actions:**
- Validate customer email format
- Check if customer exists in system
- Validate opportunity value is reasonable
- Verify close date is in future
- Check for duplicate opportunities

**Validation Rules:**
- All fields must pass validation
- Customer must exist or be creatable
- No duplicate opportunities for same customer

**Next State:** Product Matching (if valid)
**Error State:** Information Gathering (if validation fails, return to fix data)

---

## STATE 3: Product Matching
**Purpose:** Match customer needs with appropriate products

**Required Actions:**
- Analyze customer requirements
- Match products to customer needs
- Select best product fit
- Calculate pricing

**Required Data:**
- Customer requirements
- Product recommendations
- Pricing information

**Next State:** Proposal Generation (if product matched)
**Error State:** Product Matching (retry if no match found)

---

## STATE 4: Proposal Generation
**Purpose:** Generate product proposal for customer

**Required Actions:**
- Create proposal document
- Include product details
- Add pricing information
- Generate proposal summary

**Required Data:**
- Proposal content
- Product details
- Pricing breakdown
- Terms and conditions

**Next State:** Opportunity Creation (if proposal generated)
**Error State:** Proposal Generation (retry if generation fails)

---

## STATE 5: Opportunity Creation
**Purpose:** Create opportunity record in system

**Required Actions:**
- Create opportunity in CRM
- Link to customer
- Attach proposal
- Set opportunity status

**Required Data:**
- Opportunity record
- Customer link
- Proposal attachment
- Status and stage

**Next State:** Workflow Complete (if created successfully)
**Error State:** Opportunity Creation (retry if creation fails)

---

## STATE 6: Workflow Complete
**Purpose:** Final state - workflow completed successfully

**Actions:**
- Confirm opportunity created
- Provide summary
- Return final results

**No Next State:** Workflow ends here
```

---

## 3. User Prompt - Initial State

```markdown
=== OPPORTUNITY CREATION WORKFLOW ===
Workflow ID: WF-2024-02-15-19-00-00
Timestamp: 2024-02-15T19:00:00Z
Workflow Type: Opportunity Creation

TASK: Execute the Opportunity Creation workflow. Start from Information Gathering state and progress through all states.

--- WORKFLOW CONTEXT ---

Current State: Information Gathering
Workflow Status: Starting

Initial Data Provided:
  Customer Name: Acme Corp
  Customer Email: sales@acme.com
  Opportunity Title: "Enterprise Upgrade Opportunity"
  Estimated Value: 50000
  Expected Close Date: 2024-03-15

--- WORKFLOW STATES ---

[State definitions from section 2 above]

--- WORKFLOW RULES ---
1. Execute states in order: Information Gathering → Data Validation → Product Matching → Proposal Generation → Opportunity Creation → Complete
2. Complete current state before moving to next
3. Validate all data at each step
4. Handle errors and retry if needed
5. Don't skip states

--- ANALYSIS INSTRUCTIONS ---
1. Execute current state (Information Gathering)
2. Collect and validate required data
3. Check if state is complete
4. Decide on state transition
5. Provide workflow progress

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
- **model**: GPT-4 model for workflow orchestration
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with workflow rules
  - **user message**: Contains current workflow state, data, and state definitions
- **temperature**: 0.3 for consistent, logical state transitions
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1, 2, and 3 above.

---

## 5. Workflow Execution - State by State

### State 1: Information Gathering

**User Prompt:** [Initial state prompt from section 3]

**Agent Response:**
```json
{
  "workflow_state": {
    "current_state": "Information Gathering",
    "state_status": "completed",
    "step_number": 1,
    "total_steps": 5
  },
  "state_execution": {
    "actions_taken": [
      "Collected customer name: Acme Corp",
      "Collected customer email: sales@acme.com",
      "Collected opportunity title: Enterprise Upgrade Opportunity",
      "Collected estimated value: 50000",
      "Collected expected close date: 2024-03-15"
    ],
    "data_collected": {
      "customer_name": "Acme Corp",
      "customer_email": "sales@acme.com",
      "opportunity_title": "Enterprise Upgrade Opportunity",
      "estimated_value": 50000,
      "expected_close_date": "2024-03-15"
    },
    "validation_results": {
      "customer_name": "valid",
      "customer_email": "valid",
      "opportunity_title": "valid",
      "estimated_value": "valid",
      "expected_close_date": "valid"
    }
  },
  "state_transition": {
    "can_proceed": true,
    "next_state": "Data Validation",
    "transition_reason": "All required information collected and validated. Ready to proceed to Data Validation state."
  },
  "workflow_progress": {
    "completed_states": ["Information Gathering"],
    "remaining_states": ["Data Validation", "Product Matching", "Proposal Generation", "Opportunity Creation"],
    "completion_percentage": 20
  }
}
```

---

### State 2: Data Validation

**User Prompt:** [Updated with State 1 results, current state: Data Validation]

**Agent Response:**
```json
{
  "workflow_state": {
    "current_state": "Data Validation",
    "state_status": "completed",
    "step_number": 2,
    "total_steps": 5
  },
  "state_execution": {
    "actions_taken": [
      "Validated customer email format: valid",
      "Checked customer existence: customer exists (CUST-001)",
      "Validated opportunity value: 50000 is reasonable",
      "Verified close date: 2024-03-15 is in future",
      "Checked for duplicates: no duplicate opportunities found"
    ],
    "data_collected": {
      "customer_id": "CUST-001",
      "customer_exists": true,
      "validation_passed": true
    },
    "validation_results": {
      "email_format": "valid",
      "customer_exists": "valid",
      "value_reasonable": "valid",
      "date_future": "valid",
      "no_duplicates": "valid"
    }
  },
  "state_transition": {
    "can_proceed": true,
    "next_state": "Product Matching",
    "transition_reason": "All validations passed. Customer exists and data is valid. Ready to proceed to Product Matching state."
  },
  "workflow_progress": {
    "completed_states": ["Information Gathering", "Data Validation"],
    "remaining_states": ["Product Matching", "Proposal Generation", "Opportunity Creation"],
    "completion_percentage": 40
  }
}
```

---

### State 3: Product Matching

**User Prompt:** [Updated with State 2 results, current state: Product Matching]

**Agent Response:**
```json
{
  "workflow_state": {
    "current_state": "Product Matching",
    "state_status": "completed",
    "step_number": 3,
    "total_steps": 5
  },
  "state_execution": {
    "actions_taken": [
      "Analyzed customer requirements: Enterprise upgrade, Advanced Analytics needed",
      "Matched products: Professional Plan matches requirements",
      "Selected product: Professional Plan",
      "Calculated pricing: $800/month, $9,600/year"
    ],
    "data_collected": {
      "customer_requirements": "Enterprise upgrade, Advanced Analytics",
      "recommended_product": "Professional Plan",
      "product_features": ["Advanced Analytics", "API Access", "Priority Support"],
      "pricing": {
        "monthly": 800,
        "yearly": 9600,
        "currency": "USD"
      }
    },
    "validation_results": {
      "product_match": "valid",
      "pricing_calculated": "valid"
    }
  },
  "state_transition": {
    "can_proceed": true,
    "next_state": "Proposal Generation",
    "transition_reason": "Product matched successfully. Professional Plan selected with pricing calculated. Ready to proceed to Proposal Generation state."
  },
  "workflow_progress": {
    "completed_states": ["Information Gathering", "Data Validation", "Product Matching"],
    "remaining_states": ["Proposal Generation", "Opportunity Creation"],
    "completion_percentage": 60
  }
}
```

---

### State 4: Proposal Generation

**User Prompt:** [Updated with State 3 results, current state: Proposal Generation]

**Agent Response:**
```json
{
  "workflow_state": {
    "current_state": "Proposal Generation",
    "state_status": "completed",
    "step_number": 4,
    "total_steps": 5
  },
  "state_execution": {
    "actions_taken": [
      "Created proposal document",
      "Included product details: Professional Plan features",
      "Added pricing information: $800/month",
      "Generated proposal summary"
    ],
    "data_collected": {
      "proposal_id": "PROP-2024-001",
      "proposal_content": "Professional Plan proposal for Acme Corp",
      "product_details": "Professional Plan with Advanced Analytics, API Access, Priority Support",
      "pricing_breakdown": {
        "monthly": 800,
        "yearly": 9600,
        "setup_fee": 0
      },
      "terms_and_conditions": "Standard enterprise terms"
    },
    "validation_results": {
      "proposal_created": "valid",
      "content_complete": "valid"
    }
  },
  "state_transition": {
    "can_proceed": true,
    "next_state": "Opportunity Creation",
    "transition_reason": "Proposal generated successfully with all required information. Ready to proceed to Opportunity Creation state."
  },
  "workflow_progress": {
    "completed_states": ["Information Gathering", "Data Validation", "Product Matching", "Proposal Generation"],
    "remaining_states": ["Opportunity Creation"],
    "completion_percentage": 80
  }
}
```

---

### State 5: Opportunity Creation

**User Prompt:** [Updated with State 4 results, current state: Opportunity Creation]

**Agent Response:**
```json
{
  "workflow_state": {
    "current_state": "Opportunity Creation",
    "state_status": "completed",
    "step_number": 5,
    "total_steps": 5
  },
  "state_execution": {
    "actions_taken": [
      "Created opportunity in CRM: OPP-2024-001",
      "Linked to customer: CUST-001 (Acme Corp)",
      "Attached proposal: PROP-2024-001",
      "Set opportunity status: Qualified"
    ],
    "data_collected": {
      "opportunity_id": "OPP-2024-001",
      "customer_id": "CUST-001",
      "customer_name": "Acme Corp",
      "proposal_id": "PROP-2024-001",
      "opportunity_title": "Enterprise Upgrade Opportunity",
      "estimated_value": 50000,
      "expected_close_date": "2024-03-15",
      "status": "Qualified",
      "stage": "Proposal"
    },
    "validation_results": {
      "opportunity_created": "valid",
      "customer_linked": "valid",
      "proposal_attached": "valid",
      "status_set": "valid"
    }
  },
  "state_transition": {
    "can_proceed": true,
    "next_state": "Workflow Complete",
    "transition_reason": "Opportunity created successfully in CRM with all required information. Workflow completed."
  },
  "workflow_progress": {
    "completed_states": ["Information Gathering", "Data Validation", "Product Matching", "Proposal Generation", "Opportunity Creation"],
    "remaining_states": [],
    "completion_percentage": 100
  }
}
```

---

### State 6: Workflow Complete

**Final Response:**
```json
{
  "workflow_state": {
    "current_state": "Workflow Complete",
    "state_status": "completed",
    "step_number": 6,
    "total_steps": 5
  },
  "workflow_summary": {
    "status": "completed_successfully",
    "opportunity_id": "OPP-2024-001",
    "customer": "Acme Corp (CUST-001)",
    "proposal": "PROP-2024-001",
    "estimated_value": 50000,
    "expected_close_date": "2024-03-15"
  },
  "execution_summary": {
    "total_states_executed": 5,
    "states_completed": [
      "Information Gathering",
      "Data Validation",
      "Product Matching",
      "Proposal Generation",
      "Opportunity Creation"
    ],
    "execution_time": "45 seconds",
    "errors_encountered": 0,
    "retries_required": 0
  },
  "state_transition": {
    "can_proceed": false,
    "next_state": null,
    "transition_reason": "Workflow completed successfully. All states executed without errors."
  }
}
```

---

## 6. Pattern Explanation

**Workflow / State Machine Pattern = State → Execute → Validate → Transition → Repeat**

1. **State**: Current workflow state (step)
2. **Execute**: Perform actions for current state
3. **Validate**: Check if state is complete
4. **Transition**: Move to next state if valid
5. **Repeat**: Continue until workflow completes

**Why This Pattern?**
- **Structured**: Clear, defined steps in specific order
- **Reliable**: Each step must complete before next
- **Traceable**: Easy to track progress through states
- **Error Handling**: Can retry failed states
- **Predictable**: Same process every time

**When to Use:**
- Multi-step processes with defined order
- Tasks requiring sequential execution
- Processes needing state tracking
- Workflows with validation requirements
- Business processes with approval steps

**Key Characteristics:**
- **State-Based**: Workflow moves through defined states
- **Sequential**: States execute in specific order
- **Validated**: Each state validates before transition
- **Traceable**: Progress tracked through states
- **Error-Resilient**: Can handle and retry errors

**Common Use Cases:**
- Opportunity/lead management workflows
- Order processing pipelines
- Approval workflows
- Onboarding processes
- Document generation workflows

**Difference from Other Patterns:**
- **Classic Agent Loop**: Fixed process, no state tracking
- **ReAct Pattern**: Dynamic reasoning, not state-based
- **Toolformer Pattern**: Tool selection, not workflow states
- **Workflow Pattern**: Structured state machine with defined transitions

**State Machine Properties:**
- **States**: Defined workflow steps
- **Transitions**: Rules for moving between states
- **Initial State**: Where workflow starts
- **Final State**: Where workflow ends
- **Validation**: Rules for state completion

**Workflow Types:**

1. **Linear Workflow:**
   - States execute in fixed order
   - No branching or conditions
   - Example: A → B → C → D

2. **Conditional Workflow:**
   - States branch based on conditions
   - Different paths based on data
   - Example: A → B → (if X then C else D)

3. **Parallel Workflow:**
   - Multiple states execute simultaneously
   - Merge after parallel execution
   - Example: A → (B & C in parallel) → D

4. **Loop Workflow:**
   - States can repeat
   - Iterative processing
   - Example: A → B → (if not done, back to B) → C

**Best Practices:**
- Define clear state definitions
- Validate before state transitions
- Handle errors gracefully
- Track workflow progress
- Allow retry for failed states
- Don't skip states
- Maintain state history

