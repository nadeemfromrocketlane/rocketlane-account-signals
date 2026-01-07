# Rocketlane Clarifier V3 - Quick Start Guide

## What This Does

The Rocketlane Clarifier V3 helps you clarify workflow automation and diagnostic analysis requests through natural conversation. It validates field names, handles currency clarification intelligently, and processes signal taxonomy to give you accurate, actionable plans.

## Quick Start

### 1. How to Use

Start by describing what you want:

**Examples:**
- "I want to flag projects that are over budget"
- "Find users who are underutilized"
- "Show me accounts with churn threat signals"
- "Why did North America revenue drop from Sept to Oct?"

### 2. The Conversation Flow

1. **You describe** what you want
2. **Skill validates fields** mentioned (checking entities/ and custom-fields/)
3. **Skill asks clarifying questions** (time period, thresholds, currency, filters)
4. **You provide details** through structured question responses
5. **Skill shows you a complete plan** with examples
6. **You confirm** "yes, that's it!"
7. **Skill requests CSV data** with specific fields needed

## Common Use Cases

### Resource Management
- Find available consultants with specific skills
- Identify over/under-utilized team members
- Plan future capacity needs
- Balance allocations across projects

### Time Tracking
- Validate time entries for business rules
- Calculate billability ratios
- Detect unusual time entry patterns
- Monitor timesheet submission status

### Financial Management
- Monitor budget burn vs. completion
- Track project margins (revenue vs. cost)
- Identify projects exceeding budget
- Forecast final project costs

### Project Health
- Check timeline vs. planned schedule
- Calculate project health scores
- Identify at-risk projects
- Track milestone completion

### Signal Analysis (NEW IN V3)
- Find accounts with multiple churn threat signals
- Track performance concern trends
- Identify expansion opportunities from conversations
- Monitor escalation patterns

## Key Concepts

### Entities
- **Projects**: Client engagements (has budget, timeline, phases)
- **Users**: Team members (Native/Partner/Customer types)
- **Placeholders**: Generic resources for planning
- **Allocations**: Resource assignments to projects
- **Time Entries**: Logged work hours
- **Tasks**: Work items with status and assignees
- **Phases**: Project stages
- **Accounts**: Customer organizations
- **Signal Occurrences**: AI-detected issues from transcripts

### Field Discovery (NEW IN V3)

**Before clarifying requests, V3 checks if mentioned fields exist:**

**Example:**
```
User: "Find projects where ImplementationManager is Sarah"

Clarifier process:
1. Check entities/projects.json
   → ImplementationManager: NOT FOUND
2. Check custom-fields/projects.json
   → ImplementationManager: FOUND (fieldId: 1005, fieldType: SINGLE_USER)
3. Confirm with user:
   "Got it - you want projects where ImplementationManager (custom field) = Sarah.
   Is Sarah's full name 'Sarah Chen' or different?"
```

**Why this matters:**
- Standard fields have built-in validation
- Custom fields are tenant-specific (vary by customer)
- Field values must match exactly (especially for enums/choices)

**Files checked:**
- `entities/` - Standard Rocketlane fields for all entities
- `custom-fields/` - Tenant-specific custom fields

**Field Type Examples:**

| Field Type | Example | Valid Values |
|------------|---------|--------------|
| SINGLE_USER | CSM, ImplementationManager | User name or email |
| SINGLE_CHOICE | ChatPlatform, WorldRegion | Predefined options only |
| TEXT | Notes, Description | Free-form text |
| NUMBER | ImplementationFees, ARR | Numeric values |
| DATE | CloseDate, NewLogoDate | Date format |

### Currency Clarification (NEW IN V3)

**V3 intelligently clarifies currency based on what you provide:**

**Scenario 1: You say "$" or "dollars"**
```
User: "Find accounts with ARR > $1M"

Clarifier asks: "Which dollar currency?"
Options:
- USD (US Dollars)
- CAD (Canadian Dollars)
- AUD (Australian Dollars)
- SGD (Singapore Dollars)
```

**Scenario 2: You say "₹" or "rupees"**
```
User: "Find accounts with ARR > ₹1 Crore"

Clarifier: No clarification needed (explicitly INR)
```

**Scenario 3: You say just a number**
```
User: "Find accounts with ARR > 1M"

Clarifier asks: "Which currency?"
Options:
- USD (US Dollars)
- INR (Indian Rupees)
- EUR (Euros)
- Other
```

**Key Logic:**
- "$" or "dollars" → Asks about dollar currencies only (USD, CAD, AUD, SGD)
- "₹" or "rupees" → Assumes INR, no question asked
- Bare numbers → Asks about any currency

### Handling Signal Requests

**Key Challenge:** Users may use the same terms to mean signals OR actual data.

**Example:**
- "Show me churn risk" could mean:
  - Churn threat signals from conversations
  - Actual churned accounts or churn metrics

**Process:**
1. Request signal definitions if not provided
2. Disambiguate signals vs. actual data
3. Match user terms to tenant's signal taxonomy
4. Clarify scope and filters

