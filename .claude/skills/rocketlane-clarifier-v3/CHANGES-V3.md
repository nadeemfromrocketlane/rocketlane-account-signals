# Changes in V3

Complete changelog of improvements from V2 to V3 (2026-01-06)

---

## Executive Summary

V3 adds explicit field discovery and validation, intelligent currency clarification, and improved data type handling. These changes ensure accurate filtering and prevent assumptions about field existence or valid values.

**Key Improvements:**
1. **Field Discovery & Validation** - Explicitly checks entities/ and custom-fields/ directories
2. **Currency Clarification** - Intelligent handling based on currency indicators ($ vs ₹ vs bare numbers)
3. **Fuzzy Field Matching** - Handles variations like "Region" vs "WorldRegion"
4. **Field Collision Detection** - Distinguishes between standard and custom fields with same name
5. **Data Type Validation** - Catches mismatches early (e.g., text value for numeric field)
6. **Entity Field Ambiguity** - Handles fields that exist on multiple entities

---

## What Changed from V2 to V3

### Data Access Method
**✅ KEPT V2 APPROACH**
- V3 uses CSV/JSON data provided by user
- NO direct database access

### Field Discovery Method
**📝 ENHANCED FROM ORIGINAL**
- V2: Mentioned entities/ and custom-fields/ but didn't specify how to use them
- V3: Explicit instructions on checking, validating, and using field definitions

### Question Style
**✅ KEPT V2 APPROACH**
- V3 uses structured AskUserQuestion tool with predefined options
- NOT free-form conversational questions

### Signal Handling
**✅ KEPT V2 APPROACH**
- V3 maintains comprehensive signal taxonomy discovery
- Signal configurations remain tenant-specific

---

## Major Changes

### 1. Added Field Discovery & Validation Section (SKILL.md lines 122-411)

**What was added:**
- Complete directory structure documentation
- Field structure examples (standard and custom)
- Field type mapping table (SINGLE_USER, SINGLE_CHOICE, etc.)
- Step-by-step validation process
- Custom field naming convention (fieldId vs fieldLabel)
- Fuzzy field matching strategy
- Entity field ambiguity handling
- Field name collision detection
- Requesting field definitions guidance
- Complete example flow

**Key Process:**
```
User mentions field → Check entities/ → Check custom-fields/ →
Validate values → Confirm with user
```

**Example Added:**
```
User: "Show me projects where CSM is John and ChatPlatform is Slack"

Step 1: Check entities/projects.json - CSM NOT FOUND
Step 2: Check custom-fields/projects.json
  - CSM: FOUND (fieldId: 1000, SINGLE_USER)
  - ChatPlatform: FOUND (fieldId: 1001, SINGLE_CHOICE, options validated)
Step 3: Validate "Slack" against options - VALID
Step 4: Confirm with user
```

---

### 2. Added Currency Clarification Template (SKILL.md lines 571-645)

**NEW IN V3: Enhanced Currency Handling**

**Three scenarios added:**

**Scenario 1: "$" or "dollars"**
```javascript
{
  question: "Which dollar currency?",
  options: [
    {label: "USD", description: "US Dollars"},
    {label: "CAD", description: "Canadian Dollars"},
    {label: "AUD", description: "Australian Dollars"},
    {label: "SGD", description: "Singapore Dollars"}
  ]
}
```

**Scenario 2: Bare numbers (no currency indicator)**
```javascript
{
  question: "Which currency?",
  options: [
    {label: "USD", description: "US Dollars"},
    {label: "INR", description: "Indian Rupees (₹)"},
    {label: "EUR", description: "Euros (€)"},
    {label: "Other", description: "Different currency"}
  ]
}
```

**When NOT to ask:**
- User says "USD", "US dollars" → No clarification
- User says "₹" or "rupees" → Explicitly INR
- User says "EUR" or "euros" → Explicitly EUR

**Key Logic:**
- "$" or "dollars" = Dollar currencies ONLY (USD, CAD, AUD, SGD)
- "₹" or "rupees" = INR only (no question)
- No indicator = Ask about ANY currency

