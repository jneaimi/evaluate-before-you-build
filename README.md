# Evaluate Before You Build

A structured thinking framework for disciplined AI-assisted coding. Two Claude Code skills that ensure you think before you prompt — closing the gap between "it works" and "it holds."

## The Problem

AI coding assistants generate working code fast. But "works" and "holds in production" are different things. The gap isn't technical — it's cognitive. Nobody asked the right questions before the first prompt.

## The Framework

**Evaluate Before You Build** is based on Bloom's AI Collaboration model. The human leads evaluation and judgment. The AI handles research and execution. Both collaborate on analysis.

```
  Level 6: Create       HUMAN leads     Direction and vision
  Level 5: Evaluate     HUMAN leads     Judgment and decisions
  Level 4: Analyze      COLLABORATE     Research and comparison
  ─────────────────────────────────────────────────────────
  Level 3: Apply        AI leads        Draft, build, produce
  Level 2: Understand   AI leads        Explain in plain language
  Level 1: Remember     AI alone        Save and document
```

The key insight: most vibe coding starts at Level 3 (Apply). Production-ready code requires starting at Level 5 (Evaluate).

## Four Skills

Each skill applies the same Bloom ladder through a different lens. The pipeline runs:

```
/think  ──►  /design  ──►  /plan   ──►  /prebuild
(why?)       (what       (when/who?)    (build it)
              shape?)
```

You rarely need all four. Pick the entry point that matches the work in front of you.

### `/think` — Full Framework (strategic lens) — v2.0

The complete Bloom's AI Collaboration model. Use for architecture decisions, project planning, business strategy, content planning, legal agreements, life decisions — any complex decision where *whether* and *why* are still open.

**Two modes:**
- `/think quick [topic]` — 3 questions only (Purpose, Success, Scope). For low-stakes daily decisions, personal-pillar work, fast exploration.
- `/think [topic]` — Full deep mode. 6+3 evaluative questions, mandatory L4↔L5 spiral, mandatory deliverable, vault save.

**Core ideas:**
- **Auditability is the trust boundary.** L1–L3 sit "below the line" because their output has an external referent (source, document, runtime) — verifiable. L4–L6 sit above because the human's judgment is the only ground truth.
- **6+3 universal questions.** Round 1 (Purpose, Resources, Success), Round 2 (Risks, Scope, Commitment) mandatory in deep mode, Round 3 (Assumptions, Reversibility, Falsifiability) mandatory for heavy-commitment decisions.
- **Mechanical L4↔L5 spiral.** After every Level 4 analysis, the assistant must surface a follow-up question if a new decision was found, or explicitly state "no new decisions surfaced." No silent skips.
- **Pillar taxonomy.** 9 life pillars (Work/Craft, Decisions, Money, Health, Relationships, Learning, Identity/Direction, Time/Energy, Faith/Meaning) replace the v1 flat domain list. Same skeleton; pillar-adapted question wordings and risk options.
- **Subcommands:** `/think quick`, `/think continue`, `/think summary`, `/think save`, `/think pillars` (balance tracker), `/think feedback` (friction capture).

**When to use:** New projects, strategic choices, life decisions, anything that affects direction across any pillar.

The full v2.0 framework as a print-grade PDF: [`docs/bloom-framework-v2.pdf`](docs/bloom-framework-v2.pdf) — cover, table of contents, three diagrams, 14 sections.

### `/design` — Solution Design (architect lens)

An ADR-style solution design checkpoint. Scans the codebase, then compares real alternatives against named non-functional requirements before a line of code is written.

- Scan-first for codebase context
- Options matrix with honest tradeoffs (minimum two real alternatives)
- NFRs must be specific (targets, not adjectives)
- Produces an ADR document, not code

**When to use:** Non-trivial architecture decisions, system-shape questions, when two or more approaches are on the table.

### `/plan` — Planning (PM lens)

A project manager's planning checkpoint. Scope, stakeholders, constraints, dependencies, milestones, risks. Output is a phased plan with named owners and done-when criteria.

- 6 PM-tuned evaluative questions
- Dependency and capacity analysis
- Risk register with owners and mitigations
- Phased plan sized to the horizon (sprint / quarter / multi-quarter)

**When to use:** The decision to do the thing is made, and now the work needs sequencing, owners, and milestones.

### `/prebuild` — Coding Checkpoint (builder lens)

A fast, focused pre-build checkpoint for code generation. 6 questions, ~10 minutes, then you code with clarity.

- Scans your codebase first, then proposes answers you confirm
- Interactive prompts with selectable options
- Focuses on reuse, risks, and success criteria
- Generates code from a confirmed build spec

