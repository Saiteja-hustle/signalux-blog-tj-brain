# Format & Editorial Guidelines: Daily AI Marketing Blog (v0.4)

Nov 25, 2026 · Tj + Claude

**Status: 99% mandatory on every post, from our own data.** v0.1 was Claude's working guess, built from outside AEO/SEO sources before any post existed. v0.2 dogfooded what we actually learned writing Days 1-3, specifically from [How to Rank in AI Overviews](https://www.signalux.co/blog/how-to-rank-in-ai-overviews/) and [Optimize Content for AI Search](https://www.signalux.co/blog/optimize-content-for-ai-search/), which cite real citation-lift data (Semrush's 304,805-URL study, Growth Memo's citation analysis, FloTorch's chunking benchmark) rather than general advice. v0.3 added two line-level rules caught while reviewing the PAA draft: paragraphs were running three to four sentences deep on mixed ideas instead of splitting into their own subsection, and em dashes had crept back into the prose.

**v0.4 is an audit revision.** Tj asked for a review of Days 6-10 (Nov 19 through Nov 24) against v0.3, since those posts had quietly introduced real patterns that were never written down, and, separately, had quietly stopped following rules v0.3 already locked. This revision does two things: it codifies the new patterns that are genuinely worth keeping, and it re-mandates the rules that drifted, specifically because they drifted, not because they were ever repealed. See "Changelog from v0.3" near the bottom for the full list of what changed and why.

This is editorial/content-format only. Bing indexing, crawlability, backlinks, and AI-visibility tracking are deliberately out of scope here; they're workflow/technical, not writing rules.

## Why this exists

The goal for every post: an AI engine (Google AI Overviews, ChatGPT, Perplexity, Gemini) can lift a section and cite it correctly, *and* a human reader gets a clear, well-paced how-to: not a format optimized for one audience at the other's expense.

## The structure, section by section

1. **Title**: specific and literal, matching how someone would phrase the question or task (e.g. "How to Write an llms.txt File" beats "Understanding llms.txt").
2. **Key Takeaways block, mandatory, no exceptions**: directly under the H1, before the opening paragraphs. 3–4 lines giving the direct answer up front, not a teaser. This was marked mandatory in v0.2 and has not shipped on a single post since, including posts written the same week it was locked in. There is no format of post this doesn't apply to: a how-to, a definitional explainer, and a myth-busting piece can all be answered in 3–4 lines up front. It's a different job from "In This Guide": that maps the post, this one answers it. If a post ships without this block, the publish note must say which specific constraint made it impossible to write 3–4 direct-answer lines for that topic. "Forgot" or "ran out of room" is not a valid reason.
3. **Opening (first 2–3 sentences)**: answer the core question immediately. No scene-setting, no "in today's world of AI search..." throat-clearing. State what the post delivers and why it matters now. For a myth-adjacent or "does this even work" topic, the opening may lead with the objection and the payoff before the formal definition section (e.g. "Does adding this move your ranking? No." before "What is X, and why does it matter?"). This is a standard opening pattern now, not a one-off; use it only when the topic actually carries a real objection to pre-empt, don't force it onto a straightforward how-to.
4. **"In This Guide"**: the standard label, replacing "Table of Contents" as of Day 6 (Nov 19). Use this exact phrase going forward. For anything past ~1,000 words, so both readers and crawlers can see the shape of the post.
5. **Every H2/H3 phrased as a full question**: not a step label, not an abstract section name. Days 1–3 moved from 0/7 question-headers to 9/9; that's now the standard, not a style choice. Mirror the literal question a buyer would type ("What Is Content Chunking, and Why Does Passage Length Matter?"), the same way a People Also Ask box expands one question into several. Never skip a heading level. One heading roughly every 100–200 words.
6. **Numbered steps for how-to sections**, bulleted lists for options/comparisons, tables for anything with 2+ attributes being compared. Prefer these over dense paragraphs whenever there's a real list underneath the prose.
7. **Screenshots and code blocks for reference/technical topics**: when the topic is inherently visual (a rich result, a UI difference, a rendered feature) or needs an exact syntax example (JSON-LD, a config snippet), include an actual screenshot with a descriptive `img-cap` caption naming the entity shown, or a code block, rather than describing it in prose alone. First used on the schema-markup post (Nov 24) and it's the right call there: don't force images onto a pure how-to post that has nothing to show, but don't skip them either when the thing being explained is genuinely a visual or a literal syntax.
8. **FAQ section near the end, built as a collapsible accordion**: 5–8 questions, each with a self-contained 2–4 sentence answer that makes sense with zero surrounding context. Markup: `<details class="faq-item"><summary><h3>question</h3></summary><p>answer</p></details>`, matching the CSS first used on the Nov 24 post. That CSS needs to move into the shared site stylesheet so every post gets the accordion without re-pasting a `<style>` block per page; until that happens, each new post should carry the same inline block as a stopgap, not skip the accordion. Pull questions from what the learning-prompt checkpoint actually surfaced as confusing or FAQ-worthy, not generic filler. **Keep FAQ questions distinct from body H2 questions.** Reusing a body heading in the FAQ is only allowed when it's paired with a genuinely new angle or answer, not a verbatim restatement of the section above it.
9. **About the Author**: mandatory on every post, no exceptions, same exact block every time. The current standard bio, locked as of Nov 21: "Sai Teja Challapalli (Tj) is the founder of Signalux, a B2B SaaS marketing agency, and the builder of Future Self, a Chrome extension for social media focus. He has roughly five years of performance marketing experience across Meta, Google, LinkedIn, Reddit, and Amazon, spanning more than 30 brands, before leaving full-time employment in September 2024 to build his own ventures. He holds a BBA in Marketing and is based in Hyderabad, India." Semrush's data backs the practice generally: E-E-A-T signals carried a +30.64% citation lift, the second-highest of any signal measured.
10. **Closing, mandatory, no exceptions**: a short, concrete takeaway (not a recap of what was just read) plus one real next step, under a topic-specific action title rather than a generic "Takeaway" or "Closing" label (e.g. "What Should You Do With This Today?", "Start With Your Orphan Pages"). This section was dropped entirely on the Nov 24 post; that was a lapse, not a new standard, because a closing with a concrete next step is what turns a reference post back into something actionable. No "let me know what you think" sign-offs. If a post genuinely has no single next action worth naming, the publish note must say why, don't just omit the section silently.

