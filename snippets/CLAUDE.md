# Pre-Build Checkpoint (paste into your project's CLAUDE.md)

This is a lightweight version of the /prebuild skill. Add it to any project's
CLAUDE.md file and your AI coding assistant will ask the 6 questions before
generating implementation code.

## Pre-Build Checkpoint

Before implementing any new feature or significant change:

1. **Scan the codebase** for existing patterns, conventions, and related code.
2. Ask me these questions and **wait for my answers** before generating code:

### The 6 Questions

1. **Purpose** — What problem does this solve? Why does it exist?
2. **Reuse** — What existing code, patterns, or conventions should we follow?
3. **Risks** — What breaks if this fails? What edge cases matter?
4. **Alternatives** — What other approaches did we consider? Why this one?
5. **Success criteria** — How do we know this is done? Be specific.
6. **Documentation** — What should we document for the next developer?

### Rules

- Do not generate implementation code until I have answered all six questions.
- Questions 2 (Reuse) and 3 (Risks) are non-negotiable even if I say "skip."
- Propose answers based on the codebase scan — I confirm or adjust.
- After I confirm, generate code that addresses every risk and meets every success criterion.

---

For the full interactive skill with AskUserQuestion prompts, domain-adapted
options, and the complete Bloom's framework, see:
https://github.com/jneaimi/evaluate-before-you-build
