---
title: Monthly + daily writing SOP (how-to posts)
summary: The repeatable cycle for the daily how-to blog format — seed research, Open SEO validation, topic lock-in, the daily learning-checkpoint-then-draft loop.
updated: 2026-11-28
written_by: Claude Sonnet 5
approved_by:
---

# Monthly + daily writing SOP

Replaces the old 10-day blind-posting test, which had zero learning built in. [sop.md, Purpose](../../raw/signalux/sop.md#purpose)

## Monthly cycle

1. **Seed keyword research** — bring previously-published topics (avoid cannibalizing), own learning goals/client observations, plus current AI-search/AEO/SEO trends. Output: theme-based seed phrases, not finished topics.
2. **Volume validation** — run seeds through Open SEO (Phrase Match, Clickstream off, Group Keywords off, US). Under 90 volume gets dropped before it reaches a topic decision.
3. **Topic lock-in** — export validated CSVs into the Claude Master Settings project. It clusters near-duplicates, drops tool-shopping/brand queries, flags false-domain matches, prefers specific-practical over broad-generic. Proposes topics with rationale; verify each one. Locked topics go into that month's Content MD bank (see `wiki/topics/topic-bank.md`).
4. **GitHub context sync, every 15 days** — push the updated bank to the repo, refresh the daily-blog project's context, so "let's write" works without re-briefing. [Monthly cycle at a glance](../../raw/signalux/sop.md#monthly-cycle-at-a-glance)

## Daily writing loop

1. Topic + format already sorted, no daily decision needed.
2. **Learning checkpoint, mandatory, before "let's write":** 15-20 minutes, either **Execute** (do the small task, on real site/data if available, note findings) or **Read** (the suggested resource, note 2 takeaways). This is what makes the draft actual thinking plus proven demand, not filler with a keyword slapped on.
3. **Dictation** — drop raw, unpolished notes from the checkpoint into the Content MD project. Not polished, just what was actually found.
4. **Draft** — say "let's write"; drafts from topic + format + the notes.
5. **Verify + publish** — read as if deciding whether to trust it, then publish to signalux.co.
6. **Medium/X** — separate projects pull the latest published post and adapt to each platform's own voice/format, not handled here. [Phase 5 — Daily writing loop](../../raw/signalux/sop.md#phase-5--daily-writing-loop)

## Publish mechanics

Every new post updates FOUR things together: the post's own HTML page, `blog/index.html`, the homepage card list, `sitemap.xml`. Published via git branch + PR against main, never direct-to-main. Branch pattern: `day-N-topic-slug`. [case-study-system.md, SOP process](../../raw/signalux/case-study-system.md#input-process-output)

See also: [voice/format-guidelines.md](../voice/format-guidelines.md) for what the draft itself must follow. [process/case-study-sop.md](case-study-sop.md) for the parallel case-study format running alongside this one.
