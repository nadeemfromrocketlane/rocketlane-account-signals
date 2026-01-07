# TODO - Future Enhancements

Items to layer into the clarifier skill later:

## ✅ COMPLETED

### Signal Handling (2026-01-05)
- ✅ Signal taxonomy discovery framework
- ✅ Signal vs. actual data disambiguation patterns
- ✅ Request signal definition file from user
- ✅ Parse tenant-specific signal configurations
- ✅ Fuzzy matching for signal terms
- ✅ 8 concrete disambiguation examples
- ✅ Updated all phases with signal handling
- ✅ Added signal-specific anti-patterns
- ✅ Updated supporting documentation

---

## Mode Ambiguity
- "Show me projects over budget" - is this workflow (monitor going forward) or diagnostic (understand current state)?
- Need a pattern for asking: "Is this a one-time analysis or something you want to monitor ongoing?"

## Compound Requests
- "Flag over-budget projects AND tell me why revenue dropped" - both modes
- "Find underutilized consultants and also check why utilization dropped this quarter"
- Should these be split into separate clarifications?

## Priority/Urgency
- Is this urgent? Blocking a decision?
- Does this affect the depth of clarification needed?

## Scope Creep Prevention
- What if conversation keeps expanding?
- When to say "let's focus on X first, then we can tackle Y"?
- Max rounds of clarification before forcing a decision?

## Signal-Specific Enhancements (Future)
- Auto-detect signal definition files in working directory
- Fuzzy matching algorithm improvements for signal term disambiguation
- Signal pattern learning (track which terms users commonly use)
- Multi-signal combinations (e.g., "churn + poor sentiment together")
- Signal correlation analysis (which signal types often appear together)
- Smart signal defaults based on industry/tenant type
