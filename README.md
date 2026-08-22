# Send the Link: Launch, Demo & Story

**FlyRank AI Internship — General AI Fluency Capstone**

A portfolio maintenance system: documented process for adding case studies, named next project, and automated reminders.

## What this is

This capstone solves one problem: portfolios go stale because adding new work feels like a rebuild. This system makes adding a case study a 15-minute conversation, not a weekend project.

## How to add the next case study

### The three-beat structure (reuse from Week 2)

Every case study follows the same shape:

1. **Problem** — What was broken or missing? (2-3 sentences)
2. **What I did** — Tools, approach, key decisions. (3-5 sentences)
3. **What came of it** — Measurable result or outcome. (1-2 sentences)

### Steps to add a new case

1. **Open the portfolio repo** — `flyrank-portfolio/`
2. **Edit `data.json`** — Add a new entry to the appropriate category:
   ```json
   {
     "id": "new-case-id",
     "title": "Case Study Title",
     "problem": "What was broken or missing...",
     "did": "What you built/did...",
     "impact": "What changed..."
   }
   ```
3. **Add screenshots** — Drop images into `images/` folder
4. **Run the builder** — `python build.py`
5. **Deploy** — `netlify deploy --dir . --prod`

That's it. The builder regenerates all pages automatically.

### The Claude Project

My Claude Project already knows:
- My identity kit (name, email, brand colors, fonts)
- My stack (SQL, Python, Power BI, FastAPI, Supabase)
- My voice (direct, technical, results-focused)
- The portfolio structure (data.json → build.py → HTML)

Next case = short conversation with Claude, not a rebuild.

## Named next piece of work

**Next case study: Healthcare Analytics RAG System**

A RAG system over hospital management data that lets users ask natural language questions and get SQL-backed answers with source citations. This will demonstrate:
- FastAPI backend with vector search
- OpenAI embeddings for semantic matching
- Supabase for vector storage
- Real healthcare data context

## Reminder set

- Calendar reminder: September 1, 2026 — "Add Healthcare RAG case study to portfolio"
- Recurring weekly note: "Check if new work is portfolio-worthy"

## Portfolio current state

- 26 case studies across 5 categories
- 37 pages generated from data.json
- Deployed at rehanalihaider.netlify.app
- Dark terminal theme (Space Mono + Share Tech Mono)
- Netlify Forms for contact

## Files

- `data.json` — Source of truth for all case studies
- `build.py` — Generates all HTML pages
- `index.html` — Generated homepage
- `about.html` — Generated about page
- `work.html` — Generated work listing
- `skills.html` — Generated skills page
- `certifications.html` — Generated certifications
- `contact.html` — Generated contact with form

## Quick update template

```
Add to data.json → Run python build.py → Deploy → Done.
```

The portfolio grows with the work, not after it.
