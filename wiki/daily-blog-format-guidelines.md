# Daily Blog Format Guidelines (v0.4)

**Summary**: The mandatory structural and line-level editorial rules for every Signalux daily blog post, written to be simultaneously citable by AI engines and readable by humans; v0.4 is an audit revision that re-mandates rules that had quietly drifted.

**Sources**: format-guidelines.md

**Last updated**: 2026-11-28

---

v0.1 was Claude's working guess, built before any post existed. v0.2 added rules dogfooded from Days 1-3 (citing Semrush's 304,805-URL study and Growth Memo's citation analysis). v0.3 added paragraph-chunking and the no-em-dash rule. **v0.4 is an audit revision**: Tj had Days 6-10 checked against v0.3 and found real patterns worth codifying, and real rules that had quietly stopped being followed. A Nov 28, 2026 addendum adds further patterns from auditing two more posts, without changing anything already locked.

This document governs editorial/content format only — Bing indexing, crawlability, backlinks, and AI-visibility tracking are out of scope (those live under [[dr-growth-system]] and AEO tracking topics in [[17-day-topic-bank]]).

## Mandatory structure, in order

1. **Title** — specific and literal, phrased the way someone would ask the question.
2. **[[key-takeaways-block]]** — mandatory, directly under the H1, 3-4 lines, direct-answer not teaser. Marked mandatory since v0.2; still shipped on zero posts as of the v0.4 audit.
3. **Opening (2-3 sentences)** — answers the core question immediately, no throat-clearing. For myth-adjacent topics, may lead with the objection before the formal definition.
4. **"In This Guide"** — exact phrase, replacing "Table of Contents" as of Day 6 (Nov 19), for posts over ~1,000 words.
5. **Every H2/H3 phrased as a full question** — mirrors how a buyer would type it, like a [[people-also-ask-paa]] expansion. One heading roughly every 100-200 words, no skipped levels.
6. **Numbered steps / bullets / tables** per content type — numbered for how-to, bullets for comparisons, tables for 2+ attribute comparisons.
7. **Screenshots and code blocks** for genuinely visual or syntax-exact topics (first used on the [[schema-markup]] post, Nov 24).
8. **FAQ accordion**, 5-8 self-contained questions, `<details class="faq-item">` markup. Distinct from body H2 questions unless paired with a genuinely new angle.
9. **About the Author** — mandatory, exact locked bio (see [[signalux]] for the full text), locked Nov 21, 2026.
10. **Closing** — mandatory, concrete next step under a topic-specific action title, not a generic recap.

## Line-level rules

- **Chunk length**: 40-300 words per self-contained idea; opening answer 40-60 words. Chunk by idea first, then length.
- **No stacking mixed ideas** in one paragraph under one H2 — split into H3 subsections instead.
- **No em dashes, anywhere** — hard rule since v0.3. Per the Nov 28 addendum, this specifically keeps slipping back in short "term, dash, description" definitional bullet lists.
- **Flag unverified claims in the body itself**, not only the end-of-post list (e.g. "(unverified, confirm before publish)").
- **Every sentence in the opening block should stand alone** — Search Engine Journal's analysis of Growth Memo's citation data found 53% of citations pull from the middle of a paragraph, 24.5% from the first sentence, 22.5% from the last (source: format-guidelines.md).
- **One committal claim per paragraph** — no "it depends" hedging.
- **Name real things with exact numbers** — Semrush's data found clarity/summarization produced the largest citation lift of any signal tested, 32.83% (source: format-guidelines.md). See [[aeo-citation-signals]] for the full set of cited lift figures.
- **Entity clarity** — full name + one-line definition on first mention, then stay consistent.
- **Semantic depth over keyword density** — answer the natural follow-up question in the next paragraph.
- **Inline source attribution** — citation and link in the same sentence as the claim, mandatory. Fully absent on the Nov 24 post; called the one hard rule that got dropped first.
- **End-of-post Sources list** — mandatory, in addition to inline links.
- **3-5 internal links** to other Signalux posts per article.
- **Visible recency signal** in the prose itself when updating a post.

## Pre-publish QA: the Extraction Test

Copy the first two sentences under every H2 into a blank document. If it reads as a complete, correct answer alone, it passes. If it needs the paragraph above to make sense, move the real-work sentence to the top.

## Technical / on-page

- All body text in real HTML, nothing hidden behind JS-only rendering.
- Schema where content earns it: `FAQPage`, `HowTo`, `Article` with author bio, `dateModified`. See [[schema-markup]].
- 3-5 internal links per article (see [[topic-cluster-and-internal-linking]]).
- Descriptive alt text naming the actual entity shown.

## Nov 28, 2026 addendum — new patterns

1. **Illustrated info-cards** (`class="viz"`, `step-card`, `bot-card`, `q-item`, `check-card`) for multi-step processes, named comparisons, and checklists — instead of plain bullets, first used on the Claude-ranking post (Nov 26).
2. **"My Read on This" section** — a dedicated H2, explicitly labeled as Tj's own interpretation, separate from cited fact. First used on the FAQ-schema post (Nov 25). Mandatory on any post making a judgment call.
3. **A single upfront "facts checked on [date]" line**, in addition to (not instead of) per-claim checked-dates.
4. **Flag a reasoned model as a model** — when a section describes how a system is believed to work, reasoned from public docs rather than vendor-confirmed, say so explicitly in the body.
5. **Reproducible self-tests get their own callout**, distinct from cited facts — when a reader can verify a claim themselves right now.
6. **Companion-post cross-linking** — when a new post is the narrower/broader version of an existing one, add an explicit pointer sentence plus a reciprocal link back.
7. **Tables for more than spec comparisons** — changelog tables, before/after phrasing tables, and tracking-signal tables are all legitimate, not deviations.

### Drift flagged, not yet resolved

- About the Author bio diverged once (Claude-ranking post, Nov 26 used a shorter, misspelled, incorrect bio). The v0.4 locked bio is still the only approved block.
- Em dashes specifically slip back into short definitional bullet lists.
- FAQ-to-closing section order is inconsistent between posts (open, not decided).
- The illustrated info-card CSS is inline per-page, same unresolved issue as the FAQ accordion CSS — both need to move into the shared site stylesheet.

## This document is 99% mandatory

If a specific rule genuinely cannot be followed for a specific post, the draft or publish note must say which rule and the actual reason, in terms Tj can check in five seconds. "Forgot," "ran out of room," or no one noticing are not valid reasons.

## Related pages

- [[signalux]]
- [[key-takeaways-block]]
- [[aeo-citation-signals]]
- [[schema-markup]]
- [[topic-cluster-and-internal-linking]]
- [[monthly-content-sop]]
