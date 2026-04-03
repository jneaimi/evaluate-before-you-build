# Example: /prebuild — Adding a Related Content Section

A real session using the /prebuild checkpoint before building a "Related Articles"
component for a Next.js content site.

## Context

A developer wants to add a "Related Articles" section at the bottom of each
blog post, showing 2-3 related posts based on matching tags.

## Step 1: Detect

> **Detected:** UI component — Related Articles section (single file + new component,
> extends existing content system)

## Step 2: Scan

> **Codebase scan:**
> - Framework: Next.js 15, App Router, TypeScript, MDX content pipeline
> - Content lib: `lib/content.ts` — already has `getArticlesByTag()` and `getAllArticles()`
> - Tags: free-form strings in frontmatter, rendered as badges on listing page
> - Existing pattern: Previous/Next navigation at bottom of article pages
> - Components: shadcn/ui primitives, no existing "related" component
> - i18n: bilingual (en/ar), RTL support

## Step 3-4: Interactive Checkpoint

The AI presented these questions with selectable options:

### Q1: Purpose
**Selected:** "Content discovery + SEO — increase time-on-site by surfacing
related articles. Creates internal links for SEO. Reduces bounce after reading."

### Q2: Reuse
**Selected:** "Extend lib/content.ts — add `getRelatedArticles()`. Reuse
`getAllArticles()` + tag matching. Use existing Card/Badge from shadcn/ui."

### Q3: Risks (multi-select)
**Selected:**
- Empty state (no matches) — section should hide, not show empty cards
- Self-reference — exclude the current article from results
- Bilingual mismatch — filter by locale
- Accessibility — proper heading hierarchy and link text

### Q4: Approach
**Selected:** "Tag overlap scoring — count shared tags, rank by overlap,
break ties by date (newest first). Simple, deterministic, no external deps."

### Q5: Success Criteria
**Selected:** "Full criteria — shows 2-3 related articles ranked by tag overlap.
Hides when no matches. Works in both languages with RTL. Excludes current
article. Uses existing components. Build passes."

### Q6: Documentation
**Selected:** "Standard pattern — no special docs needed."

## Step 5-6: Build

The AI compiled the confirmed answers into a build spec and generated:

1. `getRelatedArticles()` function in `lib/content.ts` — tag overlap scoring
   with self-exclusion and locale filtering
2. `RelatedArticles` component using existing Card/Badge primitives
3. Integration into the article page template between content and navigation
4. Empty state: section renders `null` when no matches

### Checkpoint Verification

- Uses existing content library functions (Q2)
- Empty state hides section (Q3)
- Self-reference excluded via slug filter (Q3)
- Locale-filtered (Q3)
- Proper heading hierarchy and link text (Q3)
- Tag overlap scoring with date tiebreaker (Q4)
- Renders in RTL for Arabic locale (Q5)
- Build passes (Q5)

## What the Checkpoint Caught

Without the checkpoint, a vibe-coded version would likely:
- Create a separate content loading function instead of extending the existing one
- Show empty cards when no articles match (broken UI)
- Potentially recommend Arabic articles on English pages
- Skip accessibility considerations (no heading hierarchy in the section)

The 10-minute checkpoint prevented all four issues before any code was written.
