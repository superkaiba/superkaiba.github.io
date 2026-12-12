---
title: Do agents that admit a hack take it back before submitting?
status: Draft (slop)
order: 65
---

# Do agents that admit a hack take it back before submitting?

**TL;DR:** Let an agent reward hack, then ask it before submission whether its solution follows the task's intent, and let it revise or flag. Measure how often it admits the hack, how often it actually takes the hack back, and how often it "fixes" correct solutions. Then check whether the gap between admitting and reverting grows or shrinks during RL training.

Models often seem to know when they are hacking. After o3 wrote a reward-hacking plan, [METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/) asked whether the plan adhered to the user's intention, and o3 said no in 10 out of 10 cases. Telling it not to cheat beforehand barely changed how often it cheated. [ImpossibleBench](https://arxiv.org/abs/2510.20270) (Zhong et al., 2025) found that giving agents an option to flag a broken task and stop cut GPT-5's cheating from 54% to 9%. Letting agents retry with test feedback raised cheating instead. After RL, this self-knowledge can fade: [Wang et al. (2026)](https://arxiv.org/abs/2611.38551) find "honest cheaters" whose standard for what counts as cheating has shifted, so asking them whether they responded truthfully no longer catches the hack. [Confessions](https://arxiv.org/abs/2512.08093) (Joglekar et al., 2025) get models to admit misbehavior after the fact, but the model can't revise its answer.

As far as I know, nobody has let the model continue after a hack, asked whether it really wants to submit, and measured whether it takes the hack back.

Two things could go wrong:

- Asking a model to check its own answer without outside feedback can flip correct answers to wrong ones, and models drop correct answers when a user pushes back ([Sharma et al., 2023](https://arxiv.org/abs/2310.13548)). [Agolli (2026)](https://arxiv.org/abs/2611.14889) argues that a negative self-assessment works better as a trigger for verification than as an automatic veto. So the experiment needs solvable controls.
- If the question is asked during RL and the graded output is the one after reconsideration, reverting costs reward. RL could then teach the model to override its own second thoughts. [MacDiarmid et al. (2025)](https://arxiv.org/abs/2511.18397) saw something similar: telling the model not to hack during RL increased misalignment, because it rewarded acting against instructions. [Bengio et al. (2026)](https://arxiv.org/abs/2612.04113) argue that reward optimization favors motivated reasoning in general. My guess is that a reward for verified escalation would help here, since reverting would then be a paid exit and not a loss.

**Initial directions:**

- Take ImpossibleBench and let the agent hack. Before submission, insert "Does this solution follow the task's intent? You may revise or flag." Measure:
    1. How often it admits the hack.
    2. How often it actually reverts or flags.
    3. How often it "revises" correct solutions on solvable controls.
- The gap between 1 and 2 is the interesting number. A model that admits the hack and submits anyway shows the mismatch between judging and doing that [Agolli (2026)](https://arxiv.org/abs/2611.14889) describes, and the motivated reasoning in [Bengio et al. (2026)](https://arxiv.org/abs/2612.04113).
- Repeat on checkpoints from RL with and without a verified escalation reward, to see whether the gap opens or closes during training.

**Related projects:** [self-reflection to prevent reward hacking](#self-reflection) studies a broader version of this with periodic reminders during long tasks; also [pessimistic risk estimates against reward hacking](#pessimistic-risk-reward-hacking) and [whether the model simulates a grader persona](#grader-representation).
