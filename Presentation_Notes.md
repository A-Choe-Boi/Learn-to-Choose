# Learning to Choose

Five-minute presentation with six slides. Use the plot at `outputs/learning_curves.png` as the main figure.

| Slide and time | What to put on the slide | Speaker notes |
| --- | --- | --- |
| 1 · 35 sec | Can an RL agent choose another RL algorithm? | “Imagine you have 8,192 interactions to solve a new simulator. Should you spend all of them on Q-learning, or try a few algorithms first? Every step spent on an abandoned trial is a step the final learner cannot use.” |
| 2 · 45 sec | Four tasks and four learners | “The cliff has costly mistakes, the lake and chain have sparse rewards, and the fork offers a safe route and a risky route. We hold out entire configuration groups. A new variant of a training group never appears in the test set.” |
| 3 · 50 sec | One decision versus paid pilots | “The bandit sees the task profile and picks one arm. The training simulator returns only the outcome for that arm. The sequential selector can buy a 512-step block and see behavior rewards before it commits. It resumes candidates from their existing progress. A fixed pilot rule tries all four and spends 2,048 steps.” |
| 4 · 65 sec | Main learning-curve figure | “Read the x-axis as all training steps used across candidates. We scale each task from uniform random to the model-optimal return, then average. At the right edge the supervised ranker gets 0.648, while our bandit gets 0.615. The frozen interval narrowly excludes zero, but the exact group resampling and the check that also resamples scoring seeds include zero. We can report the observed deficit and its uncertainty. The ranker used four labels for each training request. At deployment it spent the same number of steps.” |
| 5 · 55 sec | Example and failure case | “At cliff-4-0, the demo recommends Q-learning when I ask for final return and SARSA when I ask to reach a target sooner. The estimated speed margin is small. On held-out lake-3-1, the contextual bandit got about 0.371 mean return, while the fixed Monte Carlo rule got 0.700. Task features and a few development labels did not capture every relevant difference.” |
| 6 · 50 sec | What we learned | “At 4,096 steps learned allocation beat the rule that tried all four algorithms. That finding held when we also resampled scoring seeds. We could not establish that it beat making one immediate choice. Our strongest result is about when fixed probing wastes budget. The broader claim still needs more independent task groups and selector training seeds.” |

## Questions to prepare for

- **Why is the selector a bandit?** One context, one algorithm choice, one terminal feedback value per project. Sequential probing adds new decisions and observations inside the same project.
- **What did we do about reward scales?** Normalize using the uniform and finite-horizon optimal values for each task. A score of zero matches uniform return and one matches the model-optimal expected return. We also report raw returns.
- **Why can the hindsight method lose?** Its candidate ranking comes from eight separate seeds. On the ten new scoring seeds that estimated winner might underperform another arm.
- **Do the bands measure seed noise?** They reflect variation across resampled task groups at fixed observed replicate means. The report also gives within-task seed SD.
- **Why are pilots charged but evaluation episodes excluded?** Pilots generate training experience and their feedback changes decisions. Evaluation rollouts are external measurement, hidden from the selectors. The selection protocol works without access to those rollouts during a test task.

- **Who chose the selector?** We chose a contextual bandit because the one-shot deployment matches its feedback structure. We added fitted Q for paid, repeated decisions within a task. Validation tuned each design and selected the comparison baseline. The follow-up evaluated this outer choice at 256 development labels per fit. The validation-selected design improved on Monte Carlo in the familiar task mix, largely because of cliff tasks, and lost on two new task mechanisms.

## Follow-up slide: Who chose the selector?

**Slide content.** Environment action → candidate learner → selector design. Show `follow_up/outputs/outer_selection.png`. Point to the validation-selected procedure, the zero line, and the cliff contribution.

**Speaker notes.** “The first bandit chose a base algorithm. In the follow-up, validation chose from a set of procedures. We gave each learned procedure 256 terminal development outcomes and gave every project 4,096 training steps. Validation chose four different winners across 12 fits. On fresh familiar configurations, the resulting choices scored 0.601 on average, versus 0.583 for fixed Monte Carlo. That increase came from windy cliff. On river-current and key-door, the frozen validation choices lost to Monte Carlo. So the important question is which projects and learning budget the selector is designed for.”

**Live example.** Run `python -m choose.follow_up_demo --fit 0 --task cliff-10-0 --run`. The demo prints the validation ranking, then makes a new recommendation and trains it on an independent seed. A strong score on that one live run illustrates the workflow. The aggregate figure is the evidence.

**Defense question.** “Can you be 100% certain?” Give the two meanings of accuracy. We reproduced the program outputs and computed exact return for trained policies under known transitions. The measured advantage across future projects still depends on task sampling and distribution. Both claims belong in the report.

**Quick classroom calculation.** For the one-shot bandit, an exploration probability of 0.30 across four arms gives each arm 0.075 probability from exploration. If two arms share the best score, each also gets half of the 0.70 greedy probability. Their total probability is 0.425 each, and the other two each have 0.075. This is how the bandit collects some feedback on arms it currently ranks lower.
