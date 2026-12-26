### Hi, I'm Alex

I came to software from data science and analytics. Now I build AI engineering projects (small local models, agent loops, and the evals that show whether they work) and study cause and effect in public data.

**[Portfolio](https://amaisel.github.io/)**

**Start here**

- **[Elms](https://github.com/amaisel/elmsley/blob/main/docs/writeup.md)**: can a 4B model on a 16 GB Mac handle email, calendar and to-dos safely? On 32 tasks, each worded six ways, it took the right actions 90% of the time (95% interval 83 to 96%); most answers weren't graded. It sometimes tried to follow instructions planted in a web page, so code, not the model, makes it ask before sending email. My full set of planted attacks hasn't been run on it yet. [Full results](https://github.com/amaisel/elmsley/blob/main/RESULTS.md).
- **[City data agent](https://github.com/amaisel/city-data-agent/blob/main/WRITEUP.md)**: does an AI that answers questions with SQL need to look around the database first? Not on these questions. Over 5,400 graded answers, none of four models did significantly better exploring than writing one query. One at about an eighteenth of the cost scored 3 points below the best (95% interval 1.7 to 4.5).
- **[Mappiness](https://amaisel.github.io/mappiness/)**: a live map that ranks all 177 NYC ZIP codes on eight open-data factors, weighted by what matters to you. [Code](https://github.com/amaisel/mappiness).

**Causal studies**

- **[Robot umpires](https://github.com/amaisel/abs-framing/blob/main/docs/triple-a/writeup.md)**: what happens when a robot calls every pitch? More walks: about 1.1 more per 100 plate appearances (95% interval 0.7 to 1.5) than with human umpires whose calls could be challenged. Triple-A split its weeks between the two, a natural experiment. [A second study](https://github.com/amaisel/abs-framing/blob/main/docs/writeup.md) asks whether MLB's 2026 challenges ended framing, the catcher's skill of making borderline pitches look like strikes. Not clearly, after one season.
- **[Rats vs bins](https://github.com/amaisel/rats-vs-bins-nyc/blob/main/docs/writeup.md)**: did West Harlem's street trash bins cut rats? There's no sign of it in 311 reports, which ran 16% above what similar districts predict (90% range from 21% below to 68% above). With only one district to study, a modest benefit could still be hidden.

**More AI evaluations**

- **[N4L forecaster](https://github.com/amaisel/elogim/blob/main/forecaster/README.md)**: can an LLM beat Elo, a simple team-rating model, at forecasting NFL games? Not measurably, so far. Over 750 games, gpt-oss-120b given Elo's odds scored 222 points more than Elo's 2,588, a gap chance could explain (95% interval -112 to +555). The betting market did beat Elo.
- **[Claim checker](https://github.com/amaisel/amreviz/blob/main/tools/claim-check/README.md)**: do the cited pages back up my [American Revolution site](https://am-re-viz.vercel.app)? The first run judged 44% of 325 claims fully supported by the cited page, which doesn't make the rest false. It led me to 3 errors and 2 dead citations, now fixed.

**More projects**

- **[Six-city study](https://amaisel.github.io/mappiness/six-cities/)**: which part of Tokyo is most like Williamsburg? Nakano, by open map data. But first place often flips when the method changes, so the study recommends a shortlist of three. [Method and results](https://github.com/amaisel/mappiness/blob/main/studies/six-cities/README.md).
- **[N4L](https://github.com/amaisel/elogim)**: an invite-only NFL forecasting game for friends and family, with FiveThirtyEight-style scoring.
- **[ESPN Fantasy Baseball MCP](https://github.com/amaisel/espn-fantasy-baseball-mcp)**: lets Claude and other LLMs read an ESPN fantasy baseball league.

**What I work on:** tool-using agents that ask before they act, evals that grade what a model actually did, and data studies that say how far to trust them. Mostly Python, with JavaScript for the front end.
