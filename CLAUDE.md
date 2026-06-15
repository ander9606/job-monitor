# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Coding Philosophy (Ponytail — Lazy Senior Dev Mode)

Before writing any code, work through this hierarchy in order:

1. **Does it need to exist?** — skip if not explicitly required (YAGNI)
2. **Standard library** — use built-in Node.js features first
3. **Native platform features** — leverage existing deps (axios, cheerio, puppeteer, node-cron)
4. **Existing dependencies** — check already-installed packages before adding new ones
5. **One-liner** — compress to a single expression when possible
6. **Minimum custom code** — only then write the bare minimum that works

**Rules:** no unrequested abstractions, no boilerplate, deletion over addition, boring over clever, fewest files possible. Mark intentional simplifications with a `// ponytail: <reason> — upgrade path: <how>` comment.

**Never lazy about:** input validation at trust boundaries, error handling that prevents data loss, security, scraper rate-limiting/stealth.

**Testing:** non-trivial logic gets one minimal runnable check (assertion or small script — no frameworks). Trivial one-liners need none.

## Project Overview

Automated job offer monitor for Full Stack Developer positions.

## Commands

```bash
node index.js        # run once + start cron
npm run dev          # nodemon hot-reload
npm test             # node index.js --once (single scan, no cron)
```

## Stack

- **Runtime:** Node.js (CommonJS)
- **Scraping:** `axios` + `cheerio` (static), `puppeteer-extra` + stealth plugin (dynamic)
- **Scheduling:** `node-cron`
- **Notifications:** `notifier.js` (push/alert logic)
- **Config:** `dotenv` → `.env`

## Structure

```
job-monitor/
├── index.js         # entry point, cron setup
├── bot.js           # orchestration logic
├── scrapers/        # one file per job board
├── recommender.js   # scoring/filtering logic
├── notifier.js      # notification dispatch
├── config.js        # shared config
└── db.js            # persistence layer
```
