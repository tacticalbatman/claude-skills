---
name: reddit-search
description: Search Reddit for what the user asks and summarize what threads and commenters say. Use when the user says search Reddit, check Reddit, what does Reddit say, or /reddit-search.
---

# Reddit Search

Search Reddit directly, read the best threads, and report what people actually say. Use Reddit itself for every step. Do not use Firecrawl, WebSearch, WebFetch, or any other search engine.

## 1. Build queries

- Pull 2 to 4 core keywords from the request. Drop filler words.
- Write 2 or 3 distinct queries: the plain topic, a phrasing a Redditor would use ("anyone tried", "worth it", "recommendations"), and a subreddit-targeted one if a subreddit obviously fits (e.g. r/vancouver, r/legaladvice, r/PersonalFinanceCanada).
- If the user names a subreddit, a time frame, or a location, carry it into every query.

## 2. Search Reddit in the browser

1. Load the chrome-browser skill, then load the Claude in Chrome tools in one ToolSearch call (tabs_context_mcp, tabs_create_mcp, navigate, get_page_text, find, computer, tabs_close_mcp).
2. Call tabs_context_mcp, then open a new tab.
3. For each query, open Reddit's own search:
   - Site-wide: `https://www.reddit.com/search/?q=<query>&type=posts&sort=relevance&t=year`
   - One subreddit: `https://www.reddit.com/r/<subreddit>/search/?q=<query>&restrict_sr=1&sort=relevance&t=year`
   - Use `t=all` when the topic is timeless or results are thin.
4. Read results with get_page_text. Note each thread's title, subreddit, URL, comment count, and date.

## 3. Pick threads

- Keep 3 to 6 threads. Favor: on-topic titles, high comment counts, recent posts (last 1 to 2 years unless the topic is timeless), and subreddits that match the topic.
- Skip deleted posts, pure memes, and threads with no comments.

## 4. Read threads

- Open each thread in the same tab and read it with get_page_text.
- If the new Reddit layout hides comments or loads slowly, open the `old.reddit.com` version of the same URL instead.
- Read the post and the top comments. Note upvote counts where visible.
- Do not use curl or the shell to fetch Reddit.
- Close the tab when done.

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
- If Chrome is not connected, say so and stop. Do not fall back to other search tools.
- If nothing useful turns up, say so and suggest a better query or subreddit.
