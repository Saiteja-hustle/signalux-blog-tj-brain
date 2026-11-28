# November Daily Blog SOP — Signalux Content System

Nov 9, 2026 · Tj

## Purpose

This replaces the old 10-day blind-posting test. That test had zero learning built in — topics were picked from instinct, not from proven search demand, and there was no step where Tj actually learned anything before Claude drafted.

This SOP is the repeatable, monthly version of what we already proved out once (the [17-Day Validated Topic Bank](https://claude.ai/artifact/PPiFLegF836xLUyTnkk6b1)): every topic clears a real Open SEO demand check before it's written, every day has a mandatory learning checkpoint before "let's write," and the whole cycle runs on a 15-day sync into the GitHub repo that feeds the daily blog project's context.

## Monthly cycle at a glance

1. **Seed keyword research** — Tj + Claude Master Settings turn past topics, trends, and what Tj wants to learn into theme-based seed keywords.
2. **Volume validation** — Tj runs those seeds through Open SEO. Anything under 90 volume is dropped.
3. **Topic lock-in** — Tj exports the Open SEO CSVs into Claude Master Settings. Claude filters to real-demand keywords, proposes topics, Tj verifies, and locked topics go into that month's Content MD bank.
4. **GitHub context sync** — every 15 days, the updated Content MD bank is pushed to the GitHub repo and the daily blog project's instructions are refreshed from it.
5. **Daily writing loop** — Tj says "let's write," gets that day's learning prompt, does the checkpoint (execute or read), and dictates notes.
6. **Draft, verify, publish** — Claude drafts from the topic + Tj's notes; Tj reviews and gives the go to publish.

## Phase 1 — Seed keyword research (start of every month)

Tj opens a research conversation with Claude and brings three inputs:

- **Previously written topics** — what's already published, so new seeds don't cannibalize or repeat them.
- **Tj's own thoughts** — what he's noticed in client work, his own SEO/AI-SEO learning, anything he wants the month to cover.
- **Trends Claude finds** — current AI-search / AEO / SEO shifts worth writing about.

Claude turns these into **theme-based seed keywords** — not finished topics yet, just candidate phrases per theme (the same shape as "AI Overviews," "schema markup," "llms.txt" were last cycle). Output: a short list of seed phrases per theme, handed to Tj for Phase 2.

## Phase 2 — Volume validation via Open SEO

Tj takes the seed keywords into Open SEO (workspace "CursorClip," country set to United States) and runs them with:

- **Keyword source:** Phrase match (never "Category ideas" — it returns broad, unrelated head terms)
- **Clickstream-refined volumes:** off
- **Group keywords:** off

**Minimum bar: 90 monthly search volume.** Anything below that is dropped before it ever reaches a topic decision — no exceptions, no "it feels important anyway." Tj exports the results as CSV per theme.

## Phase 3 — Topic lock-in into the Content MD bank

1. Tj exports the validated CSVs and drops them into the **Claude Master Settings** project.
2. Claude filters to the keywords that actually cleared the 90-volume bar, then:
   - **Clusters near-duplicate phrasings** into one post — never one post per keyword variant (avoids cannibalization).
   - **Drops tool-shopping / "best X" / brand-navigational queries** on sight.
   - **Flags false-domain matches** from broad-match noise (unrelated terms that only look relevant).
   - **Prefers specific-and-practical over broad-and-generic** when Tj has to choose between two real options, even at lower volume.
3. Claude proposes topics with the rationale (volume, KD, why it fits the AI-SEO positioning). Tj verifies each one.
4. Locked topics go into that month's **Content MD bank**, in the same 5-column shape as the validated topic bank: Day, How-to topic, Why this is foundational right now, Why learn this, Learning prompt (Do / Or read).

## Phase 4 — GitHub context sync (every 15 days)

Every 15 days, once that period's Content MD bank entries are locked:

1. Push the updated Content MD bank to the GitHub repo that backs the daily blog project.
2. Update that repo's instructions/context so the daily blog project knows the current month's locked topics, the day-by-day order, and this SOP itself.
3. The daily blog project now has everything it needs — no separate briefing required when Tj says "let's write."

This is the hand-off point between the monthly research cycle (Phases 1–3) and the daily writing loop (Phase 5) — it's what lets "let's write" work without Tj re-explaining the topic each time.

## Phase 5 — Daily writing loop

1. **Topic + format already sorted** — comes from the Content MD bank, no daily decision needed.
2. **Learning checkpoint** — before saying "let's write," Tj spends 15–20 minutes on that day's prompt, either way:
   - **Execute** — do the small task himself, or on a real client's actual site/data if he has one, and note what he found.
   - **Or read** — learn the topic from the suggested resource instead of doing it hands-on.
3. **Dictation** — Tj drops his raw notes/thoughts from the checkpoint into the Content MD project — not polished, just what he actually found or learned.
4. **Draft** — Tj says "let's write"; the daily blog project writes the post using the topic, format, and Tj's notes.
5. **Verify + publish** — Tj reads it as if he were a reader deciding whether to trust it, then publishes to signalux.co.
6. **Medium / X** — the Medium and X projects pull the latest published post and adapt it to each platform's voice/format.

The point of step 2 isn't busywork — it's what makes the draft Tj's thinking plus proven demand, instead of just AI-generated filler with a keyword slapped on.

## Who does what, by phase

| Phase | Tj | Claude |
| --- | --- | --- |
| 1. Seed research | Brings past topics, own thoughts, learning goals | Finds trends, turns it all into theme-based seed keywords |
| 2. Volume validation | Runs seeds through Open SEO, applies the 90-volume bar, exports CSVs | — |
| 3. Topic lock-in | Verifies and approves proposed topics | Filters, clusters, drops noise, proposes topics + rationale |
| 4. GitHub sync | Approves what goes live every 15 days | Pushes the updated bank + instructions to the repo |
| 5. Daily writing | Does the learning checkpoint, dictates notes, says "let's write," verifies, approves publish | Serves the learning prompt, drafts the post, adapts it for Medium/X |

## Related

- [17-Day Validated Topic Bank](https://claude.ai/artifact/PPiFLegF836xLUyTnkk6b1) — the current month's locked Content MD bank, built exactly the way Phases 1–3 above describe.

Next sync point: once this month's bank is live in the GitHub repo and the daily blog project's instructions are updated from it, the daily writing loop (Phase 5) starts.