## Line-level rules

- **Chunk length: 40–300 words per self-contained idea, each answering exactly one subquestion.** The opening answer itself should run 40–60 words. If one idea genuinely needs more than 300 words, split it into two linked headers instead of stretching one block: a reader or model who only needs the first half shouldn't have to wade through the second.
- **Don't stack three or four sentences of mixed ideas into one paragraph under a single H2.** New in v0.3, after the PAA draft ran this way. If a section is covering more than one real idea (a definition, then a stat, then a cause), that's two or three H3 subsections, not one dense block. Chunk by idea first, then by the 40–300 word length rule above: length alone isn't the test.
- **No em dashes, anywhere, full stop.** New in v0.3, holding clean since (one slip on Day 6, fixed from Day 7 onward). Use a period, comma, colon, semicolon, or parentheses instead. This is a hard rule, not a style call, check drafts for the character before publish.
- **Flag unverified claims in the body itself, not only in the end-of-post checklist.** New in v0.4, first seen Days 6-7. When a stat, a range, or a figure hasn't been independently confirmed, say so right where it appears, in a parenthetical or a short italicized note (e.g. "(unverified, confirm before publish)", "(Verify this range before publishing; it wasn't independently confirmed.)"). This sits alongside, not instead of, the end-of-post double-check list required by the project instructions: if the body says "flagged below," there needs to be an actual "below" listing it. A body flag with nothing matching it in the end-of-post list is worse than no flag, since it tells Tj a check exists that doesn't.
- **Every sentence in the opening block should stand alone, not just the first one.** We used to assume a model only lifts the first sentence. Search Engine Journal's analysis of Growth Memo's citation data found 53% of citations actually pull from the middle of a paragraph, 24.5% from the first sentence, 22.5% from the last. Leading with the answer still wins overall: it just means the whole block has to hold up, not only its opening line.
- **One committal claim per paragraph, stated plainly** ("X is the right call for Y because Z": not "it depends" or "there are many factors"). Hedged language gives AI nothing to cite and gives the reader nothing to act on.
- **Name real things, with exact numbers: not vague qualifiers.** Swap "most," "expensive," "growing" for an exact percentage, dollar figure, or year-over-year rate, each with a named, dated source. This isn't a style preference: Semrush's data found clarity and summarization produced the single largest citation lift of any signal tested (32.83%), and a specific sourced number is what that clarity looks like on the page.
- **Entity clarity: name it in full, define it once, then stay consistent.** The first time a tool, company, report, or person appears, give the full name plus a one-line definition. Keep that exact name for the rest of the page: don't drift into "the platform" or "the tool" mid-article. Link to the authoritative source for anything outside your own brand, including a competitor's product; handling it factually reads as more trustworthy to both a model and a human.
- **Semantic depth over keyword density.** Don't repeat one exact-match phrase: write the passage so your own next paragraph already answers the natural follow-up question a reader (or a model's query fan-out) would ask next. Covering the question behind the question, inside your own page, beats repeating a keyword.
- **Inline source attribution means the citation and link sit in the same sentence as the claim, mandatory, no exceptions.** Not just somewhere on the page, and not in a separate "Sources" list at the bottom, and not a bare source name with no link either. This was called a hard rule in v0.3 and was fully absent on the Nov 24 post, every citation there is a named source with zero `<a href>` anywhere in the body. That's not a style choice, it's the one hard rule from v0.3 that got dropped first. A model extracting one paragraph in isolation never sees your sources section; if the link isn't in that sentence, the claim arrives with nothing backing it. If a specific claim genuinely has no linkable source (an internal data point, a personal observation), say so explicitly rather than dropping the link silently.
- **End-of-post "Sources" list, mandatory on every post.** A dedicated "Sources (checked [date])" section near the end, listing every source used, in addition to the inline links above, not instead of them. Present on Days 5-6, absent from Days 7-10. If a post has fewer than two external sources worth listing, say so in the publish note rather than omitting the section with no explanation.
- **3-5 internal links to other Signalux posts per article, mandatory.** Already in the Technical/on-page section below, repeated here because it's a line-level rule in practice: Days 1, 5, and 6 had 2-3 internal links each; Days 7, 8, and 10 had zero. A post with genuinely no relevant prior post to link to is rare at 17 topics deep into one content bank; if it happens, the publish note needs to say which topics were checked and ruled out, not just skip the links.
- **Visible recency signal in the prose itself.** When you update a post, show the specific edition date and one line on what changed, in the text a reader actually sees: not just a generic "updated 2026" stamp. (The matching `dateModified` schema markup is a separate, technical concern: see below.)
- **Each section should survive being read alone**: this is the same chunking logic that makes a section AI-citable; it also just makes the post skimmable.

