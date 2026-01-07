---
name: signal-detection-skill-churn-threat
description: Use this skill ONLY when the user explicitly asks "does this transcript contain signal churn-threat" or "does this contain signal churn threat". Detects churn threat signals in customer transcripts. DO NOT use for general transcript analysis.
---

# Signal Detection: Churn Threat

## Signal Type
**RISK**

## Tenant
**Moveworks**

---

## Signal Definition

A **churn threat** signal is raised when customers exhibit any of the following:
- Dissatisfaction with AI accuracy or automation quality
- Evaluating or switching to competitor platforms
- Contract non-renewal or cancellation discussions
- Low adoption or usage decline

### Detection Threshold
**EXPLICIT ONLY** - Only flag crystal clear, direct statements where churn intent or serious dissatisfaction is unambiguous. Do not interpret hints or read between the lines.

---

## Reason Codes

### 1. Poor AI Accuracy or Resolution Rates
Bot gives incorrect answers, fails to resolve tickets, or has low automation success rates. Customers explicitly express frustration with answer quality or resolution effectiveness.

### 2. Missing Integrations or Features
Cannot integrate with critical tools (ServiceNow, Workday, Jira, etc.) or lacks needed functionality. Customer explicitly states they need capabilities Moveworks doesn't provide.

### 3. Technical or Performance Issues
System downtime, slow response times, integration failures, bugs, or technical glitches that disrupt operations.

### 4. Security or Compliance Concerns
Data privacy issues, compliance requirements not met, security incidents, or concerns about data handling.

### 5. High Cost or ROI Concerns
Platform perceived as too expensive for value received, not seeing expected cost savings or return on investment.

### 6. Budget Constraints or Cost Reduction
Financial pressures forcing cuts, need to reduce software spending due to company-wide budget reductions.

### 7. Poor Support or Implementation Experience
Slow response times from Moveworks support, unresolved issues, difficult onboarding, or inadequate customer success engagement.

### 8. Low Employee Adoption or Usage
Employees not using the bot, preferring traditional support channels, or resistance to adopting the platform.

### 9. Implementation Difficulties
Setup challenges, content migration problems, configuration complexity, or trouble getting the platform operational.

### 10. Leadership or Stakeholder Change
New executives questioning vendor relationships, pushing different solutions, or reevaluating technology stack decisions.

---

## Examples

### Positive Examples (These ARE Churn Threat Signals)

#### Example 1 - Poor AI Accuracy or Resolution Rates
**Transcript:**
```
Customer: "The bot is getting things wrong more often than it gets them right. Just yesterday it gave three different employees incorrect information about our password reset policy. We can't have that kind of accuracy problem - it's creating more work for our IT team, not less."

Moveworks Rep: "I understand your concern. Let me look into those specific incidents."

Customer: "I need more than looking into it. This has been an ongoing issue and it's making us question whether this platform is the right fit."
```
**Why this IS a signal:** Customer explicitly states the bot gives incorrect answers frequently and questions whether the platform is the right fit.
**Reason:** Poor AI Accuracy or Resolution Rates

---

#### Example 2 - Poor AI Accuracy or Resolution Rates
**Transcript:**
```
Customer: "Our ticket deflection rate is only at 23% when you promised us we'd be at 50% by now. That's a massive gap. Employees are still coming to the help desk because the bot can't handle their requests."

Moveworks Rep: "Let's review your use cases and see where we can improve."

Customer: "We've been doing that for six months. At some point we need to consider whether we're throwing good money after bad here."
```
**Why this IS a signal:** Customer explicitly states poor performance metrics and questions continuing the investment.
**Reason:** Poor AI Accuracy or Resolution Rates

---

#### Example 3 - Missing Integrations or Features
**Transcript:**
```
Customer: "We need to integrate with our custom ITSM tool, not just ServiceNow. You've told us for eight months that this integration is 'on the roadmap' but we need it now. Without it, the platform can't access half our knowledge base."

Moveworks Rep: "I can escalate this to our product team."

Customer: "We're already talking to other vendors who have this integration ready. We can't wait any longer."
```
**Why this IS a signal:** Customer explicitly states they're talking to other vendors due to missing critical integration.
**Reason:** Missing Integrations or Features

---

