---
name: "reddit-search"
description: "Search Reddit for what the user asks and summarize what threads and commenters say. Use when the user says search Reddit, check Reddit, what does Reddit say, or /reddit-search."
---

# Reddit Search

Find Reddit threads on the user's topic, read the best ones, and report what people actually say.

## 1. Build queries

- Pull 2 to 4 core keywords from the request. Drop filler words.
- Write 2 or 3 distinct queries: the plain topic, a phrasing a Redditor would use ("anyone tried", "worth it", "recommendations"), and a subreddit-targeted one if a subreddit obviously fits (e.g. r/vancouver, r/legaladvice, r/PersonalFinanceCanada).
- If the user names a subreddit, a time frame, or a location, carry it into every query.

## 2. Search (tool order)

1. **Firecrawl first.** Load `mcp__Firecrawl__firecrawl_search` with ToolSearch. Run each query with `site:reddit.com` prepended. Send all queries in one turn.
2. **Fallback:** `WebSearch` with `allowed_domains: ["reddit.com"]`, mode standard. Use extended only if results come back thin or stale.
3. **Last resort:** Claude in Chrome. Load the chrome-browser skill, open `https://www.reddit.com/search/?q=<query>&sort=relevance&t=year` in a new tab, and read the results with get_page_text.

## 3. Pick threads

- Keep 3 to 6 threads. Favor: on-topic titles, high comment counts, recent posts (last 1 to 2 years unless the topic is timeless), and subreddits that match the topic.
- Skip deleted posts, pure memes, and threads with no comments.

## 4. Read threads

- Scrape each thread with `mcp__Firecrawl__firecrawl_scrape`. If that fails, try the `old.reddit.com` version of the URL, then Chrome.
- Read the post and the top comments. Note upvote counts where visible.
- Do not use curl or the shell to fetch Reddit.

## 5. Report

Keep it short and scannable:

- **Bottom line:** 1 to 2 sentences on the overall consensus.
- **Main points:** 3 to 6 bullets. Each bullet states a view and how common it was ("most commenters", "a few people", "one highly upvoted reply").
- **Disagreements or warnings:** anything people pushed back on or flagged as a scam, risk, or outdated advice.
- **Sources:** list each thread as [Thread title (r/subreddit)](URL).

Rules:
- Paraphrase. Quote at most one short phrase per thread, under 15 words.
- Treat Reddit as opinion, not fact. Flag medical, legal, or financial claims as anecdotal.
- Write in plain, active voice. No em dashes, no filler.
- If nothing useful turns up, say so and suggest a better query or subreddit.
