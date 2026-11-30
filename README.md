# Hog Rider Master Machine
Selected training and evaluation data for the AME 505 Group 1 presentation.

* [Detector evaluation](detector-benchmark.md) compares stock KataCR and the deployed detector on the same labeled phone images.
* [Training history](training-history.csv) and [continuation](continuation.csv) contain the deployed policy’s PPO lineage, one row per saved update. The training chart uses a trailing mean of 50 updates and marks episode 489,841.
* [Simulator evaluation](simulation-panel.md) describes the fixed 240-game panel. The [live placement log](live-placements.csv) covers the recorded 1–0 win. A confirmed placement is one for which the live elixir ledger registered the spend.
* [Opponent sampling and phone timing](opponents-and-timing.md) describes the run and phone measurements. [Replay split](replay-split.json) and [imitation settings](imitation-settings.json) document the supervised stage.
* [Project implementation](https://github.com/sjdoane/clash-royale-project) and [original simulator](https://github.com/itzik123/ClashRoyaleAi).
