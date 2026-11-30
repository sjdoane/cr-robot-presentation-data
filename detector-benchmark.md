# Unit detection on phone frames

Both systems saw the same 80 annotated frames from five held-out matches, containing 436 units. We ran the original KataCR combo (detectors 1 and 2, v0.7.13) and rescored the saved single-frame round 6 detections. Match 3 of session 104801 was released for training and excluded. The frozen labels were produced by visual inspection and have not been independently adjudicated.

| Metric | Stock KataCR | Round 6 |
|---|---:|---:|
| Units located (recall) | 199 / 436 = 45.6% | 382 / 436 = 87.6% |
| Exact class among matched units with known class | 184 / 199 = 92.5% | 369 / 381 = 96.9% |
| Exact class and side among all annotated units with known class (strict recall) | 177 / 433 = 40.9% | 354 / 433 = 81.8% |
| Strict precision on retained unit predictions | 177 / 201 = 88.1% | 354 / 387 = 91.5% |

The scorer uses calibrated ground positions, a 1.5-tile matching gate and the project’s common unit taxonomy. It omits spells and unmapped entities. KataCR uses its reference arena crop, native two-model NMS and 0.7 confidence cutoff. Round 6 uses the deployed detector’s 0.35 cutoff. This compares the two configured readers. The stock model predates some live unit forms. A frame can contain several instances of the same unit, and nearby frames can show the same encounter.

[Counts for each frame](detector-frame-counts.csv) · [Full score breakdown](detector-scores.json) · [Original detector](https://github.com/wty-yy/KataCR) · [Earlier matched 30-frame benchmark](https://github.com/sjdoane/clash-royale-project/blob/92c7775193bc7e303d1358eacea70183d70c64e8/video_dataset/detector/REPORT.md)

## Tracking across frames

On the same 80 frames, adding the live unit tracker increased strict recall from 81.8% to 84.5% and F1 from 0.863 to 0.870. Strict precision went from 91.5% to 89.7%. The tracker confirms weaker boxes seen in successive frames and uses confidence-weighted votes for class and team. [Tracker counts and rates](tracker-scores.json)

## Recognizing a play over time

The older slide measured the tracker’s recognition of opponent deployments. In a separate held-out match audit, it recognized 24 of 29 opponent plays (82.8%) and 52 of 54 own plays (96.3%). An event can be missed even when the detector correctly labels a visible unit in a later frame.

The initial custom YOLOv8 training script uses COCO-pretrained YOLOv8s. KataCR supplied baseline detections and training data resources. See the [training script](https://github.com/sjdoane/clash-royale-project/blob/92c7775193bc7e303d1358eacea70183d70c64e8/video_dataset/detector/train_det.py).