#### Example 4 - Technical or Performance Issues
**Transcript:**
```
Customer: "The platform has been down three times this month. Last week's outage lasted four hours during our busiest time. Our employees couldn't get answers and we had to fall back to manual support. This level of reliability is unacceptable."

Moveworks Rep: "Those outages were related to our cloud provider issues."

Customer: "I don't care whose fault it is - we need 99.9% uptime and we're not getting it. We're reviewing our contract terms and considering our options."
```
**Why this IS a signal:** Customer explicitly states reliability issues are unacceptable and they're reviewing contract terms and considering options.
**Reason:** Technical or Performance Issues

---

#### Example 5 - Security or Compliance Concerns
**Transcript:**
```
Customer: "Our security audit flagged concerns about how Moveworks handles PII data. We need to demonstrate GDPR compliance by next quarter and we're not confident your platform meets our requirements."

Moveworks Rep: "We have our compliance documentation available."

Customer: "We've reviewed it and our legal team has concerns. If we can't get this resolved, we'll need to move to a platform that's already certified for our specific regulatory requirements."
```
**Why this IS a signal:** Customer explicitly states they'll need to move to another platform if compliance concerns aren't resolved.
**Reason:** Security or Compliance Concerns

---

#### Example 6 - High Cost or ROI Concerns
**Transcript:**
```
Customer: "We're paying $250,000 a year and we're just not seeing the ROI you promised. Our IT support costs haven't decreased meaningfully. When I present this to the CFO, the numbers don't justify the expense."

Moveworks Rep: "Let's look at your utilization metrics."

Customer: "We've done that analysis. The bottom line is we're not getting enough value for what we're paying. We need to either renegotiate drastically or look at alternatives."
```
**Why this IS a signal:** Customer explicitly states they're not seeing ROI and need to either renegotiate or look at alternatives.
**Reason:** High Cost or ROI Concerns

---

#### Example 7 - Budget Constraints or Cost Reduction
**Transcript:**
```
Customer: "Our company is doing a 20% budget cut across all departments. Every software contract is being reviewed. I'm being asked to identify what we can eliminate or reduce."

Moveworks Rep: "How can we help make sure Moveworks stays in the budget?"

Customer: "I need to cut $500K from my software spend. Moveworks is one of our biggest line items. I'm not saying we're definitely canceling, but it's on the chopping block."
```
**Why this IS a signal:** Customer explicitly states Moveworks is on the chopping block due to budget cuts.
**Reason:** Budget Constraints or Cost Reduction

---

#### Example 8 - Poor Support or Implementation Experience
**Transcript:**
```
Customer: "We've had the same critical issue open for six weeks with no resolution. Our CSM takes three days to respond to emails. This level of support is completely inadequate for what we're paying."

Moveworks Rep: "Let me escalate this to our support leadership."

Customer: "It's too late for escalation. We're already evaluating vendors who provide dedicated support with SLAs that actually mean something."
```
**Why this IS a signal:** Customer explicitly states they're evaluating other vendors due to poor support experience.
**Reason:** Poor Support or Implementation Experience

---

#### Example 9 - Low Employee Adoption or Usage
**Transcript:**
```
Customer: "Our adoption numbers are terrible. Only 15% of employees are actually using the bot regularly. The rest ignore it and go straight to email or phone. We've tried promoting it but people just don't want to use it."

Moveworks Rep: "What feedback are you hearing from employees?"

Customer: "They say it's easier to just call the help desk. At this adoption level, we can't justify the cost. We're considering whether to continue when the contract is up."
```
**Why this IS a signal:** Customer explicitly states they're considering not continuing the contract due to low adoption.
**Reason:** Low Employee Adoption or Usage

---

#### Example 10 - Implementation Difficulties
**Transcript:**
```
Customer: "We're four months into implementation and we're not even halfway done. The complexity of configuring all our workflows is way beyond what we were told during the sales process. Our IT team is drowning."

Moveworks Rep: "Implementation timelines can vary based on complexity."

Customer: "This is beyond 'varying timelines' - this is a disaster. We're seriously considering cutting our losses and going with a simpler solution."
```
**Why this IS a signal:** Customer explicitly states they're considering cutting losses and switching to another solution due to implementation difficulties.
**Reason:** Implementation Difficulties

---

#### Example 11 - Leadership or Stakeholder Change
**Transcript:**
```
Customer: "Our new CIO wants to reevaluate all our AI vendors. She's coming from a company that used ServiceNow Virtual Agent and she's pushing us to do a bake-off comparison."

Moveworks Rep: "We'd be happy to participate in an evaluation."

Customer: "Just being transparent - she's already leaning toward ServiceNow because of her experience there. We're going through the process but I wanted you to know what we're facing."
```
**Why this IS a signal:** Customer explicitly states new leadership is pushing for a competitor platform and already leaning that way.
**Reason:** Leadership or Stakeholder Change

