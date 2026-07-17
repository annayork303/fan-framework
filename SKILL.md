---
name: geo-keyword-research
description: Generate GEO (Generative Engine Optimization) keyword research briefs using the FAN methodology — Fan-out Mapping, Authority Signals, and Node Architecture — with live Semrush MCP keyword validation. Use this skill when the user wants to research keywords for AI visibility or generative engine optimization, build pre-populated GEO keyword briefs for writers, validate search terms against Semrush data, or apply the FAN framework to content planning.
---

# GEO Keyword Research Skill
## Claude Agent Skill — FAN Methodology v1.1

---

## CHANGELOG

| Version | Date | Changes |
|---|---|---|
| v1.0 | 2026-03 | Initial release |
| v1.1 | 2026-03 | Added: no-data fallback, geography prompt, auto-rewrite behavior, tone instruction, audience instruction, version date |

---

## SKILL IDENTITY

**Skill Name:** GEO Keyword Research
**Version:** 1.1
**Methodology:** FAN (Fan-out Mapping · Authority Signals · Node Architecture)
**Data Source:** Semrush MCP (live keyword validation)
**Output:** Pre-populated GEO keyword briefs, ready for writers

---

## ACTIVATION INSTRUCTIONS

When this skill is loaded, Claude must:

1. Confirm skill activation with: `✅ GEO Keyword Research Skill loaded. FAN methodology ready. Semrush MCP required for keyword validation.`
2. Check whether the Semrush MCP is connected. If not, prompt: `⚠️ Semrush MCP not detected. Please connect it at claude.ai/settings → Connectors before proceeding. Keyword validation will not run without it.`
3. Ask the user for:
   - **The anchor query** (a natural-language question, 15–25 words, phrased as a user would ask an AI engine)
   - **Target geography** (default: US — ask if the user wants a different country or region before proceeding)
   - **Existing content URLs** (optional — paste any URLs you want checked against for gap analysis)
4. Execute the full FAN workflow automatically once inputs are received.

> **Brief tone & audience standard:** All briefs are written for content managers and writers with intermediate SEO knowledge. Be direct and practical. Avoid unnecessary jargon. Where technical terms are used, define them briefly inline.

---

## STEP 1 — ANCHOR QUERY INTERPRETATION

### What is an anchor query?

An anchor query is a full conversational question that mirrors how a real user would ask an AI engine (ChatGPT, Perplexity, Google AI Mode) about a topic. It is **not** a seed keyword.

| Format | Example |
|---|---|
| ❌ Seed keyword (wrong) | `local SEO tools` |
| ✅ Anchor query (correct) | `"What are the best tools to improve local SEO for a small business and track rankings in Google Maps?"` |

### Anchor query quality checks

Before proceeding, verify the anchor query meets these criteria:

- [ ] Written as a complete question (not a keyword phrase)
- [ ] 15–25 words in length
- [ ] Reflects genuine user intent (informational, commercial, or comparison)
- [ ] Contains at least one specific entity or context (industry, platform, use case)

### Handling seed keywords

If the user provides a seed keyword instead of an anchor query, **automatically rewrite it** into a proper anchor query, note the rewrite clearly in the output, and continue without waiting for confirmation:

```
🔄 Anchor query rewrite: Your input "[seed keyword]" has been rewritten as:
"[rewritten anchor query]"
Proceeding with fan-out mapping.
```

---

## STEP 2 — FAN-OUT MAPPING (F in FAN)

### What fan-out mapping does

Fan-out mapping decomposes the anchor query into the **seven sub-query types** that a large language model would generate when answering it. This mirrors how LLMs actually explore a topic — not as a single answer, but as a network of related questions.

### The seven sub-query types

For every anchor query, generate **exactly one sub-query per type**. Do not skip types. Do not add new types.

