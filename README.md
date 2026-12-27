### Hi, I'm Alex

At LinkedIn, I've built and operated internal AI applications for sales and finance teams, including tools scoped with the people who use them. My background is in statistics and financial econometrics.

My public projects focus on agent reliability, model evaluation, and building software for real users.

**[Portfolio](https://amaisel.github.io/)**

**Start here**

- **[Elms](https://github.com/amaisel/elmsley)**: a local AI assistant with tool approval controls for email, calendar and web tasks. Its 4B default model passed behavioral checks on 18 of 22 held-out cases (two written alongside the calendar fix). Two AI reviewers judged about 70% of answers correct or correct with minor errors in a separate 192-run development experiment. [Results and limitations](https://github.com/amaisel/elmsley/blob/main/RESULTS.md).
- **[City Data Agent](https://github.com/amaisel/city-data-agent)**: a natural language SQL agent over five NYC datasets. Analyzed 5,384 responses across four models to compare SQL benchmark scores, cost and database exploration. [Findings and failure analysis](https://github.com/amaisel/city-data-agent/blob/main/WRITEUP.md).
- **[N4L](https://github.com/amaisel/elogim)**: a live, invite-only NFL forecasting game with automated ESPN synchronization, scoring, a scheduling watchdog and multiplayer browser tests. [Engineering decisions](https://github.com/amaisel/elogim#engineering-decisions).

**Causal studies**

- **[Robot umpires](https://github.com/amaisel/abs-framing/blob/main/docs/triple-a/writeup.md)**: what happens when a robot calls every pitch? With the zones Triple-A used, the study estimated 1.1 more walks per 100 plate appearances excluding intentional walks (95% interval 0.7 to 1.5) compared with human umpires whose calls could be challenged. Triple-A split its weeks between the two, a natural experiment. [A second study](https://github.com/amaisel/abs-framing/blob/main/docs/writeup.md) asks whether MLB's 2026 challenges ended framing, the catcher's skill of making borderline pitches look like strikes. Not clearly, after one season.
- **[Rats vs bins](https://github.com/amaisel/rats-vs-bins-nyc/blob/main/docs/writeup.md)**: did West Harlem's street trash bins cut rats? There's no sign of it in 311 reports, which ran 16% above what similar districts predict (90% range from 21% below to 68% above). With only one district to study, a modest benefit could still be hidden.

**More AI evaluations**

- **[N4L forecaster](https://github.com/amaisel/elogim/blob/main/forecaster/README.md)**: can an LLM beat Elo, a simple team-rating model, at forecasting NFL games? Not measurably, so far. Over 750 games, gpt-oss-120b given Elo's odds scored 222 points more than Elo's 2,588, a gap chance could explain (95% interval -112 to +555). Averaging five fresh passes for 2026 weeks 1 to 13 cut the lead to 150 points. The betting market beat Elo in this backtest.
- **[Claim checker](https://github.com/amaisel/amreviz/blob/main/tools/claim-check/README.md)**: do the cited pages back up my [American Revolution site](https://am-re-viz.vercel.app)? The first run judged 44% of 325 claims fully supported by the cited page, from 46 events whose cited pages were available. An AI-assisted source review led to three factual corrections and two citation replacements.

**More projects**

- **[Mappiness](https://amaisel.github.io/mappiness/)**: a live map that ranks 177 NYC modified ZIP areas on eight open-data factors, weighted by what matters to you. [Code](https://github.com/amaisel/mappiness).
- **[Six-city study](https://amaisel.github.io/mappiness/six-cities/)**: which part of Tokyo is most like Williamsburg? Nakano ranked first among 24 sampled Tokyo locations using open map data. But first place often flips when the method changes, so the study recommends a shortlist of three. [Method and results](https://github.com/amaisel/mappiness/blob/main/studies/six-cities/README.md).
- **[ESPN Fantasy Baseball MCP](https://github.com/amaisel/espn-fantasy-baseball-mcp)**: lets Claude and other LLMs read an ESPN fantasy baseball league.

**How I work:** I use AI coding agents, independent review passes, automated tests and reproducible experiments. I publish limitations alongside the results. Mostly Python, with JavaScript for the front end.
