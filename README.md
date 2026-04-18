#  DevPulse — Developer Intelligence Platform

Stay current with tech in one click. AI-powered feed, TL;DR summaries, career gap analysis, hype meter, micro-quizzes, OSS finder, and job market pulse.

## Features
-  **One-Click Engine** — scrapes HN, GitHub Trending, Dev.to → AI categorises → maps to your learning roadmap
-  **TL;DR Summaries** — What changed / Why it matters / Breaking or feature?
-  **Hype Meter** — Reddit + X sentiment analysis (0–100 score)
-  **Career Gap Analysis** — Upload resume → see what you're missing
-  **Micro-Quizzes** — AI-generated 5-question quiz per update
-  **OSS Finder** — Beginner-friendly issues for every new tech
-  **Job Market Pulse** — Demand trends from job boards
-  **Local-First** — Run fully offline with Ollama (no data leaves your machine)

## Quick Start
```bash
# Clone
git clone https://github.com/yourname/devpulse
cd devpulse

# Start everything (Docker)
docker compose up -d

# Or run locally
cd backend && pip install -e ".[dev]" && uvicorn app.main:app --reload
cd frontend && npm install && npm run dev
```

## Stack
| Layer | Tech |
|-------|------|
| Frontend | Next.js 14, Tailwind CSS, shadcn/ui |
| Backend | FastAPI, Celery, Redis |
| Database | PostgreSQL + FAISS |
| AI | Ollama (Mistral 7B) + LangChain |
| Scraping | Scrapy, PRAW, feedparser |
| DevOps | Docker, GitHub Actions, Prometheus |

## Architecture
```
Browser → Next.js → FastAPI → PostgreSQL
                           → Redis (cache + queue)
                           → Celery Workers → Scrapers → AI Pipeline → DB
                           → Ollama (local LLM)
```

## Roadmap
- [x] Phase 1: Core engine + feed + TL;DR
- [ ] Phase 2: Career Gap + Hype + Quiz + Jobs
- [ ] Phase 3: CLI + Raycast + Electron

## Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md). All PRs welcome!

## License
MIT