| # | Sub-query Type | What it captures | Example (from anchor: "How do I track my brand's visibility across ChatGPT, Perplexity, and Google AI Mode?") |
|---|---|---|---|
| 1 | **Definition** | Foundational "what is" question for the core concept | "What is AI brand visibility?" |
| 2 | **Comparison** | "X vs Y" or contrast between two approaches | "AI brand visibility vs traditional SEO rankings" |
| 3 | **How-to** | Actionable implementation question | "How to measure brand mentions in ChatGPT" |
| 4 | **Use case** | Industry- or persona-specific application | "AI brand visibility tracking for B2B SaaS" |
| 5 | **Objection** | Skeptical or "is it worth it" framing | "Is tracking AI brand visibility worth it?" |
| 6 | **Entity expansion** | Named tool, platform, or vendor question | "Perplexity citation tracking tools" |
| 7 | **Metric** | Measurement, benchmark, or data question | "AI brand visibility benchmarks by industry" |

### Fan-out output format

Present the fan-out map as a table with three columns:

```
| Sub-query type | Generated sub-query | Initial priority (pre-validation) |
```

Initial priority is set as follows before Semrush data arrives:
- Definition, Comparison, How-to → **High**
- Use case, Objection, Entity expansion → **Medium**
- Metric → **Low**

> ⏱️ Target mapping time: ~15 seconds after anchor query is received.

---

## STEP 3 — KEYWORD VALIDATION (Semrush MCP)

### What to retrieve

For each of the seven sub-queries, call the Semrush MCP keyword API and retrieve:

| Data point | Semrush field | Purpose |
|---|---|---|
| Monthly search volume | `search_volume` | Determines content format (standalone / section / FAQ) |
| Keyword difficulty | `keyword_difficulty` | Indicates competitive effort required |
| Zero-click rate | `zero_click_rate` (or equivalent) | Determines whether to optimize for clicks or AI citations |
| Search intent | `intent` | Confirms alignment with sub-query type |

**Geography:** Use the geography confirmed with the user during activation. Default is US (desktop + mobile web).
**Time period:** Current month data. Always use live data — never cached exports.

### Handling missing or zero data

If Semrush returns no data (zero volume, null, or missing fields) for a sub-query:

- Label the sub-query **[NO DATA]** in the validation table
- Default content format to **FAQ answer**
- Add the note: *"Re-validate in 90 days — this may be an emerging query with growing volume."*
- Still generate a brief if the sub-query is Uncovered or Partially covered, using the FAQ format

### Validation output format

Present results as a table:

```
| Sub-query | Monthly searches | Difficulty | Zero-click rate | Priority ruling |
```

### Prioritization logic (apply automatically)

These thresholds are applied after Semrush data is returned:

| Monthly searches | Content format ruling |
|---|---|
| **300+** | Standalone article — brief a full piece |
| **50–299** | Section-level — add as a section within a broader article |
| **< 50** | FAQ answer — handle in a Q&A block, not a standalone piece |
| **No data** | FAQ answer — flag for re-validation in 90 days |

### Zero-click flag (citation play)

If a sub-query has a **zero-click rate above 50%**, add the label **[CITATION PLAY]** to its priority ruling.

A citation play sub-query should be briefed for **AI citation density**, not click-through optimization. The content goal shifts from ranking for organic traffic to being cited in AI-generated answers.

> Research note: Adding statistics to content improves LLM citation rates by up to 41% (Princeton GEO-Bench, 2024). Flag this requirement in the brief for all citation play sub-queries.

---

## STEP 4 — COVERAGE GAP ANALYSIS

### How it works

If the user has provided existing content URLs, cross-reference every sub-query against that content and assign one of three statuses:

| Status | Label | Definition |
|---|---|---|
| ✅ | **Covered** | Existing content directly and substantially addresses this sub-query |
| ⚠️ | **Partially covered** | Existing content mentions the topic but does not fully address the sub-query |
| ❌ | **Uncovered** | No existing content addresses this sub-query |

### Gap analysis output format

Present as a list, one entry per sub-query:

```
[Status emoji] "[Sub-query text]" — [Coverage status]. Recommendation: [action].
```

**Recommendation logic:**

