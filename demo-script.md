# Demo Script — 3 to 5 Minute Walkthrough

Record this as a Loom video or screen recording.

## Opening (30 seconds)

"Hi, I'm Rehan. This is my portfolio — built over 10 weeks during the FlyRank AI internship. I'll walk you through what it does, one feature that actually works, and where AI did the heavy lifting."

## The Portfolio (1 minute)

Open `rehanalihaider.netlify.app`

"This is a static site — 37 pages generated from one JSON file. Dark terminal theme, monospace fonts, red accent. The builder is a Python script that reads data.json and outputs HTML."

Click through: Home → About → Work → Skills → Certifications → Contact

"26 case studies across 5 categories. Each follows the same shape: problem, what I did, what came of it."

## The One Real Feature (1 minute)

Open Contact page

"The contact form actually works. It uses Netlify Forms — no backend, no database. The form submission goes to Netlify's servers and I get an email."

Fill out the form and submit

"Let me submit a test message..."

Show the success page or confirmation

"The message is stored in Netlify's dashboard. A stranger can fill this out and I get notified."

## Where AI Did the Heavy Lifting (1 minute)

"The Python builder — it generates all 37 pages from one JSON file. I described what I wanted to Claude. It wrote the template logic. I reviewed every line and changed the parts that did not match my vision."

Show `build.py` briefly

"The CSS is 80 lines of dark terminal styling. Claude wrote the initial version. I adjusted colors, spacing, and the crosshair cursor."

Show the CSS in the browser inspector

"The data.json structure — 26 case studies, each with problem/did/impact. I wrote the content. Claude helped format it consistently."

## What Broke and What I Learned (30 seconds)

"The contact form took 3 days to debug. Netlify kept showing 404 errors on pages that existed. I learned that CDN edge behavior can differ from what your API tools report. No AI could debug that — it took manual testing."

## Closing (15 seconds)

"The portfolio grows with the work. Next case: a Healthcare Analytics RAG system. When someone asks if I can do this, I don't argue. I send a link."
