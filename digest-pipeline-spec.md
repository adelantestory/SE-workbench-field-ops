# Private — Daily Digest Pipeline: Design Spec

Operational design for the daily digest that keeps me current on GitHub Copilot, GHAS, MCP, Agent HQ / Agent Framework, and the broader agentic AI space. Not yet built. This spec is the contract for when it is — built once, refined as the signal/noise emerges.

**Build target:** GitHub Action (preferred) or Azure Function on schedule, runs at 5:00 AM Phoenix time, generates and emails a single morning digest under 5 minutes to read.

---

## Why this exists

Customer conversations move at the pace of GitHub's release cadence. Showing up unaware of a feature shipped 48 hours ago erodes credibility. The digest is the cheapest way to maintain awareness without a manual reading habit that won't survive busy weeks.

The digest's job is **filtering**, not summarization. The internet has plenty of summaries. What I need is signal: which 5 things out of yesterday's 200 actually matter for my customer engagements.

---

## Sources, tiered by signal quality

### Tier 1 — primary, check daily, always include in digest

These are ground truth. Almost never wrong. Include every notable item in the digest's "Ship/Changed Today" section.

| Source | URL | Why |
|---|---|---|
| GitHub Changelog | https://github.blog/changelog/ | Authoritative for product changes; RSS available |
| GitHub Blog (engineering + AI categories) | https://github.blog/ | Deeper context behind changelog items |
| GitHub Docs Copilot section | https://docs.github.com/en/copilot | New docs pages signal new capabilities |
| VS Code release notes | https://code.visualstudio.com/updates | Monthly drops, often include Copilot integration |
| Microsoft Learn — GitHub Copilot | https://learn.microsoft.com/en-us/copilot/ | Microsoft-side framings |
| Azure AI Foundry blog | https://devblogs.microsoft.com/foundry/ | Agent Framework and Foundry SDK changes |

### Tier 2 — high-signal secondary, check daily, include top 3-5

Industry context that affects how I frame Copilot capabilities. Not all items go in; classifier picks top 3-5 by relevance.

| Source | URL | Why |
|---|---|---|
| Simon Willison's blog | https://simonwillison.net/ | Best independent voice on LLM/agentic developments |
| Latent Space podcast / blog | https://www.latent.space/ | Industry shifts, often previews what lands in Copilot |
| Anthropic announcements | https://www.anthropic.com/news | Claude capabilities preview Copilot directions |
| OpenAI blog | https://openai.com/blog | Same — model capabilities flow downstream |
| Thomas Dohmke (GitHub CEO) posts | LinkedIn / X | Strategic direction signals |
| Mario Rodriguez (GitHub Chief Product Officer) posts | LinkedIn / X | Product roadmap signals |
| Stratechery (when GitHub/Copilot relevant) | https://stratechery.com/ | Strategic analysis when something major shifts |

### Tier 3 — community pulse, check daily, include as one-liners

Tone of the developer community. Useful for "are customers going to ask about this." One-line mentions only.

| Source | Why |
|---|---|
| r/github (top of day) | Sentiment, common pain points |
| r/ChatGPTCoding (top of day) | Cross-tool comparisons emerge here |
| Hacker News (Copilot/agent posts that hit front page) | When something breaks out beyond niche |
| Curated X/LinkedIn list (15-20 accounts max) | Real-time but selective |

### Excluded by design

- Generic AI news aggregators (already covered by Tier 2 with better signal)
- Vendor marketing blogs not in Tier 1
- AI hype influencers (Twitter/X accounts that re-share without analysis)
- Tutorial sites (useful for learning, not for awareness)

---

## Digest format

Single email, plain HTML, sectioned. Subject line: `Copilot/Agentic Digest — YYYY-MM-DD — N items`. Under 5 minutes to read end-to-end.

```
=== SHIP / CHANGED TODAY ===
(Tier 1, every notable item, ~3-8 entries)

[Title with link]
2-line summary. Why it matters for customer conversations.
Tagged: [feature] [persona]

---

=== WORTH YOUR TIME ===
(Tier 2, classifier-ranked top 3-5)

[Title with link]
2-3 line summary. Why it matters.

---

=== PULSE ===
(Tier 3, one-line each, ~5-10 entries)

- [Topic] — [community sentiment in 8 words]: [link]

---

=== BUILD THIS WEEK ===
(0-2 items per digest, only when a Tier 1 item warrants hands-on)

Feature: [name]
Why it's worth a hands-on: [1 line]
Suggested 30-min lab:
  1. Fork [repo URL]
  2. Try [specific scenario]
  3. Look for [specific behavior]
60-second customer-pitch script: [draft]
```

The **Build This Week** section is the part that turns awareness into competence. When a notable feature ships, the digest doesn't just notify — it drafts the lab. This is the section that compounds over time.

---

## Classifier behavior

A Claude API call ranks each candidate item against this rubric. The classifier prompt should be tight — under 500 words — and stable. Refine it monthly based on what got incorrectly included or excluded.

Items get tagged on:
- **Tier** (1, 2, or 3)
- **Feature** (Copilot coding agent, GHAS, MCP, Agent HQ, etc. — match canonical taxonomy)
- **Personas affected** (developer, security-engineer, devops-platform, pm-em, ops-sre)
- **Relevance score** (0-10) — how likely this comes up in next 30 days of customer calls
- **Build-this-week candidate** (boolean) — is this a Tier 1 item with a clear hands-on lab path

Filtering thresholds:
- Tier 1: include all items with relevance ≥ 4
- Tier 2: rank by relevance, include top 3-5
- Tier 3: include items with relevance ≥ 6, max 10
- Build-this-week: max 2 per digest, only Tier 1, only relevance ≥ 7

---

## Build approach (when ready)

**Recommended path:** GitHub Action on cron schedule. Why: free Actions minutes for public-repo or low-volume usage, version-controlled prompt, reusable secrets via Actions secrets, runs anywhere GitHub does. Output to email via SendGrid or Resend, or to a private Slack/Teams channel.

**Components:**
1. RSS/feed pullers for sources that have feeds
2. Scrapers for Tier 2 sources without feeds (lighter touch — title + excerpt only)
3. Deduplication against last 7 days of items (avoid repeating)
4. Claude API call per item for tagging + relevance scoring
5. Markdown-to-HTML render
6. Email send

**Estimated build effort:** 8-12 hours of focused work. Roughly two evening sessions. This is Claude Code work, not Project work.

**Cost estimate:** Anthropic API calls — roughly $0.10-0.30 per digest (50-100 items × small classification call). SendGrid free tier covers the email volume. Total monthly cost under $15 for daily delivery.

---

## What success looks like

- Digest takes under 5 minutes to read every morning
- Within 30 days, I've stopped checking GitHub Changelog manually because the digest catches everything that matters
- Within 60 days, the "Build This Week" section has triggered 3-4 hands-on labs that became content for engagement kits
- Customer conversations include references to features shipped within the past week, accurately

## Failure modes to watch for

- Digest gets longer over time (resist — prune the prompt, raise thresholds)
- Classifier consistently misses a category (surface in retrospectives, refine prompt)
- Source goes stale (vendor blog stops posting) — quarterly source review
- I stop reading it (the real failure — means filtering needs work, not that the concept is wrong)

---

## Iteration plan post-launch

- Week 1: read every item including filtered-out ones, validate classifier
- Week 2-4: refine prompt based on misses
- Month 2: drop sources that consistently produce noise
- Month 3: add the "weekly retrospective" companion email — what got built, what got used in customer calls, what the classifier got wrong
