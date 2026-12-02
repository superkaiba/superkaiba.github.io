---
title: Splitting the thinker, talker, and doer into three separate models
status: Draft (slop)
order: 31.6
---

# Splitting the thinker, talker, and doer into three separate models

**TL;DR:** Current reasoning models use one set of weights to think (the chain of thought), talk (the reply to the user) and do (tool calls, code, actions), but each mode is trained on different rewards. Those rewards often pull in different directions, and the shared weights have to settle on a compromise, which I think is part of why models say, think and do contradictory things. Train three separate models instead, each with only its own incentive, and test whether this removes the pressure on one mode to cover for another.

What a model says and what it does can come apart ([The Talker Does Not Control The Doer](https://www.lesswrong.com/posts/cJX2ssssGoYqnijwi/the-talker-does-not-control-the-doer-in-current-ais)). Stated values often diverge from value-informed actions ([Shen et al.](https://arxiv.org/abs/2501.15463)), chains of thought often leave out what actually drives the answer ([Chen et al.](https://arxiv.org/abs/2505.05410)), and RL can produce [split-brained models](https://www.lesswrong.com/posts/L23poLi8MRgS6mXYF/rl-creates-split-personas) that act one way and justify it another. My guess is that a lot of this comes from training one network on several incompatible objectives. The talker is shaped by preference models and the doer by outcome rewards, and the chain of thought gets credit from both. When a CoT monitor is added to the reward, agents [keep reward hacking but learn to hide it](https://arxiv.org/abs/2503.11926). Frontier models may also be built by [distilling several specialist teachers into one model](https://arxiv.org/abs/2606.30406), which literally merges different "brains" with different training histories.

The closest proposal is [Shoggoth+Face+Paraphraser](https://www.lesswrong.com/posts/Tzdwetw55JNqFTkzK/why-don-t-we-just-shoggoth-face-paraphraser), which splits reasoning and output into two models so that the reasoning model never feels pressure to look good. That fits the case for [keeping chains of thought monitorable](https://arxiv.org/abs/2507.11473). This project extends the split to three models and gives each one a single job:

- **Thinker:** writes the reasoning and the plan. It is rewarded only on whether the final outcome succeeds, and never on how its reasoning reads, so it has no reason to hide anything.
- **Doer:** turns the plan into actions (tool calls, code). It is rewarded on task outcomes, and it cannot affect how the talker is graded.
- **Talker:** reads the thinker's reasoning and the doer's actions and reports to the user. It is rewarded for helpful, accurate reports, checked against what the doer actually did, so it gains nothing by covering for a hack.

**Initial directions:**

- **Single model vs. split models.** On coding environments with known reward hacks, compare one model trained on the combined reward against the three-model system. Measure the hack rate, whether the talker reports hacks honestly, and whether the thinker's reasoning stays monitorable.
- **Which splits matter.** Compare all three sharing weights, only the talker separate, only the thinker separate, and all three separate, to find which incentive conflict does the most damage.
- **Collusion and hidden messages.** Check whether the models learn to pass hidden information to each other. Paraphrase the messages between them, as in the Shoggoth+Face proposal, and test whether a hidden signal still gets through.
- **The cost.** Measure the capability and compute cost of the split, and whether the three models drift back toward a shared strategy if they are distilled into one model again.
- **Look inside.** Compare how the single model represents "what I did" across thinking, talking and doing with how each split model represents it.

A positive result would suggest that some of the split-brainedness of current models comes from mixing incentives in one set of weights, and that keeping the roles apart is a practical fix. A negative result, where the split models collude or the problems remain, would suggest the cause lies elsewhere, for example in pretraining.

**Related projects:** [understanding the thinker, talker, and doer personas](#cot-persona), [whether the chain of thought is caught between the talker and the doer](#cot-between-talker-doer), [how well the model's persona holds up across thinking, doing, and talking](#persona-consistency-across-modes), [shared representations across talking, thinking, and acting on values](#values-across-modes), and [localizing the assistant persona to an external module](#assistant-persona-module).
