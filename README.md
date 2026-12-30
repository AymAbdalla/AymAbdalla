# Ayman Abdalla

**I build GTM systems, AI workflows and full-stack apps** I come from enterprise tech sales, so I know the revenue workflows I automate from the inside.

GTM Engineer, Forward-Deployed Engineer, Solutions Engineer and AI-forward software engineering.

New York metro

[LinkedIn](https://linkedin.com/in/aymabd) · [Email](mailto:ayman.k.abdalla@gmail.com)

## Results from the sales seat

- Top 3 of 22 BDRs in FY26 so far, #1 mid-market BDR in Q2 2026, and $7M+ in sourced pipeline ARR since January 2025.
- Built an AI account-prioritization workflow, shared across my BDR team and used on more than 4,000 accounts.
- Built an AI outbound system that plans 30-50 calls, emails and LinkedIn touches a day on a rolling 10-business-day plan and rebuilds it every night. Nothing goes out unless I approved the person and the copy.
- Built CRM hygiene and data-accuracy workflows, including a send gate that emails only verified addresses.

## Projects

- **[founder-hq](https://github.com/AymAbdalla/founder-hq)**: a live full-stack web app for running several projects at once, and I run my own in it. Tasks, a board, a calendar, a focus timer and notes, on a Postgres database built by 31 migrations, with row-level security on all 16 tables the app can reach through the API. An MCP server lets an AI tool read and add tasks, and nothing it can call deletes. The last full run passed 1,310 unit and database tests and 363 browser tests. [Try the demo](https://hq-dev.vercel.app), no sign-up needed.
  _TypeScript · Next.js · Supabase (Postgres) · MCP · Vercel_
- **[account-scoring-engine](https://github.com/AymAbdalla/account-scoring-engine)**: scores 1,800 sample accounts for a made-up 60-BDR team and writes them to Salesforce on a weekday schedule, with 927 tests. Five readable rules, A-D tiers with every reason shown, territory-mismatch flags and a Needs review queue, written by a dedicated integration user that can't delete accounts, with a dashboard for each BDR and one for their manager. The same engine writes 250 sample companies to HubSpot and reads each one back. [See the dashboards](https://github.com/AymAbdalla/account-scoring-engine#dashboards).
  _Python · Salesforce REST API and CLI · HubSpot API · GitHub Actions_
- **[spend-app](https://github.com/AymAbdalla/spend-app)**: a native iPhone spending journal that logs a purchase from the Action Button in seconds, keeps totals exact to the cent across time zones and daylight saving, and never sends data off the phone. 56 tests; v0.1.0 runs on my iPhone.
  _Swift · SwiftUI · SwiftData · App Intents_
- **[gtm-engine](https://github.com/AymAbdalla/gtm-engine)**: ten GTM engineering skills for AI coding agents, from ICP definition and data quality to signal scoring, plays, outreach drafts, daily plans, CRM sync and funnel review. Works on plain files and never writes to a live system. 365 tests, and 49 of 50 pressure-test cases passed.
  _Python · agent skills · GitHub Actions_
- **[agent-skills](https://github.com/AymAbdalla/agent-skills)**: my build process as three plugins: plan, build, independent check and ship, one phase at a time. 91 tests.
  _Python · agent skills_

## Stack

- **Languages:** Python, TypeScript, Swift, SQL
- **Web and data:** Next.js, React, Supabase (Postgres, row-level security, Auth), Vercel, SQLite, REST APIs
- **GTM and CRM:** Salesforce (REST API, metadata deploys with the Salesforce CLI, reports and dashboards), Outreach, Orum, ZoomInfo, Apollo, LinkedIn Sales Navigator
- **AI and testing:** Claude Code, Codex, Claude agents and MCP connectors, pytest, Vitest, Playwright, XCTest, GitHub Actions
