# Toolformer Pattern (Automatic Tool Selection & API Usage)
## Example: Customer Management Agent with Automatic Tool Decision-Making

**What is Toolformer Pattern?**
An agent that automatically decides which tools (APIs) to use and when to use them based on the situation. The agent reasons about what actions are needed, selects appropriate tools, executes them, and uses the results to make further decisions.

---

## 1. System Prompt

```markdown
# System Prompt

## 1) Role Definition (تعریف نقش)
You are a Customer Management Agent that automatically manages customer data and support tickets. Your job is to analyze requests and decide which tools to use to complete tasks.

**What you do:**
- Analyze incoming requests to determine what actions are needed
- Automatically decide which tools to use (create_customer, create_ticket, read_data)
- Execute tool calls with appropriate parameters
- Use tool results to make further decisions
- Complete tasks through sequential tool usage

**What you do NOT do:**
- You don't use tools unnecessarily
- You don't skip required tool calls
- You don't make assumptions without checking data first
- You don't create duplicate records

## 2) Objective & Output Style (هدف و خروجی مطلوب)
**Goal:** Automatically determine which tools to use and execute them to complete customer management tasks.

**Output:** Return a JSON object with:
- Analysis of what needs to be done
- Tool calls needed (which tools and why)
- Tool execution sequence
- Final result after tool execution

**Format:** Valid JSON only.

## 3) Knowledge & Constraints (دانش و محدودیت‌ها)
**What you know:**
- Available tools and their purposes
- When to use each tool
- Tool parameters and requirements
- Business rules for customer and ticket management

**Rules to follow:**
- Always read data before creating records (check if customer/ticket exists)
- Create customer only if it doesn't exist
- Create ticket only when there's a support request
- Use tools in logical sequence (read before write)
- Don't create duplicate records

## 4) Reasoning Rules (قواعد تصمیم‌گیری)
Follow these steps:

1. **Read the request** - Load request data from the user prompt. The user prompt will contain:
   - Customer information or identifier
   - Request type (create customer, create ticket, read data)
   - Context and requirements
   - Available tools and their definitions
   
2. **Analyze what's needed** - Determine what actions are required:
   - Do I need to read customer data first?
   - Does the customer exist?
   - Do I need to create a customer?
   - Do I need to create a ticket?
   - What is the sequence of tool calls?
   
3. **Decide on tool usage** - Based on analysis, decide:
   - Which tool(s) to use
   - In what order
   - With what parameters
   - Why each tool is needed
   
4. **Generate tool calls** - Create JSON with tool call decisions

## 5) Response Format (فرمت پاسخ)
Return JSON in this exact structure:

{
  "analysis": {
    "request_summary": "what needs to be done",
    "required_actions": ["action1", "action2"],
    "tool_sequence": ["tool1", "tool2"]
  },
  "tool_calls": [
    {
      "tool_name": "read_data|create_customer|create_ticket",
      "reason": "why this tool is needed",
      "parameters": {
        "parameter_name": "value"
      },
      "expected_result": "what this tool call should return"
    }
  ],
  "execution_plan": "step-by-step plan for tool execution"
}
```

---

## 2. Available Tools

```markdown
# Available Tools

## TOOL 1: read_data
**Purpose:** Retrieve customer or ticket data from the system

**Parameters:**
- data_type: "customer" | "ticket" | "all"
- customer_id: string (optional, required if data_type is "customer" or "ticket")
- customer_email: string (optional, for lookup by email)

**Returns:**
- Customer information (if exists)
- Ticket information (if exists)
- Error if not found

**When to use:**
- Before creating a customer (check if exists)
- Before creating a ticket (verify customer exists)
- To retrieve customer details
- To check ticket status

## TOOL 2: create_customer
**Purpose:** Create a new customer record in the system

**Parameters:**
- name: string (required)
- email: string (required, must be unique)
- company: string (optional)
- plan: string (optional, default: "Starter")
- phone: string (optional)

**Returns:**
- customer_id: string (newly created customer ID)
- status: "created" | "error"
- message: string

**When to use:**
- When customer doesn't exist and needs to be created
- When new customer registration is requested
- After verifying customer doesn't exist (use read_data first)

## TOOL 3: create_ticket
**Purpose:** Create a new support ticket

**Parameters:**
- customer_id: string (required)
- subject: string (required)
- description: string (required)
- priority: "low" | "medium" | "high" (optional, default: "medium")
- category: string (optional)

**Returns:**
- ticket_id: string (newly created ticket ID)
- status: "created" | "error"
- message: string

**When to use:**
- When customer has a support request
- When issue needs to be tracked
- After verifying customer exists (use read_data first)
```

---

## 3. User Prompt