**Examples:**
- ❌ "ARR > $1M" → Ask: "USD, CAD, AUD, or SGD?" (NOT "USD or INR")
- ✅ "ARR > $1M USD" → No clarification needed
- ❌ "ARR > 1M" → Ask: "USD, INR, EUR, or other?"
- ✅ "ARR > ₹1 Crore" → No clarification needed

---

### 3. Updated Phase 2 with Field Checking (SKILL.md lines 834-886)

**Added Step 0.5: Check Field Definitions**

Before asking clarifying questions, validate any fields mentioned:

```
User: "For enterprise projects with poor sentiment, tell me why revenue dropped"

Internal check:
1. "enterprise projects" - check for CustomerTier or similar
   → NOT FOUND in entities/projects.json
   → NOT FOUND in custom-fields/projects.json
   → Need to ask user what field this refers to

2. "poor sentiment" - check for Sentiment field
   → NOT FOUND
   → Need to ask user what field this is
```

Then use AskUserQuestion with field clarification options.

---

### 4. Enhanced Key Principle #1 (SKILL.md lines 1787-1802)

**Changed from V2:**
```
Always check entities/ and custom-fields/ when user mentions any field name or value.
```

**To V3:**
```
**ALWAYS check entities/ and custom-fields/ when user mentions any field name or value.**

**Process:**
1. User mentions field name or value
2. Check `entities/<entity>.json` for standard fields
3. Check `custom-fields/<entity>.json` for custom fields
4. If found: Use exact field name, validate values against options/enums
5. If not found: Ask user for clarification (don't assume it exists)

**Examples:**
- User says "Filter by Region" → Check users.json entities AND custom-fields
- User says "ChatPlatform = Slack" → Validate "Slack" is valid option
- User says "Enterprise accounts" → Check if CustomerTier or similar exists

**This applies to BOTH modes (Workflow and Diagnostic).**
```

---

### 5. Added Currency Clarification Principle (SKILL.md line 1812)

**NEW Principle #12:**
```
### 12. Currency Clarification (NEW IN V3)

When user mentions monetary amounts without explicit currency:
1. If "$" or "dollars": Ask which dollar currency (USD, CAD, AUD, SGD)
2. If "₹" or "rupees": It's INR (don't ask)
3. If bare number: Ask which currency (USD, INR, EUR, etc.)
4. Never ask about rupees when user says "$" or "dollars"
5. Never ask about dollars when user says "₹" or "rupees"
```

---

### 6. Updated Checklists (SKILL.md lines 1819-1832)

**Added to Shared Checklist:**
- ✅ If currency mentioned: Clarified which currency based on indicator ($ vs ₹ vs bare number)

**Updated Workflow & Diagnostic Checklists:**
- Added data type mismatch handling
- Added field validation checks

---

### 7. Added Field Discovery Anti-Patterns (ANTI-PATTERNS.md)

**8 New Anti-Patterns Added:**

1. **Not checking field definitions before proceeding**
   - Bad: Assumes ChatPlatform exists
   - Good: Checks custom-fields/projects.json first

2. **Assuming field values without validation**
   - Bad: Uses "North America" without checking
   - Good: Maps to "AMER" after checking WorldRegion options

3. **Not distinguishing standard vs custom fields**
   - Bad: Doesn't clarify which ProjectStatus
   - Good: Specifies standard or custom

4. **Ignoring enum/choice field options**
   - Bad: Uses "Teams" instead of "Microsoft Teams"
   - Good: Validates exact option value

5. **Not handling missing custom fields gracefully**
   - Bad: Says "field doesn't exist"
   - Good: Checks both standard and custom, asks for clarification

6. **Not handling entity field ambiguity**
   - Bad: Assumes Region is on accounts
   - Good: Checks which entity has the field

7. **Ignoring field name collisions**
   - Bad: Doesn't clarify when field exists in both locations
   - Good: Asks which one (standard or custom)

