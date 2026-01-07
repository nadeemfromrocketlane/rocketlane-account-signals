# Rocketlane Signals - Agent Instructions

## Project Overview

This project contains skills for detecting and generating account signals from customer transcripts. Signals identify important patterns like churn threats, expansion opportunities, escalations, and feature requests.

---

## Multi-Skill Workflows

### Signal Creation Workflow

When the user asks to create an account signal (e.g., "create a churn threat signal for Zenoti", "create an expansion signal for Chargebee"), execute this workflow:

**Step 1: Gather Rocketlane Context (Clarifier)**

First, use the `rocketlane-clarifier-v3` skill to gather account/project filter conditions.

Prompt the clarifier with:
```
"I'm creating a '{signal_name}' signal for account-level detection.
Help me clarify which Rocketlane accounts this signal should apply to.

IMPORTANT: Account signals are account-centric. Focus your questions on:
1. Account-level filters (ARR, region, CSAT, customer tier, account status)
2. People filters (CSM, Account Owner, users associated with accounts)
3. Exclusions (internal accounts, specific customer types)

After gathering account and people filters, ask ONE optional catch-all question:
'Are there any other conditions?' (for projects, invoices, or other entities)

If the user says 'all accounts' or 'no filters', confirm and proceed."
```

The clarifier will:
- Ask the user questions about filtering conditions
- Validate field names against Rocketlane entities
- Handle currency clarification if needed
- Return structured plain-language conditions

**Step 2: Define the Signal (Account Signal Clarifier)**

Once the clarifier returns filter conditions, IMMEDIATELY continue with the `account-signal-clarifier` skill.

- Pass the filter conditions to the account signal clarifier
- Say: "Got it! Now let's define what '{signal_name}' means for {tenant}."
- Continue with signal definition questions (scenarios, reason codes, etc.)

**Step 3: Generate Output**

The account signal clarifier produces:
- `SKILL.md` - Signal detection instructions
- `filter.md` - Rocketlane applicability conditions (from rocketlane-clarifier output)

---

## Seamless Transitions

When executing multi-skill workflows:

1. **Do NOT wait for user input between skills** - transitions should be automatic
2. **Do NOT ask "should I continue?"** - just proceed to the next step
3. **Make it feel like one conversation** - the user should not notice skill boundaries
4. **Preserve context** - pass relevant information from one skill to the next

**Example flow:**
```
User: "Create a churn threat signal for Chargebee"

[Clarifier runs - asks about ARR, regions, etc.]
User answers clarifier questions...

[Seamless transition]
Agent: "Got it! Now let's define what 'churn threat' means for Chargebee."

[Account Signal Clarifier runs - asks about scenarios, reason codes, etc.]
User answers signal definition questions...

[Generation]
Agent: "I've created the signal detection skill..."
```

---

## Available Skills

### Signal Detection Skills
- `signal-detection-skill-*` - Detect specific signals in transcripts

### Signal Skill Generation
- `account-signal-clarifier` - Clarifies signal requirements and creates signal detection skills
- `signal-meta-prompt-generator` - Generate signal detection instructions

### Filter Clarification
- `rocketlane-clarifier-v3` - Clarify Rocketlane entity filters and conditions

### Multi-Signal Detection
- `signal-multi-detector` - Detect all signals in a transcript

---

## Conventions

### Signal Naming
- Signal detection skills: `signal-detection-skill-{signal-name}`
- Output directory: `.claude/skills/signal-detection-skill-{signal-name}/`

### Output Files
When creating signals, always generate both:
1. `SKILL.md` - Detection instructions
2. `filter.md` - Rocketlane applicability conditions

### Filter Format
The `filter.md` should be plain text markdown describing conditions in natural language. A downstream agent will convert this to structured conditions.
