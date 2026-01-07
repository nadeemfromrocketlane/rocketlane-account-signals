# V4.1 Account Signal Clarifier (Agent-Orchestrated)

## Overview

The V4.1 Account Signal Clarifier uses **agent-level orchestration** (via CLAUDE.md) for multi-skill workflows. The rocketlane-clarifier skill runs first to gather Rocketlane filter conditions, then this skill clarifies and defines the signal through dynamic questioning. Outputs both SKILL.md and filter.md.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLAUDE.md (Agent)                        │
│              Orchestrates the workflow                      │
└─────────────────────────────────────────────────────────────┘
                            │
           ┌────────────────┴────────────────┐
           ▼                                 ▼
┌─────────────────────┐           ┌─────────────────────────┐
│ rocketlane-         │           │ account-signal-         │
│ clarifier-v3        │ ────────► │ clarifier               │
│ (Black Box)         │  filter   │ (This Skill)            │
│                     │  output   │                         │
└─────────────────────┘           └─────────────────────────┘
```

## Key Difference from V4.0

| Feature | V4.0 | V4.1 (Agent-Orchestrated) |
|---------|------|---------------------------|
| **Orchestration** | Account signal clarifier invokes rocketlane-clarifier | CLAUDE.md orchestrates both |
| **Clarifier** | Invoked directly | Black box - only receives output |
| **Coupling** | Skills know about each other | Skills are independent |
| **Maintainability** | Update both skills if flow changes | Update CLAUDE.md only |

## Key Difference from V2

| Feature | V2 (Structured Wizard) | V4 (Rocketlane Context + Conversational) |
|---------|----------------------|------------------------------|
| **Structure** | Explicit "Step 1, Q1, Q2..." | Natural conversation flow |
| **Question Order** | Fixed, linear progression | Dynamic based on what's missing |
| **User Experience** | Feels like a form | Feels like a consultation |
| **Flexibility** | Must complete steps in order | Can provide info in any sequence |
| **Visibility** | User sees structure | Structure is invisible |
| **Rocketlane Context** | Not captured | Captured via clarifier skill |

## How It Works

### 1. Internal Checklist (Never Shown)

The agent maintains a mental checklist:

```
ROCKETLANE CONTEXT (Phase 0 - FIRST):
[ ] rocketlane_filters_gathered - Clarifier skill has run
[ ] filter_conditions - Account/project conditions captured
[ ] filter_md_content - Plain text content for filter.md

CORE IDENTIFICATION:
✓ tenant_name
✓ signal_name
✓ business_context_json

SIGNAL DEFINITION:
[ ] signal_type
[ ] signal_scenarios
[ ] detection_threshold

REASON CODES:
[ ] reason_codes

GENERATION:
[ ] ready_to_generate - All above gathered → auto-generate SKILL.md + filter.md
```

**Note:** Examples are auto-generated internally - no user review needed.

### 2. Dynamic Questioning

After each response:
- Parse what user provided
- Check off completed items
- Identify what's still missing
- Ask the most natural next question

### 3. AskUserQuestion Tool Integration

Every question uses the AskUserQuestion tool with:
- 2-4 clear MCQ options with descriptions
- multiSelect where appropriate
- "Other" option always available
- Natural phrasing

## Usage

Simply say:
```
"Create a [signal-name] signal for [tenant]"
```

**Examples:**
- "Create a churn threat signal for Zenoti"
- "Create an expansion opportunity signal for Rocketlane"
- "Create a feature request signal for Salesforce"

## Example Conversation

```
User: "Create a churn threat signal for Zenoti"

═══ PHASE 0: ROCKETLANE CONTEXT ═══

Agent: "Before we define 'churn threat', let's clarify which accounts
this signal should apply to."

[Invokes rocketlane-clarifier-v3 skill]

Clarifier: [Uses AskUserQuestion]
"Should this signal apply to all accounts or specific segments?"

Options:
1. All accounts - No filtering
2. By ARR value - Filter by revenue threshold
3. By region - Filter by WorldRegion
4. By CSAT score - Filter by customer satisfaction

User: "By ARR value - only accounts over $100k, and also by region - AMER only"

Clarifier: "Got it! Now, should this apply to specific people?"

Options:
1. All CSMs
2. Specific CSMs
3. Specific Account Owners

User: "All CSMs"

Clarifier: "Perfect. Are there any other conditions? For example, project-level
filters, invoice status, or other criteria?"

User: "No, just account-level filters"

Clarifier: "Got it! Apply to AMER accounts with ARR > $100k USD."

[Clarifier completes, returns to account signal clarifier]

═══ PHASE 1: SIGNAL DEFINITION ═══

Agent: "Now let's define what 'churn threat' means for Zenoti."

[Uses AskUserQuestion]
"What scenarios should trigger this signal?"

Options:
1. Customers expressing dissatisfaction with platform performance
2. Customers evaluating competitor alternatives
3. Customers discussing contract non-renewal or cancellation
4. Customers reporting declining usage or adoption issues

User: "Options 2 and 3"

[Uses AskUserQuestion]
"Got it. How strict should detection be?"

