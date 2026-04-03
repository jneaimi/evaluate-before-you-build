# Example: /think — Distribution Strategy for a Developer Tool

A real session using the /think framework to decide how to distribute a
developer productivity tool.

## Context

A developer built an internal productivity tool and wants to decide whether
to share it publicly and how.

## Level 5: Evaluate

### Domain Detection

The AI proposed three domain options. **Selected:** Business/Strategy —
distribution decision for an asset, positioning for maximum reach and brand value.

### Round 1 (3 questions)

**Q1 — Purpose:** "What's the strategic goal?"
- Selected: "Community contribution — give back a useful tool"
- (Other options: brand authority, lead generation)

**Q2 — Resources:** "What do you have vs. what's missing?"
- Selected: "Everything exists — just need to decide the format"
- (Other option: need packaging and distribution channel)

**Q3 — Success:** "What does success look like in 3 months?"
- Selected: "Developers reference the framework by name in discussions"
- (Other options: measurable installs/traffic, internal tool only)

### Round 2 (3 questions)

**Q4 — Risks:** (multi-select)
- Selected: "Maintenance burden from external users" + "Fragmentation — people
  fork and rename, losing attribution"
- (Skipped: premature release, overcomplication)

**Q5 — Scope:**
- Selected: "GitHub repo + article embed — two entry points"
- (Other options: article snippet only, full package/registry)

**Q6 — Commitment:**
- Selected: "Heavy — full package with docs, examples, changelog"
- (Other options: light/article only, medium/quarterly updates)

## Level 4: Analyze

The AI identified a tension: "maintenance burden" was flagged as a risk, but
"heavy commitment" was selected. These contradict.

### Loop Back to Level 5

New decision surfaced via interactive prompt:

**"How do you resolve the maintenance vs. heavy commitment tension?"**

- Selected: "Version-locked releases — ship v1 polished, update only when
  the framework evolves. Not continuous maintenance."
- (Other options: community-maintained, reduce to medium commitment)

This resolved the tension. Version-locked = high quality per release, low
ongoing maintenance.

## Level 5 Final Summary

- **Purpose:** Community contribution, attributed to the author
- **Success:** Framework referenced by name in developer discussions
- **Distribution:** GitHub repo + article embed
- **Commitment:** Version-locked releases (v1 polished, update on evolution)
- **Risks mitigated:** Attribution via LICENSE + branding. Maintenance via
  version-locked model.

## Level 3: Deliverables

The session produced a clear action plan:
1. GitHub repo with skills, README, examples, and LICENSE
2. Article update with copy-paste snippet and repo link
3. LinkedIn post referencing the open-source tool

## What the Framework Caught

Without /think, the developer would likely have jumped straight to creating
a GitHub repo without resolving the maintenance vs. commitment tension. The
Level 4 analysis surfaced the contradiction, and the loop back to Level 5
forced a conscious decision (version-locked releases) that shapes the entire
project's sustainability.

The 15-minute session prevented a commitment mismatch that would have led to
either burnout (maintaining a living project) or abandonment (heavy start,
no follow-through).
