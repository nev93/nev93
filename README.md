# Michał Łacina

When two models get different scores, I check whether they answered the same questions and whether the difference holds up. On four archived HELM subjects, my audit reproduced all 264 statistical decisions with 93 instead of 124 yes/no answers. It saved checks on algebra and chemistry and took the same number on the other two subjects.

[Reproduce the result, try a one-minute example, or see the next experiment](https://github.com/nev93/leaderboard-significance/blob/main/MODEL-EVAL.md).

If you already have exact score totals from a matched benchmark, [run the panel planner on your totals](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/own-panel). It tells you what is settled and writes the next question for the person who holds the paired scores. It runs locally; there’s nothing to upload.

- **DialBench.** Matching IDs once made two sets of answers to different questions look statistically different. [Check your own result files against the source items before pairing](https://github.com/nev93/dialbench#check-two-result-files-against-their-source-questions).
- **ADOS.** A [459-move puzzle solve](https://github.com/nev93/ados-benchmark#puzzle-replay) passed independent replay and failed when a movement rule took effect a turn earlier. I built a separate offline grader to [compare two prompts on the same tasks](https://github.com/nev93/ados-benchmark#compare-your-own-prompts).

I study Finance at Poznań University of Economics and Business. The repos document what I designed, what I checked, and where I used AI coding tools.

[Kaggle](https://www.kaggle.com/kckk999) · [LinkedIn](https://www.linkedin.com/in/michal-lacina-865451429)
