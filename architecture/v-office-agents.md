# V-Office Agent Architecture

## System Overview

```
                    ┌─────────────────────┐
                    │   CEO (Human-in-    │
                    │    the-Loop)         │
                    │   COO Dashboard      │
                    └────────┬────────────┘
                             │ Directives
                    ┌────────▼────────────┐
                    │   Agent Runner      │
                    │   (Lightsail $5/mo) │
                    │   PM2 managed       │
                    └────────┬────────────┘
              ┌──────┬──────┼──────┬──────┐
              ▼      ▼      ▼      ▼      ▼
          Monitor  Refresh  Feed   Exec  Telegram
          (30min)  (6AM/PM) (7AM)  (8AM) (always)
              │      │      │      │      │
              ▼      ▼      ▼      ▼      ▼
         ┌─────────────────────────────────────┐
         │        13 Product Repos             │
         │   (each with .voffice/ folder)      │
         │   Read/Write via GitHub API         │
         └─────────────────────────────────────┘
```

## Daily Schedule (Fix-First-Email-Last)

### Morning Flow
```
6:00 AM  REFRESH  → Fix stale status.md from git log
7:00 AM  FEED     → Distribute directives + intelligence (FEED-ONLY)
8:00 AM  EXEC     → Send accurate morning briefing email
```

### Evening Flow
```
6:00 PM  REFRESH  → Fix stale data before EOB
6:30 PM  FEED     → Distribute directives + intelligence (FEED-ONLY)
7:00 PM  EXEC     → Send accurate evening summary email
```

## Agent Communication

Agents don't talk to each other directly. They communicate through shared state:

- **GitHub repos** — `.voffice/status.md` (product state)
- **GitHub repos** — `.voffice/company-feed.md` (broadcast DOWN)
- **GitHub repos** — `.voffice/company-response.md` (intelligence UP)
- **Vercel KV** — CEO directives, issue overrides, activity logs
- **Telegram** — Real-time alerts and commands

## Why $5/Month Works

The entire agent system runs on a single AWS Lightsail instance:
- Node.js process managed by PM2
- Cron scheduling via node-cron
- No database server — all state in GitHub + Vercel KV
- No queue system — sequential cron, not concurrent
- Memory: ~95 MB for all agents combined
