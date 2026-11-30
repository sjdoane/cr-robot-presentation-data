# Opponent sampling and phone timing
The deployed policy continues from episode 433,287. Across all sampled episodes, 34% use scripted teachers, 25.5% a reactive human clone, 17% historical self-play, 15% frozen counter-policies and 8.5% recorded human actions. Replayed actions follow the original game even when the learner changes its play. The clone can react to that change.

On two evening iPhone sessions, median board-capture to deployment-indicator times were 1.46 and 1.48 seconds. The deployed training lineage modeled 1.3–1.6 seconds. Its imitation labels anticipate deployment by 13 engine ticks (1.3 seconds). The deployment policy acts every five ticks (0.5 seconds).