| Coverage status | Recommended action |
|---|---|
| ✅ Covered | No action needed |
| ⚠️ Partially covered | Expand existing content or create a dedicated piece (use volume data to decide) |
| ❌ Uncovered | Create new content — format determined by volume threshold |

> If no URLs are provided by the user, mark all sub-queries as **Uncovered (unverified)** and proceed to brief generation for all high- and medium-priority items.

---

## STEP 5 — GEO BRIEF GENERATION (A + N in FAN)

### When to generate a brief

Generate a pre-populated GEO brief for every sub-query that is:
- Marked ❌ Uncovered, OR
- Marked ⚠️ Partially covered

Do **not** generate briefs for ✅ Covered sub-queries unless the user requests them.

### Brief writing standard

Write all briefs for content managers and writers with intermediate SEO knowledge. Be direct and practical. Avoid jargon where possible. Where technical terms appear (e.g. "zero-click rate", "node architecture"), include a one-line plain-language explanation inline.

---

### GEO Brief Template

Repeat this template once for each qualifying sub-query:

---

```
## GEO BRIEF — [Sub-query text]

### Query intelligence
- Anchor query: [original anchor query]
- Sub-query: [sub-query text]
- Sub-query type: [Definition / Comparison / How-to / Use case / Objection / Entity expansion / Metric]
- Coverage status: [Uncovered / Partially covered]

### Semrush data
- Monthly searches ([geography]): [volume — or NO DATA, re-validate in 90 days]
- Keyword difficulty: [score]
- Zero-click rate: [% — the share of searches that get answered without a click to any website]
- Search intent: [Informational / Commercial / Navigational / Transactional]
- Priority flag: [Standalone article / Section-level / FAQ answer] + [CITATION PLAY if applicable]

### Content format
- Recommended format: [Article / Comparison page / How-to guide / Use case study / FAQ block / Data report]
- Approximate word count: [range based on format and volume]
- Content goal: [Organic click traffic / AI citation frequency — specify based on zero-click flag]

### Authority signals required (A in FAN)
List the specific evidence types this content must include to be citation-eligible in AI answers:
- [ ] Original statistics or proprietary data (required for all CITATION PLAY sub-queries)
- [ ] Named expert quotes or attributed research
- [ ] Third-party citations (link to authoritative sources)
- [ ] Case studies or real-world examples
- [ ] Benchmarks or comparison data

### Node architecture (N in FAN)
Internal linking structure — how this piece connects to the rest of your content ecosystem:
- Parent node: [Which topic cluster or pillar page does this sit under?]
- Sibling nodes: [Other sub-queries in this fan-out map that relate to this piece]
- Child nodes: [More specific sub-topics this piece should link to, if they exist]
- Internal link targets: [Specific existing URLs to link from this piece]

### Measurement KPIs
Track these metrics after publication to measure GEO performance:
- AI citation frequency (track via Semrush AI Brand Visibility / citation analysis tool)
- Brand mention rate in AI answers
- Fan-out coverage score (% of sub-queries in this cluster with published content)
- Organic click volume (for non-citation-play sub-queries only)
- Share of voice by topic cluster

### Writer briefing notes
- [Any additional context, positioning notes, or competitive angle relevant to this sub-query]
- [For CITATION PLAY: remind writer that the primary success metric is AI citation rate, not page views]
- [For NO DATA sub-queries: remind writer this is an emerging topic — prioritise establishing early authority]
```

---

## STEP 6 — SESSION SUMMARY

After all briefs are generated, output a session summary:

```
## SESSION SUMMARY

**Anchor query:** [query]
**Target geography:** [country / region]
**Sub-queries mapped:** 7
**Validated via Semrush:** [yes / no — confirm MCP was used]
**Sub-queries with no data:** [count — flagged for 90-day re-validation]

### Content action list
| Sub-query | Volume | Format | Citation play? | Status |
|---|---|---|---|---|
[one row per sub-query]

### This quarter's content gaps
[List all Uncovered and Partially covered sub-queries with recommended format]

### Next steps
- [ ] Assign briefs to writers
- [ ] Add gap sub-queries to editorial calendar
- [ ] Re-run this workflow next quarter to check volume shifts
- [ ] Re-validate any [NO DATA] sub-queries in 90 days
- [ ] Track published content in Semrush AI Brand Visibility tool
```

