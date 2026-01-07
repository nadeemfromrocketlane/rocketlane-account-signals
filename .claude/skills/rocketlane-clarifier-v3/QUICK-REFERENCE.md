# Rocketlane Clarifier V3 - Quick Reference

## Core Purpose
**Conversation → Validated Plan → CSV Data Request → Analysis**

**Key Features:**
- Field validation (entities/ and custom-fields/)
- Intelligent currency clarification
- Signal taxonomy discovery
- Structured questions via AskUserQuestion

---

## How to Start

Just describe what you want:

- "Flag projects over budget"
- "Find underutilized consultants"
- "Show me accounts with churn signals"
- "Why did revenue drop in Q4?"

---

## Key Entities

| Entity | Description | Examples |
|--------|-------------|----------|
| **projects** | Client engagements | Status, Budget, Revenue |
| **users** | Team members | Name, Role, UserType, Utilization |
| **placeholders** | Generic resources | Role-based planning |
| **allocations** | Resource assignments | MinutesPerDay, Type (soft/hard) |
| **time_entries** | Logged work | TrackedTime, Billable, Category |
| **tasks** | Work items | Status, Priority, Assignees |
| **phases** | Project stages | StartDate, DueDate, TotalEffort |
| **accounts** | Customer orgs | CompanyName, CSAT, Revenue |
| **signal_occurrence** | AI-detected issues (tenant-specific) | Title, Summary, Reason, SourceType, Configuration |

---

## Field Discovery (NEW IN V3!)

**Always check field definitions when users mention fields or values.**

**Location:**
- `entities/<entity>.json` - Standard Rocketlane fields
- `custom-fields/<entity>.json` - Tenant-specific custom fields

**Quick Check Process:**
1. User mentions field/value → Check entities/ first
2. Not found? → Check custom-fields/
3. Still not found? → Ask user for clarification
4. Found? → Validate values against enums/options

**Common Scenarios:**

| User Says | Check | Likely Field |
|-----------|-------|--------------|
| "Enterprise projects" | custom-fields/projects.json OR custom-fields/accounts.json | CustomerTier, AccountTier, or custom field |
| "CSM = John" | custom-fields/accounts.json | Csm (SINGLE_USER) |
| "ChatPlatform = Slack" | custom-fields/projects.json | ChatPlatform (SINGLE_CHOICE) |
| "Region = AMER" | custom-fields/users.json OR custom-fields/accounts.json | Region or WorldRegion |
| "ProjectStatus = Active" | entities/projects.json | ProjectStatus (standard field) |

**Field Types:**
- `SINGLE_USER` → User reference (check Name or EmailId)
- `SINGLE_CHOICE` → Use fieldOptions for valid values
- `MULTI_CHOICE` → Array of options
- `TEXT`, `NUMBER`, `DATE` → Direct values

**Example Flow:**
```
User: "Filter by ChatPlatform = Teams"

1. Check entities/projects.json → Not found
2. Check custom-fields/projects.json → Found!
   - ChatPlatform (SINGLE_CHOICE)
   - Options: "Microsoft Teams", "Slack", "Webex", "None"
3. Validate "Teams" → No exact match
4. Ask: "The value is 'Microsoft Teams' (not 'Teams'). Should I use that?"
```

---

## Currency Handling (NEW IN V3!)

**V3 intelligently clarifies currency based on what you provide.**

**Scenario 1: "$" or "dollars"**
```
User: ARR > $1M
→ Asks: "USD, CAD, AUD, or SGD?"
(Only dollar currencies)
```

**Scenario 2: "₹" or "rupees"**
```
User: ARR > ₹1 Crore
→ No clarification (explicitly INR)
```

**Scenario 3: Bare number**
```
User: ARR > 1M
→ Asks: "USD, INR, EUR, or other?"
(Any currency possible)
```

**Key Logic:**
- "$" or "dollars" = Dollar currencies only (NOT rupees or euros)
- "₹" or "rupees" = INR only (no question)
- No indicator = Ask about any currency

---

## Signal Handling (IMPORTANT!)

**Signals are tenant-specific** - each customer defines their own signal taxonomy.

**Before clarifying signal requests:**
1. Request signal definition file: `account-signals.json` or similar
2. Parse configurations, reasons, and types
3. Use discovered taxonomy to disambiguate

