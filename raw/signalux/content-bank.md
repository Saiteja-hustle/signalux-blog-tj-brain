# November 17-Day AI SEO How-To Bank + Learning Checkpoint

Nov 9, 2026

## Why this exists

The 10-day SOP proved the pipeline (research → content MD → draft → verify → publish) but produced zero learning — topics went straight from label to draft with no step where Tj actually read anything. This doc fixes two things at once: it switches the next 14 days from "best tools" listicles to how-to format (how-tos compound into topical authority for AI SEO/AEO faster than list posts, and match how people actually phrase questions to AI search engines), and it inserts a mandatory learning checkpoint between topic-lock and draft so every post is downstream of 15–20 minutes of Tj's own reading and raw notes, not just a topic name.

## Daily process (unchanged steps, one new step inserted)

This is the day-level loop only (Phase 5 of the monthly cycle). The full monthly system — seed research → Open SEO volume validation → topic lock-in → the 15-day GitHub context sync that feeds this — is written up in the [November Daily Blog SOP](https://claude.ai/artifact/2XHhYpidMtKnRyAvcmRL1s).

1. **Topic + format already sorted** — comes from the 14-day bank below, no daily decision needed.
2. **Learning checkpoint (new)** — before saying "let's write," spend 15–20 minutes on that day's prompt, either way: **(1) Execute** — do the small task yourself, or on a real client's actual site/data if you have one, and note what you found; or **(2) Read** — learn the topic from the suggested resource instead of doing it hands-on. Either way, drop your notes in the Content MD project.
3. **Draft** — say "let's write"; Content MD writes the blog post using the topic, format, and your notes.
4. **Verify + publish** — review for whether you'd read it yourself, publish to signalux.co.
5. **Medium** — Claude Medium project pulls the latest published post, writes in Medium format/trends.
6. **X** — Claude X project pulls the latest published post, writes in your X voice/format.

Your input stays exactly where it already was: topic/format research (done once for all 14 days here), the new learning notes per day, and final verification at steps 4–6.

## Before locking topics: run these through Open SEO

The 14 below are drafts, not proof of demand. Don't write against any of them until they clear your volume bar. Paste these seed phrases into Open SEO and pull volume + whether the SERP already shows an AI Overview (if it does, a blog post is competing against Google itself, not just other sites).

| Theme | Seed phrases to check |
| --- | --- |
| AI Overviews / citations | ai overview seo, how to get cited by chatgpt, how to rank in ai overviews |
| PAA / featured snippets | people also ask seo, how to get featured snippet, paa optimization |
| GSC / first-party data | google search console content ideas, gsc query report seo |
| Topical authority / clusters | topic cluster seo, content silo strategy, internal linking seo |
| Schema / structured data | schema markup for seo, faq schema, howto schema |
| llms.txt | llms.txt, llms.txt seo, ai crawler file |
| E-E-A-T | eeat seo, eeat for small business, how to show eeat |
| AI search tracking | track ai search rankings, chatgpt seo tracking, ai search visibility tool |
| Competitor/question gaps | competitor keyword gap, question keyword research |

Set a minimum volume bar before you check (even a rough one — e.g. 50+/mo, or just "nonzero and not AI-Overview-locked"). Whatever clears it becomes the 14. Whatever doesn't gets dropped, not rewritten into something vaguer to force a pass.

## Validated topics (locked from Open SEO data)

These replace the draft 14-day bank's guesses for the themes checked so far. Near-duplicate keyword variants are merged into one post each, not written separately.

### Theme 1 — AI Overviews / citations (3 topics)

1. **How to get cited by ChatGPT.** Keyword: "how to get cited by chatgpt" (170 vol, KD 9). Lowest difficulty in the whole theme and an exact-match title — almost nothing is competing for it yet.
2. **How to rank in AI Overviews.** Merges "how to rank in ai overviews" (140, KD 19), "how to rank in google ai overviews" (110, KD 32), "how to rank in ai search results" (90, KD 17). Same question asked three ways; one post covers all three.
3. **How to optimize content for AI search.** Merges "how to optimize content for ai search" (210, KD 37), "optimize website for ai search" (90, KD 24). Highest volume of the cluster; broader "how to prepare your content" angle, distinct from the ranking-outcome angle in #2.

*Dropped:* "ai overview search" (1,300 vol) has volume but KD 64 — too hard for a DR-5 site to win outright; folded in as a supporting phrase inside #2/#3, not a headline. "ai overview seo" / "ai overview and seo" / "google ai overview seo impact" are bare head-term variants, not separate questions — skipped.

### Theme 2 — PAA / featured snippets (2 topics)

1. **How to get a featured snippet on Google.** Merges "how to get featured snippet" (90, KD 29), "how to get a featured snippet on google" (10, KD 11).
2. **How to rank in People Also Ask (PAA SEO).** Merges "how to optimize for people also ask" (70, KD 26), "how to rank in people also ask" (40, KD 11), "people also ask seo" (20, KD 1 — essentially uncontested). "what is people also ask" and "people also ask schema" fold in as sections inside this post rather than their own titles.

*Dropped:* "people also ask" (2,900) and "google people also ask" (3,600) looked like the biggest numbers in the raw export, but they're people asking what the PAA box is or wanting the meme version — not practitioner intent. Not real topics.

### Theme 4 — Topical authority / clusters (4 topics)

1. **What a topic cluster is and how to build one.** Merges "topic clusters" (260, KD 34), "what is a topic cluster" (70, KD 36), "topic cluster examples" (70, KD 18), "topic clusters and pillar pages" (50, KD 29), "content cluster example" (30). "Keyword mapping" (170, KD 25) folds in as the how-to step, not a separate post.
2. **How to fix keyword cannibalization.** Standalone — "keyword cannibalization" (390, KD 37) is a distinct problem, not a cluster variant, and carries the highest CPC in the dataset so far ($310), a real pain point despite informational intent.
3. **Why internal linking matters for SEO.** Merges "internal linking and seo" + "seo internal linking" (590 each, same phrase reordered), "why are internal links important for seo" (90), "does internal linking help seo" (90), "what is internal linking in seo" (50), "how does internal linking help seo" (40).
4. **Internal linking best practices / how to audit your links.** Kept separate from #3 — meaningfully easier to rank (KD 13–21 vs KD 39–41) and answers "how," not "why." Merges "internal linking best practices" (90), "internal link audit" (110), "internal linking checker" (140), "internal linking seo strategy" (90). Anchor text ("anchor text html," "descriptive anchor text," 70–90 vol) folds in as a section here.

*Dropped:* "url checker" (14,800), "da pa checker" (9,900), "backlink generator" (260), "best backlink checker" (170), "external link icon" (720) — unrelated tool-shopping queries. "internal link debate" / "what is an internal link in debate" / "link turn debate" — false match on competitive-debate jargon, not SEO.

### Theme 5 — Schema / structured data (2 topics)

1. **What schema markup is and how to add it for SEO.** Merges "what is schema markup in seo" (140, KD 33), "how to add schema markup in wordpress" (40, KD 24), "types of schema markup" (70, KD 34), "how to use schema markup for seo" (50, KD 57), "why/how important is schema markup for seo" (10–20, KD 38–53). Organization schema (260, KD 21) and Product schema (210, KD 36) fold in here as the concrete type examples, not a separate post — they answer the same "types of schema markup" question, not a new one.
2. **FAQ schema: how to add it, and is it still worth it.** Merges "faq schema" (720, KD 29), "faq page schema example" (390, KD 24), "what is faq schema" (90, KD 28), "is faq schema still relevant" (30, KD 23), "how to use faq schema" (30).

*Dropped:* "schema validator," "rich results test," "schema markup validator," "schema generator/checker/testing tool" variants (1,000–8,100 vol) — tool-shopping intent, same pattern as the banned "best tools" posts. "json schema validator/generator" and "unstructured/semi-structured data" — false matches on the word "schema" from an unrelated domain (dev data-validation, data science). "local business schema generator" (110, KD 9 — the easiest keyword in the set) — wrong audience, local-business SEO not B2B SaaS. "howto schema" (the third original seed) — zero rows anywhere, no search demand exists for that phrase.

### Theme 6 — llms.txt (1 topic)

1. **What is llms.txt, and how to set one up.** Merges the bare term "llms.txt" (5,400, navigational — people finding out what it is, not navigating to a brand) and "what is llms.txt" (480, informational) — same intent, different phrasing length. "how to create llms.txt file" (10 vol) is too thin to carry its own post, so it folds in as the practical setup section.

*Dropped:* "llms.txt generator," "llms.txt validator," "llms.txt directory" (40–480 vol) — tool-seeking, same pattern banned in Themes 1, 4, and 5. Mention generator/validator tools as options inside the setup section, don't title a post around finding one.

### Theme 7 — E-E-A-T (2 topics)

1. **What is E-E-A-T, and how to improve it.** Merges "eeat seo" (590, KD 85 — too hard, skip as title target), "what is eeat/e-e-a-t in seo" (140, KD 54), "e-e-a-t signals" (140, KD 54), "eeat seo meaning" (70, KD 42), "e-e-a-t checklist" (40, KD 0 — the real target), "how to improve e-e-a-t" (10). "eeat and ai" / "llm seo eeat" (10 vol each) fold in as a closing section on E-E-A-T mattering more for AI search — too thin for their own post.
2. **What is YMYL content, and why it matters for SEO.** Kept separate from #1 — a genuinely different Google guideline term, not a variant. Merges "ymyl meaning" (260, KD 13), "ymyl seo" (50, KD 31), "ymyl topics" (50, KD 0), "ymyl content" (40, KD 0), "what is ymyl content" (30, KD 0), "google ymyl" (40, KD 41).

*Dropped:* "google earth" and its variants (18,100–5,000,000 vol) — false match on the word "google," nothing to do with SEO. All "google quality rater guidelines" rows, foreign-language rows, "search quality rater salary" — job-search intent, not content.

### Theme 8 — AI search tracking / AEO & GEO (2 topics)

16. **How to track if your brand is being mentioned in AI search** — merges "how to track brand mentions in ai search" (210), "best ways to track brand mentions in ai search" (30), and "how to track ai search visibility" (10) with the informational-intent slice of the ai-visibility tracker/checker/score/audit cluster (320/390/320/320/210/170) once vendor-brand variants (Semrush, Ahrefs, etc.) are stripped out.
17. **What is AEO and GEO (and how do they differ from SEO)** — merges "what is seo and aeo" (110), "what is geo in seo" (260), and "aeo and geo in digital marketing" (90).

*Dropped:* the entire batch's tool-brand noise (Turnitin, Surfer SEO, Notta AI, Peec AI, Sonix AI, Jamie AI, Profound AI, Amplitude AI, RankScale AI, iQrush, LightSite AI) and vendor-dashboard navigational queries (every "Semrush/Ahrefs ai visibility checker" variant); generic tool-shopping ("best ai seo tools," "free ai seo tools," "seo report/audit generator free," "website audit checklist," "best seo tools for beginners"); unrelated broad-match noise ("google earth," "google search console," "google trends"); and "optimize website for ai search" (90) as a near-duplicate of Day 3's already-locked "how to optimize content for AI search."

### Theme 9 — Competitor/question gaps (1 topic)

1. **How to do competitor keyword gap analysis.** Kept over the broader "what is competitor analysis" (880 vol, KD 33) on purpose — specific and practical over generic filler, even at lower volume. Merges "competitor keyword gap analysis" (20, KD 14), "competitor keyword gap" (10), "how to do competitor keyword analysis" (20), "how to do competitor keyword research" (10), plus "find questions your customers are asking" (30) as a subsection. Thinnest-volume topic in the whole batch (~90 combined), locked anyway for being on-positioning and specific.

*Dropped:* the "question keyword research" half of this theme's original seed came back essentially empty — real signal either duplicated Theme 2 (people also ask) or was noise: "google trends" (368,000), "answer the public" (18,100 — a competitor tool's brand), "socrative student login" (40,500), "questionpro" (3,600), "alsoasked" variants — all tool/brand names, not content. One false match worth naming: "answer socrates," "socratic method," "gm socrates hourly payroll sign in" matched on "Socrates/Socratic," pulling in ancient philosophy and a GM employee payroll portal — nothing to do with SEO. Also dropped: the bulk of the competitor-analysis tool-shopping cluster (google keyword planner 49,500; ahrefs backlink checker 12,100; spyfu 8,100; and a dozen more) — same tool-shopping pattern banned since Theme 1.