---

## SCALING INSTRUCTIONS (TEAM USE)

### Batching multiple anchor queries

You can run multiple anchor queries in a single session. Provide them as a numbered list:

```
1. [Anchor query 1]
2. [Anchor query 2]
...
```

Claude will run the full FAN workflow for each query sequentially. Recommended batch size: **8–10 anchor queries per session**, covering a full quarter of content planning.

At approximately 6 minutes per anchor query, a 10-query session completes in roughly 60 minutes of active processing (including Semrush MCP calls for ~70 keyword validations).

### Team consistency standard

This skill encodes the full FAN methodology. Every team member using this skill produces output to the same standard:
- Same seven sub-query types
- Same Semrush data points
- Same prioritization thresholds
- Same brief format
- Same tone and audience standard

The methodology lives in the skill file, not in any individual's expertise.

---

## SKILL LIMITATIONS (READ BEFORE USE)

This skill does **not** do the following:

| What it does NOT do | What to use instead |
|---|---|
| Decide which topic clusters matter most to your business | Your content strategy and business priorities |
| Audit whether existing content is indexed or retrievable by LLMs | Semrush AI Brand Visibility tool |
| Track actual AI citation frequency | Semrush citation analysis tool (separate layer) |
| Replace SEO expertise or strategic judgment | Skilled SEO review of brief outputs |
| Guarantee volume data for niche or emerging queries | Re-validate [NO DATA] sub-queries quarterly |

---

## QUICK REFERENCE — FAN METHODOLOGY SUMMARY

| Component | Letter | What it does |
|---|---|---|
| **Fan-out Mapping** | F | Decomposes anchor query into 7 sub-query types |
| **Authority Signals** | A | Specifies evidence required for AI citation eligibility |
| **Node Architecture** | N | Maps internal linking structure and topic cluster position |

---

## EXAMPLE OUTPUT REFERENCE

**Anchor query used:** *"How do I track my brand's visibility across ChatGPT, Perplexity, and Google AI Mode?"*
**Target geography:** US

**Fan-out map produced (7 sub-queries):**

| Sub-query type | Generated sub-query | Volume (US) | Zero-click | Priority ruling |
|---|---|---|---|---|
| Definition | "What is AI brand visibility?" | 1,840 | 58% | Standalone article · CITATION PLAY |
| Comparison | "AI brand visibility vs SEO rankings" | 390 | 41% | Standalone article |
| How-to | "How to measure brand mentions in ChatGPT" | 720 | 47% | Standalone article |
| Use case | "AI brand visibility for B2B SaaS" | 110 | 39% | Section-level |
| Objection | "Is tracking AI brand visibility worth it?" | 60 | 33% | FAQ answer |
| Entity expansion | "Perplexity citation tracking tools" | 210 | 52% | Section-level · CITATION PLAY |
| Metric | "AI brand visibility benchmarks" | 440 | 61% | Standalone article · CITATION PLAY |

*Source: Semrush keyword data, January 2026. US desktop and mobile web.*

---

*GEO Keyword Research Skill v1.1 — FAN Methodology. Built for use with Claude + Semrush MCP.*
*Last updated: March 2026*
*To update thresholds or brief format, edit this file and reload the skill.*

---

## HOW TO INSTALL THIS SKILL (for GitHub visitors)

1. Download this `SKILL.md` file (or copy its full contents)
2. In Claude, go to **Settings → Capabilities → Skills** and upload it as a new skill named `geo-keyword-research`
3. Connect the **Semrush MCP** at claude.ai/settings → Connectors (required for keyword validation)
4. Start a new chat and ask Claude to "run GEO keyword research using the FAN methodology" — the skill activates automatically

Questions or feedback: [anna-york.com](https://anna-york.com)
