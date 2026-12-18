# ANTICHEESEMOD 3.2.3 — changes vs 3.1.0

- File: `ANTICHEESEMOD-3.2.3.fbmod` (285,207 bytes, 50 EBX assets, gameHead 4343401)
- SHA256: `d85568754ae1c04849d8ec1389fe73f3db78b6abb6b520c492406eaf3729acf1`
- **NOT installed.** The Mods folder, MMC config and the game were not touched.
- 3.2.3 = 3.2.2 (SHA256 `51d68e68…4ae20d`) + section 7 below. Sections 1–6 are unchanged.

## 7. New in 3.2.3: slower user-controlled players, slower QB in the pocket, lower league top speed, earlier deep-drop slowdown

### 7a. User-controlled player speed and acceleration (user only)

The player you are controlling, on offense or defense, gets these multipliers. 1 = no bonus.

| Asset | Field | Offset | 3.2.2 | 3.2.3 |
|---|---|---:|---:|---:|
| character_interaction (+ _gamestyle_simulation) | UserControlSpeedBonusDefault | 468 | 1.0 | **0.75** |
| same | UserControlSpeedBonusFull | 856 | 1.0 | **0.75** |
| same | UserControlAccelBonusDefault | 656 | 1.0 | **0.75** |
| same | UserControlAccelBonusFull | 604 | 1.0 | **0.75** |

- The _gamestyle_simulation copy was stock before and is now added to the mod.
- The base copy keeps the Merged mod's other character_interaction edits.
- The ramp times (UserControlSpeedBonusTime and AccelBonusTime, 0.5 s) are unchanged.

### 7b. QB pocket speed (all QBs)

gameplay_tuning `qb_in_pocket_speed_curve`. X = QB speed rating / 100, Y = speed factor. The X positions and the leading zero points are unchanged.

| Point (x) | Offset | 3.2.2 | 3.2.3 |
|---|---:|---:|---:|
| 0.35 | 25640 | 0.65 | **0.50** |
| 0.65 | 25668 | 0.80 | **0.55** |
| 0.85 | 25696 | 0.95 | **0.60** |
| 1.0 | 25724 | 1.00 | **0.65** |
| 1.0 (duplicate end point) | 25752 | 1.00 | **0.65** |

### 7c. League top speed (every player, both teams)

These are the Player Speed Threshold slider curves in gameplay_tuning: `speed_curve_playerspeedslidermin` and `speed_curve_playerspeedslidermax`. X = speed rating / 100, Y = share of maximum field speed. The slider blends between the two curves. Only the top point (rating 100) changed. The low points (rating 30: 0.5 and 0.05) are unchanged.

| Curve | Offset | 3.2.2 | 3.2.3 |
|---|---:|---:|---:|
| speed_curve_playerspeedslidermax, x=1.0 | 23832 | 0.95 | **0.75** |
| speed_curve_playerspeedslidermin, x=1.0 | 31664 | 0.95 | **0.75** |

- A 99-speed player goes from about 0.94 to 0.75 of max field speed, about 21% slower.
- A 90-speed player loses about 19–21% and a 75-speed player about 16–20%, depending on the slider position. Below rating 30 nothing changes, so the slowdown shrinks toward the bottom of the scale.

### 7d. Deep-drop slowdown (user-side anti-exploit)

| Asset | Field | Offset | 3.2.2 | 3.2.3 |
|---|---|---:|---:|---:|
| exploitmgr (+ _gamestyle_simulation) | QBDropBack_TooFarBehindLOSDist_For_Speed | 168 | 20 | **10** |

The penalty multipliers are unchanged: QBDropBack_SpeedModifierPct 0.15 and AccelModifierPct 0.15.

Readback: 45 assets are byte-identical to 3.2.2. character_interaction, exploitmgr (+ sim) and gameplay_tuning differ only at the offsets above. The new character_interaction_gamestyle_simulation differs from stock only at its 4 offsets.

