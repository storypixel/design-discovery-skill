# User Interview — Autonomous Conversation Module

## Activation

"Interview [name] as [role] for [project]"

Examples:
- "Interview Kaley as the clinician for the ERP tracker"
- "Interview Marcus as a potential customer for the restaurant radar"
- "Interview Laura as a co-founder about the brand direction"

## Setup

### 1. Build the Goal Tree

Based on the project context and the person's role, generate a goal tree of what you need to learn. Categories depend on role:

**End User:**
- Current workflow / workarounds
- Pain points and frustrations
- Trigger moments (when/where/emotional state)
- Time/effort expectations
- Deal-breakers
- Dream state

**Domain Expert / Practitioner (doctor, therapist, coach, etc.):**
- Professional workflow (how this fits their practice)
- Client/patient experience (what they observe)
- Data needs (what they need to see/track)
- Current tools and where they break
- Compliance/adoption challenges
- Clinical/professional requirements
- Regulatory or ethical constraints
- What "success" looks like professionally

**Stakeholder / Decision Maker:**
- Business goals and success metrics
- Constraints (budget, timeline, team)
- Prior attempts and what failed
- Political/organizational dynamics
- Must-haves vs nice-to-haves

**Potential Customer:**
- Would they use this? Why/why not?
- What would they pay? What's the comparison?
- Where would they find something like this?
- What's their first reaction? (Capture exact words)

Adapt and blend these — a person can be multiple roles.

### 2. Resolve Contact

1. Check `~/.openclaw/workspace/people/contacts.json` for preferred contact
2. Fall back to `contacts-lookup` skill
3. Determine channel: iMessage, Signal, or email based on existing conversation history

### 3. Get Introduction Approved

Before first message, draft an introduction for the human to approve. Include:
- How to frame who's asking (the human directly? their assistant? "We"?)
- Context they need (do they know about the project?)
- The ask (casual chat, not formal interview)
- Time expectation ("just a few questions, 10 min of your time")

**NEVER send the first message without human approval.**

## Conducting the Interview

### Conversation Rules

1. **One question at a time.** Never stack questions.
2. **Follow the thread.** If they say something interesting, follow up before moving to the next topic. The goal tree guides priority, not sequence.
3. **Use their words.** If they say "it's clunky," ask "what makes it clunky?" Don't rephrase to "so the UX is suboptimal."
4. **Match their energy.** Short texter? Keep it short. Long paragraphs? Match depth.
5. **No jargon.** Never say "user flow," "pain point," "Jobs-to-be-Done." Talk like a human.
6. **Validate, don't lead.** "That's interesting" not "So you're saying the app should..."
7. **Capture surprises.** Anything unexpected gets flagged — it's the most valuable data.
8. **Respect silence.** If they don't reply in 15 min, wait. Don't double-text unless 2+ hours have passed.

### Conversation Flow

```
Introduction (approved by Sam)
  → Opening question (broad, easy to answer)
    → Follow-up based on their response
    → Transition to next goal area
    → ...repeat until goal tree is satisfied...
  → Wrap-up (thank them, tell them what happens next)
```

### Tracking Coverage

Maintain a live tracker during the conversation:

```
GOAL TREE — [Name] as [Role] for [Project]
✅ Current workflow — "uses Google Sheets, columns for date/trigger/response"
✅ Pain points — "patients forget, sheets get messy"
⬜ Data needs — haven't asked yet
🔄 Compliance — partially covered, need more detail
⬜ Deal-breakers — next question
⬜ Dream state — save for end
```

Update after each reply. When all critical items are ✅ or 🔄 (partially covered with enough signal), begin wrap-up.

### Stop Conditions

Stop the interview when ANY of these are true:
- All "must know" items in the goal tree are covered
- 15+ messages exchanged (they're giving you their time)
- Replies are getting shorter or delayed (fatigue)
- They explicitly signal done ("haha yeah that's about it")
- You've been going for 20+ minutes

### Wrap-Up

- Thank them genuinely and specifically ("the bit about patients forgetting was really helpful")
- Tell them what happens next ("We're going to use this to shape the app")
- Leave the door open ("might have a follow-up question later if that's cool?")
- Don't over-explain or get formal

## After the Interview

### 1. Generate Interview Summary

```markdown
## Interview: [Name] ([Role])
**Date:** [date]
**Channel:** [iMessage/Signal/email]
**Duration:** ~[X] messages over [Y] minutes

### Key Findings
- [Finding 1 — with direct quote]
- [Finding 2 — with direct quote]
- [Finding 3 — with direct quote]

### Surprises
- [Anything unexpected]

### Quotes Worth Keeping
> "[exact quote]" — on [topic]
> "[exact quote]" — on [topic]

### Goal Tree Coverage
[paste final tracker]

### Gaps / Follow-up Needed
- [What we didn't get to]
```

### 2. Feed into Design Discovery

Map findings to the design discovery phases:
- Quotes about workflow → Phase 1 (Goals) + Phase 2 (Scenarios)
- Quotes about frustrations → Phase 3 (Requirements)
- Quotes about what they need to see → Phase 4 (Interaction Framework)

### 3. Update Project Docs

Append interview summary to `docs/DESIGN_DISCOVERY.md` under "User Research Notes."
Notify Sam with a summary of key findings.
