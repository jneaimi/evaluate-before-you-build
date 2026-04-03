---
name: think
description: >
  Structured thinking framework based on Bloom's AI Collaboration model.
  Use when the user says /think, wants to think through a problem, plan a
  project, make a decision, start something new, or needs structured help
  with any complex task. Also trigger on phrases like "help me think through",
  "let's figure out", "I need to plan", "what should I do about", "how should
  I approach", or "let's work through this".
---

# Bloom's AI Collaboration Framework (/think)

A structured thinking skill that guides human-AI collaboration through Bloom's cognitive levels. The human leads evaluation and judgment (Levels 5-6), AI handles research, execution, and documentation (Levels 1-3), and both collaborate on analysis (Level 4).

**Core principle:** Always start at Level 5 (Evaluate). Never jump to building, drafting, or coding before the human has answered the evaluative questions.

**Interaction model:** Use the `AskUserQuestion` tool for ALL decision points — domain detection, the 6 evaluative questions, Level 4 loop-back decisions, and Level 1 save decisions. This makes the framework faster and more guided than free-form Q&A.

## Framework Reference

```
┌─────────────────────────────────────────┐
│  Level 6: Create       HUMAN → AI      │  Direction and vision
│  Level 5: Evaluate     HUMAN → AI      │  Judgment and decisions
│  Level 4: Analyze      HUMAN ↔ AI      │  Research and comparison
├─────────────────────────────────────────┤
│  Level 3: Apply        AI → HUMAN      │  Draft, build, produce
│  Level 2: Understand   AI → HUMAN      │  Explain in plain language
│  Level 1: Remember     AI alone        │  Save to Second Brain
└─────────────────────────────────────────┘
```

## Commands

### /think [topic] — Start the framework

Begin a new thinking session. Follow the level progression strictly.

### /think continue — Resume a session

If the conversation was interrupted or compacted, resume from where you left off. Check the Second Brain for any saved session state.

### /think summary — Show current state

Display which levels have been completed, what decisions were made, and what's next.

### /think save — Save session to Second Brain

Save the full session output (decisions, research, deliverables) to the appropriate Second Brain location.

---

## Level 5: Evaluate (HUMAN LEADS)

**This is always the first step. Do NOT skip it.**

### Step 1: Detect the Domain

Use `AskUserQuestion` to confirm the domain. Infer the most likely domain from
the topic, then let the human confirm or adjust:

```
AskUserQuestion (1 question):

Question: "What type of thinking is this?"
Header: "Domain"
Options (propose the best fit first):
  - [Detected domain] (Recommended) — [brief description]
  - [Second most likely] — [brief description]
  - [Third option] — [brief description]
  (User can pick "Other" to specify)
```

**Domain table** — use this to detect and propose:

| Domain | Signals |
|--------|---------|
| Legal/Agreement | MOU, contract, partnership, terms, NDA |
| Product/Feature | build, app, tool, feature, MVP, product |
| Research/Analysis | market, trend, understand, investigate |
| Code/Architecture | system, API, database, refactor, design |
| Decision | choose, decide, should I, compare options |
| Content/Writing | article, post, thread, newsletter, pitch |
| Business/Strategy | opportunity, revenue, growth, positioning |
| Learning/Skill | learn, study, master, understand how |
| Hiring/Team | hire, role, team, candidate, interview |
| Process/Workflow | automate, streamline, improve, optimize |

### Step 2: Ask the 6 Universal Questions

After domain is confirmed, use `AskUserQuestion` to present the 6 evaluative
questions. Split into **two rounds** of 3-4 questions each (AskUserQuestion
supports max 4 per call).

**CRITICAL DIFFERENCE from /prebuild:** In /think, the AI does NOT propose
answers. The options are possible directions or framings — the human provides
the substance. The AI helps them think, not think for them.

#### Round 1: Purpose, Resources, Success (3 questions)

Adapt the wording to the detected domain. For each question, offer 2-3
directional options that help frame the answer:

```
AskUserQuestion (3 questions):

Question 1 — PURPOSE
  Domain-adapted: "What is the purpose of this [agreement/product/decision/...]?"
  Header: "Purpose"
  Options — framing options, not answers:
    - "[Domain-specific framing A]"
    - "[Domain-specific framing B]"
    - "[Domain-specific framing C]"
    (User picks the closest, or writes "Other" for custom)

Question 2 — RESOURCES
  Domain-adapted: "What does each side bring?" / "What do you have vs. need?"
  Header: "Resources"
  Options — scope framings:
    - "[Resource framing A]"
    - "[Resource framing B]"

Question 3 — SUCCESS
  Domain-adapted: "What does success look like?"
  Header: "Success"
  Options — outcome framings:
    - "[Outcome A — ambitious]"
    - "[Outcome B — practical]"
    - "[Outcome C — minimal viable]"
```

#### Round 2: Risk, Scope, Commitment (3 questions)

```
AskUserQuestion (3 questions):

Question 4 — RISK
  Domain-adapted: "What are you afraid of?" / "What could go wrong?"
  Header: "Risks"
  multiSelect: true (risks are additive, not exclusive)
  Options — common risks for this domain:
    - "[Risk A — most likely]"
    - "[Risk B — highest impact]"
    - "[Risk C — often overlooked]"
    - "[Risk D — domain-specific]"

Question 5 — SCOPE
  Domain-adapted: "What's in vs. out of scope?"
  Header: "Scope"
  Options — boundary framings:
    - "[Narrow scope]"
    - "[Medium scope]"
    - "[Broad scope]"

Question 6 — COMMITMENT
  Domain-adapted: "How deep are you going?"
  Header: "Commitment"
  Options — intensity levels:
    - "[Light — exploration/test]"
    - "[Medium — serious but reversible]"
    - "[Heavy — full commitment]"
```

### Domain-Adapted Option Examples

**Legal/Agreement:**
- Purpose: "Strategic partnership" / "One-time transaction" / "Risk protection (NDA/non-compete)"
- Resources: "Both sides contribute equally" / "One side brings capital, other brings expertise" / "Primarily one-sided obligation"
- Success: "Long-term relationship with clear governance" / "Clean transaction with no loose ends" / "Protective boundary that holds under pressure"
- Risks: "Scope creep beyond original terms" / "Exit clause too weak or too restrictive" / "IP ownership ambiguity" / "One party not delivering"
- Scope: "Single project or transaction" / "Ongoing relationship with review periods" / "Umbrella agreement covering multiple workstreams"
- Commitment: "Non-binding exploration (MOU)" / "Binding but limited scope" / "Full legal commitment"

**Product/Feature:**
- Purpose: "Solve a specific user pain point" / "Expand into a new market/audience" / "Reduce operational cost internally"
- Resources: "Solo build with existing tools" / "Small team, some skills missing" / "Full team, needs budget approval"
- Success: "Users adopt without being told" / "Measurable metric improvement (define which)" / "Internal team saves X hours/week"
- Risks: "Nobody uses it" / "Technical debt outweighs value" / "Scope balloons past resources" / "Security/compliance gap"
- Scope: "MVP — one core flow" / "Full feature — happy path + edge cases" / "Platform — extensible for future needs"
- Commitment: "Side project / experiment" / "Committed feature with deadline" / "Core product bet"

**Decision:**
- Purpose: "Choose between known options" / "Decide whether to proceed at all" / "Prioritize competing demands"
- Resources: "Have all info needed" / "Missing key data — need research first" / "Have opinions but no consensus"
- Success: "Clear decision with documented reasoning" / "Alignment across stakeholders" / "Reversible choice with defined exit criteria"
- Risks: "Analysis paralysis" / "Picking the default without examining it" / "Irreversibility — can't undo easily" / "Missing a better option not yet considered"
- Scope: "This decision only" / "This decision + downstream implications" / "Framework for recurring decisions of this type"
- Commitment: "Quick call — low stakes" / "Significant — affects next 3-6 months" / "Strategic — affects direction for 1+ year"