8. **Using fieldId instead of fieldLabel**
   - Bad: Says "field 1001"
   - Good: Says "ChatPlatform (custom field)"

---

### 8. Added Currency Anti-Patterns (ANTI-PATTERNS.md)

**5 New Anti-Patterns Added:**

1. **Assuming currency when user says "dollars"**
   - Bad: Assumes USD
   - Good: Asks which dollar currency

2. **Asking about wrong currencies for $ symbol**
   - Bad: Asks about INR when $ was used
   - Good: Only asks about dollar currencies

3. **Asking about wrong currencies for "dollars" word**
   - Bad: Asks about rupees when user said "dollars"
   - Good: Only asks about dollar currencies

4. **Not asking when currency is ambiguous**
   - Bad: Assumes USD for bare numbers
   - Good: Asks which currency

5. **Asking when currency is explicit**
   - Bad: Asks when ₹ symbol is present
   - Good: Doesn't ask, recognizes INR

---

### 9. Added Signal Anti-Patterns (ANTI-PATTERNS.md)

**5 New Anti-Patterns Added:**

1. **Assuming signal types without definitions**
2. **Not disambiguating signals vs. actual data**
3. **Hardcoding signal configurations**
4. **Not validating signal terms**
5. **Confusing signal reasons with configurations**

(These were in V2 but added to ANTI-PATTERNS.md in V3)

---

### 10. Added Data Type Validation Anti-Patterns (ANTI-PATTERNS.md)

**2 New Anti-Patterns Added:**

1. **Not catching data type mismatches**
   - Bad: Accepts "high" for numeric field
   - Good: Asks for numeric threshold

2. **Using numeric values for SINGLE_CHOICE fields**
   - Bad: Uses "1" for text-based option
   - Good: Maps to actual option label

---

### 11. Updated QUICK-REFERENCE.md

**Added Sections:**
- Field Discovery (location, process, scenarios, field types)
- Currency Handling (3 scenarios with examples)
- Signal field reference with examples

**Updated Sections:**
- Added Signal Occurrences fields
- Added signal configuration and reason examples
- Added field name reference for signals

---

### 12. Updated GUIDE.md

**Added Sections:**
- Field Discovery explanation with example flow
- Currency Clarification with 3 scenarios
- Example conversation with field discovery
- Example conversation with currency clarification

**Key Examples Added:**
```
User: "Find projects where CSM is John and ChatPlatform is Slack"
→ Shows complete field validation flow

User: "Find accounts with ARR > $1M"
→ Shows currency clarification flow
```

---

### 13. Updated README.md

**Added Notes:**
- Field validation explanation
- Currency handling (NEW IN V3)
- What's New in V3 section

**What's New highlights:**
- Explicit Field Discovery
- Enhanced Currency Handling
- Fuzzy Field Matching
- Field Collision Detection
- Data Type Validation
- Improved Signal Handling

---

## Philosophy Changes

### V2 Philosophy
- Use field definitions (mentioned but not detailed)
- Ask minimum essential questions
- Dynamic signal discovery

### V3 Philosophy (Enhanced)
- **Validation-First Approach:**
  - Never assume fields exist without checking
  - Always validate enum/choice values against options
  - Distinguish between standard and custom fields
  - Handle missing fields gracefully by asking user

- **Intelligent Currency Clarification:**
  - Match clarification to what user provided
  - $ or "dollars" → Dollar currencies only
  - ₹ or "rupees" → INR (no question)
  - Bare numbers → Any currency

- **Field Check Workflow:**
  1. Parse user input for field references
  2. Check `entities/<entity>.json` for standard fields
  3. Check `custom-fields/<entity>.json` for custom fields
  4. If found: Extract field type, validate values, confirm with user
  5. If not found: Ask user to clarify what field they mean

---

## Impact & Benefits

### 1. Accurate Field Validation
- **Before:** Might assume fields exist
- **After:** Always checks before proceeding

### 2. Correct Value Matching
- **Before:** Might use approximate values
- **After:** Enum/choice values match exactly

