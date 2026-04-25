---
type: reference
created: 2026-04-25
tags: [framework, bloom, pillars, /think, taxonomy]
related:
  - /Users/jneaimi/.claude/skills/think/SKILL.md
  - /Users/jneaimi/vault/knowledge/2026-03-15-blooms-ai-collaboration-framework.md
version: 1.0.0
---
# /think Pillar Taxonomy (v2)

Replaces the flat domain table from v1. The 9 pillars cover the full surface of cognitive collaboration — not just work and code. Each pillar adapts the 6 universal questions to its specific framing while preserving the framework's skeleton.

## How /think uses this file
- **Detection** — match the user's topic against each pillar's "Detection signals" to propose a pillar.
- **Question wording** — when the pillar is confirmed, use that pillar's adapted 6 questions (not the generic versions).
- **Save location** — route the L1 save to the pillar's default vault location.
- **Audit referent** — when explaining L1-L3 outputs, name the external referent the human should check against.

---

## 1. Work / Craft

**Covers:** Building, coding, shipping, and any professional output — features, systems, documents, products.

**Detection signals (words that suggest this pillar):**
- build, ship, code, feature, MVP, refactor, architecture
- product, tool, API, system, deploy, deliverable
- professional, project, sprint, workflow

**Adapted 6 universal questions:**

1. PURPOSE — What problem does this solve, and for whom? Is this fixing something broken, building something new, or replacing something that works but costs too much?
2. RESOURCES — What do you already have (codebase, team, time, budget) vs. what needs to be acquired? What constraints are non-negotiable?
3. SUCCESS — What does done look like? Options: ships to production without incident / measurable user metric improves / team can maintain it in 6 months without you
4. RISKS — What could go wrong?
   - Scope expands past the time and skill available
   - Nobody uses it once built
   - Technical debt from shortcuts outweighs the value
   - A dependency or integration breaks the whole thing
5. SCOPE — What is explicitly in and out of bounds? Options: single component or endpoint / full feature with edge cases / system-level change affecting multiple teams
6. COMMITMENT — How deep are you going? Options: spike or prototype (throw-away) / committed feature with a deadline / long-term architectural bet

**Default save location:** `~/vault/projects/<project-name>/` (use project folder if one exists; otherwise `~/vault/knowledge/learnings/`)

**External referent for L1-L3 audit:** Code review, test results, user metrics, or a colleague who can read the spec cold — not the builder's intuition.

**Worked-example seed:** Deciding whether to refactor the pipeline orchestrator before adding new agents — this pillar surfaces scope, debt trade-offs, and the risk of delaying a useful feature to polish something that works.

---

## 2. Decisions

**Covers:** Choosing between options, go/no-go calls, prioritization, and trade-off analysis — when the primary work is the choice itself.

**Detection signals (words that suggest this pillar):**
- should I, choose, decide, compare, options, trade-offs
- go or no-go, prioritize, which one, evaluate
- stuck, can't decide, thinking through

**Adapted 6 universal questions:**

1. PURPOSE — Are you choosing between known options, deciding whether to proceed at all, or building a framework for a class of recurring decisions?
2. RESOURCES — Do you have the information needed to decide, or is the first step gathering it? Are there people whose input is required before you can commit?
3. SUCCESS — What does a good decision look like here? Options: a clear choice with documented reasoning / alignment across all stakeholders / a reversible test that proves the hypothesis before the full commitment
4. RISKS — What could go wrong with how you decide?
   - Analysis paralysis — researching to avoid deciding
   - Defaulting to the familiar option without examining it
   - Making an irreversible choice in a reversible situation
   - Missing a third option that wasn't on the original list
5. SCOPE — What does this decision govern? Options: this one situation only / this decision plus its downstream dependencies / a reusable decision framework for cases like this
6. COMMITMENT — What stakes are attached? Options: low-stakes, easily reversed / significant — affects the next 3-6 months / strategic — locks in a direction for a year or more

**Default save location:** `~/vault/knowledge/decisions/`

**External referent for L1-L3 audit:** The decision record itself, reviewed in 90 days against what actually happened. A trusted person who was not in the room when the decision was made.

**Worked-example seed:** Deciding whether to build a custom CRM or use an off-the-shelf tool — this pillar surfaces the real criteria (control vs. speed), the reversibility window, and the sunk-cost trap of work already started.

---

## 3. Money

**Covers:** Spending, investing, pricing, deals, financial commitments, and any question where money is the primary object of evaluation.

**Detection signals (words that suggest this pillar):**
- cost, spend, invest, price, budget, deal, afford
- subscription, contract, salary, revenue, profit
- financial, money, cash, return, ROI, worth it

