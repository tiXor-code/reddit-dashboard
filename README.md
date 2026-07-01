# Reddit Pain-Mining Dashboard

A personal, read-only research tool that reads public Reddit discussions in
business, startup, and freelancing communities to identify recurring problems
and unmet needs that people describe in their own words.

> This repository documents the application and its Reddit Data API usage.
> The application source is maintained privately; this README is published so
> that Reddit's Data API review can assess exactly how the app interacts with
> the platform.

## What it does

- **Strictly read-only.** It never posts, comments, votes, messages, subscribes,
  edits, or modifies anything on Reddit.
- Authenticates with **application-only OAuth (`client_credentials` grant)** as a
  single "script" app.
- On a daily schedule, fetches **public post listings** (new / hot / top / rising)
  from a defined set of subreddits via the standard listing endpoints, for
  example `GET /r/{subreddit}/new` and `GET /r/{subreddit}/top?t=day`.
- Reads only **public fields**: post title, body text, subreddit, score, and
  creation time. It does not collect user profiles, private messages, or any
  non-public data.
- Stores that post text in a **local SQLite database** on the operator's own
  machine.
- Clusters similar posts into ranked "pain themes" using TF-IDF and embedding
  similarity, ranks them by number of distinct authors, and generates a short
  market-research summary per theme.

## How it uses the Reddit API

| Aspect | Detail |
|---|---|
| Access | Read-only listing endpoints only |
| Grant | `client_credentials` (application-only OAuth); no user-authorization/redirect flow |
| Writes | None |
| Rate limits | Stays well under 100 requests/minute and honors Reddit's rate-limit response headers |
| Scope | Public post metadata and body text only |

## Subreddits

Primarily business, startup, and freelancing communities, plus broad discovery
via `r/all` and `r/popular`. Representative list: r/Entrepreneur, r/smallbusiness,
r/startups, r/SaaS, r/EntrepreneurRideAlong, r/growmybusiness, r/indiehackers,
r/freelance, r/marketing, r/digital_marketing, r/webdev, r/nocode, r/sidehustle,
r/productivity, r/digitalnomad, r/consulting, r/sweatystartup, r/analytics.

## Data handling

- Data stays local to the operator's machine and is used for private product research.
- Reddit data is **not resold or redistributed**.

## Tech stack

Next.js, TypeScript, SQLite, embedding-based clustering, and an external LLM
summarizer for per-theme research notes.

## Contact

Operated by a single developer for personal product research.
Questions about API usage: contact@teodorlutoiu.com