**When to use:** Before implementing any feature, endpoint, component, or integration.

### When to Use Which

| Situation | Use |
|-----------|-----|
| "Should we build this?" | `/think` |
| "Why are we doing this?" | `/think` |
| "What's the right shape / architecture?" | `/design` |
| "Compare approach A vs B" | `/design` |
| "How should this phase? Who owns what?" | `/plan` |
| "Build a roadmap / set milestones" | `/plan` |
| "Build this feature" | `/prebuild` |
| New endpoint or component | `/prebuild` |
| Already decided + designed, need implementation | `/prebuild` |

## Install

### Option 1: Copy the Skills (Recommended)

Copy the skill files into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/jneaimi/evaluate-before-you-build.git

# Copy all four skills (includes pillars.md inside think/)
cp -r evaluate-before-you-build/skills/think    ~/.claude/skills/think
cp -r evaluate-before-you-build/skills/design   ~/.claude/skills/design
cp -r evaluate-before-you-build/skills/plan     ~/.claude/skills/plan
cp -r evaluate-before-you-build/skills/prebuild ~/.claude/skills/prebuild
```

All four skills will be available as `/think`, `/design`, `/plan`, and `/prebuild` in your next Claude Code session. The `/think` skill ships with `pillars.md` alongside `SKILL.md` — the pillar taxonomy reference for the 9 life pillars.

### Option 2: Copy-Paste the Snippet

If you just want the pre-build checkpoint without installing a full skill, add this to your project's `CLAUDE.md`:

```markdown
## Pre-Build Checkpoint

Before implementing any new feature or significant change, ask me
these questions and wait for my answers before generating code:

1. What is the purpose of this change?
2. What existing code or patterns should we reuse?
3. What could break? What are the risks?
4. What alternatives did we consider?
5. How will we know this works? (success criteria)
6. What should we document for next time?

Do not generate implementation code until I have answered all six.
```

The full snippet with additional configuration is in [`snippets/CLAUDE.md`](snippets/CLAUDE.md).

## Examples

- [`examples/think-decision.md`](examples/think-decision.md) — A `/think` session evaluating a distribution strategy
- [`examples/prebuild-feature.md`](examples/prebuild-feature.md) — A `/prebuild` session before building a Related Insights component

## Background

This framework emerged from building autonomous agent systems and observing where AI-generated code breaks down. The pattern is consistent: code fails not because the AI can't write it, but because nobody defined what "production-ready" means for their specific context.

The full story:
- [Vibe Coding and the Production Gap](https://jneaimi.com/en/insights/vibe-coding-production-gap) — The research behind the framework
- [Evaluate Before You Build: A Practitioner's Guide](https://jneaimi.com/en/insights/evaluate-before-you-build) — The walkthrough with a real use case

## Version

**v2.0** (2026-04-25) — Bloom's AI Collaboration Framework rewritten after 25 real /think invocations across 40 days. Changes:

- **Auditability replaces "trust" as the boundary principle.** The line at L3/L4 is drawn at whether output has an external referent, not at AI capability. L1 rewritten honestly — AI fast at recall, AI hallucinates, the source is the referent.
- **6 questions become 6+3.** Round 3 — Assumptions, Reversibility, Falsifiability — mandatory for heavy-commitment decisions.
- **Two operational tiers.** Quick mode (3 questions) for daily work; deep mode (full 6+3, mandatory L4↔L5 spiral, mandatory save) for serious work.
- **9 pillars replace 10 flat domains.** Work/Craft, Decisions, Money, Health, Relationships, Learning, Identity/Direction, Time/Energy, Faith/Meaning. Same skeleton, pillar-adapted question wordings and risk options. Full taxonomy in `skills/think/pillars.md`.
- **Mechanical L4↔L5 spiral.** Required loop-back check after every Level 4 analysis. No silent skips.
- **Failure modes documented** — including auto-fire transparency: when Claude invokes /think because context matched (~40% of historical usage), the assistant must announce it on the first turn.
- **New subcommands:** `/think pillars` (balance tracker), `/think feedback` (friction capture), `/think quick` (lightweight tier).
- **Print-grade PDF** of the framework added at [`docs/bloom-framework-v2.pdf`](docs/bloom-framework-v2.pdf).

**v1.0** (2026-04-03) — Initial release. Two skills: `/think` and `/prebuild`.

The framework evolves with practice. Updates are versioned, not continuous.

## License

MIT — Use it, fork it, adapt it. Attribution appreciated.

Built by [Jasem Al Neaimi](https://jneaimi.com)
