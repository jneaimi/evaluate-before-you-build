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

## Two Skills

### `/think` — Full Framework

The complete Bloom's AI Collaboration model. Use for architecture decisions, project planning, business strategy, content planning, legal agreements — any complex decision.

- 6 evaluative questions adapted to 10 domains
- Interactive prompts (not walls of text)
- Research and analysis phase with loop-back when new decisions emerge
- Produces deliverables matched to the domain
- Saves decisions to your knowledge base

**When to use:** New projects, architecture decisions, strategic choices, anything that affects direction.

### `/prebuild` — Coding Checkpoint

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
| "How should we build this?" | `/think` |
| "Build this feature" | `/prebuild` |
| New project or major pivot | `/think` |
| New endpoint or component | `/prebuild` |
| Already decided, need implementation | `/prebuild` |
| Need to choose between approaches | `/think` |

## Install

### Option 1: Copy the Skills (Recommended)

Copy the skill files into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/jneaimi/evaluate-before-you-build.git

# Copy both skills
cp -r evaluate-before-you-build/skills/think ~/.claude/skills/think
cp -r evaluate-before-you-build/skills/prebuild ~/.claude/skills/prebuild
```

Both skills will be available as `/think` and `/prebuild` in your next Claude Code session.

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

**v1.0** — Initial release. The framework evolves with practice. Updates are versioned, not continuous.

## License

MIT — Use it, fork it, adapt it. Attribution appreciated.

Built by [Jasem Al Neaimi](https://jneaimi.com)
