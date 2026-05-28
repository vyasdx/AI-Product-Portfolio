# V-Office

**AI Operations Platform — Managing 13 Products Autonomously**

## What It Does

V-Office is a multi-agent AI operations platform that autonomously manages 13 products for a solo founder. Five coordinating agents run 24/7 on a $5/month server, handling monitoring, data freshness, cross-product intelligence, executive reporting, and real-time commands.

## The Five Agents

| Agent | Role | Schedule |
|-------|------|----------|
| Monitor | Pings production URLs, alerts on downtime via Telegram | Every 30 minutes |
| Refresh | Auto-fixes stale product data from git log | 6:00 AM + 6:00 PM |
| Feed | Distributes cross-product intelligence + CEO directives | 7:00 AM + 6:30 PM |
| Exec | Sends accurate morning briefing + evening summary emails | 8:00 AM + 7:00 PM |
| Telegram | Live command bot — /status, /product, /agents, /blockers | Always on |

## Key Architecture Decisions

**Fix-First-Email-Last** — Refresh fixes stale data, Feed distributes intelligence, THEN email goes out. Every report is accurate.

**Two-Way Company Feed** — Company broadcasts flow DOWN to all products. Products report intelligence back UP. CEO reviews via COO dashboard. Over cycles, all products converge to alignment.

**COO Dashboard with HITL** — CEO reviews cross-product discrepancies, assigns directives to agents, tracks resolution with per-product health scorecards.

**Decentralized State** — Each product owns its own `.voffice/` folder. No central database. Products self-report. V-Office reads from all repos via GitHub API.

## Infrastructure

| Component | What | Cost |
|-----------|------|------|
| AWS Lightsail | 2 vCPU, 2GB RAM, Mumbai | $5/month |
| Vercel | Dashboard hosting | Free |
| Vercel KV | Issue overrides, CEO directives | Free |
| GitHub API | Read all 13 repos | Free |
| Resend | SOB/EOB emails | Free tier |
| Telegram | Bot commands + alerts | Free |

**Total V-Office infrastructure: $5/month**

## What It Tracks Per Product

- Status (In Progress, Pending, Blockers, Completed, Decisions)
- Budget (monthly costs, shared subscriptions)
- Infrastructure (hosting, domains, env vars)
- Issues (530+ tracked IDs with BUG/ENH/DEC/RF types)
- Chat Captures (ideas from Claude Chat/ChatGPT/Gemini)
- Company Feed Response (cross-product intelligence)

## Status

Active — 5 agents running 24/7, managing 13 products, COO dashboard live.
