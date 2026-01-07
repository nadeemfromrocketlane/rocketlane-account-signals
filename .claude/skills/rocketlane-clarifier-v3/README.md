# Rocketlane Clarifier Skill V3 for Claude Code

This skill helps Rocketlane admins and consultants clarify their intent through progressive disclosure, turning vague requests into structured, actionable plans.

## How It Works

```
User Request → Clarification Conversation → Structured Plan → User Provides CSV Data → Analysis
```

The clarifier:
1. Understands what you want through conversation
2. Asks clarifying questions to remove ambiguity
3. Validates field names and values against entities/ and custom-fields/
4. Identifies what data is needed (entities, columns, filters)
5. Requests you provide CSV data with specific columns
6. Helps analyze the data to answer your question

## Usage

**Example requests:**
- "Show me accounts with 3 churn threat signals from the last 5 weeks"
- "Find projects burning budget faster than making progress"
- "Why did North America revenue drop from Sept to Oct?"
- "Flag users who are underutilized"

**The clarifier will:**
- Ask clarifying questions (time period? thresholds? filters?)
- Validate field names mentioned (checking entities/ and custom-fields/)
- Clarify currency when needed ("dollars" → USD, CAD, AUD?)
- Confirm understanding of your intent
- Tell you what CSV data is needed
- Help you filter/analyze that data once provided

## Available Entities

The clarifier can help analyze Rocketlane entities including:
- **Projects** - Client engagements with budgets, timelines, phases
- **Users** - Team members (Native/Partner/Customer types)
- **Tasks** - Work items with status, assignees, estimates
- **Allocations** - Resource assignments to projects
- **Time Entries** - Logged work (billable/non-billable)
- **Accounts** - Customer organizations with health metrics
- **Signal Occurrences** - AI-detected issues from meeting/email transcripts

**Note on Signals:** Signal configurations (types, reasons, categories) are tenant-specific. Each Rocketlane customer defines their own signal taxonomy. The clarifier will request signal definitions (e.g., `account-signals.json`) when handling signal-related requests to ensure accurate clarification.

**Note on Fields:** The clarifier validates field names and values against:
- **Standard fields** (`entities/<entity>.json`) - Built-in Rocketlane fields
- **Custom fields** (`custom-fields/<entity>.json`) - Tenant-specific custom fields

This ensures accurate filtering and avoids assumptions about field existence or valid values.

**Note on Currency (NEW IN V3):** When you mention monetary amounts, the clarifier will ask for clarification based on what you provided:
- "$" or "dollars" → Asks which dollar currency (USD, CAD, AUD, SGD)
- "₹" or "rupees" → Assumes INR (no clarification needed)
- Bare numbers → Asks which currency (USD, INR, EUR, etc.)

## How to Provide Data

When the clarifier asks for data, you can provide either:
- **CSV format** - Comma-separated values
- **JSON format** - Array of objects

The clarifier will specify what fields/columns are needed based on your request.

## What's New in V3

- **Explicit Field Discovery:** Validates all field names and values against entities/ and custom-fields/ directories
- **Enhanced Currency Handling:** Intelligent clarification based on currency indicators ($ vs ₹ vs bare numbers)
- **Fuzzy Field Matching:** Handles variations like "Region" vs "WorldRegion"
- **Field Collision Detection:** Distinguishes between standard and custom fields with same name
- **Data Type Validation:** Catches mismatches early (e.g., text value for numeric field)
- **Improved Signal Handling:** Better disambiguation between signal data and actual business data