Options:
1. Explicit only - Only clear statements
2. Explicit + Strong implicit - Include obvious hints

User: "Option 2"

[Reason codes gathered...]

═══ PHASE 3: AUTO-GENERATION ═══

Agent: [Auto-generates examples and files]

"I've created the signal detection skill:

📁 .claude/skills/signal-detection-skill-churn-threat/
├── SKILL.md (signal detection instructions)
└── filter.md (applies to accounts with ARR > $100k USD)"
```

## What Gets Generated

Two files are always generated:

### 1. SKILL.md
- Signal definition with clear boundaries
- Detection threshold rules
- 8-15 reason codes with detailed descriptions
- 8-15 positive examples (auto-generated)
- 5-10 negative examples with explanations (auto-generated)
- Production-grade detection rules
- Analysis steps for signal detection agents

### 2. filter.md
- **Primary filters:** Account-level conditions (ARR, region, CSAT, tier, etc.)
- **People filters:** CSM, Account Owner, users associated with accounts
- **Exclusions:** Internal accounts, specific customer types
- **Optional enrichments:** Project conditions, invoices, etc. (only if specified)
- Plain language summary (for downstream agent to parse)

**Output Location:**
```
.claude/skills/signal-detection-skill-{signal-name}/
├── SKILL.md
└── filter.md
```

## Key Principles

### Natural Conversation
- No "Step 1", "Question 2" language
- Questions flow based on context
- References previous answers
- Adapts to user's communication style

### Intelligent Parsing
- Uses volunteered information even if not asked
- Infers implicit information (e.g., "leaving" → RISK signal)
- Doesn't ask redundant questions

### MCQ-First Approach
- Makes it easy to respond quickly
- Always allows custom "Other" input
- Provides contextual options based on tenant

### Quality Assurance
- Verifies all checklist items before generation
- Auto-generates examples (no user review needed)
- Direct generation without confirmation prompts

## Advantages Over V3

✅ **Rocketlane Context** - Captures account/project applicability conditions FIRST
✅ **filter.md Output** - Applicability conditions for downstream agent
✅ **Streamlined Flow** - No example review or generation confirmation
✅ **Clarifier Integration** - Uses platform-wide clarifier for consistent filtering

## Advantages Over V2

✅ **More Natural** - Feels like conversation, not a survey
✅ **More Flexible** - Can provide info in any order
✅ **More Adaptive** - Adjusts to user's style and responses
✅ **Less Rigid** - No forced step-by-step structure
✅ **Smarter** - Uses context from earlier in conversation
✅ **Rocketlane Context** - Captures when/where signal should apply

## When to Use V4

### Use V4 When:
- You need to specify which accounts/projects the signal applies to
- You want to filter by ARR, region, project status, etc.
- You want streamlined generation without review steps
- You need both SKILL.md and filter.md output

## Technical Details

### Business Context Generation
Same as v2 - generates comprehensive JSON with:
- Company info, industry, business model
- Core offerings and customer segments
- Revenue model and value proposition
- Pain points and competitive landscape

Uses FULL JSON internally for contextual MCQ generation.

### Template
Uses the exact same SKILL.md template as v2 (lines 387-661 from v2 SKILL.md) with all production-grade features:
- Customer-only rule
- Transcript-level detection
- Multi-speaker support
- Format adaptability
- Edge case handling

## Limitations

Same as v2:
- Testing mode only (uses LLM knowledge, not vector DB yet)
- No Urgency/Impact fields (coming later)
- Requires some initial clarity from user

## Success Metrics

You've succeeded when:
✅ Rocketlane context gathered FIRST via clarifier
✅ User doesn't feel like filling out a form
✅ Conversation flows naturally
✅ No redundant questions asked
✅ All required info gathered
✅ User feels heard and consulted
✅ Final SKILL.md is comprehensive and production-ready
✅ filter.md captures applicability conditions accurately
✅ Both files generated without user reviewing examples

## Version History

**v4.1.0** (Current)
- Agent-orchestrated architecture: CLAUDE.md handles skill sequencing
- Clarifier as black box: This skill only receives filter output
- Skills are fully decoupled and independent
- Single point of orchestration control

**v4.0.0**
- Phase 0: Rocketlane context via clarifier skill (always runs first)
- filter.md output: Plain text applicability conditions
- No example review: Auto-generated without user validation
- Streamlined generation: Direct output without confirmation prompts
- Clarifier integration: Uses rocketlane-clarifier-v3 skill

**v3.0.0**
- Conversational checklist approach
- Dynamic questioning based on what's missing
- Extensive AskUserQuestion tool integration
- Natural conversation flow
- No explicit "Step X" structure
- Intelligent parsing of user responses
- Same comprehensive output as v2

## Related Skills

- **rocketlane-clarifier-v3** - Gathers Rocketlane filter conditions (independent skill, orchestrated by CLAUDE.md)
- **v2-interactive-signal-generator** - Structured 3-step wizard approach
- **signal-meta-prompt-generator** - Legacy signal generator
- **Generated signal detectors** - signal-detection-skill-{signal-name}

## Support

For questions or issues, contact the Rocketlane Signals Team.
