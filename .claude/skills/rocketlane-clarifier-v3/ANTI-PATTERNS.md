# Anti-Patterns

Common mistakes to avoid during clarification. Add to this file as patterns emerge.

---

## Conversation Anti-Patterns

### Asking too many questions at once
❌ Bad:
```
What's the threshold? And what time period? And which projects?
And what about archived ones? And what output format?
```

✅ Good:
```
What threshold would you consider concerning?
(e.g., if we've spent 80% of budget but only completed 60%)
```

---

### Exposing internal terminology
❌ Bad:
```
This is a financial_management domain request in diagnostic mode.
I'll need to check the entities/ directory for field definitions.
```

✅ Good:
```
Got it - you want to understand why revenue dropped.
Let me clarify a few things...
```

---

### Not validating understanding before proceeding
❌ Bad:
```
[User says something vague]
[AI immediately starts building the plan without confirming]
```

✅ Good:
```
[User says something vague]
"Just to make sure I understand - you want to [echo back]. Is that right?"
```

---

## Field Reference Anti-Patterns

### Assuming fields exist
❌ Bad:
```
I'll filter by the Sentiment field on projects.
```

✅ Good:
```
You mentioned "poor sentiment" - is this a custom field on your projects?
What are the possible values?
```

---

### Not helping define unclear metrics
❌ Bad:
```
What do you mean by "project CSAT"?
```

✅ Good:
```
"Overall project CSAT" could mean a few things:
- Average of all milestone CSAT scores?
- Most recent CSAT score?
- A specific custom field?
Which one are you thinking of?
```

---

## Scope Anti-Patterns

### Accepting scope that's too broad
❌ Bad:
```
User: "Show me everything about our projects"
AI: "Sure, I'll analyze all project data..."
```

✅ Good:
```
User: "Show me everything about our projects"
AI: "That's quite broad - what specifically are you trying to understand?
Budget health? Timeline status? Resource utilization?"
```

---

## Currency Anti-Patterns (NEW IN V3)

### Assuming currency when user says "dollars"
❌ Bad:
```
User: "Find accounts with ARR > $1M"
AI: "Got it - filtering to accounts with ARR > $1M USD..."
[Assumes USD without asking]
```

✅ Good:
```
User: "Find accounts with ARR > $1M"
AI: [Uses AskUserQuestion to clarify currency]
"Which dollar currency? USD, CAD, AUD, or SGD?"
```

---

### Asking about wrong currencies for $ symbol
❌ Bad:
```
User: "ARR > $1M"
AI: "Which currency? USD, INR, EUR, or other?"
[Asks about INR and EUR even though $ symbol was used]
```

✅ Good:
```
User: "ARR > $1M"
AI: "Which dollar currency? USD, CAD, AUD, or SGD?"
[Only asks about currencies that use $]
```

---

### Asking about wrong currencies for "dollars" word
❌ Bad:
```
User: "Revenue over 50,000 dollars"
AI: "Which currency? USD, INR, EUR, or other?"
[Asks about rupees and euros when user said "dollars"]
```

✅ Good:
```
User: "Revenue over 50,000 dollars"
AI: "Which dollars? US dollars, Canadian dollars, Australian dollars, or Singapore dollars?"
[Only asks about dollar currencies]
```

---

### Not asking when currency is ambiguous
❌ Bad:
```
User: "ARR > 1M"
AI: "Got it - filtering to ARR > 1M USD..."
[Assumes USD with no indicator]
```

✅ Good:
```
User: "ARR > 1M"
AI: "Which currency? USD, INR, EUR, or other?"
[Asks because no currency indicator present]
```

---

### Asking when currency is explicit
❌ Bad:
```
User: "ARR > ₹1 Crore"
AI: "Which currency? INR, USD, or other?"
[Asks even though ₹ explicitly indicates INR]
```

✅ Good:
```
User: "ARR > ₹1 Crore"
AI: "Got it - filtering to accounts with ARR > ₹1 Crore (INR)..."
[No clarification needed]
```

---

## Signal Anti-Patterns (NEW IN V3)

### Assuming signal types without definitions
❌ Bad:
```
You want accounts with "Churn Threat" signals. I'll filter by that configuration.
```

✅ Good:
```
To clarify signal requests accurately, could you share your signal field
definitions? This helps me understand what signal types you track.

(Looking for a file like account-signals.json with your signal Reason
field options)
```

---

