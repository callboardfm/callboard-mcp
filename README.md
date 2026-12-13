# Callboard MCP Connector

[![mcptry](https://mcptry.com/badge/fm.callboard/connector)](https://mcptry.com/servers/fm.callboard/connector)

[Callboard](https://www.callboard.fm) is booking intelligence for independent concert
promoters. This connector lets an AI assistant run and read **Promoter Briefs** —
market fit score, venue sizing, tiered pricing, deal economics and risk flags for an
"should I book this artist in this market?" question — under your Callboard account.

> This repository holds the connector's public metadata (`server.json`) for MCP
> registries. The server itself is a hosted service; there is nothing to install.

## Connect

| Client | URL |
|---|---|
| Claude (claude.ai, Desktop, mobile) | `https://api.callboard.fm/mcp` |
| Claude Code | `claude mcp add --transport http callboard https://api.callboard.fm/mcp` |
| ChatGPT (Business, Enterprise or Edu, on the web) | `https://api.callboard.fm/sse/` |

Sign in with your Callboard account when prompted — OAuth 2.1, no API keys.
No account yet? [Sign up](https://www.callboard.fm/sign-up) first; new accounts come
with 2 free briefs. Full setup guide: **https://www.callboard.fm/docs/mcp**

## What it can do

| Tool | |
|---|---|
| `run_brief` | Start a Promoter Brief for an artist + market question (~5 minutes; uses one of your briefs) |
| `get_brief_job` | Progress of a running brief; the memo and full brief when it finishes |
| `revise_brief` | Rewrite one of your briefs with different terms: room, date, fee, costs, ticket prices or sell-through (~1 minute; doesn't use a brief; up to 10 changes per brief) |
| `get_brief` / `list_briefs` | Read and browse your (and your team's) brief history |
| `search_artists` | Resolve which artist you mean |
| `get_watchlist` | Artists you're watching |
| `get_account` | Plan and briefs left (free, this period's, and any bought in a pack) |
| `search` / `fetch` | ChatGPT connector contract over your briefs |

Every tool except `run_brief` and `revise_brief` is read-only annotated. `run_brief`
is the only tool that spends anything; `revise_brief` writes a new version of one of
your briefs without using a brief. Every Callboard account can use the connector, on
any plan or none: briefs come from the 2 free briefs a new account starts with, then
your plan or a brief pack — see [pricing](https://www.callboard.fm/pricing).

## Privacy & support

- Privacy policy: https://www.callboard.fm/privacy
- Support: support@callboard.fm
