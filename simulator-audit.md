# Simulator comparison against recorded play

Scored on the 46 frozen exact_1128 windows (live start boards and stored plays replayed exactly). The score is tower
|err|/100 plus the first-hit, end and stop timing errors (s). B = the 24 gen2_m switches. All [measured].

| switch | what it does | score (B 453.4) | windows better/worse | target evidence |
|---|---|---|---|---|
| logreal | The Log rolls in real rows (engine rows 14/19 squeezed out): body centred on the cast point, 10.1 real rows at 0.41 a tick (2.47 s), so a Log cast at the bridge reaches the Princess | 449.4 | 4/1 | Log chip on the Princess -35 now lands in 5 windows (was 0; real 35) |
| towerreach | a Crown Tower measures acquisition, range and sight in real rows (ArenaLayout::realRow), so it reaches the extra bank row across the river (E41: real first arrow at y 18.0, sim 19.7) | 418.8 | 13/3 | first-arrow mean abs error 0.52 -> 0.28 s; also fixes the Princess first shot (+0.65 s) |
| areasize | death damage and splash reach the target's surface (radius + body) like AreaSpell | 432.6 | 7/3 | Ice Golem nova on a Princess at 2.63 tiles: 0 -> 84 (real 84); Sparky on the King |
| balloonfuse | Balloon (and Hero Balloon) death bomb lands 3.0 s after the death, 240 in 1.5 + body (was immediate) | ~453 | 1/1 | E24: the recorded extra 240 bomb is reproduced |
| jumpbridge | a river jumper (Hog, Prince, Ram...) on the bridge deck is not mid-jump, so ground spells and splash reach it there (E14: a Log passed under a Prince) | 445.0 | 2/2 | E14 tower 1382 -> 600 HP |
| evobarrage | evo Cannon barrage lands 13 ticks after the Cannon on an arena-centred 4+5 shell layout, one volley (a unit is hit once: 261, 76 on a Crown Tower) | 454.3 | 1/1 | E03 end error 3.2 -> 1.1 s; 783 on one Hog -> 261 |

All six together: score 453.4 -> **400.8**; our tower damage summed |err| 17,139 -> 14,426 HP (own 13,238 -> 11,626,
opponent 3,901 -> 2,800); first-arrow mean |d| 0.52 -> 0.28 s [measured].