### 3. Custom Field Support
- **Before:** Unclear handling of custom fields
- **After:** Explicit distinction between standard and custom

### 4. Better Error Prevention
- **Before:** Invalid fields/values caught later
- **After:** Caught early during clarification

### 5. Clearer Communication
- **Before:** User might not know which fields are being used
- **After:** User sees exact field names and validation

### 6. Currency Accuracy
- **Before:** Might assume USD for "$"
- **After:** Clarifies USD vs CAD vs AUD vs SGD

### 7. Data Type Safety
- **Before:** Might accept "high" for numeric field
- **After:** Catches type mismatches early

---

## Example Improvements

### Example 1: Field Discovery

**Before V3:**
```
User: "Filter by ChatPlatform = Teams"
V2: "Got it, ChatPlatform = Teams"
[Might fail if exact value is "Microsoft Teams"]
```

**V3:**
```
User: "Filter by ChatPlatform = Teams"
V3: [Checks custom-fields/projects.json]
V3: [Finds exact value is "Microsoft Teams"]
V3: "The exact value is 'Microsoft Teams' (not 'Teams'). I'll use that."
```

---

### Example 2: Currency Clarification

**Before V3:**
```
User: "ARR > $1M"
V2: "Got it - ARR > $1M USD"
[Assumes USD]
```

**V3:**
```
User: "ARR > $1M"
V3: "Which dollar currency?"
Options: USD, CAD, AUD, SGD
[User selects USD]
V3: "Got it - ARR > $1M USD"
```

---

### Example 3: Entity Field Ambiguity

**Before V3:**
```
User: "Show accounts with Region = AMER"
V2: "Got it - filtering accounts by Region"
[Might fail if Region is on users, not accounts]
```

**V3:**
```
User: "Show accounts with Region = AMER"
V3: [Checks accounts - no Region]
V3: [Checks users - finds Region]
V3: [Checks accounts - finds WorldRegion]
V3: "Region is on users, not accounts. Did you mean:
1. Accounts where WorldRegion = AMER?
2. Accounts whose users have Region = AMER?"
```

---

## Files Modified (2026-01-06)

| File | Changes | Lines Added/Modified |
|------|---------|----------------------|
| **SKILL.md** | Field discovery section, currency template, updated Phase 2, updated principles | ~400 lines |
| **ANTI-PATTERNS.md** | 20 new anti-patterns (field discovery, currency, signal, data type) | ~350 lines |
| **QUICK-REFERENCE.md** | Field discovery section, currency section, signal fields | ~80 lines |
| **GUIDE.md** | Field discovery examples, currency examples, updated flows | ~120 lines |
| **README.md** | Field validation note, currency handling, What's New section | ~25 lines |
| **CHANGES-V3.md** | This complete changelog | ~600 lines |

**Total:** ~1,575 new lines across 6 files

---

## Migration from V2 to V3

### What Stays the Same
- CSV/JSON data access method
- AskUserQuestion tool usage
- Signal taxonomy discovery
- Workflow and Diagnostic modes
- Phase structure (1-6)

### What to Update
- Add field checking to Phase 1 parsing
- Add Step 0.5 to Phase 2 (field validation)
- Use currency clarification template when amounts mentioned
- Check data types during validation
- Handle field ambiguity across entities

### Breaking Changes
**None** - V3 is backwards compatible with V2 conversations. It just adds more validation steps.

---

## Future Enhancements

**Not included in V3 but potential for V4:**
- Auto-detection of field types from data samples
- Field value suggestions based on common patterns
- Multi-currency conversion support
- Field alias mapping (e.g., "Rev" → "Revenue")
- Historical field validation (check if field existed in time period)

---

## Summary

V3 transforms the clarifier from "mention fields and hope they exist" to "validate every field explicitly". Combined with intelligent currency handling, this prevents errors and ensures users get exactly what they ask for.

**Key Takeaway:** V3 = Validation First, Assumptions Never.