The game reads all of these values in its own code. "User only" for 7a and 7d comes from the field names and the systems they belong to; there's no behaviour-tree gate that proves it.

## 6. New in 3.2.2: weaker USER press, less sticky USER man coverage

Only user-only values were changed. The shared values (press stick, Press_Default_ReceiverWinChance, contested catch) are untouched, so CPU defenders play the same.

| # | Asset | Field | Offset | 3.2.1 | 3.2.2 |
|---|---|---|---:|---:|---:|
| 1 | wrdb | CounterWinChance_UserDefender_NotHolding_Modifier (user DB win chance in the press/counter battle) | 392 | 0 | **-0.15** |
| 2 | coverage + coverage_gamestyle_simulation | CoverageLock_Enabled (lock-on coverage, used only by human-controlled defenders) | 448 | true | **false** |
| 3 | mancoverage_trypress.bt | lock-on press branch gate, ConstComparison ConstB ("lock target >= 0" → ">= 1e9", never true) | 468 | 0 | **1e9** |
| 4 | coverage + coverage_gamestyle_simulation | ManCov_User_Reaction_Quick_Window | 348 | 25 | **17.5** |
| 4 | same | ManCov_User_Reaction_Late_Window | 336 | 60 | **42** |
| 4 | same | ManCov_User_Reaction_Max_Distance | 208 | 4 | **2.8** |
| 4 | same | ManCov_User_Reaction_Move_Dir_Tolerance | 388 | 30 | **21** |

Notes:
- coverage was stock in 3.2.1, so this is new to the mod. Each gamestyle file has its own copy and both were changed.
- #3: The whole TryPress tree is gated by IsPlayerControlled HUMAN_NOJOYABORT, so it only runs for a user-selected defender. Only the lock-on branch was disabled. Normal press (IsTryingToChuck → ShouldTryPress) still works, and ANTICHEESEMOD's existing YMaxDist 2.5 is kept.
- #4 makes the user-reaction help 30% less forgiving. Every value was cut by 30%: shorter quick and late windows, a smaller distance, and a tighter stick-direction tolerance. Max_Distance and Move_Dir_Tolerance are clearly "bigger = more help". For the two windows I read them as "a reaction inside the window counts as quick or still in time", so shorter = less help. That reading comes from the field names; the game code isn't visible.
- Readback: 47 assets are byte-identical to 3.2.1. wrdb, mancoverage_trypress and the two new coverage files differ only at the offsets above.

### Skipped
- **5. Break-on-throw for a user-selected defender** (ManCoverage_TryBreak: BreakOnRun / ManBreakOnThrow; ZoneCoverage_TryBreakOnThrow: BreakOnPass / BreakOnThrow). These nodes carry no chance or delay value, only Blocking/receiver bindings and skill-level gates. The auto-break strength is decided in game code, so there's nothing to scale by 0.7 or 1.3.

## 5. New in 3.2.1: QB scramble speed below stock

| Asset | Field | Offset | 3.2.0 (stock) | 3.2.1 |
|---|---|---:|---:|---:|
| gameplay_tuning | qb_scramble_speed_curve, point x=0.3, Y | 35260 | 0.35 | **0.25** |
| gameplay_tuning | qb_scramble_speed_curve, point x=1.0, Y | 35288 | 0.9 | **0.7** |

- Y is the share of top speed a scrambling QB is allowed. The 3.0 merged version was 0.5 / 1.0, stock is 0.35 / 0.9, and 3.2.1 is 0.25 / 0.7.
- The curve exists only in the base gameplay_tuning file. The _gamestyle_simulation copy references it, so this one edit covers both gamestyles.
- It applies to both teams' QBs. CPU QBs rarely scramble (and ANTICHEESEMOD already stops them scrambling against the blitz), so it lands mostly on the user.
- The X positions and tangents are unchanged.
- Readback: 46 of 47 assets are byte-identical to 3.2.0. gameplay_tuning differs only at offsets 35260 and 35288.
- Not included: the deep-drop slowdown and the scramble fatigue changes.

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
