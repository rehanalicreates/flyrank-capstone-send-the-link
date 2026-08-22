# Build Write-Up — Rehan Ali Haider Portfolio

## Stack Decision

I chose a static site generator approach: Python reads `data.json` and generates 37 HTML pages. No framework, no build tools, no npm. The stack is:

- **Python** for the builder script
- **Vanilla HTML/CSS** — no JavaScript frameworks
- **Space Mono + Share Tech Mono** fonts
- **Netlify** for hosting and forms

Why this stack: I already knew Python. A framework would have added complexity I didn't need. The portfolio has one job — show my work clearly — and static HTML does that better than anything with a runtime.

## The Hardest Thing That Broke

The contact form. I spent 3 days debugging Netlify Forms. The site had `pretty_urls: true` in its processing settings (set when it was created via drag-and-drop), which generated broken redirects. My browser kept showing 404 while API tools confirmed the page existed. The fix was switching to Vercel for the capstone deploys and using a clean Netlify site for the portfolio. Lesson: CDN edge behavior can differ from what your tools report.

## What I Would Build Next

A healthcare analytics RAG system. I have hospital management data, SQL schemas, and Power BI dashboards. A RAG layer on top would let users ask natural language questions and get SQL-backed answers. Same data, different interface.

## Honest Assessment

AI handled the CSS, the repetitive HTML structure, and the Python builder logic. I made the design decisions — dark terminal theme, red accent, sharp corners — and I wrote the data.json content. The parts where AI struggled: Netlify's CDN edge behavior. No AI could debug that; it took manual curl tests and PowerShell commands to figure out.
