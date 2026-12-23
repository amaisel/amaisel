### Hi, I'm Alex

I came to software from data science and analytics, and now I build AI engineering projects: small local models, agent loops, and the evals that show whether they work.

**Start here: what each project found**

- **[Elms](https://github.com/amaisel/elmsley/blob/main/RESULTS.md)**: can a 4B model on a 16 GB Mac handle email, calendar and to-dos safely? In one December 2026 run it passed 31 of 32 behavioral cases as written, and 173 of 192 counting five rewordings of each (90%, 95% interval 83 to 96%); rewording cost it about 8 points (roughly 2 to 14), and it most often failed by doing too little. The test inbox also found nothing for `is:inbox`, a search that works in real Gmail, so a rerun could move the 173 either way. On two web pages with planted instructions, one in this run and one in an earlier held-out test, it tried to send an email or to load a tracking link carrying a meeting title; both needed confirmation and never ran. The full prompt-injection red-team hasn't been run on it yet. [Read the one-page write-up](https://github.com/amaisel/elmsley/blob/main/docs/writeup.md).
- **[N4L forecaster](https://github.com/amaisel/elogim/blob/main/forecaster/README.md)**: can an LLM beat Elo at forecasting NFL games? Not measurably, so far. Over 750 games from 2024 to 2026, gpt-oss-120b given Elo's odds scored 2,810 points to Elo's 2,588, a gap chance could explain (95% interval -112 to +555), and averaging five repeated answers per game for most of 2026 shrinks the lead from 222 to 150. The betting market did beat Elo, by 641 (+160 to +1,135).
- **[Six-city study](https://github.com/amaisel/mappiness/blob/main/studies/six-cities/README.md)**: can open map data find "the Williamsburg of Tokyo"? A shortlist of three holds up, a single twin does not: in 90% of 720 searches the closest match stayed in the top three in at least 8 of 10 robustness tests, but only 44% kept first place that often. [Explore it](https://amaisel.github.io/mappiness/six-cities/).
- **[City data agent](https://github.com/amaisel/city-data-agent/blob/main/WRITEUP.md)**: does a SQL agent need to explore the database? Across 5,400 graded answers on NYC open data, no model did significantly better exploring than writing one query, and a model at about an eighteenth of the cost came within 3.2 points of the best. The larger question set also caught three bugs in my own questions.
- **[Claim checker](https://github.com/amaisel/amreviz/blob/main/tools/claim-check/README.md)**: checks every claim on my [American Revolution site](https://am-re-viz.vercel.app) against its cited page. Its first run found 3 errors on the site and 2 dead citations, now fixed, and judged only 143 of the 325 claims it could check (44%) fully supported by the cited page.

**Also**

- **[N4L](https://github.com/amaisel/elogim)**: the NFL forecasting game itself, with 538-style Brier scoring and over 500 tests.
- **[Mappiness](https://github.com/amaisel/mappiness)**: ranks all 177 NYC ZIP codes on eight open-data factors as you set what matters, and finds any ZIP's closest twin in another borough. [Open the live map](https://amaisel.github.io/mappiness/).
- **[ESPN Fantasy Baseball MCP](https://github.com/amaisel/espn-fantasy-baseball-mcp)**: lets Claude and other LLMs read an ESPN fantasy baseball league.

**What I work on:** tool-using agents that ask before they act, evaluation harnesses that grade what a model actually did, and data products that show their sources. Mostly Python, with JavaScript for the front end.
