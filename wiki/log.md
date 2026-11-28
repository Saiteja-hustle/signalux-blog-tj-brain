# Log

Append-only record of all wiki operations.

---

## 2026-11-28 — Initial ingestion

**Sources ingested**: `raw/signalux/format-guidelines.md`, `raw/signalux/content-bank.md`, `raw/signalux/sop.md`, `raw/signalux/case-study-system.md`, `raw/signalux/dr-growth-system.md` (all copied 28 Nov 2026 from `Saiteja-hustle/signalux-b2bsaas`, per `raw/README.md`).

**Pages created** (16 total):

- `index.md`, `log.md`
- `signalux.md`
- `daily-blog-format-guidelines.md`
- `monthly-content-sop.md`
- `17-day-topic-bank.md`
- `case-study-system.md`
- `dr-growth-system.md`
- `aeo-citation-signals.md`
- `domain-rating.md`
- `eeat-ymyl.md`
- `schema-markup.md`
- `llms-txt.md`
- `topic-cluster-and-internal-linking.md`
- `open-seo-keyword-validation.md`
- `key-takeaways-block.md`
- `people-also-ask-paa.md`

**What changed**: Full initial ingestion — no prior wiki existed. Five source documents, each covering a distinct part of the Signalux content system, were summarized into one page each, then 10 cross-cutting concept pages were created to carry ideas that recur across multiple sources (citation-lift data, Domain Rating, E-E-A-T/YMYL, schema markup, llms.txt, topic clusters/internal linking, Open SEO validation, the Key Takeaways block, and PAA).

**Open items flagged during ingestion**:

- Several citation-lift figures in `aeo-citation-signals.md` (Surfer's 405,576-overview study, Ahrefs' 300K-keyword CTR study, FloTorch's chunking benchmark) are cited by format-guidelines.md secondhand, via Signalux's own blog posts, not from a primary source directly ingested into this wiki. Marked "needs verification" on that page.
- The actual published posts (Days 1-17 of the blog, the 5 case studies) are not yet in `raw/` or the wiki — `raw/README.md` already flags this as the next ingestion pass.
- Two posts mentioned in the format-guidelines.md Nov 28 addendum ("Is FAQ Schema Still Worth It in 2026?" and "How to Rank in Claude (and Rank on Claude)") are referenced but not themselves ingested as sources.