## Pre-publish QA: the Extraction Test

Before publishing, copy the first two sentences under every H2 into a blank document with nothing else around them. If it still reads as a complete, correct answer, the section passes. If it needs the paragraph above it to make sense, it fails: the fix is almost always moving the one sentence doing the real work to the top. Run this on the draft before it goes live, and periodically on the top-traffic posts already published.

## Technical / on-page

- Keep all body text in real HTML: nothing hidden behind JS-only rendering, accordions, or tabs that hide the answer text.
- Add schema where the content actually earns it: `FAQPage` for the FAQ block, `HowTo` for genuine step-by-step tutorials, `Article` with author name/bio on everything, `dateModified` alongside any visible recency update. Don't force schema onto content that isn't that shape.
- 3–5 internal links to other Signalux posts per article (feeds topical authority and gives both crawlers and readers a next step).
- Descriptive alt text on every image, naming the actual entity shown: not "screenshot1.png."

## What this is NOT asking for

This is not permission to strip out voice or turn posts into spec sheets. The "answer-first" rule applies at the section level, not the whole-post level: the personality, the dictated notes from the learning checkpoint, and Tj's own read still carry the piece. Front-loading the answer makes a section citable; it doesn't replace the thinking around it. Clarity and structure are the floor both a model and a human need: the depth and judgment on top of that floor are still what makes a page worth reading, not just worth extracting.

## Resolved in this revision (previously "Open / Tj's call")

- **Target word count: ~1,800–2,400 per post, mandatory.** Day 1 ran ~1,740 (inside the old 1,200–1,800 range); Days 2–3 ran ~2,330–2,340 once About the Author, fuller FAQ coverage, and more question-headers were added. Days 6 and 8 both fell short, ~1,495 and ~1,545. That's drift, not a new lower range, if a topic genuinely can't sustain 1,800 words without padding, say so in the publish note instead of quietly shipping short.
- **FAQ vs. body-heading overlap**: resolved above under section 8: stay distinct by default, reuse only with a genuinely new angle.
- **About the Author**: resolved above under section 9: mandatory, every post, exact bio text locked.

## Still open: explicitly out of scope for this revision

- Bing indexing / crawlability basics (from "How to Get Cited by ChatGPT")
- Backlinks and external mentions, AI-visibility tracking workflow (from "How to Rank in AI Overviews," Steps 8–10)
- Topical authority / cluster planning: already handled at the content-bank level, not a per-post format rule
- How much of the "my read" / first-person voice pattern from the case-study editorial guidelines (`docs/editorial-guidelines.md`) should carry over here
- Moving the FAQ accordion CSS out of a per-page inline `<style>` block and into the shared site stylesheet (a template/build task, not a per-post writing rule)