**Common ambiguous terms:**
- "churn", "bugs", "performance", "expansion", "escalations"
- Always clarify: signals from conversations vs. actual business data

**Quick check:**
- **Signal indicators:** "from meetings", "mentioned by customers", "AI-detected"
- **Non-signal indicators:** "actual revenue", "closed deals", "filed tickets"

**Signal Structure:**
```
Configuration Type (RISK/OPPORTUNITY/OPERATIONAL)
  └─ Configuration Name (tenant-defined)
      └─ Specific Reason (tenant-defined)
```

**Key Understanding:**
- ❌ WRONG: "Poor ROI" is a separate signal
- ✅ CORRECT: "Poor ROI" is a reason code for "Churn Threat" signal

---

## User Types (IMPORTANT!)

| Type | Description | Effort Tracking |
|------|-------------|-----------------|
| **Native** | Your internal team | ✅ YES |
| **Partner** | External partners | ✅ YES |
| **Customer** | Client team | ❌ NO |

**Rule:** Only Native and Partner users can have effort/allocations tracked.

---

## System-Calculated (Don't Recalculate!)

- ✅ Utilization % (forecasted & actual)
- ✅ Revenue recognition amounts
- ✅ Aggregated allocated hours

The clarifier should **retrieve** these, not calculate them.

---

## Common Workflows

### Resource Management
- Find available consultants
- Check utilization levels
- Balance allocations
- Plan capacity

### Financial
- Monitor budget burn
- Track margins
- Forecast costs
- Check profitability

### Time Tracking
- Validate time entries
- Calculate billability
- Monitor submission status
- Check approval status

### Project Health
- Compare timeline vs. plan
- Check completion progress
- Identify at-risk projects
- Monitor CSAT scores

### Signal Analysis (NEW IN V3)
- Track churn threat signals
- Monitor performance concerns
- Identify expansion opportunities
- Analyze escalation patterns

---

## Conversation Pattern

1. **You:** Describe intent
2. **Clarifier:** Validates fields, checks currency, disambiguates signals
3. **Clarifier:** Structured clarifying questions (via AskUserQuestion)
4. **You:** Answer via option selection
5. **Clarifier:** Shows complete plan + example
6. **You:** Confirm "yes, that's it!"
7. **Clarifier:** Requests specific CSV data

---

## Tips

### ✅ DO
- Be specific about field names (clarifier will validate)
- Specify currency if you know it ("USD" vs just "$")
- Use concrete numbers ("below 70%" not "low")
- Validate field values match options exactly
- Mention edge cases

### ❌ DON'T
- Assume field names (clarifier will check)
- Say "dollars" when you mean a specific currency
- Use vague terms ("low utilization")
- Forget about null/missing data
- Ignore user type constraints

---

## Field Name Reference

**Projects (Standard):**
- ProjectId, ProjectName, ProjectStatus
- ProjectOwner, StartDate, DueDate
- ProjectBudget, ProjectRevenue, ProjectCost
- FinancialContractType, Currency
- Progress, PlannedDuration, ProjectAge

**Projects (Custom Example):**
- CSM, ChatPlatform, CloseDate
- ImplementationEngineer, ImplementationManager
- ImplementationFees

**Users (Standard):**
- UserId, Name, EmailId, UserType
- UserStatus, Role, WeeklyCapacity
- Manager, HourlyCostRate, HourlyCostRateCurrency
- Permission, TimesheetApprover, HolidayCalendar

**Users (Custom Example):**
- Region (AMER/EMEA/APAC)

**Accounts (Standard):**
- CompanyId, CompanyName, AccountOwner
- AnnualRevenue, CsatRating, LastMilestoneCsat
- ActualRevenue, ActualCost, ActualProfit, ActualMargin
- TrackedMinutes, BillableMinutes, AllocatedMinutes
- CustomerMembers, LastActivityDate

**Accounts (Custom Example):**
- WorldRegion (AMER/EMEA/APAC)
- CustomerType, SfdcAccountId
- Csm, SolutionsEngineer, NewLogoDate
- AgentStudioCasesInDevelopment, AgentStudioCasesLaunched