**Adapted 6 universal questions:**

1. PURPOSE — Is this money being allocated toward a goal you've explicitly defined, or is this a reactive spend triggered by opportunity or social pressure?
2. RESOURCES — What is the actual number available (not the comfortable number)? What is the opportunity cost — what else could this same money do?
3. SUCCESS — What does this money need to produce? Options: a measurable financial return in a defined timeframe / a quality-of-life improvement you'd pay that price again / reduced risk that has a dollar value attached
4. RISKS — What could go wrong with this financial move?
   - Lifestyle creep without any actual joy uplift
   - Over-saving against goals you don't actually have anymore
   - Sunk-cost on a deal or investment that has already gone south
   - Optimizing the tax or the headline number instead of the life outcome
5. SCOPE — What is the boundary of this commitment? Options: one-time transaction with no ongoing obligation / recurring cost that compounds over time / a structural change to income or expenses
6. COMMITMENT — How locked in does this get? Options: low-stakes, reversible within 30 days / moderate — unwinding costs something / locked — exit costs are high or the money is gone

**Default save location:** `~/vault/knowledge/decisions/`

**External referent for L1-L3 audit:** Actual bank statements, a financial advisor, or a partner who shares financial outcomes — not the narrative you tell yourself about money.

**Worked-example seed:** Evaluating whether to move from a monthly SaaS subscription to an annual commitment across 6 tools — this pillar surfaces the real vs. felt savings, the cashflow impact, and whether the tools will still be used in 12 months.

---

## 4. Health

**Covers:** Sleep, fitness, eating, mental load, medical decisions, and any question where the body or mental state is the primary subject.

**Detection signals (words that suggest this pillar):**
- sleep, tired, energy, exercise, diet, eating, weight
- stress, anxiety, burnout, mental load, overwhelmed
- doctor, symptoms, medication, recovery, pain, health

**Adapted 6 universal questions:**

1. PURPOSE — Are you trying to fix something that's broken, build a sustainable baseline, or optimize something that's already functional?
2. RESOURCES — What is your current actual capacity (time, energy, access to facilities or professionals)? What constraints are real vs. assumed?
3. SUCCESS — How will you know this is working? Options: a specific observable outcome (sleep hours, lab result, weight, energy level) / the absence of a symptom you're currently living with / a habit maintained without willpower for 30+ days
4. RISKS — What could go wrong with this health approach?
   - Optimization theater — looks like progress, doesn't actually improve health
   - Overcorrection causing burnout or injury before any benefit lands
   - Ignoring a symptom that needs a professional, not a protocol
   - All-or-nothing trap — missing one day means the whole thing collapses
5. SCOPE — What is the intervention limited to? Options: single variable changed (just sleep, just diet) / integrated change across 2-3 interconnected factors / full lifestyle restructure
6. COMMITMENT — What level of behavior change is required? Options: low friction — add one habit or remove one thing / moderate — requires scheduling and some sacrifice / high — restructures a meaningful part of daily life

**Default save location:** `~/vault/knowledge/health/`

**External referent for L1-L3 audit:** Lab results, observable outcomes that others can verify, a doctor's assessment, or wearable data — not how you feel about your health behaviors.

**Worked-example seed:** Deciding whether to fix a broken sleep schedule by adjusting wake time alone or by restructuring the full evening routine — this pillar surfaces the minimal-viable change, the overcorrection risk, and what success looks like in measurable terms.

---

## 5. Relationships

**Covers:** Partner, family, friends, professional connections — any question where the primary subject is how people relate to each other.

**Detection signals (words that suggest this pillar):**
- partner, spouse, family, friend, colleague, conflict
- conversation, boundary, communication, trust, repair
- relationship, connection, dynamic, tension, estrangement

**Adapted 6 universal questions:**

1. PURPOSE — Are you trying to repair something broken, deepen something that's surface level, or resolve a specific tension before it compounds?
2. RESOURCES — What have you already tried? What does each person in this relationship actually bring — and what are you asking for that they may not be able to give?
3. SUCCESS — What does a better state look like? Options: one hard conversation that clears a backlog of unsaid things / a sustained shift in how you interact over weeks / the relationship becoming something it has never been before
4. RISKS — What could go wrong with how you approach this?
   - Saying the easy thing instead of the true thing
   - Avoiding the hard conversation until it becomes a rupture
   - Drift — letting the relationship coast and calling it stability
   - Confusing intensity or busyness with actual closeness
