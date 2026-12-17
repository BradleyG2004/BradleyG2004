## Hi 👋

I'm **Bradley KANA** — software engineer, apprenticeship-trained SRE-in-progress, based in Paris.

Currently shipping internal tooling at **Malakoff Humanis** (DSI, Environment Governance team) while finishing my M2 in Software Architecture & AI (CESI + UQO dual degree, graduating summer 2027). Daily driver: Cursor + Claude Code, with firm rules on what gets pasted into them when the codebase is sensitive.

---

## 🧰 What I actually use

- **Linux & systems** — RHEL (3 yrs daily, 1 yr owning a DNE Docker multi-container stack), Docker, bash scripting
- **Backend** — TypeScript / Node, Python (FastAPI, automation pipelines), PHP, Java
- **Frontend** — React, Vite, Tailwind, FullCalendar
- **Cloud** — AWS (EC2/RDS/S3, GenAI + Cloud 101 certified), GCP (GenAI + LLM certified), Docker, Terraform (notions)
- **AI-assisted dev** — Cursor, Claude Code, OpenAI / Mistral / Gemini APIs, RAG (BM25 + vector), scrubber patterns for sensitive codebases

---

## 📦 Projects I actually maintain

### 🗓️ [Jasper](https://github.com/BradleyG2004/Jasper) — env-occupation tracker shipped to a real team

Internal full-stack tool replacing a shared Excel that kept producing silent double-bookings for an IT governance team. Node/TS + React + MySQL on Render + TiDB. Reservation workflow (demandeur → validateur), multi-scale calendar, agentic NL assistant with read-only + action-drafting pattern (safe tool-use), CSV & Excel import/export with arbitrage **before** write, 194/194 integration tests, 14 releases. **The piece I'm proudest of — maintained in production, iterated with real users.**

### 🔄 [MigrationCycle2](https://github.com/BradleyG2004/MigrationCycle2) — dual-track legacy migration (PHP + DB)

Automated PHP 5.3 → 8.2 **and** MySQL 5.5 → PostgreSQL 15 of a national salary simulator for the French Ministry of National Education. Docker Compose profiles (`run` for exploitation, `migrate` for the full pipeline), zero-downtime side-by-side validation, chain of CodeSniffer → Rector → pgloader. Documented in a "Risks" matrix because automated migration ≠ validated migration.

### 🤖 [DocuWriter](https://github.com/BradleyG2004/docuwriter) — LLM template filler, built in a 12h solo sprint

Python + FastAPI + React. Versioned public API, SSE streaming, BM25 retriever, provider abstraction (local Ollama / OpenAI / Gemini), SQLite persistence, RAG confidence badges per completion.

### 🛡️ [php-securite-lab](https://github.com/BradleyG2004/php-securite-lab) — 27 intentional web vulnerabilities

Pedagogical lab shipping real SQLi, XSS, CSRF, RCE, session-fixation cases — built to practice what attackers exploit at the web layer, by writing the attacker side first.

### 🧪 [KATIKA](https://github.com/BradleyG2004/KATIKA) — co-subscription app

Solo product ownership. Vue.js front, split-payment flow.

---

## 📬 Reach me

[LinkedIn](https://www.linkedin.com/in/bradleykana/) · [Email](mailto:bgangnoukana@gmail.com)

Open to conversations on SRE, DevOps, platform engineering, product engineering with coding agents, or anything about making legacy systems work better in production.
