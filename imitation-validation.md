# Imitation learning on held-out human replays

These results evaluate the epoch-4 imitation policy used to initialize PPO. Whole matches were assigned to one split. The Hog 2.6 subset and its close variants contain 13,539 training player sides and 718 validation player sides.

| Measure | Result |
| --- | ---: |
| Human card matched by the policy on labeled play decisions | 23,051 / 36,579 (63.0%) |
| Human card matched by the training-frequency baseline on the same decisions | 13,807 / 36,579 (37.7%) |
| Median distance from the human tile, given the human card | 2.24 tiles across 36,547 placements |

The baseline ranks card identities by frequency among 708,059 unmirrored, eligible card-play events in the training split. On each validation decision it picks the highest-ranked legal card in the hand, using the same affordability mask as the policy. Both card scores compare a single top choice with the human card. Wait decisions are excluded. For placement, the policy receives the human card and chooses the highest-probability legal tile. The error is the Euclidean distance to the recorded human tile on examples where the target tile is legal. Evaluation uses the checkpoint’s observation noise, in-flight card handling and deployment timing.

The animation illustrates one held-out Cannon play. At the decision 1.3 seconds before deployment, the card head assigned 83.7% to Cannon given play. The conditional placement head’s most likely tile was two columns and one row from the recorded tile. This example was selected to illustrate the median placement error. All aggregate scores use the full eligible validation split.