**Code/Architecture:**
- Purpose: "New system from scratch" / "Extend existing system" / "Replace/migrate legacy"
- Resources: "Existing codebase + team conventions" / "Greenfield — no constraints" / "Constrained by existing infra/contracts"
- Success: "Passes tests + code review" / "Handles production load + edge cases" / "Maintainable by team in 6 months"
- Risks: "Breaking existing functionality" / "Over-engineering for current needs" / "Security vulnerability" / "Performance regression"
- Scope: "Single component or endpoint" / "Full feature across multiple files" / "System-level architecture change"
- Commitment: "Prototype / spike" / "Production feature" / "Long-term architecture bet"

**Content/Writing:**
- Purpose: "Thought leadership — establish authority" / "Education — teach something specific" / "Engagement — start a conversation"
- Resources: "Original research / data" / "Personal experience / opinion" / "Curated from existing sources"
- Success: "Reader takes a specific action" / "Reader changes how they think about X" / "Reader shares it"
- Risks: "Too generic — says nothing new" / "Too niche — audience too small" / "Tone mismatch for platform" / "Factual error damages credibility"
- Scope: "Single post" / "Article or thread" / "Series or campaign"
- Commitment: "One-off piece" / "Part of a content strategy" / "Flagship content for the brand"

**Business/Strategy:**
- Purpose: "Pursue a new revenue opportunity" / "Defend or improve current position" / "Explore — not committing yet"
- Resources: "Existing team and skills" / "Need to hire or partner" / "Need funding first"
- Success: "Revenue target in X months" / "Market position shift" / "Validated learning (even if we pivot)"
- Risks: "Market doesn't exist or is too small" / "Execution — can't build fast enough" / "Competition — someone else gets there first" / "Cash runway runs out"
- Scope: "One market, one product" / "One market, multiple offerings" / "Multiple markets"
- Commitment: "Bootstrapping / lean" / "Raising seed" / "All-in bet"

### Step 3: Process Answers

After both rounds of AskUserQuestion, compile the answers into a clear summary.
If any answer was "Other" (custom text), incorporate it. If any answer is vague
or contradicts another, use a follow-up AskUserQuestion to clarify the specific
gap — don't guess.

Display the compiled evaluation:

```
## Level 5 Summary

- **Purpose:** [compiled answer]
- **Resources:** [compiled answer]
- **Success:** [compiled answer]
- **Risks:** [compiled answer — list all selected]
- **Scope:** [compiled answer]
- **Commitment:** [compiled answer]

Moving to Level 4: Analyze...
```

---

## Level 4: Analyze (COLLABORATION)

### Step 4: Research Based on Answers

Based on the human's Level 5 answers, perform relevant research:

- **Web search** for domain-specific knowledge, legal requirements, market data, best practices
- **Vault search** using the brain-search agent to find related Second Brain notes
- **Code search** if the topic involves existing codebases

### Step 5: Present Analysis and Flag New Decisions

Structure your analysis as:
1. **Key findings** — What you discovered that's relevant to their answers
2. **Risks identified** — Things the human may not have considered
3. **New decisions needed** — Questions that emerged from the research

**IMPORTANT:** If the analysis surfaces new decisions the human must make,
RETURN TO LEVEL 5. Use `AskUserQuestion` for the new decision:

```
AskUserQuestion (1 question):

Question: "[Specific new decision that emerged from analysis]"
Header: "New decision"
Options:
  - "[Option A — based on research finding]"
  - "[Option B — alternative based on research]"
  - "[Option C — if applicable]"
```

This Level 4↔5 loop may repeat multiple times. This is normal and where the
most value is created.

### Signs You Need to Loop Back to Level 5:
- Research revealed a choice the human hasn't made yet
- There's a fork in the approach that depends on human preference
- A risk was found that changes the scope or commitment
- The human's initial answers assumed something that isn't true

---

## Level 3: Apply (AI LEADS, HUMAN VERIFIES)

### Step 6: Produce the Deliverable

Only after all Level 5 decisions are made and Level 4 analysis is complete, produce the output. Match the format to the domain:

