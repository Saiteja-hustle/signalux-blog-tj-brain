---
title: Topic selection and the locked topic bank
summary: How a topic gets validated and locked (90-volume floor, dedup, no tool-shopping), and the current 17-day bank across 9 themes.
updated: 2026-11-28
written_by: Claude Sonnet 5
approved_by:
---

# Topic selection and the locked topic bank

Nothing gets written without cleared search demand first. [content-bank.md, Before locking topics](../../raw/signalux/content-bank.md#before-locking-topics-run-these-through-open-seo)

## The filtering rules (apply in this order)

- Minimum bar: 90 monthly search volume on Open SEO (Phrase Match, Clickstream off, Group Keywords off, workspace CursorClip, US). No exceptions, no "it feels important anyway."
- Near-duplicate keyword phrasings merge into ONE post, never split per variant — avoids cannibalization.
- Tool-shopping / "best X" / brand-navigational queries dropped on sight, every theme, every time.
- False-domain matches from broad-match noise get flagged and dropped (e.g. "internal link" matching debate jargon, "schema" matching data-science JSON schema).
- Specific-and-practical beats broad-and-generic even at much lower volume (competitor keyword gap analysis kept over the 10x-bigger "what is competitor analysis").
- Format preference: how-to over listicle/"best tools" — how-tos compound into topical authority faster and match how people phrase questions to AI search engines. [Validated topics](../../raw/signalux/content-bank.md#validated-topics-locked-from-open-seo-data)

## AEO/POV stance

Write "answer-ready" content: semantic depth (covering subtopics/entities/relationships) weighted over repeating one exact phrase. Not keyword-stuffing, and not a spec sheet for machines at the expense of the human reader. [AEO/POV stance](../../raw/signalux/content-bank.md#validated-topics-locked-from-open-seo-data)

## Current locked bank: 17 topics across 9 themes

1. AI Overviews/citations (3): get cited by ChatGPT, rank in AI Overviews, optimize content for AI search
2. PAA/featured snippets (2): featured snippet on Google, rank in PAA
3. Topical authority/clusters (4): topic clusters, fix keyword cannibalization, why internal linking matters, internal linking best practices
4. Schema/structured data (2): what schema markup is, FAQ schema
5. llms.txt (1): what it is and how to set one up
6. E-E-A-T (2): what E-E-A-T is, what YMYL is
7. AI search tracking/AEO & GEO (2): track brand mentions in AI search, what AEO and GEO are
8. Competitor/question gaps (1): competitor keyword gap analysis

Theme 3 (GSC/first-party data) was dropped entirely — too generic classic-SEO, not AI-search-specific enough. [17-Day Validated Topic Bank](../../raw/signalux/content-bank.md#17-day-validated-topic-bank)

Each locked topic carries a 5-column shape: Day / topic / why foundational now / why learn this / learning prompt (Do or Read) — the learning prompt feeds the mandatory 15-20 min checkpoint before drafting (see `wiki/process/writing-sop.md`).

See also: [DR growth](../growth/dr-growth-system.md) for how topics later get reformatted into linkable-asset shape, once Day 17 is past.
