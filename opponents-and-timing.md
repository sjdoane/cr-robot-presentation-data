# Opponent sampling and phone timing
The deployed policy continues from episode 433,287. Across all sampled episodes, 34% use scripted teachers, 25.5% a reactive human clone, 17% historical self-play, 15% frozen counter-policies and 8.5% recorded human actions. Replayed actions follow the original game even when the learner changes its play. The clone can react to that change.

On two evening iPhone sessions, median board-capture to deployment-indicator times were 1.46 and 1.48 seconds. The deployed training lineage modeled 1.3–1.6 seconds. Its imitation labels anticipate deployment by 13 engine ticks (1.3 seconds). The deployment policy acts every five ticks (0.5 seconds).

## Timing figure and training randomization

[Measured delays for the figure](phone-deployment-delays.csv) are screen capture to first detected deployment indicator for plays with a recorded indicator. The cumulative curves use 191 observations from the first session and 269 from the second. The shaded band represents the simulated action queue, which addresses one component of the full live delay. At reset, draw a base delay uniformly from 13, 14 and 15 ticks. Independently add zero or one tick per queued play. Each tick is 0.1 s.

Board omissions use a two-state process with stationary miss rates of 3% for isolated units, 15% just after deployment, 16% for overlapping units and 13% around spells. Mean miss duration is three perception frames at the noise model’s 4 Hz reference rate.

For the deployed continuation, draw a hand/HUD/touch noise multiplier s uniformly from 0 to 1.5 per game. For each available hand slot, the per-decision misread probability is 0.004 × s × exp(U(−ln 3, ln 3)); an error lasts two decisions on average. Half of misreads are blank and the rest substitute an out-of-hand deck card when available. After a play, the elixir transient rate is s × U(0, 0.30), with an 80% chance of −1 versus +1, for 3–10 ticks. The tap-failure target is s × U(0, 0.06); failures cluster with a 50% probability of another failure. For a surviving action the placement perturbation probability is s × U(0, 0.05). Try one of four adjacent tiles with equal probability, moving only if the candidate is legal.
