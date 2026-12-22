# Sabha Brief: site package

An independent record of Sri Lanka's Parliament, built only from official government sources.
Static site served by Netlify from this repository. No build step.

## Pages
- index.html (This week): one sitting week at a time: the headline and key decisions, then every item by day,
  each opening to its figures, next step, what a bill changes and its sources. Older weeks are linked at the bottom.
- bills.html: every government bill of the current Parliament, grouped by outcome
- gazette.html: the Gazette feed (daily.json gzfeed), notices from last week on
- about.html: how Parliament makes law and how the site tracks it
- 404.html

## Data
- daily.json: sittings, bills pipeline, Gazette feed and the week's brief
- library.json: what each bill changes, and the Acts certified since the current Parliament met
- statutes.json: the reference index of Acts and Ordinances, used by the document checker

The "Sabha Brief daily update" scheduled task rewrites daily.json and library.json twice a day (about 7.40 am and
9.40 pm Sri Lanka time) from official sources and commits them to main; Netlify redeploys on every commit.
It touches no other file.

## Document checker (MCP server)
netlify/functions/mcp.mjs serves an MCP server at /mcp. Readers add https://sabhabrief.lk/mcp to Claude as a
custom connector, upload a notice or contract, and Claude checks it against the official text of the Acts it cites.
The server never sees the document: it only looks up Acts in statutes.json and library.json and reads Act text
from parliament.lk, gov.lk or supremecourt.lk. package.json holds its one dependency (unpdf, to read PDFs).

## Other files
- site.css, site.js, favicon.svg, robots.txt, sitemap.xml
- netlify.toml: serves the JSON fresh, hides the function source, and redirects retired addresses, including the
  old Jobs pages (/jobs.html, /job/*, /apply.html), which now live at closingdate.lk
