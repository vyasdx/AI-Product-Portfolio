# AI-AppLens

**Codebase Alignment Tool for Engineering Teams**

## What It Does

Upload project documentation and get AI-analyzed insights across 15 dimensions — architecture, dependencies, test coverage, security vulnerabilities, refactor opportunities, and more. Two-pass analysis with SVG architecture diagrams and PDF export.

## The Two-Pass System

| Pass | Model | Purpose | Cost |
|------|-------|---------|------|
| Pass 1 | Claude Haiku | Lightweight screening across 15 dimensions | Low |
| Pass 2 | Claude Sonnet | Deep enrichment on flagged sections only | Higher, but targeted |

This routing strategy reduces inference costs by ~70% compared to running everything through a frontier model.

## 15 Analysis Dimensions

Architecture, Dependencies, Test Coverage, Security, Code Quality, Performance, API Design, Error Handling, Documentation, Database, CI/CD, Monitoring, Scalability, Accessibility, Refactor Opportunities.

## Tech Stack

- **Frontend:** React + TypeScript (Vite)
- **Backend:** Fastify (Node.js)
- **ORM:** Prisma + SQLite (MVP)
- **AI:** Claude Haiku 4.5 (Pass-1) + Claude Sonnet 4 (Pass-2)
- **Reports:** PDFKit (open-source PDF generation)
- **Charts:** Recharts (data visualization)
- **Validation:** Zod (runtime schema validation)

## Key Metrics

- First external user onboarded
- Cost per document analysis: ₹36 (verified)
- 70% cost savings vs all-Sonnet processing
- 15-dimension analysis in ~45 seconds

## Status

Active — first external user, production deployment planned.
