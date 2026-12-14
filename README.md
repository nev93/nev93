# Michał Łacina

I build tools for checking model evaluations, from whether the questions match to whether the evidence is enough to report a difference.

If you have exact score totals from a matched benchmark but not the paired answers, [run the panel planner on your totals](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/own-panel). It tells you which comparisons are settled under the stated test and writes one question for the data owner when more evidence is needed. It runs locally; there’s nothing to upload.

I built it after auditing archived HELM results. In chemistry, [one final answer settled 20 open comparisons](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/helm-four-panel#one-answer-settled-20-open-decisions). Across four subjects, [the follow-up reproduced all 264 decisions with 93 instead of 124 yes/no answers](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/helm-triangle).

- **DialBench.** Matching IDs once made two sets of answers to different questions look statistically different. [Check your own result files against the source items before pairing](https://github.com/nev93/dialbench#check-two-result-files-against-their-source-questions).
- **ADOS.** A [459-move puzzle solve](https://github.com/nev93/ados-benchmark#puzzle-replay) passed independent replay and failed when a movement rule took effect a turn earlier. I built a separate offline grader to [compare two prompts on the same tasks](https://github.com/nev93/ados-benchmark#compare-your-own-prompts).

I study Finance at Poznań University of Economics and Business. The repos document what I designed, what I checked, and where I used AI coding tools.

[Kaggle](https://www.kaggle.com/kckk999) · [LinkedIn](https://www.linkedin.com/in/michal-lacina-865451429)
