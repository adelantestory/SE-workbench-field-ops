# Private — Manual Reading List (Until the Pipeline Exists)

The daily digest pipeline isn't built yet. Until it is, this is the fallback: a curated reading list to check on a deliberate schedule. Bookmark this page; treat it as the morning reading routine.

Realistic time budget: **15 minutes per morning, 45 minutes once a week.** If the daily check creeps over 15 minutes, the list is too long — prune.

---

## Daily — 10-15 minutes, every weekday morning

Open these tabs in this order. Skim, don't read. Click into anything that looks like it shipped or changed.

1. **GitHub Changelog** — https://github.blog/changelog/
   *What you're looking for:* anything new under Copilot, Code Security, Actions, Security. Star or note items that might come up in customer calls this week.

2. **GitHub Blog (filtered to AI / engineering)** — https://github.blog/category/ai-and-ml/ and https://github.blog/category/engineering/
   *What you're looking for:* deeper context behind changelog items, especially product announcements that explain the "why" behind shipped features.

3. **VS Code release notes (when on calendar)** — https://code.visualstudio.com/updates
   *Cadence:* monthly drops, usually first Wednesday. Check that day specifically.

4. **One Tier 2 source on rotation** — pick one of these per day, cycle through:
   - Monday: Simon Willison — https://simonwillison.net/
   - Tuesday: Anthropic news — https://www.anthropic.com/news
   - Wednesday: Latent Space — https://www.latent.space/
   - Thursday: Microsoft Learn Copilot — https://learn.microsoft.com/en-us/copilot/
   - Friday: Azure AI Foundry blog — https://devblogs.microsoft.com/foundry/

   *What you're looking for:* industry context that affects how you frame Copilot capabilities. Read one piece if any catch your eye.

---

## Weekly — 30-45 minutes, Friday morning

Block this time. It's the difference between staying current and falling behind by month two.

1. **GitHub Docs Copilot section** — https://docs.github.com/en/copilot
   *What you're looking for:* new docs pages added in the past week. New docs almost always signal new capabilities — sometimes the docs ship before the changelog announcement. Use the docs sidebar's "what's new" or scan the URL changes.

2. **Hacker News search for Copilot/Anthropic/agentic AI** — https://hn.algolia.com/?q=github+copilot
   *Filter:* past week. *What you're looking for:* anything that hit the front page. Front-page HN means customers will be asking about it.

3. **r/github top of week** — https://www.reddit.com/r/github/top/?t=week
   *What you're looking for:* sentiment, common pain points, what's resonating with developers. One scroll, no rabbit holes.

4. **r/ChatGPTCoding top of week** — https://www.reddit.com/r/ChatGPTCoding/top/?t=week
   *What you're looking for:* cross-tool comparisons (Copilot vs Cursor vs Claude Code vs Cline). These are the comparisons customers will surface in calls.

5. **The Microsoft and GitHub leadership signals (LinkedIn check):**
   - Thomas Dohmke (GitHub CEO)
   - Mario Rodriguez (GitHub CPO)
   - Asha Sharma (Microsoft AI Platform)
   - Eric Boyd (Microsoft AI)

   *What you're looking for:* strategic positioning posts that hint at roadmap direction.

---

## Build This Week — 60-90 minutes, Tuesday morning

The block that matters most for compounding competence. Pick one new feature from the past week's reading and do it hands-on.

The pattern:
1. Identify the feature (from this week's daily/weekly reading)
2. Find or fork a repo to test it on
3. Spend 30-45 min actually using it
4. Capture: a 60-second talk track, a 90-second screen recording, an L1/L2 entry for when the toolkit exists, two specific things that work and one thing that doesn't

This is the activity that produces engagement-kit content over time. Without it, the reading is informational-only and decays fast.

---

## When to add or remove sources

**Add a source when:**
- You missed something important in customer calls and trace the miss to a source you weren't checking
- A new authoritative voice emerges in the space (rare — usually existing sources cover it)

**Remove a source when:**
- Three weeks pass without it producing anything you used in a customer call
- It's consistently re-reporting what other sources already covered
- You stop opening it (be honest)

The list should probably stabilize at 8-10 daily sources and 5-6 weekly sources. If it grows past that without producing more value, prune.

---

## Bookmarking convention

In your browser, create a bookmark folder structure:

```
Copilot Field Reading/
  ├── Daily/
  │   ├── GitHub Changelog
  │   ├── GitHub Blog AI
  │   ├── VS Code Updates
  │   └── Tier 2 Rotation/
  │       ├── Monday — Simon Willison
  │       ├── Tuesday — Anthropic
  │       └── ...
  └── Weekly/
      ├── GitHub Docs Copilot
      ├── HN Copilot search
      └── ...
```

"Open all in tabs" on the Daily folder gives you the morning routine in one click.

---

## Migration path to the automated digest

When the pipeline is built (see `digest-pipeline-spec.md`):
1. Use this list as the source seed for Tier 1 / Tier 2 / Tier 3
2. Keep this manual list active for the first 2 weeks of pipeline operation as a sanity check
3. Once the pipeline catches everything you would have caught manually, retire this list

The pipeline replaces this list — it doesn't supplement it.
