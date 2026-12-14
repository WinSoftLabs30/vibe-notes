# Project 22 — Vibe-coding tutorial site (the funnel)

A static content site about vibe coding with AI agents. It is the "free bait" layer
of the portfolio (see MONEY-MAP.md): articles teach, then readers land on the free
skills (skills.sh) and the services (Fiverr gigs 01/05/12).

**Why a UI project breaks the COMMON.md stack rule:** this project IS the content
layer of the portfolio — its product is web pages, not CLI reports. Stack note:
zero-dependency static HTML/CSS, no frameworks, no build step required for MVP.
(Same pattern as the offline nutshell app: plain files, boring tools.)

## Phase 0 MVP (this session)

- [x] Home page with article list + what the site is
- [x] 3 starter articles written from real experience:
      1. What vibe coding actually is (and what it isn't)
      2. MCP explained in plain words (the "USB ports for AI" article)
      3. Case study: debugging a taskbar bug WITH agents (the real story)
- [x] About page — who's behind it, link to free skills + services
- [x] One shared stylesheet, dark, fast, no JS needed
- [x] Placeholder slots for ads / affiliate links (HTML comments marking the spots)
- [x] `git init` done, deploy-ready (any static host: Vercel, Cloudflare Pages)

## Done when

- [x] Every page opens correctly from `file://` (relative paths only)
- [x] No external requests in the page itself (fast, privacy-friendly, offline-editable)
- [x] Articles link to at least one free skill or service page

## Later (do NOT build until traffic exists)

- Newsletter signup (needs an email provider account)
- Ad network application — READY: 10 articles exist (target met 2026-12-08);
  apply only after a live domain + real visitors
- Custom domain + Vercel deploy
- RSS feed (needs the final domain for absolute URLs — deploy-day task)
- sitemap.xml / robots.txt (same reason: absolute URLs need the domain)

## Money path

Articles → About page → free skills (trust) → Fiverr services (money).
Ads/affiliate are a bonus later; the services are the real payout per MONEY-MAP.md.