---

#### Example 12 - Competitive Alternative Found
**Transcript:**
```
Customer: "We've been demoing Microsoft Copilot and it integrates natively with our Microsoft 365 environment in ways Moveworks doesn't. Plus it's bundled with our existing licensing so the cost comparison is dramatic."

Moveworks Rep: "What specific capabilities are you seeing that we don't have?"

Customer: "It's not just capabilities - it's cost and integration depth. We're leaning toward making the switch when our contract is up in two months."
```
**Why this IS a signal:** Customer explicitly states they're leaning toward switching to a competitor platform.
**Reason:** Missing Integrations or Features (also could be High Cost or ROI Concerns - choose the dominant theme)

---

### Negative Examples (These are NOT Churn Threat Signals)

#### Example 1 - Feature Request Without Churn Intent
**Transcript:**
```
Customer: "It would be great if Moveworks could integrate with our custom ticketing system. That's on our wishlist for this year."

Moveworks Rep: "Let me check on the roadmap for that integration."

Customer: "No rush - we have a workaround for now. Just something we'd like to see eventually."
```
**Why this is NOT a signal:** Customer mentions wanting a feature but shows no dissatisfaction, urgency, or intent to leave. This is a feature request, not a churn threat.

---

#### Example 2 - Solvable Issue Without Exit Intent
**Transcript:**
```
Customer: "We had a couple of wrong answers from the bot last week. Can you help us understand what happened?"

Moveworks Rep: "Absolutely, let me pull those transcripts."

Customer: "Thanks. Just want to make sure we're training it correctly so this doesn't happen again."
```
**Why this is NOT a signal:** Customer reports an issue but is collaborative and solution-oriented. No indication they're questioning the relationship or considering leaving.

---

#### Example 3 - Normal Business Discussion
**Transcript:**
```
Customer: "We're doing budget planning for next year. Can you send over the renewal pricing and terms?"

Moveworks Rep: "Of course, I'll get that to you this week."

Customer: "Great. We'll review and get back to you with any questions."
```
**Why this is NOT a signal:** Standard renewal discussion with no negative sentiment or indication of reconsidering the relationship.

---

#### Example 4 - Competitive Research Without Intent
**Transcript:**
```
Customer: "I saw an article about ServiceNow's AI capabilities. How does Moveworks compare on those specific features?"

Moveworks Rep: "Happy to walk through our competitive positioning."

Customer: "I just like to stay informed about the market. Want to make sure we're using best practices."
```
**Why this is NOT a signal:** Customer asks about competitors out of general market awareness, not dissatisfaction. No indication they're evaluating alternatives or unhappy.

---

#### Example 5 - Moveworks Team Internal Discussion
**Transcript:**
```
Moveworks CSM: "I'm concerned about the customer's adoption numbers. They're lower than we'd like to see at this stage."

Moveworks Manager: "Let's put together a plan to drive engagement. What resources do they need?"

Moveworks CSM: "I think more training sessions would help. I'll propose that on our next call."
```
**Why this is NOT a signal:** This is internal Moveworks team discussion, not a customer statement. We only flag customer-originated concerns, not Moveworks team observations.

---

#### Example 6 - Resolved Concern
**Transcript:**
```
Customer: "We were frustrated last month about the integration delays, but your team really stepped up. The integration is now live and working great."

Moveworks Rep: "Glad we could get that resolved for you."

Customer: "Yeah, we're in a much better place now. Looking forward to expanding usage to more departments."
```
**Why this is NOT a signal:** Customer mentions past frustration but explicitly states it's resolved and they're moving forward positively. No current churn threat.

---

#### Example 7 - Clarifying Question Without Negative Intent
**Transcript:**
```
Customer: "What's your typical contract term? Are most customers on annual or multi-year agreements?"

Moveworks Rep: "We offer both. Most enterprise customers opt for multi-year."

Customer: "Good to know. Just curious about industry norms."
```
**Why this is NOT a signal:** Customer asks about contract terms as informational question, not as part of considering exit. No dissatisfaction or intent to leave.

---

## Detection Instructions