## Changelog from v0.3 (what changed and why)

This revision came from auditing Days 6-10 (Nov 19 - Nov 24) against v0.3, published Nov 18. Two kinds of change came out of that audit:

**Newly codified, because the posts were already doing it and it's worth keeping:** "In This Guide" label, the objection-first opening for myth-adjacent topics, screenshots/code blocks for visual or technical topics, the in-body unverified-claim flag, the collapsible FAQ accordion, the expanded About the Author bio, and the topic-specific action-titled closing.

**Re-mandated, because a rule v0.3 already locked had quietly stopped being followed, not because it was ever repealed:** the Key Takeaways block (never shipped, despite being called mandatory in v0.2), the end-of-post Sources list (dropped after Day 6), inline hyperlinked citations in the same sentence as the claim (thinned out, then fully absent on Day 10), 3-5 internal links per post (dropped to zero on Days 7, 8, and 10), the mandatory Closing section (dropped on Day 10), and the 1,800-2,400 word-count range (missed on Days 6 and 8).

## This document is 99% mandatory

Every rule above applies to every post, every time. "99% mandatory" means this: if a specific rule genuinely cannot be followed for a specific post, the draft or the publish note must say which rule, and the actual reason it doesn't apply here, in plain terms Tj can check in five seconds. What doesn't count as a reason: forgetting, running short on time, the draft "feeling long enough already," or no one having noticed. A rule going quiet with no explanation is exactly the failure mode this revision exists to catch, and it's the one place this document has zero tolerance.

## Related

