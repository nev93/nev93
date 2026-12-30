# Michał Łacina

I write Python tools to check whether differences between model scores hold up. On four archived HELM subjects, my audit reproduced all 264 statistical decisions using 93 yes/no answers; my earlier audit rule needed 124 for the same decisions. It saved checks on algebra and chemistry and took the same number on the other two subjects.

On a new benchmark, I’d test which checks the team can skip without changing its statistical decisions. [See one question the audit can skip, and replay the HELM result](https://github.com/nev93/leaderboard-significance/blob/main/MODEL-EVAL.md).

If you already have exact score totals from a matched benchmark, [run the panel planner on your totals](https://github.com/nev93/leaderboard-significance/tree/main/case-studies/targeted-disclosure/threshold-bits/own-panel). It tells you what is settled and writes the next question for the person who holds the paired scores. It runs locally; there’s nothing to upload.

- **JunkEval.** Pairwise checks admitted 67 candidate orders in FT06; only 53 were optimal. Seven three-way constraints explain the difference. [Replay the exact result in Python](https://github.com/nev93/JunkEval#replay-in-one-command).
- **DialBench.** I found that the evaluator could pair answers to different questions when their IDs matched. [Replay the regression](https://github.com/nev93/dialbench#replay-the-pairing-check) or [check your own paired results](https://github.com/nev93/dialbench#check-two-result-files-against-their-source-questions).
- **ADOS.** I checked which movement rule a [459-move model solution](https://github.com/nev93/ados-benchmark#puzzle-replay) depended on. I also built a grader to [compare two prompts on the same tasks](https://github.com/nev93/ados-benchmark#compare-your-own-prompts).

I study Finance at Poznań University of Economics and Business. The repos document what I designed, what I checked, and where I used AI coding tools.

[Kaggle](https://www.kaggle.com/kckk999) · [LinkedIn](https://www.linkedin.com/in/michal-lacina-865451429)
