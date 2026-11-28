# Open SEO Keyword Validation

**Summary**: The tool and process Signalux uses to validate real search demand before any topic is locked into the content bank — the step that replaced instinct-based topic picking.

**Sources**: sop.md, content-bank.md

**Last updated**: 2026-11-28

---

Tj runs candidate seed phrases through Open SEO (workspace "CursorClip," country set to United States) with:

- **Keyword source**: Phrase match (never "Category ideas" — it returns broad, unrelated head terms).
- **Clickstream-refined volumes**: off.
- **Group keywords**: off.

**Minimum bar: 90 monthly search volume.** Anything below that is dropped before it reaches a topic decision — no exceptions, "it feels important anyway" is explicitly not a valid reason to keep it (source: sop.md). Results are exported as CSV per theme.

When checking seed phrases that could already have an AI Overview on their SERP, that's flagged too: if the SERP already shows one, a blog post competes against Google itself, not just other sites (source: content-bank.md).

## What the data determines beyond go/no-go

Once a phrase clears the bar, Claude also uses its **KD (keyword difficulty)** and whether it's a near-duplicate of another cleared phrase to decide:

- **Clustering**: near-duplicate phrasings merge into one post, never one post per keyword variant, to avoid cannibalization.
- **Prioritization**: specific-and-practical topics are preferred over broad-and-generic ones even at lower volume (e.g. Day 15's competitor-gap-analysis topic, locked over the 9x-higher-volume but generic "what is competitor analysis").
- **Rejection categories**: tool-shopping/"best X" queries, brand-navigational queries, and false-domain matches from broad-match noise are dropped on sight regardless of volume.

This process feeds directly into [[monthly-content-sop]] Phase 2-3, and its output for the current cycle is [[17-day-topic-bank]].

## Related pages

- [[monthly-content-sop]]
- [[17-day-topic-bank]]