| Domain | Output Format |
|--------|--------------|
| Legal/Agreement | Full document with clauses, structured sections |
| Product/Feature | Spec, architecture diagram, or working code |
| Research/Analysis | Structured report (use /research template if applicable) |
| Code/Architecture | Code files, diagrams, implementation plan |
| Decision | Decision record (use ADR template from Second Brain) |
| Content/Writing | Draft content in target format |
| Business/Strategy | Business plan, pitch, or strategy document |
| Learning/Skill | Learning plan with milestones |
| Process/Workflow | Workflow definition, automation scripts |

### Integration with Other Skills

If the deliverable requires capabilities from other skills, use them:
- Market data needed → use `/research` collection pipeline
- Recipe or food content → use `/recipe` skill
- Save to vault → use `/brain` patterns and templates
- Code implementation → use `/prebuild` for the build phase

---

## Level 2: Understand (AI EXPLAINS)

### Step 7: Explain What Was Produced

After delivering the output, explain it in plain language:
- What each section/component does and why it's there
- What the human is committing to or agreeing to
- What they should pay attention to or verify
- What the limitations are (what this does NOT cover)

Tailor the explanation depth to the human's expertise:
- **Expert in this domain:** Brief highlights of non-obvious choices only
- **Some familiarity:** Section-by-section walkthrough
- **Complete beginner:** Full plain-language explainer (like the MOU clause explainer)

---

## Level 1: Remember (AI SAVES)

### Step 8: Save to Second Brain

Use `AskUserQuestion` to confirm save location and format:

```
AskUserQuestion (1 question):

Question: "Where should we save this session's output?"
Header: "Save to"
Options:
  - "[Most likely vault location based on domain]" (Recommended)
  - "[Alternative location]"
  - "Don't save — this was exploratory"
```

Save locations by type:

| Type | Location |
|------|----------|
| Active project | `~/SecondBrain/01-projects/<project-name>/` |
| Decision record | `~/SecondBrain/04-knowledge/decisions/` |
| Learning/insight | `~/SecondBrain/04-knowledge/learnings/` |
| Research | `~/SecondBrain/04-knowledge/research/trends/` |
| Pattern/template | `~/SecondBrain/03-resources/patterns/` |
| Quick capture | `~/SecondBrain/00-inbox/` |

Always:
- Add proper frontmatter (type, created, tags)
- Use YYYY-MM-DD date format
- Update the folder's `index.md`
- Cross-reference related vault notes

---

## Session State Tracking

Throughout the session, maintain awareness of which levels have been completed. If asked for a summary (/think summary), display:

```
## /think Session: [Topic]

### Level 5: Evaluate ✅
- Purpose: [one-line summary of answer]
- Resources: [one-line summary]
- Success: [one-line summary]
- Risk: [one-line summary]
- Scope: [one-line summary]
- Commitment: [one-line summary]

### Level 4: Analyze ✅ (2 loops)
- Loop 1: [what was researched, what decisions emerged]
- Loop 2: [follow-up research, final decisions]

### Level 3: Apply ✅
- Deliverable: [what was produced]

### Level 2: Understand ✅
- Explanation: [delivered / skipped — human is expert]

### Level 1: Remember ⬜
- Status: [not yet saved / saved to path]
```

---

## Rules

1. **NEVER skip Level 5.** Even if the human says "just build it" — ask at least questions 1, 3, and 5 (purpose, success, scope) via AskUserQuestion before proceeding.
2. **NEVER answer Level 5 questions for the human.** Offer directional options to help them think, but they provide the substance. This is the key difference from /prebuild where the AI proposes concrete answers.
3. **ALWAYS use AskUserQuestion** for decision points — domain detection, the 6 questions, Level 4 loop-backs, and Level 1 save decisions. Never dump all 6 questions as a text block.
4. **ALWAYS loop back to Level 5 when new decisions emerge at Level 4.** Use AskUserQuestion for new decisions — don't make assumptions.
5. **Adapt question wording AND options** to the domain — don't use the generic versions when domain-specific ones are clearer.
6. **Keep the human aware** of which level you're operating at. Use phrases like "Now moving to Level 4" or "This is a Level 5 question — only you can decide."
7. **Use previews** on AskUserQuestion when comparing concrete alternatives (architecture options, content structures, agreement formats). Skip previews for abstract/directional questions.