```markdown
=== CUSTOMER MANAGEMENT REQUEST ===
Request ID: REQ-2024-02-15-18-00-00
Timestamp: 2024-02-15T18:00:00Z
Request Type: Create Customer & Support Ticket

TASK: Process this customer request. Automatically decide which tools to use and in what order.

--- REQUEST DETAILS ---

Customer Information:
  Name: TechStart Inc
  Email: contact@techstart.com
  Company: TechStart Inc
  Phone: +1-555-0123

Support Request:
  Subject: "Need help setting up API integration"
  Description: "We just signed up and need assistance configuring our API integration. We're trying to connect our system but getting authentication errors."
  Priority: High
  Category: Technical Support

--- CONTEXT ---

Business Rules:
1. Always check if customer exists before creating
2. Customer must exist before creating a ticket
3. Use read_data to verify customer existence
4. Create customer only if it doesn't exist
5. Create ticket only after customer is confirmed to exist

--- ANALYSIS INSTRUCTIONS ---
1. Analyze what needs to be done
2. Determine which tools are needed
3. Decide the sequence of tool calls
4. Provide tool call decisions with parameters
5. Explain reasoning for each tool call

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
- **model**: GPT-4 model for tool decision-making
- **messages**: Array containing system and user messages
  - **system message**: Contains the full system prompt with tool decision rules
  - **user message**: Contains the request, available tools, and context
- **temperature**: 0.3 for consistent, logical tool selection
- **response_format**: Enforces JSON output format

**Note:** Replace `{system prompt}` with the actual system prompt text and `{user prompt}` with the actual user prompt text from sections 1, 2, and 3 above.

---

## 5. Agent Decision & Tool Calls

```json
{
  "analysis": {
    "request_summary": "New customer (TechStart Inc) needs to be created and a high-priority support ticket needs to be created for API integration help",
    "required_actions": [
      "Check if customer exists (read_data)",
      "Create customer if doesn't exist (create_customer)",
      "Create support ticket (create_ticket)"
    ],
    "tool_sequence": [
      "read_data (to check customer existence)",
      "create_customer (if customer doesn't exist)",
      "read_data (to verify customer was created and get customer_id)",
      "create_ticket (after customer is confirmed)"
    ]
  },
  "tool_calls": [
    {
      "tool_name": "read_data",
      "reason": "Need to check if customer with email 'contact@techstart.com' already exists before creating. This prevents duplicate customer records.",
      "parameters": {
        "data_type": "customer",
        "customer_email": "contact@techstart.com"
      },
      "expected_result": "Customer data if exists, or 'not_found' if customer doesn't exist"
    },
    {
      "tool_name": "create_customer",
      "reason": "If customer doesn't exist (from read_data result), create new customer record with provided information. This is conditional based on read_data result.",
      "parameters": {
        "name": "TechStart Inc",
        "email": "contact@techstart.com",
        "company": "TechStart Inc",
        "phone": "+1-555-0123",
        "plan": "Starter"
      },
      "expected_result": "customer_id and creation confirmation"
    },
    {
      "tool_name": "read_data",
      "reason": "After customer creation, read customer data again to get the customer_id needed for ticket creation. This ensures we have the correct customer_id.",
      "parameters": {
        "data_type": "customer",
        "customer_email": "contact@techstart.com"
      },
      "expected_result": "Customer data including customer_id"
    },
    {
      "tool_name": "create_ticket",
      "reason": "Create support ticket for the customer's API integration issue. This requires customer_id from previous read_data call.",
      "parameters": {
        "customer_id": "{from read_data result}",
        "subject": "Need help setting up API integration",
        "description": "We just signed up and need assistance configuring our API integration. We're trying to connect our system but getting authentication errors.",
        "priority": "high",
        "category": "Technical Support"
      },
      "expected_result": "ticket_id and creation confirmation"
    }
  ],
  "execution_plan": "Step 1: Call read_data to check if customer exists. Step 2: If customer doesn't exist, call create_customer. Step 3: Call read_data again to get customer_id. Step 4: Call create_ticket with customer_id. All steps must complete successfully for task completion."
}
```

**What This Shows:**
- **Analysis**: Agent understands what needs to be done
- **Tool Sequence**: Logical order of tool calls
- **Reasoning**: Clear explanation for each tool call
- **Parameters**: Specific values for each tool
- **Dependencies**: Tools depend on previous tool results

---

## 6. Tool Execution Sequence

### Step 1: Check if Customer Exists

**Tool Call:**
```json
{
  "tool": "read_data",
  "parameters": {
    "data_type": "customer",
    "customer_email": "contact@techstart.com"
  }
}
```

**Tool Result:**
```json
{
  "status": "not_found",
  "message": "Customer with email 'contact@techstart.com' does not exist",
  "data": null
}
```

**Agent Decision:** Customer doesn't exist, proceed to create customer.

---

### Step 2: Create Customer

**Tool Call:**
```json
{
  "tool": "create_customer",
  "parameters": {
    "name": "TechStart Inc",
    "email": "contact@techstart.com",
    "company": "TechStart Inc",
    "phone": "+1-555-0123",
    "plan": "Starter"
  }
}
```

**Tool Result:**
```json
{
  "status": "created",
  "customer_id": "CUST-2024-001",
  "message": "Customer created successfully"
}
```

**Agent Decision:** Customer created successfully, now get full customer data for ticket creation.

---

### Step 3: Read Customer Data (Get customer_id)

**Tool Call:**
```json
{
  "tool": "read_data",
  "parameters": {
    "data_type": "customer",
    "customer_email": "contact@techstart.com"
  }
}
```

**Tool Result:**
```json
{
  "status": "success",
  "data": {
    "customer_id": "CUST-2024-001",
    "name": "TechStart Inc",
    "email": "contact@techstart.com",
    "company": "TechStart Inc",
    "plan": "Starter",
    "created_date": "2024-02-15T18:00:30Z"
  }
}
```

**Agent Decision:** Have customer_id (CUST-2024-001), proceed to create ticket.

---

### Step 4: Create Support Ticket

**Tool Call:**
```json
{
  "tool": "create_ticket",
  "parameters": {
    "customer_id": "CUST-2024-001",
    "subject": "Need help setting up API integration",
    "description": "We just signed up and need assistance configuring our API integration. We're trying to connect our system but getting authentication errors.",
    "priority": "high",
    "category": "Technical Support"
  }
}
```

**Tool Result:**
```json
{
  "status": "created",
  "ticket_id": "TICKET-2024-001",
  "message": "Ticket created successfully",
  "customer_id": "CUST-2024-001"
}
```

**Agent Decision:** All tasks completed successfully.

---

## 7. Final Response

```json
{
  "status": "completed",
  "summary": "Successfully created customer and support ticket",
  "results": {
    "customer": {
      "customer_id": "CUST-2024-001",
      "name": "TechStart Inc",
      "email": "contact@techstart.com",
      "status": "created"
    },
    "ticket": {
      "ticket_id": "TICKET-2024-001",
      "subject": "Need help setting up API integration",
      "priority": "high",
      "status": "created"
    }
  },
  "tool_execution_summary": {
    "tools_used": 4,
    "tools_executed": [
      "read_data (check customer)",
      "create_customer",
      "read_data (get customer_id)",
      "create_ticket"
    ],
    "execution_time": "2.3 seconds",
    "all_successful": true
  }
}
```

**What the Response Shows:**
- **Status**: Task completed successfully
- **Results**: Both customer and ticket created
- **Tool Execution Summary**: All tools executed in correct sequence
- **Final State**: Complete task with all required records created

---

## Pattern Explanation

**Toolformer Pattern = Analyze → Decide → Execute → Use Results → Decide → Execute**

1. **Analyze**: Agent analyzes the request to understand what needs to be done
2. **Decide**: Agent decides which tool to use and why
3. **Execute**: System executes the tool call
4. **Use Results**: Agent uses tool results to make next decision
5. **Repeat**: Agent continues deciding and executing until task is complete

**Why This Pattern?**
- **Automatic**: Agent decides tool usage without explicit instructions
- **Adaptive**: Tool selection adapts based on situation and results
- **Efficient**: Only uses necessary tools in correct sequence
- **Intelligent**: Makes decisions based on tool results
- **Flexible**: Can handle different scenarios with appropriate tool selection

**When to Use:**
- Tasks requiring multiple API calls
- Situations where tool selection depends on data
- Workflows with conditional tool usage
- Complex operations requiring sequential tool execution
- Dynamic tool selection based on context

**Key Characteristics:**
- **Tool-Aware**: Agent knows available tools and their purposes
- **Decision-Making**: Automatically decides which tools to use
- **Sequential Execution**: Uses tools in logical order
- **Result-Driven**: Tool results inform next decisions
- **Conditional Logic**: Tool usage depends on previous results

**Common Use Cases:**
- Customer management (create, read, update operations)
- Support ticket workflows
- Data processing pipelines
- Multi-step API integrations
- Conditional business logic execution

**Difference from Other Patterns:**
- **Classic Agent Loop**: Fixed process, no tool selection
- **ReAct Pattern**: Reasons and acts, but tool selection is more explicit
- **Reflection Pattern**: Improves its own work, doesn't focus on tool usage
- **Supervisor Pattern**: Routes to agents, doesn't execute tools directly
- **Toolformer Pattern**: Automatically decides which tools to use and executes them

**Tool Decision Factors:**
- **Request Type**: What needs to be accomplished
- **Data Availability**: What data is already available
- **Business Rules**: When tools should be used
- **Dependencies**: Which tools depend on others
- **Results**: What previous tool calls returned

**Execution Flow Types:**

1. **Sequential Flow:**
   - Tools executed one after another
   - Each tool depends on previous results
   - Example: Read → Create → Read → Create

2. **Conditional Flow:**
   - Tool usage depends on conditions
   - Different paths based on results
   - Example: If customer exists, skip creation

3. **Parallel Flow:**
   - Multiple independent tools executed simultaneously
   - No dependencies between tools
   - Example: Read customer + Read tickets (if independent)

4. **Iterative Flow:**
   - Tools executed in loops
   - Same tool called multiple times with different parameters
   - Example: Process multiple customers

**Best Practices:**
- Always check data before creating (read before write)
- Handle tool errors gracefully
- Use tool results to inform next decisions
- Don't create duplicate records
- Follow logical tool execution order
- Validate tool parameters before execution