- [November Daily Blog SOP](https://claude.ai/artifact/2XHhYpidMtKnRyAvcmRL1s): this format slots into Phase 5 (Daily writing loop), applied at the draft step.
- `docs/editorial-guidelines.md`: the separate, more developed editorial system for case studies (different content type, different rules; not merged with this).

## Sources

**This revision (v0.2), dogfooded from our own posts:**

- [How to Rank in AI Overviews](https://www.signalux.co/blog/how-to-rank-in-ai-overviews/): Surfer's 405,576-overview study, Ahrefs' 300K-keyword CTR study, E-E-A-T and sourced-data guidance (checked Nov 14, 2026)
- [Optimize Content for AI Search](https://www.signalux.co/blog/optimize-content-for-ai-search/): Semrush's 304,805-URL citation study, Growth Memo/Search Engine Journal's within-paragraph citation analysis, FloTorch's chunking benchmark, entity-clarity and semantic-depth guidance (checked Nov 17, 2026)
- [How to Get Cited by ChatGPT](https://www.signalux.co/blog/how-to-get-cited-by-chatgpt/): structural baseline for comparison (Day 1)

**v0.1, original research base:**

- [AEO content structure: AirOps](https://www.airops.com/blog/AEO-content-structure)
- [How to Format Your Blog Posts for AI Search: Perplexity, ChatGPT, Claude, and Gemini: Gaurav Tiwari](https://gauravtiwari.org/format-blog-posts-for-ai-search/)
- [The Blog Post Structure That Google (and Readers) Love: CrazyEgg](https://www.crazyegg.com/blog/blog-post-structure/)
- [AI Search Content Structure: Formatting for Maximum Visibility (2026): Stackmatix](https://www.stackmatix.com/blog/ai-search-content-structure)
- [How Should You Structure a Blog Post So AI Models Actually Cite It?: CrafterCMS](https://craftercms.com/blog/content-management/how-should-you-structure-a-blog-post-so-ai-models-actually-cite-it)

## Addendum (Nov 28, 2026): new patterns from the FAQ-schema and Claude-ranking posts

Everything above this line is untouched. This addendum is pure addition, from auditing the two posts published after v0.4 locked: "Is FAQ Schema Still Worth It in 2026?" (Nov 25) and "How to Rank in Claude (and Rank on Claude)" (Nov 26). It adds new mandatory rules and flags open drift it found; it does not change, soften, or override a single rule already written above.

### New structural and voice patterns, mandatory going forward

1. **Illustrated info-cards for process steps, comparisons, and checklists.** First used on the Claude-ranking post: a bordered, tinted card block (`class="viz"`) holding a labeled pill, a short heading, and a grid of smaller cards (`step-card`, `bot-card`, `q-item`, `check-card`), used for a retrieval pipeline, a crawler-by-crawler comparison, a numbered question list, and a page-readiness checklist. Use this instead of a plain bulleted list whenever the content is genuinely a multi-step process, a side-by-side comparison of named things, or a checklist someone will scan rather than read as prose. Don't force it onto content that's really just a list, plain bullets still win there.
2. **A dedicated "My Read on This" section for personal interpretation, kept separate from cited fact.** First used on the FAQ-schema post. This is the resolution of the open question in v0.3/v0.4 about how much first-person voice should carry over: give it its own H2, explicitly labeled as Tj's read, so a reader (and a model) can tell clearly where sourced fact ends and Tj's own interpretation starts. Mandatory on any post where the post is making a judgment call, not just reporting what happened.
3. **A single upfront "facts checked on [date]" line, in addition to per-claim checked-dates, not instead of them.** First used on the Claude-ranking post ("All facts below carry the date they were checked: 26 Nov 2026."), placed right after the opening paragraph. Keep this and keep tagging individual claims with their own checked-date where it adds precision; the upfront line is a floor, not a replacement.
4. **Flag a reasoned model as a model, not just a flagged stat.** Extends the existing "flag unverified claims in the body" rule (v0.4) to cover entire explanations, not only numbers: when a section describes how a system is believed to work, and that belief is reasoned from public documentation rather than confirmed by the vendor, say so in the text itself ("treat this as a model, not a confirmed pipeline"). Same bar as the unverified-stat flag: specific, in the body, not buried in a footer disclaimer.
5. **Reproducible self-tests get their own callout, distinct from cited facts.** When a reader can verify a claim themselves, on their own account or setup, right now, say so explicitly and give the exact steps, and mark it as the one piece of proof in the post the reader doesn't have to take on faith. Don't blend this into the surrounding cited material, it's a different kind of evidence and should read as one.
6. **Companion-post cross-linking when a new post is the narrower or broader version of an existing one.** When a post covers one slice of a topic an earlier post already covered more broadly (or vice versa), add one explicit sentence near the top pointing to the companion piece and what it covers that this one doesn't, and add a reciprocal link back from the earlier post. First used linking the Claude-ranking post and the existing ChatGPT/Claude/Google post.
7. **Tables aren't just for spec comparisons.** Confirmed in practice across these two posts: a dated changelog table (date, what happened), a before/after phrasing comparison table (hard to cite, easy to cite), and a tracking-signals table (signal, what to look for) are all legitimate uses, not deviations from the original rule. Pick the table shape the content actually needs; don't force every table into a feature-comparison grid.

### Drift to flag, not to silently adopt

8. **About the Author bio diverged on one post.** The FAQ-schema post (Nov 25) used the exact locked v0.4 bio, word for word. The Claude-ranking post (Nov 26) used a different, shorter bio instead ("Authored by Sai Teja Challapalli, founder of SignaluX..."), dropping Future Self, the Sept 2024 detail, the BBA, and Hyderabad, and misspelling the company name. The locked v0.4 bio is still the only approved block. If the bio itself needs to change, that's a deliberate edit to the locked text for every future post, not a one-off substitute on a single draft.
9. **Em dashes slipped back in specifically inside short "term, dash, description" bullet lists.** The FAQ-schema post has three (in the schema-type list: Organization schema, Product schema, Article schema). The no-em-dash rule already covers this, this is a note on exactly where it keeps failing: short definitional bullet lists are the one spot that needs a second look before publish.
10. **FAQ-to-closing order is still inconsistent and unresolved.** The FAQ-schema post runs closing, then FAQ, then About the Author. The Claude-ranking post runs FAQ, then closing ("The Takeaway"), then About the Author. Flagging this as open, not picking a side here, since changing it would mean editing the existing structure section above, which this addendum isn't doing.
11. **Illustrated info-card CSS is inline per-page, same unresolved issue as the FAQ accordion.** Noted as "still open" in v0.4 for the accordion; the new `viz`/`step-card`/`bot-card`/`q-item`/`check-card` styles have the identical problem, each post re-pastes its own `<style>` block. Same fix needed, moving both into the shared site stylesheet, is still outstanding.

### Mandatory status of this addendum

Items 1 through 7 above apply to every draft from this point forward, with the same force as every rule already locked in this document: if one of them is skipped on a specific post, the publish note has to say which one and why, exactly as the "This document is 99% mandatory" section above already requires for everything else in this file. Items 8 through 11 are flagged drift and open questions, not new rules, they're listed so they get a decision rather than continuing unnoticed.