**Running total: 17 locked topics across Themes 1, 2, 4, 5, 6, 7, 8, and 9.** Theme 3 (GSC/first-party data) was dropped for being generic classic-SEO, not AI-search-specific. All 9 themes have now been checked against real Open SEO demand — nothing left pending.

## 17-Day Validated Topic Bank

Every row below cleared an actual Open SEO volume/KD check, theme by theme (see above). This replaces the draft 14 entirely — nothing here is a guess.

| Day | How-to topic | Why this is foundational right now | Why learn this | Learning prompt (15–20 min, before you say "let's write") |
| --- | --- | --- | --- | --- |
| 1 | How to get cited by ChatGPT | Lowest-difficulty keyword in the whole batch (KD 9) with an exact-match title — almost nothing is competing for it yet | You learn how AI models actually choose what to cite, not just how Google ranks pages | **Do:** Search your brand and 3 core topics in ChatGPT and Perplexity — your own site, or a client's if you have one. Note whether you're cited, and which page (if any) is winning instead. **Or read:** An article on how AI models/LLMs decide what to cite. Note 2 patterns it describes. |
| 2 | How to rank in AI Overviews | Merges 3 near-duplicate "how to rank" phrasings (KD 17–32) into one post instead of three competing ones | You learn what makes content "answer-ready" instead of merely keyword-optimized | **Do:** Google 2 target topics, screenshot whether an AI Overview appears. Note which domains it pulls from and what those pages have in common. **Or read:** A guide on what makes content "AI Overview-ready." Note 2 takeaways. |
| 3 | How to optimize content for AI search | Highest-volume keyword in this theme (210, KD 24–37) — the practical "prepare your content" companion to Day 2's ranking outcome | You learn to write content an AI can extract, not just a human can read | **Do:** Reread one of your own posts (or a client's) as if you were an AI deciding whether to cite it. Is the answer extractable in one sentence? Rewrite that sentence if not. **Or read:** An article on writing "AI-extractable" content. Note 2 techniques it recommends. |
| 4 | How to get a featured snippet on Google | A classic SEO mechanic still worth owning — KD 11–29, genuinely winnable | You learn Google's exact answer-formatting mechanics — the same mechanics every AI engine copied | **Do:** Google one of your topics, screenshot the featured snippet if one exists. Note its exact format (paragraph, list, table) and length. **Or read:** A guide on how Google generates featured snippets. Note the 3 formats it favors. |
| 5 | How to rank in People Also Ask (PAA SEO) | KD as low as 1 on the exact-match phrase — essentially uncontested | You learn how search engines break one question into many — the core of query fan-out | **Do:** Google a topic, open the PAA box, expand 3 questions. Write down the pattern in how each one is phrased. **Or read:** An explainer on People Also Ask / query fan-out. Note how one question expands into many. |
| 6 | What a topic cluster is and how to build one | This is literally the model your own 15-day bank is built on | You learn to structure a whole site for authority, not just optimize one post at a time | **Do:** Map 3 of your own posts (or a client's) into a cluster. Where's the missing pillar or link? **Or read:** An article on topic clusters and pillar pages. Note how it structures pillar-to-cluster links. |
| 7 | How to fix keyword cannibalization | Highest CPC in the whole dataset ($310) — a real, expensive pain point despite informational intent | You learn to see your own site the way Google sees it: competing pages, not separate posts | **Do:** Search site:signalux.co plus one of your core topics in Google (or a client's domain). See if more than one of your own pages shows up for it. **Or read:** A guide on keyword cannibalization. Note the 2 most common causes it lists. |
| 8 | Why internal linking matters for SEO | Biggest volume in this theme (590) — the explainer half of the internal-linking pair | You learn why Google needs a path to a page, not just the page itself | **Do:** Pick 2 of your posts (or a client's pages). Count how many internal links point to each from the rest of the site. Note the gap. **Or read:** An article on why internal linking matters for SEO. Note 2 reasons beyond "it helps crawling." |
| 9 | Internal linking best practices (how to audit your links) | Same topic as Day 8, meaningfully easier to rank (KD 13–21 vs 39–41) — the "how," not the "why" | You learn the mechanical skill of linking with intent, not habit | **Do:** Manually crawl 5 of your pages (or run a free checker). List any page with zero internal links pointing to it. **Or read:** A guide on internal-linking best practices. Note 2 rules of thumb for anchor text. |
| 10 | What schema markup is and how to add it for SEO | Foundational technical-SEO piece; Organization and Product schema fold in as the concrete type examples | You learn to speak machine-readable — the literal language AI crawlers read | **Do:** View-source on 2 of your own pages (or a client's). Check for a `<script type="application/ld+json">` block. Note what's there or missing. **Or read:** A guide on adding schema markup for SEO. Note 2 schema types beyond FAQ you could use. |
| 11 | FAQ schema: how to add it, and is it still worth it | Biggest standalone volume in this theme (720) | You learn to question a tactic you'd otherwise assume still works | **Do:** Check 2 of your own pages (or a client's) for FAQ schema markup, if any exists. **Or read:** Google's current FAQ rich-result documentation. Note whether FAQ schema still produces the expandable result or has been scaled back. |
| 12 | What is llms.txt, and how to set one up | A brand-new standard — the bare term already pulls 5,400 navigational searches even though almost nobody has one yet | You learn the newest layer of technical SEO before almost anyone else writing about it does | **Do:** Draft a one-page llms.txt file for your own site (or a client's), using the spec as reference. **Or read:** The llms.txt spec at llmstxt.org, end to end. Write 2 sentences on what it's actually for. |
| 13 | What is E-E-A-T, and how to improve it | KD 0 on the checklist variant — the easiest real win in the whole 15 | You learn what "trustworthy content" actually means to Google, not just what sounds trustworthy | **Do:** Audit one of your own posts (or a client's) against the 4 E-E-A-T letters. Note where it's weak. **Or read:** Google's Search Quality Rater Guidelines section on E-E-A-T (or a reputable summary). Write what each of the 4 letters means, in your own words. |
| 14 | What is YMYL content, and why it matters for SEO | Kept separate from E-E-A-T on purpose — a distinct guideline concept, lowest KD in that theme (13) | You learn to recognize which of your own content gets held to a higher bar, and why | **Do:** Decide whether Signalux's own content (or a client's) counts as YMYL. Write your reasoning in 2–3 sentences. **Or read:** An article explaining Google's YMYL guideline. Note 2 example topics outside finance/health. |
| 15 | How to do competitor keyword gap analysis | Locked over the broader "what is competitor analysis" on purpose — specific and practical beats generic filler, even at lower volume | You learn to see your content bank the way a competitor does: what's missing, not just what's there | **Do:** Pick 1 real competitor (a client's, if you have one). Manually compare 5 of their post titles against your own content bank. List 2 topics they cover that you don't. **Or read:** A guide on doing a competitor keyword gap analysis. Note the 2 main methods it describes. |
| 16 | How to track if your brand is being mentioned in AI search | Merges 3 near-duplicate "track brand mentions in AI search" phrasings with the ai-visibility tracker/checker/score/audit cluster, once vendor-brand noise (Semrush, Ahrefs, etc.) is stripped out | You learn to actually monitor your AI-search presence instead of guessing at it | **Do:** Search your brand name in ChatGPT, Perplexity, and Google's AI Overview (your own brand, or a client's). Note whether you're mentioned, and whether a tracking tool shows the same result. **Or read:** An article on how brand-mention tracking for AI search works. Note 2 methods it describes beyond paid tools. |
| 17 | What is AEO and GEO, and how do they differ from SEO | Merges "what is seo and aeo" (110), "what is geo in seo" (260), and "aeo and geo in digital marketing" (90) — ~460 combined informational demand on a genuinely new-standard definitional topic | You learn the vocabulary this whole bank sits inside, before most people writing about it do | **Do:** Write your own one-paragraph definitions of AEO and GEO, then check them against one authoritative source. **Or read:** An article explaining AEO and GEO and how they differ from traditional SEO. Note the 2 biggest differences it names. |

### Sources

- [How to Optimize Content for AI Search Engines (2026 Guide)](https://blog.mean.ceo/?p=8118)
- [AI Search Isn't Keywords, It's Topics](https://www.startuphub.ai/news/ai-search-isn-t-keywords-it-s-topics)
- [AI Search Keyword Research for SEO: A Practical Guide](https://www.texta.ai/api/md/blog/ai-search-keyword-research-seo)