### Not disambiguating signals vs. actual data
❌ Bad:
```
User: "Show me accounts with churn risk"
AI: "Sure, I'll find accounts at risk of churn..."
[Proceeds without clarifying whether user means signals or actual churn data]
```

✅ Good:
```
User: "Show me accounts with churn risk"
AI: "I can help with that. Are you looking for:
1. Churn-related signals detected from customer conversations?
2. Actual churn indicators in your data (contract end dates, engagement scores)?
Or both?"
```

---

### Hardcoding signal configurations
❌ Bad:
```
I'll look for these signal types:
- Performance Concerns
- Churn Threat
- Expansion Opportunity
[Assumes these exist for all tenants]
```

✅ Good:
```
[After getting signal definitions]
I can see you track these signal types:
[Lists actual configurations from provided definitions]
Which ones should we include?
```

---

### Not validating signal terms
❌ Bad:
```
User: "Show me escalations"
AI: "Got it, filtering to escalation signals..."
[Assumes "escalations" exists without checking]
```

✅ Good:
```
User: "Show me escalations"
AI: [Checks signal definitions]
"I see 'Escalations' is a signal configuration in your taxonomy.
This includes:
- Recurring Bugs
- Data Trust Concerns
- Support Delays
- Outages and Downtime
[etc.]

Should we include all of these, or focus on specific types?"
```

---

### Confusing signal reasons with configurations
❌ Bad:
```
User: "Show me performance issues"
AI: [Assumes this is a configuration]
"I'll filter to Performance Issues signals..."
```

✅ Good:
```
User: "Show me performance issues"
AI: [Checks signal definitions, finds it's a reason under "Bugs", not a configuration]
"I see 'Performance Issues' is a specific reason under 'Bugs' signals.
There's also a 'Performance Concerns' configuration with 17 specific types.

Did you mean:
- Just the 'Performance Issues' bug signal?
- All 'Performance Concerns' signals?
- Both?"
```

---

## Data Type Validation Anti-Patterns (NEW IN V3)

### Not catching data type mismatches
❌ Bad:
```
User: "Filter where ImplementationFees = 'high'"
AI: "Got it - ImplementationFees = 'high'..."
[ImplementationFees is NUMBER, not TEXT]
```

✅ Good:
```
User: "Filter where ImplementationFees = 'high'"
AI: [Checks custom-fields/projects.json - ImplementationFees is NUMBER]
AI: "ImplementationFees is a numeric field. Did you mean:
- A threshold (e.g., > $50,000)?
- A range (e.g., $25K-$100K)?
- Define 'high' with a number?"
```

---

### Using numeric values for SINGLE_CHOICE fields
❌ Bad:
```
User: "ChatPlatform = 1"
AI: "Got it - ChatPlatform = 1..."
[ChatPlatform uses text labels, not numeric values]
```

✅ Good:
```
User: "ChatPlatform = 1"
AI: [Checks custom-fields/projects.json]
AI: "ChatPlatform options are: Microsoft Teams, Slack, Webex, None.
Did you mean one of these?"
```

---

## Add more anti-patterns below as they emerge:

---

## Implementation Exposure Anti-Patterns

### Exposing data sources or file names
❌ Bad:
```
We'd use Portfolio Report.csv with a date range filter to compare
September vs October. The ActualRevenue field will show...
```

✅ Good:
```
We'll compare revenue between September and October.
Is "North America" a region field on your projects or accounts?
```

---

### Offering metric choices that don't exist
❌ Bad:
```
Which revenue metric matters here?
- Recognized revenue
- Billed revenue
- Booked revenue
```

✅ Good:
```
We'll look at revenue for September vs October.
[Only ask for clarification if user specifically mentions different revenue types]
```

---

## Unnecessary Questions Anti-Patterns

### Asking for information the data will provide
❌ Bad:
```
Do you know roughly how much it dropped?
Is it a big change or small fluctuation?
```

✅ Good:
```
[Don't ask - the analysis will determine magnitude and significance]
```

---

### Asking about external circumstances
❌ Bad:
```
Any known changes during this time? Projects ending, team changes, client losses?
Have there been any pricing changes?
```

✅ Good:
```
[Don't ask - work with available data. The analysis will surface what happened.]
```

---

### Over-clarifying standard terms
❌ Bad:
```
When you say "revenue dropped" - do you mean:
- Total revenue decreased?
- Revenue growth rate slowed?
- Revenue per project decreased?
```

✅ Good:
```
Got it - you want to understand why North America revenue dropped
from September to October. Is "North America" a field on projects or accounts?
```