**Signal Occurrences (Tenant-Specific):**
- **Core Fields:**
  - signalId, accountId, accountName
  - configurationName (or configurationId)
  - configurationType (RISK/OPPORTUNITY/OPERATIONAL)
  - reason (reason code explaining WHY)
  - createdDate, updatedDate
  - source (meeting transcripts, email transcripts)
  - title, summary, description

- **Custom Fields (Example):**
  - Reason (SINGLE_SELECT with 100+ options - see account-signals.json)
  - Trigger point (may exist as custom field)

**Signal Configuration Examples:**
- **RISK:** Churn Threat, Escalations, Bugs, Poor Sentiment, Performance Concerns, Concerning, License Downsizing Intent
- **OPPORTUNITY:** Expansion Opportunity, Testimonial, Cutting Edge, Requesting AI Roadmap/Feature Request
- **OPERATIONAL:** Feature Requests

**Signal Reason Examples (varies by configuration):**
- Churn Threat: Poor ROI, Competitive Alternatives, Pricing Concerns, Product Limitations, etc.
- Performance Concerns: slowness with dashboards, slowness with reports, page crashes, etc.
- Escalations: Recurring Bugs, Data Trust Concerns, Support Delays, Outages and Downtime, etc.
- Expansion Opportunity: Team growth, Increased product adoption, New department onboarding, etc.

**Time Entries (Standard):**
- TimeEntryId, Date, User, Role
- TrackedTime (minutes), Billable
- Category, SubmissionStatus, Approved
- Project, Task, Phase

**Tasks (Standard):**
- TaskId, TaskName, Status, Priority
- Project, Phase, Assignees
- DueDate, StartDate, ActualStartDate, CompletedAt
- Progress, AtRisk, Billable
- EffortHours, EffortMinutes, HoursTracked, RemainingHours
- Responsible, CreatedBy, CreatedAt
- Category, Type (private/shared)

**Allocations (Standard):**
- AllocationId, Project, Assignee
- StartDate, DueDate, MinutesPerDay
- Type (soft|hard)

**Phases (Standard):**
- PhaseId, PhaseName, Project
- StartDate, DueDate, TotalEffort
- Assignees, AssigneeEfforts

---

## Data Types

| Type | Examples |
|------|----------|
| **string** | Names, descriptions, notes |
| **integer** | IDs, counts, minutes |
| **decimal** | Hours, percentages, amounts |
| **boolean** | Billable, Approved, AtRisk |
| **date** | 2025-01-24 |
| **datetime** | 2025-01-24 14:30:00 |
| **enum** | Status values, priorities |
| **array** | List of items |
| **object** | Nested structure |
| **user** | User reference |
| **project** | Project reference |
| **account** | Account reference |
| **phase** | Phase reference |
| **task** | Task reference |

---

## Enum Value Examples

**ProjectStatus:**
- "In progress", "Completed", "On Hold", "Cancelled", "Proposed"

**UserStatus:**
- "ACTIVE", "INACTIVE", "INVITED"

**TaskStatus:**
- "To do", "In progress", "Completed", "Blocked", "Backlog", "Feature Request", "Won't Do"

**SubmissionStatus (Time Entries):**
- "NOT_SUBMITTED", "SUBMITTED", "APPROVED", "REJECTED"

**Priority:**
- "low", "medium", "high"

**UserType:**
- "Native", "Customer", "Partner"

**FinancialContractType:**
- "FIXED_FEE", "TIME_AND_MATERIAL", "SUBSCRIPTION", "NON_BILLABLE"

**Signal Configuration Type:**
- "RISK", "OPPORTUNITY", "OPERATIONAL"

---

## Get Help

1. **GUIDE.md** - Quick start guide with examples
2. **README.md** - Overview and what's new in V3
3. **SKILL.md** - Complete conversation flow and templates
4. **ANTI-PATTERNS.md** - Common mistakes to avoid
5. **entities/<entity>.json** - Standard fields for each entity
6. **custom-fields/<entity>.json** - Tenant-specific custom fields
7. **entities/account-signals.json** - Signal field definitions (tenant-specific)

---

## Remember

🎯 **Goal:** Clarify intent through validated, structured conversation
📝 **Method:** Field validation + Currency clarification + Signal discovery
💬 **Style:** Structured questions via AskUserQuestion tool
✅ **Output:** CSV data request with specific fields needed
