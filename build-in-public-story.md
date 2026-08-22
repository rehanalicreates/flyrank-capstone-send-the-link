# How I Built My Portfolio With AI

I did not know how to build a website. I know SQL, Python, and Power BI. I know healthcare data and automation workflows. I did not know HTML from a weekend project.

So I asked Claude to teach me. Not to build it for me — to build it with me. I described the dark terminal aesthetic I wanted: black background, red accent, monospace fonts, sharp corners. Claude wrote the CSS. I made the decisions. That distinction matters.

The hardest part was not the code. It was the deployment. Netlify kept returning 404 errors on pages that existed. I spent three days debugging with PowerShell commands, curl tests, and API calls. AI could not help — this was a CDN edge behavior issue that only showed up in browsers. I learned that production systems have failure modes no tutorial covers.

What AI did that I could not have done alone: the Python builder that generates 37 pages from one JSON file. I described what I wanted. Claude wrote the template logic. I reviewed every line, changed the parts that did not match my vision, and tested the output. The builder is mine — I understand every function — but I would not have written it from scratch in a week.

The portfolio now has 26 case studies across 5 categories. Each one follows the same three-beat structure: problem, what I did, what came of it. That structure came from the FlyRank program. The content came from my actual work.

One thing that broke: the contact form. Netlify Forms worked in every tool except the browser. The fix was switching hosting providers. Lesson: production systems fail in ways tutorials never show you.

My next case study is already named: a Healthcare Analytics RAG system. The portfolio grows with the work, not after it.