5. SCOPE — What is the focus of this work? Options: one specific issue or conversation / the pattern underneath multiple recent friction points / the whole relationship and where it is going
6. COMMITMENT — How much of yourself are you willing to put into this? Options: low — a single gesture or message / moderate — sustained attention over weeks or months / high — structural change in how you show up, possibly including professional support

**Default save location:** `~/vault/knowledge/relationships/`

**External referent for L1-L3 audit:** The other person's actual words and behavior, not your interpretation of them. A third party (therapist, trusted mutual friend) who knows both sides.

**Worked-example seed:** Thinking through whether a friendship has drifted past saving or just needs one honest conversation — this pillar surfaces the pattern vs. the incident, the commitment asymmetry, and what the person actually wants from you.

---

## 6. Learning

**Covers:** New skills, deep dives, deliberate practice, formal study, and any question where the goal is acquiring knowledge or capability.

**Detection signals (words that suggest this pillar):**
- learn, study, understand, master, course, skill
- practice, read, research, deep dive, get better at
- curious about, how does X work, want to know

**Adapted 6 universal questions:**

1. PURPOSE — Are you learning to be able to do something specific, to understand something more deeply, or to explore a domain you don't yet know enough about to know what matters?
2. RESOURCES — How much time can you realistically dedicate? Do you learn better through doing, reading, or conversation? What access do you have (courses, mentors, practice environments)?
3. SUCCESS — How will you know you've learned it? Options: you can do the thing without looking it up / you can explain it to someone with no background / you have shipped something real using the new skill
4. RISKS — What could go wrong with this learning approach?
   - Tutorial hell — consuming without ever producing
   - Shallow breadth that never reaches working depth in anything
   - Learning the theory while avoiding the uncomfortable practice
   - Stopping at the first plateau instead of pushing through it
5. SCOPE — What is the learning bounded by? Options: one specific skill or concept with a clear endpoint / a domain with enough depth to take months / a full field you intend to develop a professional edge in
6. COMMITMENT — What does this learning require of your schedule? Options: light — 30-60 minutes per week, fits in existing time / moderate — requires carving out dedicated blocks / heavy — restructures priorities for a season

**Default save location:** `~/vault/knowledge/learnings/`

**External referent for L1-L3 audit:** A real task or project that requires the skill — not a self-assessment. The gap between what you thought you knew and what a practice attempt reveals.

**Worked-example seed:** Deciding how to actually learn Arabic beyond vocabulary apps — this pillar surfaces the production vs. consumption gap, the need for a practice environment with real feedback, and what a meaningful milestone looks like.

---

## 7. Identity / Direction

**Covers:** Values clarification, long bets on who you want to be, career direction, and any question where the self is the primary subject.

**Detection signals (words that suggest this pillar):**
- who I am, values, direction, purpose, meaning, calling
- career change, pivot, next chapter, what I want
- drift, lost, misaligned, not myself, what matters

**Adapted 6 universal questions:**

1. PURPOSE — Are you recalibrating after drift, making a deliberate long bet on a new direction, or examining whether current commitments still reflect who you actually are?
2. RESOURCES — What evidence do you have about yourself — past choices, things you've returned to without being told to, feedback from people who know you well? What assumptions about yourself might be outdated?
3. SUCCESS — What does alignment feel like in concrete terms? Options: a clear sentence you can say when someone asks what you're about / choices that stop requiring justification / a five-year picture you'd actually be glad to live in
4. RISKS — What traps does this kind of thinking fall into?
   - Optimizing for someone else's metric (prestige, income, approval) instead of your own
   - Defaulting to the current path because deciding feels harder than drifting
   - Drift — months pass with no realignment and the window closes
   - Sunk-cost identity — this is who I've been, so it must be who I am
5. SCOPE — What is the realignment covering? Options: one specific role or commitment being examined / a cluster of interconnected choices (work, location, relationships) / the full picture of how you want to spend your attention over the next decade
6. COMMITMENT — What kind of change are you willing to act on? Options: reflection only — no immediate change, just clearer sight / moderate — one concrete commitment adjusted / deep — structural change in how your time and energy are organized

**Default save location:** `~/vault/knowledge/identity/`

**External referent for L1-L3 audit:** Your own past statements and patterns — what you've actually chosen when no one was watching. A person who has known you long enough to notice the gap between what you say you value and what you do.

**Worked-example seed:** Thinking through whether a successful professional track still reflects what you want, or whether it's a path you boarded years ago and never re-examined — this pillar surfaces the sunk-cost identity trap and what a concrete re-bet would require.

---

## 8. Time / Energy

**Covers:** Calendars, routines, priorities, deciding what to drop, and any question where the primary constraint is attention, hours, or sustainable output.