### Step 1: Identify the Speakers
- Determine who is speaking in each segment
- Identify which statements come from the **customer** (not Moveworks team members)

### Step 2: Customer-Only Detection
- **CRITICAL:** Only analyze statements made BY the customer
- Ignore observations or concerns raised by Moveworks team members
- Example: If a Moveworks CSM says "The customer seems unhappy with adoption," this does NOT count as a signal

### Step 3: Explicit Statement Check
- Look for **direct, unambiguous statements** of:
  - Dissatisfaction with product quality, features, or performance
  - Evaluation of competitor platforms
  - Discussion of contract cancellation or non-renewal
  - Low adoption or usage problems impacting value
- **Do NOT interpret** subtle hints, implied concerns, or vague statements
- **Do NOT infer** intent from neutral questions or standard business discussions

### Step 4: Multi-Speaker Transcript Consideration
- If multiple customer speakers, **any explicit statement** from any customer speaker counts
- Example: If 3 customer employees are in the meeting and one says "We're evaluating alternatives," that's sufficient

### Step 5: Transcript-Level Detection
- Signal applies to the **entire transcript**, not individual lines
- If ANY part of the transcript contains an explicit churn threat statement, flag the transcript
- One clear statement is sufficient - don't require multiple mentions

### Step 6: Classify the Reason
Match the explicit statement to the most appropriate reason code:
1. Poor AI Accuracy or Resolution Rates
2. Missing Integrations or Features
3. Technical or Performance Issues
4. Security or Compliance Concerns
5. High Cost or ROI Concerns
6. Budget Constraints or Cost Reduction
7. Poor Support or Implementation Experience
8. Low Employee Adoption or Usage
9. Implementation Difficulties
10. Leadership or Stakeholder Change

### Step 7: Extract Context
Capture:
- The specific statement(s) that triggered the signal
- Who said it (role/title if mentioned)
- What the specific issue or concern is

---

## Analysis Steps

1. **Read the full transcript** to understand context and speakers
2. **Identify customer speakers** (exclude Moveworks team)
3. **Scan for explicit churn threat statements**:
   - Direct dissatisfaction with product/service
   - Mentions of competitors or alternatives
   - Discussion of cancellation or non-renewal
   - Adoption or value realization problems
4. **Apply EXPLICIT ONLY threshold** - do not interpret hints
5. **If signal found:**
   - Classify the reason code
   - Extract the triggering statement
   - Note the speaker if identifiable
6. **If no explicit statement found:** Mark as no signal, even if tone seems negative

---

## Classification Fields

### Required Fields
- **signal_detected**: true/false
- **reason**: One of the 10 reason codes (if signal detected)
- **confidence**: high/medium/low
  - **high**: Crystal clear, unambiguous churn threat statement
  - **medium**: Explicit but could have multiple interpretations
  - **low**: Borderline explicit (rarely used with EXPLICIT ONLY threshold)

### Optional Context Fields
- **triggering_statement**: The exact quote that triggered the signal
- **speaker_role**: Role/title of the person who made the statement (if mentioned)
- **additional_context**: Any relevant surrounding context

---

## Output Format

### If Signal Detected:
```json
{
  "signal_detected": true,
  "reason": "<reason_code>",
  "confidence": "<high|medium|low>",
  "triggering_statement": "<exact quote from transcript>",
  "speaker_role": "<role if known, else 'Customer'>",
  "additional_context": "<brief relevant context>"
}
```

### If No Signal Detected:
```json
{
  "signal_detected": false,
  "reason": null,
  "confidence": null,
  "notes": "<brief explanation of why no signal was detected>"
}
```

---

## Important Reminders

1. **Customer statements only** - Ignore Moveworks team observations
2. **Explicit only** - Don't interpret or infer intent
3. **Any customer speaker counts** - Multiple people in transcript, any explicit statement triggers
4. **Transcript-level detection** - One clear statement is sufficient
5. **When in doubt, don't flag** - Ambiguous statements don't meet EXPLICIT threshold
6. **Context matters** - Resolved issues or past concerns don't count as current threats

---

## Quality Checks

Before finalizing your analysis, verify:
- ✅ You only analyzed customer statements (not Moveworks team)
- ✅ The triggering statement is explicit and unambiguous
- ✅ You didn't interpret hints or read between lines
- ✅ The reason code accurately reflects the issue
- ✅ The confidence level matches the clarity of the statement
- ✅ You provided the actual triggering quote in your output
