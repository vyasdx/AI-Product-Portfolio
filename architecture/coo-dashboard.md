# COO Dashboard — Human-in-the-Loop

## What It Does

The COO Dashboard gives the CEO a single view of cross-product intelligence. Click a product card → see its discrepancies, requests, and details → assign directives to agents → track resolution over cycles.

## Flow

```
Products report discrepancies + requests
        ↓
COO Dashboard aggregates across all 13 products
        ↓
CEO reviews: 90 discrepancies, 63 requests
        ↓
CEO types directive → assigns to agent (Refresh/COO/Exec/Monitor)
        ↓
Directive flows into next company feed
        ↓
Product reads directive → acts on it → responds
        ↓
Next cycle: discrepancy resolved → CEO clicks Resolve
```

## Dashboard Layout

```
┌──────────────────────────────────────────────────┐
│  13 Products  │  90 Disc.  │  63 Req.  │  0 Res. │
├──────────────────────────────────────────────────┤
│  Click a product to review its intelligence       │
│                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ VidyaSutra│  │ LinuxDiag│  │ BankaiAlgo│       │
│  │ 23/0 disc│  │ 17/0 disc│  │ 16/0 disc │       │
│  │ 34 open  │  │ 21 open  │  │ 20 open   │       │
│  └──────────┘  └──────────┘  └──────────┘        │
│                                                    │
│  Click card → drill into product:                  │
│  [Discrepancies] [Requests] [Details]              │
│                                                    │
│  ┌─────────────────────────────────────┐           │
│  │ ASSIGNED → Exec Agent              │           │
│  │ "Open bug list is stale..."        │           │
│  │ CEO Directive: Fix before next EOB │           │
│  │ [directive...] [Assign▼] [Resolve] │           │
│  └─────────────────────────────────────┘           │
└──────────────────────────────────────────────────┘
```

## Assign-to-Agent

CEO can assign discrepancies or requests to:
- **Refresh Agent** — for stale data fixes
- **COO Agent** — for cross-product coordination
- **Exec Agent** — for email/report corrections
- **Monitor Agent** — for uptime issues
- **Product (self)** — send back to the product that flagged it

## Per-Product Health

| Status | Meaning |
|--------|---------|
| Aligned (green) | Zero open discrepancies or requests |
| In Progress (yellow) | Directives assigned, awaiting resolution |
| Needs Action (red) | Open items with no assignment |
