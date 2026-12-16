# ANTICHEESEMOD 3.2.0 — changes vs 3.1.0

- File: `ANTICHEESEMOD-3.2.0.fbmod` (274,460 bytes, 47 EBX assets, gameHead 4343401)
- SHA256: `c836c90569598fa794b715ef99bbcc514a32f304a1f0e618bdbd5f595c5af820`
- The earlier 3.2.0 build without section 4 (198,184 bytes, SHA256 `712d45f1…0e206`) is kept as `ANTICHEESEMOD-3.2.0.fbmod.bak-before-shed`.
- **NOT installed.** Mods folder, MMC config, the game and the 3.1.0 files were not touched.
- Built with `ModBuilder pack-ac32` (new file `tools\ModBuilder\Ac32Pack.cs`). Same inputs as 3.1.0 plus overrides in `work\overrides\`.
- Backups: `tools\ModBuilder\Program.cs.bak-before-3.2.0` and `tools\ModBuilder\build.bak-before-3.2.0\`.

Offsets below are byte offsets in the raw EBX payload. "3.1.0" values are the bytes 3.1.0 shipped. "3.2.0" values are stock unless noted.

## 1. User O-line blocking boost removed (coachmodifiers)

This all came from the "Faster QB Drop Back / blocking" part of the Merged mod. coachmodifiers has **no user/CPU split**. Its 88 fields are coach-role (HC/OC/DC) modifiers that apply to both teams, so going back to stock is the only clean fix.

| Field | Offset | 3.1.0 | 3.2.0 |
|---|---:|---:|---:|
| OffensiveLineBlockSuccessModifier | 196 | **100** | 0.1 |
| OffensiveLineBlockSignificantSuccessModifier | 340 | 1.0 | 0.2 |
| DoubleTeamBlockSuccessModifier | 164 | 1.0 | 0.1 |
| DoubleTeamShedSuccessModifier | 252 | 1.0 | 0.1 |
| BrokenSackSuccessModifier | 300 | 1.0 | 0.1 |
| DefenderPassRushSuccessModifier | 312 | 1.0 | 0.1 |
| DefenderPassRushSignificantSuccessModifier | 304 | 1.0 | 0.2 |

Kept: BrokenTackleSuccessModifier (offset 308) stays at 1.5. It is not part of the drop-back mod.

## 2. "Faster QB Drop Back Scrambling Boost" removed

| Asset | Field | Offset | 3.1.0 | 3.2.0 |
|---|---|---:|---:|---:|
| exploitmgr | QBDropBack_SpeedModifierPct | 112 | 1.0 | 0.15 |
| exploitmgr | QBDropBack_AccelModifierPct | 164 | 1.0 | 0.15 |
| exploitmgr | QB_Scramble_Velocity_Y | 172 | 1.8 | 1.5 |
| exploitmgr_gamestyle_simulation | QB_Scramble_Velocity_Y | 172 | 1.8 | 1.5 |
| gameplay_tuning | qb_in_pocket_speed_curve point x=0.85, Y | 25696 | 0.99 | 0.95 |
| gameplay_tuning | qb_scramble_speed_curve point x=0.3, Y | 35260 | 0.5 | 0.35 |
| gameplay_tuning | qb_scramble_speed_curve point x=1.0, Y | 35288 | 1.0 | 0.9 |

Two assets were dropped from the mod, so they are now stock. Every change the Merged mod made to them came from the drop-back mod.

**breaktackle** (breaking sacks):
- BreakSack_InPocket_Bonus: 1.0 → 0.75
- BreakSack_Bonus: 1.0 → 0.4
- BreakSack_AutoChance curve Y: 0.7 / 0.8 / 0.9 / 1.0 → 0.0357 / 0.0679 / 0.0893 / 0.125
- BreakSack_AutoChance_Scrambling curve Y: 0.8 / 0.9 / 1.0 → 0.0642 / 0.0752 / 0.0796

**qbscramble**:
- min_sacks_in_pocket: 1 → 3

These fields are kept on purpose, because other included mods set them:
- exploitmgr `RunPlayExploit_*` stay at 1.0 (Smarter CPU).
- riskreward is unchanged (Momentum/Trucking).
- The gameplay_tuning Spin_chance curve stays at 0, and the string at 49840 is unchanged.

## 3. CPU play action vs man blitz

| Asset | Change | Offset | 3.1.0 | 3.2.0 |
|---|---|---:|---|---|
| offensivestrategy_cancelplayaction_scenarios | IsBlitz.BlitzType | 968 | 2 (BlitzMan) | 5 (BlitzManCover0) |
| balancedcoach_offense_determinestrategy *(newly in mod)* | Preplay selector ChildIndices | 4692 | [20,28,23,7,29,4] | [20,28,29,23,7,4] |
| same | Preplay selector Nodes pointers | 4728 | → inst [4,11,10,7,19,25] | → inst [4,11,19,10,7,25] |
| offensivestrategy_audible_to_pass *(newly in mod)* | AdjustOffensePrePlay.AudPlayType | 216 | 3 (Pass) | 101 (Pass3Step) |

The selector change moves "Cancel PA" ahead of "Block Extra" in the preplay order. Before, Block Extra ran first, succeeded, and Cancel PA never got its turn.

## 4. CPU D-line sheds faster vs a scrambling QB

New in the mod: blocking, blocking_gamestyle_simulation, blocking_win_chance, blocking_win_chance_gamestyle_simulation (3.1.0 had them at stock). These fields apply to all AI defenders, both teams, but only fire when the QB scrambles, leaves the pocket or drops very deep, so in practice they mostly help the CPU D-line against a scrambling user QB. The defender you control yourself is unaffected (it uses the separate UserControlShedBonus values).

| Asset | Field | Offset | 3.1.0 (stock) | 3.2.0 |
|---|---|---:|---:|---:|
| blocking_win_chance | SlowDisengage_DefenderBonusForQBScrambling | 632 | 0.6 | 1.0 |
| blocking_win_chance_gamestyle_simulation | SlowDisengage_DefenderBonusForQBScrambling | 632 | 0.6 | 1.0 |
| blocking | blocking_Pass_Disengage_Angle_QBScrambling | 2112 | 150 | 180 |
| blocking_gamestyle_simulation | blocking_Pass_Disengage_Angle_QBScrambling | 2112 | 120 | 160 |
| blocking | DefensiveDisengages_QBDropBackDistanceToForceEdgeRushersToDisengage | 2196 | 14.5 | 11 |
| blocking_gamestyle_simulation | DefensiveDisengages_QBDropBackDistanceToForceEdgeRushersToDisengage | 2196 | 14.5 | 11 |
| blocking | BlockingDisengage_PassRushQBPocketCenterXDistToUseScramblingDisengageAngle, Y at x=0 / 0.5 / 1 | 158400 / 158428 / 158456 | 3.6 / 2.8 / 1.6 | 2.4 / 1.8 / 1.0 |
| blocking | …_Contain variant, Y at x=0 / 0.5 / 1 | 100608 / 100636 / 100664 | 3.2 / 2.4 / 1.3 | 2.1 / 1.6 / 0.85 |

Notes:
- The two curves exist only in the base blocking file; the _simulation copy references them, so one edit covers both gamestyles.
- The simulation gamestyle had its own peel-off angle (120, not 150); it was raised by a similar amount to 160.
- Curve offsets were found by following the field's PointerRef to the curve instance; only the Y values changed (tangents untouched).
- Readback: the 43 assets shared with the earlier 3.2.0 build are byte-identical; the 4 new assets differ from stock at exactly the offsets above.

## Verification

- Both fbmods were read back with FrostyModReader and decompressed: 43 EBX payloads each.
- Every 3.2.0 payload matches the input SHA256 in `work\final-ebx\_index.json`.
- A dword diff of each changed asset against its 3.1.0 payload shows exactly the offsets above and nothing else.
- The reordered selector pointers decode to the right instances and agree with ChildIndices.

## Caveats

1. **BlitzManCover0 vs BlitzMan.** I can't confirm from data alone whether `BlitzManCover0` is narrower than `BlitzMan`. If it only matches Cover 0, Cover 1 man blitzes may stop cancelling PA. The broader option is `BlitzPlayType_Any` (0), a one-byte change at offset 968.
2. **QuickPass doesn't exist** in the enum this node uses (OffensePlayType). Only Pass, PassPlayAction, Pass1Step (100) and Pass3Step (101) are available, so I used Pass3Step. That needs a 3-step play in the current formation. Pass1Step (100) is the alternative.
3. **Both selector arrays reordered.** I don't know whether the runtime reads ChildIndices or the Nodes pointers, so I changed both consistently.
4. **Cancel PA only turns the RB into a pass blocker.** The QB still carries out the fake. It doesn't turn a PA play into a non-PA play; the audible to pass does that.
5. Your own "Slants" preplay preset uses a tree that ANTICHEESEMOD already modifies (unchanged in 3.2.0).
