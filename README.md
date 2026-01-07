# Rocketlane Account Signals - Agent & Skills

This repository contains the agent orchestration and skills for detecting and generating account signals from customer transcripts in Rocketlane.

## Repository Structure

```
.
├── CLAUDE.md                                    # Agent-level orchestration instructions
└── .claude/
    └── skills/
        ├── account-signal-clarifier/                        # Account signal clarifier skill (v4.1.0)
        │   ├── SKILL.md                                      # Main skill instructions
        │   ├── skill.json                                    # Skill metadata
        │   └── README.md                                     # Skill documentation
        │
        └── rocketlane-clarifier-v3/                          # Rocketlane filter clarifier skill
            ├── SKILL.md                                      # Main skill instructions
            ├── README.md                                     # Skill documentation
            ├── GUIDE.md                                      # Usage guide
            ├── QUICK-REFERENCE.md                            # Quick reference
            ├── ANTI-PATTERNS.md                              # Common mistakes
            ├── CHANGES-V3.md                                 # Version changelog
            ├── entities/                                     # Standard Rocketlane entity definitions
            └── custom-fields/                                # Tenant-specific custom field definitions
```

## Overview

### CLAUDE.md (Agent Orchestration)

The `CLAUDE.md` file at the project root provides agent-level instructions for orchestrating multi-skill workflows. It ensures seamless transitions between skills during signal creation.

**Key workflow:**
1. User requests signal creation (e.g., "create a churn threat signal for Zenoti")
2. Agent invokes `rocketlane-clarifier-v3` to gather account/project filter conditions
3. Agent passes filter output to `account-signal-clarifier`
4. Account signal clarifier produces `SKILL.md` and `filter.md` outputs

### Skills

#### 1. Account Signal Clarifier (v4.1.0)
**Path:** `.claude/skills/account-signal-clarifier/`

Clarifies account signal requirements through conversational questioning. Uses an internal checklist approach with progressive disclosure via the `AskUserQuestion` tool.

**Features:**
- Receives Rocketlane filter conditions from clarifier (black box)
- Dynamic MCQ-based questioning
- Auto-generates comprehensive examples
- Outputs both `SKILL.md` (detection instructions) and `filter.md` (applicability conditions)
- No user review of examples - streamlined generation

**Version:** 4.1.0 (Agent-orchestrated architecture)

#### 2. Rocketlane Clarifier (v3)
**Path:** `.claude/skills/rocketlane-clarifier-v3/`

Independent skill for gathering and validating Rocketlane entity filter conditions. Used platform-wide for multiple workflows.

**Features:**
- Field validation against entity definitions
- Intelligent currency clarification
- Signal taxonomy discovery
- Structured questions via `AskUserQuestion`
- Validates field names, enums, and custom fields

**Key entities:** projects, users, accounts, allocations, time_entries, tasks, phases, signal_occurrence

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

## Usage

### Creating a Signal

Simply say:
```
"Create a [signal-name] signal for [tenant]"
```

**Examples:**
- "Create a churn threat signal for Zenoti"
- "Create an expansion opportunity signal for Rocketlane"
- "Create a feature request signal for Salesforce"

The agent will automatically:
1. Invoke the clarifier to gather filter conditions
2. Pass conditions to the account signal clarifier
3. Generate both `SKILL.md` and `filter.md` outputs

## Design Principles

### Agent-Orchestrated Architecture (v4.1.0)
- **CLAUDE.md handles skill sequencing** - Single point of orchestration control
- **Skills are independent** - Clarifiers don't know about each other
- **Clarifier as black box** - Account signal clarifier only receives output, doesn't invoke rocketlane-clarifier directly
- **Seamless transitions** - User experiences one continuous conversation

### Conversational Design (v3+)
- No explicit "Step X" structure - feels natural
- Dynamic questioning based on what's missing
- MCQ-first approach with "Other" option always available
- Intelligent parsing of volunteered information

## Output

When a signal is created, two files are generated in `.claude/skills/signal-detection-skill-{signal-name}/`:

1. **SKILL.md** - Signal detection instructions including:
   - Signal definition with clear boundaries
   - Detection threshold rules
   - 8-15 reason codes with detailed descriptions
   - 8-15 positive examples (auto-generated)
   - 5-10 negative examples with explanations (auto-generated)
   - Production-grade detection rules

2. **filter.md** - Applicability conditions including:
   - **Primary filters:** Account-level conditions (ARR, region, CSAT, tier, etc.)
   - **People filters:** CSM, Account Owner, users associated with accounts
   - **Exclusions:** Internal accounts, specific customer types
   - **Optional enrichments:** Project conditions, invoices, etc. (only if specified)
   - Plain language summary (for downstream agent to parse)

## Version History

### v4.1.0 (Current)
- Agent-orchestrated architecture via CLAUDE.md
- Clarifier as black box to signal generator
- Skills fully decoupled and independent
- Single point of orchestration control
- Account-centric filter focus: Primary filters (accounts + people), optional enrichments (projects, invoices)

### v4.0.0
- Rocketlane context capture via clarifier
- filter.md output for applicability conditions
- No example review - auto-generated
- Streamlined generation without confirmation prompts

### v3.0.0
- Conversational checklist approach
- Dynamic questioning based on missing information
- AskUserQuestion tool integration
- Natural conversation flow

## Requirements

- Claude Code CLI or Claude Agent SDK
- Skills loaded via `setting_sources=["user", "project"]`

## Support

For questions or issues, contact the Rocketlane Signals Team.
