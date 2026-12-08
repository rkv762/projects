# Projects — Randhir Kumar Verma

An index of what I build: tools for power distribution utilities, AI agents for real business problems, and products I use myself. Projects marked 🔓 have public code you can open. Projects marked 🔒 are private; I'm happy to walk through them on a call.

[randhirverma.com](https://www.randhirverma.com/) · [LinkedIn](https://www.linkedin.com/in/randhirkverma/) · [rkv762@gmail.com](mailto:rkv762@gmail.com)

---

## ⚡ Power & utilities

### 🔓 [Feeder → DTR → Consumer Network Mapper](https://github.com/rkv762/fdr-dtr-consumer-mapper)
Maps an electricity distribution network across its three levels (feeder, distribution transformer, consumer) on an interactive, colour-coded map, with parent–child validation and saved history. Built for the indexing work that underpins energy accounting and smart-meter rollouts.
`HTML` `JavaScript` `Leaflet` `OpenStreetMap`

### 🔒 Smart-Meter O&M Communication Dashboard
Tracks non-communicating and never-communicated smart meters across several AMI service providers for a power distribution utility. Cascading org-hierarchy filters, three summary views, drill-down to line-level records, and Excel ingestion with duplicate-safe loading. Each vendor can upload only its own data, isolated on the server side.
`Next.js 15` `TypeScript` `Supabase` `PostgreSQL` `Vercel`

### 🔒 Smart Meter Field Operations App
A mobile-first prototype for utility field engineers, following the smart-meter analytics SOP under India's RDSS scheme: outage restoration, theft-site inspections with camera proof, energy-audit and load views, an offline work queue and MDMS sync.
`React` `TypeScript` `Vite` `Recharts` `Gemini`

### 🔒 Digital Resource Repository for DISCOMs
A knowledge portal for India's power distribution sector. Public content is open to all, and registered utilities get a member, reviewer and approver governance workflow. Includes containerised deployment, object storage, background jobs and load tests.
`Next.js` `TypeScript` `PostgreSQL / Prisma` `S3` `BullMQ` `Docker`

### 🔒 Utility Client Support Ticketing Portal
A multi-tenant ticketing portal where utility clients log issues against smart-metering products (MDMS, HES and the O&M app, down to module level). Vendor teams see and work every ticket; each client sees only its own. Status tracking, remarks and SLA awareness.
`ASP.NET Core MVC` `C#`

---

## 🤖 AI agents & applied AI

### 🔓 [SetuHaul Logistics Agent](https://github.com/rkv762/setuhaul-fde-logistics-agent)
A conversational exception-handling service for truck drivers, built for an FDE challenge. A language model only parses the driver's free text; feasibility, holding, confirming and escalation are deterministic Python against the database, with an integrity proof against double-booking. Includes a decision register, client readout and AWS deployment.
`Python` `SQLite` `LLM` `AWS Lambda` `AgentCore`

### 🔓 [Next Purchase Nudge — Dhaga & Co.](https://github.com/rkv762/dhaga-next-purchase-nudge)
An agentic LangChain pipeline that turns a customer's orders, browsing and reviews into one personalised re-engagement recommendation, evaluated automatically and approved by a human before it is sent. Aimed at a repeat-purchase rate stuck at 22%.
`Python` `LangChain` `Claude` `OpenRouter`

### 🔒 Feedback Sentiment Board
Turns a week of raw reviews and support tickets into consistently themed, counted complaints so recurring problems are caught in days, not weeks. A single validated Gemini call per batch, Supabase backend and automated deploys. Built for the FDE Sprint hackathon.
`React` `TypeScript` `Supabase` `Gemini` `GitHub Actions`

### 🔒 OpenRouter AI Chat
A ChatGPT-style workspace with a multi-model switcher, streaming answers, visible reasoning, personas and a prompt library.
`React` `TypeScript` `OpenRouter`

---

## 📊 Dashboards & analytics

### 🔓 [Executive Sales Dashboard](https://github.com/rkv762/executive-sales-dashboard)
Interactive KPI dashboard (revenue, profit, units, ratings) with date, region, product and segment filters, ready for Streamlit Community Cloud.
`Python` `Streamlit` `Plotly` `Pandas`

---

## 📱 Products & personal tools

### 🔒 Family Ledger
A family income and expense platform: Android app plus an installable web app, with SMS transaction parsing, automatic categorisation and role-based visibility for family members. A Turborepo monorepo with shared finance, parsing and currency packages, documented with architecture decision records.
`Expo / React Native` `Next.js` `Supabase` `Turborepo`

### 🔓 [Household Expense Tracker](https://github.com/rkv762/Randhir-Expense-Tracker)
An iOS-styled expense tracker for households, with UPI/bank SMS parsing, per-member charts, PIN lock, multiple languages and AI spending insights.
`React` `TypeScript` `Gemini` `Recharts`

### 🔒 [randhirverma.com](https://www.randhirverma.com/)
My personal website and blog, with a custom admin panel: Markdown editor, scheduled posts, moderated comments, contact and consulting forms, and 2FA login.
`Next.js 15` `Supabase` `Vercel`

---

*Utility projects are described in general terms only. No client data or code is published.*
