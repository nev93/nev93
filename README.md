# Michał Łacina

If you have exact score totals from a matched benchmark but not the paired answers, [run the panel planner on your totals](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/own-panel). It tells you which comparisons are settled under the stated test and writes one question for the data owner when more evidence is needed. It runs locally; there’s nothing to upload.

I built it after auditing archived HELM results. In chemistry, [one final answer settled 20 open comparisons](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/helm-four-panel#one-answer-settled-20-open-decisions). Across four subjects, [the follow-up reproduced all 264 decisions with 93 instead of 124 yes/no answers](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/helm-triangle).

- [**DialBench**](https://github.com/nev93/dialbench#replay-the-pairing-check): The evaluator thought it had eight matched answers. The IDs agreed, but the questions didn’t. I added a check that leaves it with no pairs to test.
- [**ADOS**](https://github.com/nev93/ados-benchmark/blob/main/research-ledger/baba-neon-strict.md#replay-checkpoints): I checked a puzzle solution that won on move 459. Let one movement rule take effect a tick earlier and the route no longer wins.

I study Finance at Poznań University of Economics and Business. The repos document what I designed, what I checked, and where I used AI coding tools.

[Kaggle](https://www.kaggle.com/kckk999) · [LinkedIn](https://www.linkedin.com/in/michal-lacina-865451429)
