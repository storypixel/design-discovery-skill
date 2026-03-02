---
name: design-discovery
description: Goal-directed design process that derives screens from user goals, not the other way around. Includes user interview mode for gathering requirements through real conversations with the target user (via iMessage, Signal, or email). Use when starting a new app or product, when someone says "let's plan this app," "what should we build," "let's talk to the user," or when a PRD/spec is needed but no design work has happened yet. NOT for visual design, UI polish, or technical architecture — those come after.
---

# Design Discovery

Derive what to build from user goals, not feature lists. Based on Alan Cooper's Goal-Directed Design: **Goals → Scenarios → Requirements → Screens.**

## Two Modes

### Mode 1: Discovery Session
Work through the design process with the product owner. Conversational, one phase at a time.

Activate: "Start design discovery for [project]" or "Continue design discovery for [project]"

### Mode 2: User Interview
Conduct a real conversation with anyone to gather design input. Builds a goal tree based on the person's role, messages them on their preferred channel, adapts questions based on their responses, and tracks coverage until goals are met.

Activate: "Interview [name] as [role] for [project]"

See `references/user-interview.md` for the full interview protocol — goal tree generation, conversation rules, tracking, stop conditions, and output format.

**Important:** First message always requires human approval. Subsequent messages are autonomous but can be overridden.

---

## The Process

### Phase 0: Competitive Teardown (Optional but Recommended)

Before defining goals, understand what already exists.

For each competitor:
- **What they do well** — features, UX patterns, positioning
- **What's bloated** — features that add complexity without value
- **What's missing** — gaps that your user has complained about
- **Their target user** — are they serving the same person or a different one?
- **App Store reviews** — 1-star reviews are a goldmine (real pain points from real users)

Output a **Competitive Landscape** doc:
- Feature matrix (what each app does)
- Bloat list (what to deliberately NOT copy)
- Gap list (opportunities)
- Positioning insight (where you fit that they don't)

Store in Obsidian: `Projects/[Project Name]/Competitive Analysis.md`

### Phase 1: User Goals

Not features. Not tasks. Goals — what does success look like for this person?

Three levels:
- **Life goals** — who do they want to be? ("Someone who manages their OCD, not someone defined by it")
- **Experience goals** — how do they want to feel using this? ("Quick, not like homework")
- **End goals** — what do they need to accomplish? ("Log my ERP exercise and move on")

The end goal is what drives the product. The life and experience goals shape HOW it works.

**Interview questions for this phase:**
- What are you doing now to handle this? Walk me through it.
- What's the most annoying part of how you do it today?
- When you imagine the perfect version, what's different?
- How much time do you want to spend on this? (Seconds? Minutes?)
- What would make you stop using something like this?

**Output:** Goal Statement — "The user wants to [end goal] in a way that feels [experience goal] so they can [life goal]."

### Phase 2: Context Scenarios

Write narrative stories — NOT user stories, not flows, real stories in plain language.

Template: *"[Name] is [context]. They [trigger]. They [action]. They [result]. They feel [emotion]."*

Write scenarios for:
- **Daily use** — the core loop, the thing they do most
- **First use** — they just downloaded it, what happens?
- **Edge case** — worst time to use it (2am anxiety spike, public place, low battery)
- **Return** — they haven't used it in a week, what brings them back?
- **Success** — 3 months in, what does "it's working" look like?

Each scenario reveals requirements. Capture them as they emerge — don't wait for a separate phase.

**Interview questions for this phase:**
- Walk me through the last time you [did the thing]. Where were you? What time?
- What was going on emotionally when you started?
- How long did it take? Was that too long?
- What did you do right after?
- Has there been a time you wanted to do it but didn't? What got in the way?
- If you could snap your fingers and it was done, what would "done" look like?

**Output:** 3-5 context scenarios as short narratives

### Phase 3: Requirements Extraction

Don't brainstorm requirements. **Extract them from the scenarios.**

For each scenario, ask:
- What does this moment DEMAND from the product?
- What would ruin this moment?
- What's the minimum the product needs to do here?

Categorize:
- **Must have** — the scenario breaks without this
- **Should have** — makes the scenario significantly better
- **Won't have (v1)** — explicitly excluded, with reason

**Interview questions for this phase:**
- [Based on a scenario] If you could only do ONE thing in the app, what would it be?
- What would make this feel like too much? Like too complicated?
- Is there anything you'd want to see later? Like after a week, a month?
- Would you ever want to share any of this with anyone? (Therapist, partner?)
- What's the one thing that would make you delete this app?

**Output:** Requirements list derived from scenarios, categorized

### Phase 4: Interaction Framework

Before screens, define the **modes** of the product.

A mode is a state the user is in:
- "Capture mode" — logging something quickly
- "Review mode" — looking back at history
- "Setup mode" — first-time configuration

For each mode:
- What's the user's mindset?
- How do they enter/exit this mode?
- What's the primary action?
- How much attention do they have?

Map how modes connect. This IS your app structure — screens derive from modes.

**Output:** Mode map with transitions

### Phase 5: Screen Derivation

Now — and only now — define screens. Each screen exists because a scenario demanded it and a mode contains it.

For each screen:
- Which scenario does this serve?
- Which mode is the user in?
- What's the ONE primary action?
- What can be removed and the scenario still works?

If a screen can't point to a scenario that needs it, kill it.

**Output:** Screen list with scenario justification

### Phase 6: Design Principles & Experience

Derive from everything above:

**Design Principles** (3-5):
- Opinionated ("Speed over completeness")
- Create tension (the opposite is also reasonable)
- Testable (you can check any design against them)

**Experience Definition:**
- Emotional tone and why
- Pace (fast/slow) and why
- What real-world object is this most like?
- What this must NOT feel like

See `references/design-principles-examples.md` for inspiration.

**Output:** Design principles + experience brief

---

## User Interview Mode

Full protocol in `references/user-interview.md`. Key points:

- Goal tree is generated dynamically based on the person's **role** (end user, domain expert, stakeholder, potential customer)
- One question at a time, follow the thread, match their energy
- Track coverage live, stop when goals are met or fatigue signals appear
- First message requires Sam's approval; rest is autonomous
- Output: structured interview summary with direct quotes, fed into design discovery phases

---

## Final Deliverable

Save to `docs/DESIGN_DISCOVERY.md`:

```markdown
# Design Discovery: [Product Name]

## User Goals
[Goal statement + supporting evidence/quotes]

## Context Scenarios
[3-5 narratives]

## Requirements
[Extracted from scenarios, categorized]

## Interaction Framework
[Modes and transitions]

## Screens
[Derived from scenarios + modes]

## Design Principles
[3-5 principles with rationale]

## Experience Definition
[Tone, pace, physicality, anti-patterns]

## User Research Notes
[Interview quotes, observations, surprises]
```

This document feeds into: PRD → Architecture → UX Spec