**Detection signals (words that suggest this pillar):**
- too much, overwhelmed, calendar, schedule, routine
- priorities, drop, cut, say no, time management
- energy, capacity, pace, sustainable, burnout, rest

**Adapted 6 universal questions:**

1. PURPOSE — Are you trying to reclaim capacity from commitments that have grown past what you agreed to, redesign a routine that's no longer working, or make a one-time prioritization call about what gets your time this season?
2. RESOURCES — What is your actual available time in a week, accounting for non-negotiables? What is your real energy curve (when are you sharp vs. depleted)?
3. SUCCESS — What does a well-structured period look like? Options: the most important thing gets protected time and happens reliably / the calendar reflects your actual priorities, not the loudest requests / you end the week with enough reserve to feel like a person, not a task processor
4. RISKS — What goes wrong with time and energy management?
   - Optimizing the calendar while leaving the root cause (too many commitments) untouched
   - Protecting low-value tasks that feel urgent and cutting high-value ones that feel optional
   - Redesigning the system instead of doing the hard work of saying no
   - Rest that doesn't actually restore — activity that looks like recovery but isn't
5. SCOPE — What is being restructured? Options: one recurring time block or commitment / the weekly rhythm as a whole / a longer season (quarter or year) and what it is organized around
6. COMMITMENT — How much of the current structure are you willing to change? Options: light — add one protection or remove one obligation / moderate — redesign a meaningful portion of the week / deep — restructure the season and renegotiate external commitments

**Default save location:** `~/vault/knowledge/time-energy/`

**External referent for L1-L3 audit:** A calendar audit against how time was actually spent (not intended), energy logs if they exist, or a partner or colleague who sees your week from the outside.

**Worked-example seed:** Deciding whether to drop a standing commitment that has become draining rather than energizing — this pillar surfaces the identity attachment underneath the calendar entry, what the freed capacity would actually go to, and what saying no would cost relationally.

---

## 9. Faith / Meaning

**Covers:** Spiritual direction, principles, what matters at depth, the questions underneath the questions — any topic where the frame is not practical but existential.

**Detection signals (words that suggest this pillar):**
- faith, God, prayer, spiritual, religion, meaning
- why does this matter, purpose of life, what's the point
- values, principles, conscience, grief, mortality, legacy

**Adapted 6 universal questions:**

1. PURPOSE — Are you examining a belief or practice that has started to feel hollow, seeking to deepen something already present, or holding a question that doesn't resolve into a decision but still needs to be sat with?
2. RESOURCES — What traditions, texts, communities, or relationships have shaped your beliefs? What have you found trustworthy? What do you bring to this question that is yours alone?
3. SUCCESS — What does clarity or growth look like here? Options: a practice resumed or begun that you can sustain / a belief examined honestly and either held more deliberately or released / a question that stops producing anxiety even if it remains open
4. RISKS — What goes wrong in this territory?
   - Substituting intellectual exploration for actual practice or change
   - Using spiritual language to avoid a concrete decision that is really just hard
   - Letting a community's answers overwrite the personal examination
   - Treating certainty as the goal when the question may be permanent
5. SCOPE — What is the inquiry covering? Options: one specific practice or belief being examined / a season of intentional deepening within an existing tradition / a fundamental re-examination of what you hold
6. COMMITMENT — What kind of engagement does this require? Options: reflection — thinking and reading without structural change / moderate — regular practice or community engagement / deep — a deliberate restructuring of how faith or meaning-making is woven into daily life

**Default save location:** `~/vault/knowledge/faith-meaning/`

**External referent for L1-L3 audit:** The texture of your actual daily life — not your beliefs about your beliefs. Trusted people from within your tradition, or those who hold different ones with integrity.

**Worked-example seed:** Examining whether a religious practice has become habit without meaning or whether it needs to be rebuilt rather than abandoned — this pillar surfaces the difference between form and substance, what the practice was originally for, and what an honest re-commitment would look like.

---

## Cross-pillar usage

Some /think sessions span pillars (e.g., a career pivot is Identity + Money + Time/Energy). When this happens:

- The PRIMARY pillar drives question wording and save location
- SECONDARY pillars contribute risk options (multi-select)
- Save the session under the primary pillar with cross-references to the others

## Tracking pillar balance

The `/think pillars` subcommand reads saved sessions from each pillar's default save location and reports which pillars are getting attention vs. neglected. The framework is universal in design; the pillar tracker keeps the human's actual usage from collapsing onto one pillar (the v1 problem — 7 of 14 sessions were Product/Feature).
