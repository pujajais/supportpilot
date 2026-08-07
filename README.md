# supportpilot
# SupportPilot — Week 1 Starter Kit (Aug 3–9, 2026)
**Goal by Saturday:** Python running, Git repo live, SQLBolt done (lessons 1–12), and `triage.py` working — a script that sends support tickets to Claude and gets back structured triage JSON. That's your Week 1 milestone from the master plan.

**Daily budget:** ~90–120 min. If a day gives you only 45 min, do the BUILD task only, skip drills. Protect the streak, not the hours.

---

## Day 1 — Sunday Aug 3 (TODAY, ~90 min): Environment + first script

1. **Install (30 min):**
   ```bash
   # Mac (assuming — adjust if Windows):
   brew install python@3.12 uv git
   # VS Code + extensions: Python (Microsoft), Pylance
   ```
2. **Create the repo (10 min):**
   ```bash
   mkdir supportpilot && cd supportpilot
   uv init            # creates pyproject.toml — think of it as your pom.xml
   uv add httpx anthropic python-dotenv
   git init && git add . && git commit -m "day 1: project setup"
   # Create empty repo on github.com named supportpilot, then:
   git remote add origin <your-repo-url> && git push -u origin main
   ```
3. **Copy this kit's files into the repo**, then run your first script (20 min):
   ```bash
   uv run day1_warmup.py
   ```
   Read every line of `day1_warmup.py` — comments map each concept to Java.
4. **Exercism (30 min):** exercism.org → Python track → do "Hello World", "Two Fer", "Grains" or any 3 easy ones. Don't overthink — the goal is fingers-on-keyboard.

**✅ Done when:** script runs, repo is on GitHub, 3 Exercism exercises submitted.

---

## Day 2 — Monday Aug 4: Python syntax, Java-dev speedrun

- **Build (45 min):** Work through `day2_syntax_tour.py` — run it section by section, modify each example, break it, fix it. Covers: lists/dicts (your ArrayList/HashMap), comprehensions (your streams), functions, f-strings, type hints.
- **Drill (30 min):** SQLBolt lessons 1–4 (sqlbolt.com) — SELECT, WHERE, filtering, sorting.
- **Read (15 min):** Skim FastAPI homepage (fastapi.tiangolo.com) — just the front-page example. You'll recognize Spring Boot's soul in 10 lines.

**✅ Done when:** you can write a function with a dict + list comprehension without googling syntax.

---

## Day 3 — Tuesday Aug 5: JSON + APIs in Python (your comfort zone, new language)

- **Build (45 min):** Write YOUR OWN script from scratch (no copying): hit `https://api.github.com/repos/anthropics/anthropic-sdk-python/issues?per_page=5`, print each issue's title + number + created date, save results to `issues.json`. This is Day 1's script pattern, from memory.
- **Drill (30 min):** SQLBolt lessons 5–8 — JOINs start here. This is the heart of your refresh.
- **Read (15 min):** httpx docs quickstart — params, headers, timeouts, raise_for_status.

**✅ Done when:** your from-scratch script runs first or second try.

---

## Day 4 — Wednesday Aug 6: First Claude API call

- **Setup (20 min):** console.anthropic.com → create account → add $5 credits → create API key. Then:
  ```bash
  cp .env.example .env    # paste your key into .env
  # .env is gitignored — NEVER commit API keys (interview talking point, btw)
  ```
- **Build (40 min):** Run `day4_first_claude_call.py`. Then modify it: change the system prompt, change the ticket text, print token usage. Read the response object structure.
- **Drill (30 min):** SQLBolt lessons 9–12 — aggregates (COUNT/SUM/AVG/GROUP BY). SQLBolt COMPLETE. 🎉
- **Read (15 min):** docs.claude.com → Messages API page. Your first "API doc cold-read" — note: auth method, required params, response shape.

**✅ Done when:** Claude responds to your prompt from YOUR code.

---

## Day 5 — Thursday Aug 7: Build triage.py v1

- **Build (60 min):** Study `triage.py` in this kit — it triages ONE ticket and returns structured JSON (category, priority, sentiment, summary, suggested reply). Type it out yourself rather than copy-pasting (seriously — typing builds retention). Run it on 3 different tickets from `tickets.json`.
- **Learn along the way:** try/except (your try/catch), `json.loads`, f-strings, dataclass-style dict handling.
- **Drill (20 min):** Redo any 2 SQLBolt JOIN lessons from memory.

**✅ Done when:** one ticket in → clean JSON triage out.

---

## Day 6 — Friday Aug 8: triage.py v2 — batch mode

- **Build (60 min):** Extend triage.py YOURSELF to: loop over all 10 tickets in `tickets.json`, triage each, collect results, print a summary table (how many P1s? most common category?), save to `triage_results.json`. Hint: it's a for-loop + list of dicts + a couple of counts.
- **Ship it:** `git add -A && git commit -m "week 1: working triage script" && git push`
- **Drill (20 min):** Write 3 SQL queries on paper for your future tickets table: "count tickets by priority", "tickets per customer", "avg tickets per day".

**✅ Done when:** batch triage runs + repo pushed. **WEEK 1 MILESTONE HIT.**

---

## Day 7 — Saturday Aug 9: Light day / catch-up

- Catch up anything missed. If all done: 3 more Exercism exercises + 15-min voice note to yourself: "what I learned this week" (this becomes interview material later).
- Life admin: order *Demonstrating to Win*, join presalescollective.com, start the target-companies spreadsheet (20 companies × "who do I know there").

---

## Files in this kit
| File | What it is |
|---|---|
| `day1_warmup.py` | First script — public API call, JSON, file write (heavily commented for Java devs) |
| `day2_syntax_tour.py` | Interactive Python-for-Java-devs syntax tour |
| `day4_first_claude_call.py` | Minimal first Anthropic API call |
| `triage.py` | The Week-1 milestone: structured ticket triage with Claude |
| `tickets.json` | 10 realistic sample support tickets |
| `.env.example` | Template for your API key |

## Week 2 preview (so you know where this goes)
These triaged tickets become rows in your FastAPI + Postgres backend. `triage.py` becomes an endpoint. The JSON structure you built this week becomes your Pydantic model. Nothing is throwaway.
