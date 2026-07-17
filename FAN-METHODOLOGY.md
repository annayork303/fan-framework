# The FAN Methodology — Full Documentation

**Version 1.1 · Anna York, Citation School · 2026**

FAN is a six-step workflow for GEO (Generative Engine Optimization) keyword research. It takes a single conversational question — the kind a real user asks ChatGPT or Perplexity — and turns it into a validated, prioritized set of content briefs designed to earn AI citations.

---

## Step 1 — Start with an anchor query, not a keyword

An **anchor query** is a full conversational question that mirrors how a real user asks an AI engine about a topic. It is not a seed keyword.

| Format | Example |
|---|---|
| ❌ Seed keyword (wrong) | `local SEO tools` |
| ✅ Anchor query (correct) | "What are the best tools to improve local SEO for a small business and track rankings in Google Maps?" |

A good anchor query is:

- A complete question, 15–25 words
- Reflective of genuine user intent (informational, commercial, or comparison)
- Anchored to at least one specific entity or context (industry, platform, use case)

If you only have a seed keyword, rewrite it into a question before proceeding.

## Step 2 — Fan-out Mapping (F)

LLMs don't answer a question as a single lookup. They explore it as a network of related sub-questions. Fan-out mapping decomposes the anchor query into the **seven sub-query types** an LLM generates when answering it — exactly one per type, no skipping, no additions.

| # | Sub-query type | What it captures | Example |
|---|---|---|---|
| 1 | **Definition** | Foundational "what is" question | "What is AI brand visibility?" |
| 2 | **Comparison** | "X vs Y" contrast | "AI brand visibility vs traditional SEO rankings" |
| 3 | **How-to** | Actionable implementation | "How to measure brand mentions in ChatGPT" |
| 4 | **Use case** | Industry/persona application | "AI brand visibility tracking for B2B SaaS" |
| 5 | **Objection** | Skeptical framing | "Is tracking AI brand visibility worth it?" |
| 6 | **Entity expansion** | Named tool/platform/vendor | "Perplexity citation tracking tools" |
| 7 | **Metric** | Measurement and benchmarks | "AI brand visibility benchmarks by industry" |

Pre-validation priority defaults: Definition, Comparison, How-to → **High**. Use case, Objection, Entity expansion → **Medium**. Metric → **Low**.

## Step 3 — Keyword validation

Validate every sub-query against live keyword data (the reference implementation uses the Semrush MCP). Retrieve four data points per sub-query:

| Data point | Purpose |
|---|---|
| Monthly search volume | Determines content format (standalone / section / FAQ) |
| Keyword difficulty | Indicates competitive effort required |
| Zero-click rate | Determines whether to optimize for clicks or AI citations |
| Search intent | Confirms alignment with the sub-query type |

**Format thresholds:**

| Monthly searches | Content format ruling |
|---|---|
| 300+ | Standalone article |
| 50–299 | Section within a broader article |
| < 50 | FAQ answer |
| No data | FAQ answer — re-validate in 90 days (may be an emerging query) |

**The zero-click flag (citation play).** If a sub-query's zero-click rate exceeds **50%**, label it **CITATION PLAY**. Its content goal shifts from ranking for organic traffic to being cited inside AI-generated answers — the success metric is AI citation rate, not page views. Research on GEO methods has found that adding statistics to content can improve LLM citation rates by up to 41% (Princeton GEO-Bench, 2024), so original data is mandatory for citation-play content.

## Step 4 — Coverage gap analysis

Cross-reference each sub-query against your existing content and assign a status:

| Status | Definition | Action |
|---|---|---|
| ✅ Covered | Existing content directly and substantially addresses it | No action |
| ⚠️ Partially covered | Topic mentioned but not fully addressed | Expand or create a dedicated piece (use volume data to decide) |
| ❌ Uncovered | No existing content addresses it | Create new content — format per the volume thresholds |

If no existing content is available, treat all sub-queries as uncovered and proceed to briefing all high- and medium-priority items.

## Step 5 — GEO brief generation (A + N)

Generate a brief for every uncovered or partially covered sub-query. Each brief includes:

**Query intelligence** — anchor query, sub-query, type, coverage status.

**Validation data** — volume, difficulty, zero-click rate, intent, format ruling, citation-play flag.

**Content format** — recommended format, word count range, and the content goal: organic click traffic *or* AI citation frequency (determined by the zero-click flag).

**Authority Signals (the A in FAN)** — the evidence types the content must include to be citation-eligible:

- Original statistics or proprietary data (required for all citation-play briefs)
- Named expert quotes or attributed research
- Third-party citations to authoritative sources
- Case studies or real-world examples
- Benchmarks or comparison data

**Node Architecture (the N in FAN)** — where the piece sits in your content ecosystem:

- Parent node: the topic cluster or pillar page it belongs under
- Sibling nodes: related sub-queries from the same fan-out map
- Child nodes: more specific sub-topics it should link to
- Internal link targets: specific existing URLs to link from the piece

## Step 6 — Measurement

Track post-publication:

- AI citation frequency (via an AI brand visibility / citation analysis tool)
- Brand mention rate in AI answers
- Fan-out coverage score — the % of sub-queries in a cluster with published content
- Organic click volume (non-citation-play content only)
- Share of voice by topic cluster

Re-run the workflow quarterly to catch volume shifts, and re-validate any no-data sub-queries after 90 days.

---

## What FAN does not do

| Not covered by FAN | Use instead |
|---|---|
| Deciding which topic clusters matter to your business | Your content strategy |
| Auditing whether content is indexed/retrievable by LLMs | An AI brand visibility tool |
| Tracking actual AI citation frequency | A citation analysis tool |
| Replacing SEO expertise and strategic judgment | Skilled SEO review of brief outputs |

---

## Run it automatically

A Claude Agent Skill implementing this entire workflow — including Semrush MCP validation and auto-generated briefs — is included in this repository: [`skill/SKILL.md`](skill/SKILL.md).

---

*© 2026 Anna York / Citation School. Released under CC BY 4.0 — free to use, adapt, and teach with attribution.*