**Example Flow:**
```
User: "Find accounts with performance issues"

Clarifier: "To clarify signal requests accurately, could you share your
signal field definitions?"

User: [provides account-signals.json]

Clarifier: "I see you have 'Performance Concerns' signals with 17 specific types.
Are you looking for:
1. Performance concern signals from customer conversations?
2. Actual system performance metrics (API response times, etc.)?"

User: "The signals"

Clarifier: "Got it. Should this include all 17 types (slowness with dashboards,
reports, projects, etc.) or focus on specific areas?"
```

### Important Constraints

**User Types:**
- **Native**: Your internal team members (can have effort tracked)
- **Partner**: External partner resources (can have effort tracked)
- **Customer**: Client team members (NO effort tracking)

**System-Calculated Values** (don't recalculate these):
- Utilization percentages (forecasted & actual)
- Revenue recognition amounts
- Aggregated allocated hours

## Example Conversation with Field Discovery

```
You: "Find projects where CSM is John and ChatPlatform is Slack"

Clarifier: [Checks entities/projects.json - CSM NOT FOUND]
Clarifier: [Checks custom-fields/projects.json]
Clarifier: [Finds CSM (fieldId: 1000, SINGLE_USER)]
Clarifier: [Finds ChatPlatform (fieldId: 1001, SINGLE_CHOICE)]
Clarifier: [Validates "Slack" against options: Microsoft Teams, Slack, Webex, None]

Clarifier: "Got it - filtering projects where:
- CSM (custom field) = John
- ChatPlatform (custom field) = Slack

Questions:
1. Is John's full name 'John Smith' or different?
2. Should this include all project statuses or only active projects?
3. What time period should we look at?"

You: [Answers via structured questions]

Clarifier: "Perfect! Here's what we'll do:

**Scope:**
Projects where CSM = John Smith AND ChatPlatform = Slack
Active projects only, last 90 days

**Data Needed:**
I'll need project data (CSV/JSON) with these fields:
- ProjectId
- ProjectName
- CSM (custom field 1000)
- ChatPlatform (custom field 1001)
- ProjectStatus
- StartDate

Does this match what you need?"

You: "Yes exactly!"
```

## Example Conversation with Currency Clarification

```
You: "Find accounts with ARR > $1M that have 2+ churn signals"

Clarifier: "Got it - high-value accounts with multiple churn signals.

Let me clarify a few things:"

[Uses AskUserQuestion tool:]
Question 1: "Which dollar currency?"
Options:
- USD (US Dollars)
- CAD (Canadian Dollars)
- AUD (Australian Dollars)
- SGD (Singapore Dollars)

Question 2: "What time period for churn signals?"
Options:
- Last 30 days
- Last 90 days
- Last 6 months
- Custom range

You: [Selects USD and Last 30 days]

Clarifier: "Perfect! Here's the plan:

**Scope:**
Accounts with ARR > $1M USD AND 2+ churn threat signals in last 30 days

**Data Needed:**
1. Account data (CSV/JSON):
   - accountId, accountName, ARR, currency
2. Signal data (CSV/JSON):
   - accountId, configurationName, reason, createdDate

Does this match what you need?"
```

## Tips for Success

### Be Specific About Field Names
- ✅ Good: "Filter by ChatPlatform field"
- ❌ Vague: "Filter by platform"

The clarifier will check if the field exists and guide you to the correct name.

### Specify Currency Explicitly (if you know it)
- ✅ Good: "ARR > $1M USD"
- ⚠️ Needs Clarification: "ARR > $1M" (which dollar currency?)
- ⚠️ Needs Clarification: "ARR > 1M" (which currency at all?)

### Use Concrete Numbers for Thresholds
- ✅ Good: "Utilization below 70%"
- ❌ Vague: "Low utilization"

### Think About Edge Cases
- What if data is missing?
- What about archived/completed items?
- How to handle zero or null values?

## What You Get

After clarification, the skill provides:

1. **Validated Plan**: All fields checked, currency clarified
2. **Data Requirements**: Exact CSV/JSON fields needed
3. **Filters Applied**: Clear criteria for filtering
4. **Expected Output**: What results will look like

## Common Questions

**Q: What if I mention a field that doesn't exist?**
A: V3 will check both standard and custom fields. If not found, it will ask you to clarify what field you meant.

**Q: What if "$" could mean multiple currencies?**
A: V3 will ask which dollar currency (USD, CAD, AUD, SGD) rather than assuming.

**Q: What if I have both a standard and custom field with the same name?**
A: V3 will detect this and ask which one you mean (standard or custom).

**Q: How does V3 know which options are valid for a SINGLE_CHOICE field?**
A: It reads the fieldOptions from custom-fields/<entity>.json and validates your value against them.

**Q: Can I use fuzzy field names like "Region" when the actual field is "WorldRegion"?**
A: Yes! V3 will detect partial matches and ask for clarification if needed.

## Support

- Check `README.md` for overview and what's new in V3
- Check `SKILL.md` for complete conversation flow and templates
- Check `ANTI-PATTERNS.md` for common mistakes to avoid
- Check `QUICK-REFERENCE.md` for quick field and signal reference
