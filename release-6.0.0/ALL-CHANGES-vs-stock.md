# ANTICHEESEMOD 6.0.0: every change vs EA stock, as a Simulation league plays it

- File: `ANTICHEESEMOD-6.0.0.fbmod`, 61 game files, 346,204 bytes, SHA256 `d74b511e…0a24abf2`.
- 4.0.0 is 3.2.12 renumbered. 4.1.0 is 4.0.0 with the base ballrules catch difficulty back to stock. 4.2.0 is 4.1.0 with the CPU QB-run threat check back to EA's scramble system. 4.2.1 raises the scramble shed bonus to 1.25. 4.2.2 widens the Simulation scramble disengage angle to 190. **5.0.0 is the online release of 4.2.2 (same game values, first upload since 3.2.3).** 5.0.1 adds the ANTICHEESEMOD icon (no game values changed). **5.1.0 adds 3 CPU-defense values so defenders go after a scrambling QB sooner (zonecoverage and gameplan, both new to the mod).** 5.1.1 to 5.1.5 tune injuries: rate 6 in both injury files and new severity tables. **6.0.0 is the online release of 5.1.5 (same game values, first upload since 5.0.0).**

**How this list was made:**
1. I pulled the current game's stock copy of all 59 files (2026-12-17).
2. I compared each one, value by value, with what the mod actually contains, read back from the packed file.
3. Field names come from EA's stock exports and our change logs.

**Which numbers are shown.** These are the values for the Simulation game style.
- **Sim stock** is EA's value that a Simulation game uses.
- **3.2.3** is what the 3.2.3 mod had, read back from `ANTICHEESEMOD-3.2.3.fbmod` itself (not from logs), on the same Simulation basis. "(not in 3.2.3)" means 3.2.3 didn't include that file, so the game used EA stock.
- **6.0.0 on Sim** is what Simulation games use now. The AssessThreatLevels table also has 4.1.0 and 4.2.0 columns, because it changed in 4.2.0.
- **From** says which file the game reads the value from on Simulation:
  - **sim**: the `_gamestyle_simulation` copy has its own value.
  - **base (used by Sim)**: the Simulation copy points to the base file for this field, or the file has no Simulation copy at all.
- Base-file changes that Simulation does **not** use are in the last section.

**Columns:**
- **Who:**
  - **User**: only the player or defender you control.
  - **CPU**: CPU AI decisions, for whichever team the computer runs.
  - **Shared**: both teams.
  - These are read from field names. EA's game code isn't visible.
- **Source:**
  - **ours** plus the version.
  - **AC 0.3 / AC 2.0**: early ANTICHEESEMOD.
  - **SP**: SnowballPudi's gameplay mods, merged in at 3.0/3.1 with his permission.
- **🆕 with a bold version** means it changed after 3.2.2.

## Version numbers (from 4.0.0)
- **First number +1** on every online upload.
- **Second number +1** when a build edits a variable never edited before, or removes one (puts it back to stock).
- **Third number +1** when a build only changes the value of a variable we already edit.

## Changed since 3.2.2 (summary)

| Version | What changed | Who |
|---|---|---|
| **3.2.3** | Player you control: speed and acceleration × 0.75. Lower QB pocket speed. League top speed 0.95 → 0.75. QB deep-drop slowdown trigger 20 → 10 yd. | User / QBs / Shared / User |
| **3.2.4** | CPU defense spies a running QB by rushing yards (60+ spy, 80+ spy + contain). "Stop QB Scramble" checked first in 7 defensive coaches. | CPU |
| **3.2.5** | LEAGUEINJURY folded in: about half of injuries cost games, no career-ending injuries, and no skipping injuries at 14+ point leads. | Shared |
| **3.2.6** | Injury tuning_factor 1 → 6. | Shared |
| **3.2.7** | Contested catch back to stock (now equal to stock, so not in the tables). | Shared |
| **3.2.8** | Precision deep-pass penalties 0.62 → 0.5 (high) and 0.7 → 0.6 (low). | User |
| **3.2.9** | QB scramble top speed 0.7 → 0.6 (stock 0.9). | QBs |
| **3.2.10** | Simulation catch knockouts and catch difficulty back to stock. Defender-win interception share 0.15 → 0.10. | Shared |
| **3.2.11** | User man-coverage reaction 60% of stock. User press win -0.15 → -0.25. | User |
| **3.2.12** | RunPlayExploit (run against a pass-committed defense) back to stock 0.15 (now equal to stock, so not in the tables). | Shared |
| **4.1.0** | Base ballrules catch difficulty back to stock. This doesn't change Simulation, because Simulation uses its own copy, which was already stock. | Shared |
| **4.2.0** | CPU QB-run threat check back to EA's scramble-count system (3.2.4 rushing-yards rule undone) in the Balanced, Aggressive and Conservative coaches. The "Stop QB Scramble first" order from 3.2.4 stays. | CPU |
| **4.2.1** | Scramble shed bonus (SlowDisengage_DefenderBonusForQBScrambling) 1.0 → 1.25, both files. | Defenders vs scrambling QB |
| **4.2.2** | Simulation scramble disengage angle 160 → 190 (base stays 180). | Defenders vs scrambling QB |
| **5.0.0** | Online release. Same game values as 4.2.2. | — |
| **5.0.1** | ANTICHEESEMOD icon added to the mod header. No game values changed. | — |
| **5.1.0** | CPU zone defenders more likely to leave their zone for a scrambling QB (0.35 → 0.55). CPU "QB scramble" game plan: zones break farther from the line (1.5 → 3.0) and react to the run more often (0.5 → 0.75). | CPU defense vs scrambling QB |
| **5.1.1 to 5.1.5** | Injuries, both files. Base tuning_factor 1 → 6 (Simulation was already 6). New severity tables, so more injuries cost games; on hard hits, far fewer rolls end as wear only. | Shared |
| **6.0.0** | Online release. Same game values as 5.1.5. | — |

---

## Gameplay tuning (used on Simulation)

### exploitmgr: anti-exploit rules

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **QBDropBack_TooFarBehindLOSDist_For_Speed** (QB drop depth where the speed/accel × 0.15 slowdown starts) | 20 | 10 | **10** | sim | User QB (by name) | ours **3.2.3** |

Everything else is at stock. RunPlayExploit values went back to 0.15 in **3.2.12**.

### character_interaction: player-to-player interaction

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **UserControlSpeedBonusDefault** | 1.0 | 0.75 | **0.75** | sim | User | ours **3.2.3** |
| 🆕 **UserControlSpeedBonusFull** | 1.0 | 0.75 | **0.75** | sim | User | ours **3.2.3** |
| 🆕 **UserControlAccelBonusDefault** | 1.0 | 0.75 | **0.75** | sim | User | ours **3.2.3** |
| 🆕 **UserControlAccelBonusFull** | 1.0 | 0.75 | **0.75** | sim | User | ours **3.2.3** |

The base character_interaction is SP's whole file, built on an older game layout. 1,501 words differ from today's stock, so it **can't be field-mapped**. The Simulation copy is our clean one (stock plus the 4 fields above), but it points to the base file for its curves, so some of SP's base values probably reach Simulation. Who: shared.

### gameplay_tuning: speed curves and general gameplay
The Simulation copy points to the base file for all of these.

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **speed_curve_playerspeedslidermax**, top point (rating 100) Y | 0.95 | 0.75 | **0.75** | base (used by Sim) | Shared (league top speed) | ours **3.2.3** |
| 🆕 **speed_curve_playerspeedslidermin**, top point Y | 0.95 | 0.75 | **0.75** | base (used by Sim) | Shared | ours **3.2.3** |
| 🆕 **qb_in_pocket_speed_curve**, x=0.35 Y | 0.65 | 0.50 | **0.50** | base (used by Sim) | QBs | ours **3.2.3** |
| 🆕 **qb_in_pocket_speed_curve**, x=0.65 Y | 0.80 | 0.55 | **0.55** | base (used by Sim) | QBs | ours **3.2.3** |
| 🆕 **qb_in_pocket_speed_curve**, x=0.85 Y | 0.95 | 0.60 | **0.60** | base (used by Sim) | QBs | ours 3.2.0, **3.2.3** |
| 🆕 **qb_in_pocket_speed_curve**, x=1.0 Y (two points) | 1.0 | 0.65 | **0.65** | base (used by Sim) | QBs | ours **3.2.3** |
| qb_scramble_speed_curve, x=0.3 Y | 0.35 | 0.25 | 0.25 | base (used by Sim) | QBs (mostly user) | ours 3.2.1 |
| 🆕 **qb_scramble_speed_curve**, x=1.0 Y | 0.9 | 0.7 | **0.6** | base (used by Sim) | QBs (mostly user) | ours 3.2.1, **3.2.9** |
| Spin_chance curve, Y at x = 0.125 / 0.25 / 0.375 / 0.5 / 0.625 / 0.75 / 1 | same as x | 0 at every point | 0 at every point | base (used by Sim) | Shared (spin moves) | SP |
| One text value at offset 49840 (one letter's case) | — | — | — | base | unknown | SP |

### injury: injury severity and rate

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **severity_medium**: CouplePlays / CoupleQtrs / GameEnding | 25 / 25 / 16 | 25 / 25 / 16 (not in 3.2.3) | **11.44 / 11.44 / 7.32** | sim | Shared | ours **3.2.5**, now **5.1.3** |
| 🆕 **severity_medium**: CoupleGames / SeveralGames / SeasonEnding / CareerEnding | 4 / 3 / 1.5 / 1 | 4 / 3 / 1.5 / 1 (not in 3.2.3) | **29.9 / 12.46 / 2.94 / 0** | sim | Shared | ours **3.2.5**, now **5.1.3** |
| 🆕 **severity_high**: WearMinor / WearModerate / WearSevere | 40 / 20 / 20 | 40 / 20 / 20 (not in 3.2.3) | **20 / 10 / 10** | sim | Shared | ours **5.1.5** |
| 🆕 **severity_high**: CouplePlays / CoupleQtrs / GameEnding | 10 / 3.5 / 2.5 | 10 / 3.5 / 2.5 (not in 3.2.3) | **15 / 5.25 / 3.75** | sim | Shared | ours **3.2.5**, now **5.1.5** |
| 🆕 **severity_high**: CoupleGames / SeveralGames / SeasonEnding / CareerEnding | 1 / 1 / 1 / 1 | 1 / 1 / 1 / 1 (not in 3.2.3) | **23.76 / 9.9 / 2.34 / 0** | sim | Shared | ours **3.2.5**, now **5.1.5** |
| 🆕 **severity_low**: CouplePlays / CoupleQtrs / GameEnding | 25 / 23 / 14 | 25 / 23 / 14 (not in 3.2.3) | **12.9 / 11.87 / 7.23** | sim | Shared | ours **3.2.5**, now **5.1.3** |
| 🆕 **severity_low**: CoupleGames / SeveralGames / SeasonEnding / CareerEnding | 10 / 4.5 / 2 / 1.5 | 10 / 4.5 / 2 / 1.5 (not in 3.2.3) | **31.68 / 13.2 / 3.12 / 0** | sim | Shared | ours **3.2.5**, now **5.1.3** |
| 🆕 **score_diff_to_ignore_injuries** | 14 | 14 (not in 3.2.3) | **100** | sim | Shared | ours **3.2.5** |
| 🆕 **tuning_factor** | 1 | 1 (not in 3.2.3) | **6** | sim | Shared | ours **3.2.6** |

The wear rows of severity_medium (10 / 7.5 / 7) and severity_low (10 / 5 / 5) are stock. The base injury file has the same values as the Simulation file, including tuning_factor 6 (stock 1; it was still 1 in 5.0.0).

Wear and Tear must be ON in the dynasty for in-game injuries to happen.

### coverage: man/zone coverage rules

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **ManCov_User_Reaction_Quick_Window** | 25 | 17.5 | **15** | sim | User | ours 3.2.2, **3.2.11** |
| 🆕 **ManCov_User_Reaction_Late_Window** | 60 | 42 | **36** | sim | User | ours 3.2.2, **3.2.11** |
| 🆕 **ManCov_User_Reaction_Max_Distance** | 4 | 2.8 | **2.4** | sim | User | ours 3.2.2, **3.2.11** |
| 🆕 **ManCov_User_Reaction_Move_Dir_Tolerance** | 30 | 21 | **18** | sim | User | ours 3.2.2, **3.2.11** |
| CoverageLock_Enabled (lock-on coverage for your defender) | true | false | false | sim | User | ours 3.2.2 |

The base coverage file has the same changes.

### wrdb: receiver vs DB press battle (no Simulation copy)

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **CounterWinChance_UserDefender_NotHolding_Modifier** | 0 | -0.15 | **-0.25** | base (used by Sim) | User DB | ours 3.2.2, **3.2.11** |
| MaxDistanceFromLOSToChuck (WR release window off press) | 15 | 18 | 18 | base (used by Sim) | Shared | AC 2.0 |
| Chuck_WinChance_ReceiverBeatPressRatingFactor | 0.5 | 0.35 | 0.35 | base (used by Sim) | Shared | AC 2.0 |
| Chuck_WinChance_DefenderZoneRatingFactor | 0.55 | 0.4 | 0.4 | base (used by Sim) | Shared | AC 2.0 |
| Chuck_WinChance_ReceiverAwarenessRatingFactor | 0.5 | 0.35 | 0.35 | base (used by Sim) | Shared | AC 2.0 |

### ballrules: catches and interceptions

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **Catch_Multiplayer_Defensive_Interception_Chance** | 0.15 | 0.15 | **0.10** | sim | Shared | ours **3.2.10** |

On Simulation, catch difficulty (Medium 0.9, Hard 0.8, VeryHard 0.6, Jumping 0.95, Tipped below waist 0.7) and the knockouts (severity 1, additional defender 0.49, midair 0.45) are all at **Sim stock**. They were restored in **3.2.10**.

### passing: QB passing, vision and accuracy

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **precision_high_deep_acc_penalty** | 0.62 | 0.62 | **0.5** | sim | User (precision passing) | ours **3.2.8** |
| 🆕 **precision_low_deep_acc_penalty** | 0.7 | 0.7 | **0.6** | sim | User | ours **3.2.8** |
| angle_receiver_vision_range_normal | 170 | 200 | 200 | sim | CPU QB AI | AC 0.3 |
| angle_receiver_vision_range_impaired | 150 | 175 | 175 | sim | CPU QB AI | AC 0.3 |
| angle_receiver_vision_range_bad | 130 | 155 | 155 | sim | CPU QB AI | AC 0.3 |
| wobble_effect_max_wobble (max miss on a bad throw) | 1.25 | 1.5 | 1.5 | sim | Shared | AC 0.3 |
| QB_ReceiverProgression_Timer (time per read), QB rating 0 / 70 / 90 / 99 | 1 / 0.7 / 0.2 / 0.1 | 0.6 / 0.42 / 0.12 / 0.06 | 0.6 / 0.42 / 0.12 / 0.06 | base (used by Sim) | CPU QB AI | AC 0.3 |
| QB_MaxTimeReceiverOnProgression (longest look), rating 0 / 70 / 90 / 99 | 3 / 2 / 0.85 / 0.75 | 1.8 / 1.2 / 0.51 / 0.45 | 1.8 / 1.2 / 0.51 / 0.45 | base (used by Sim) | CPU QB AI | AC 0.3 |
| tight_window_factor, rating 80 / 90 / 99 | 0.25 / 0.5 / 1 | 0.05 / 0.15 / 0.4 | 0.05 / 0.15 / 0.4 | base (used by Sim) | CPU QB AI | AC 0.3 |
| Rating_Based_Deep_Accuracy, rating 0 / 60 / 70 / 80 / 90 / 95 / 99 | 0.3 / 0.45 / 0.55 / 0.65 / 0.75 / 0.775 / 0.8 | 0.255 / 0.383 / 0.468 / 0.553 / 0.638 / 0.659 / 0.68 | 0.255 / 0.383 / 0.468 / 0.553 / 0.638 / 0.659 / 0.68 | base (used by Sim) | Shared | AC 0.3 |
| Rating_Based_Medium_Accuracy, same ratings | 0.45 / 0.7 / 0.8 / 0.85 / 0.9 / 0.925 / 0.95 | 0.423 / 0.658 / 0.752 / 0.799 / 0.846 / 0.870 / 0.893 | 0.423 / 0.658 / 0.752 / 0.799 / 0.846 / 0.870 / 0.893 | base (used by Sim) | Shared | AC 0.3 |
| CPU_VeryInaccurate_Adjust_Pct (CPU bad throw way off), rating 0 / 99 | 0.5 / 0.1 | 0.6 / 0.2 | 0.6 / 0.2 | base (used by Sim) | CPU QB | AC 0.3 |
| QB focus time by Awareness 0 / 60 / 70 / 75 / 80 / 85 / 90 / 99 | 0.66 flat | 0.66 / 0.62 / 0.56 / 0.52 / 0.47 / 0.42 / 0.37 / 0.30 | 0.66 / 0.62 / 0.56 / 0.52 / 0.47 / 0.42 / 0.37 / 0.30 | base (used by Sim) | CPU QB | AC 2.0 |

- The base passing file is SP's QB Read Progression + BLT Pass Trajectory file. It was built on an older game layout (51,698 vs 51,282 bytes), and our edits above were merged into it. It **can't be field-mapped byte by byte**. The base rows above come from our own change logs.
- SP's read-progression and trajectory curves are also in it, but his release didn't list their values.
- 5 words at 2140–2156 in the Simulation file are internal references to that base file, not tuning values.

### tackle: tackling, broken tackles, swats
- Both tackle files are SP's, built on an older game layout, so they **can't be field-mapped**.
- **Simulation copy, which Simulation games use:** same size as stock, but 969 words differ from today's stock. Against the stock of his day, SP changed 15 values, mostly break-tackle chances raised to 0.46–5.
- **Base copy:** 4,671 float and 103 int changes against the stock of his day.
- Spot-checked at Sim stock: Swat 0.9, PlayBall 0.75, CpuReceiverTeamKnockoutMod 0.07.
- Who: shared.

### riskreward: momentum and Focus/Aggressive modifiers (no Simulation copy, SP "Momentum/Trucking")

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| Blocking_Aggressive_Increase | 1 | 1.13 | 1.13 | base (used by Sim) | Shared | SP |
| Blocking_Aggressive_Holding_Increase | 0.1 | 12.5 | 12.5 | base (used by Sim) | Shared | SP |
| Blocking_Passive_Decrease | 1 | 0.87 | 0.87 | base (used by Sim) | Shared | SP |
| BigRun_Fumble_Increase / Decrease | 0.1 / -0.1 | 0.2 / -0.15 | 0.2 / -0.15 | base (used by Sim) | Shared | SP |
| BigRun_BreakTackle_Increase / Decrease | 0.03 / -0.03 | 0.3 / -0.3 | 0.3 / -0.3 | base (used by Sim) | Shared | SP |
| Focus_Play_BreakTackle_Increase | 0.35 | 5 | 5 | base (used by Sim) | Shared | SP |
| Focus_Ball_BreakTackle_Decrease | -1 | 0 | 0 | base (used by Sim) | Shared | SP |
| PassRush_Passive_QBBreakSack_Decrease | -0.5 | 0 | 0 | base (used by Sim) | Shared | SP |
| Stripball_Aggressive_BreakTackle_Increase | -0.15 | 0.15 | 0.15 | base (used by Sim) | Shared | SP |
| Stripball_Passive_BreakTackle_Decrease | 0.15 | -0.4 | -0.4 | base (used by Sim) | Shared | SP |
| BigHit_Aggressive_Tackle_Decrease | -0.25 | 0 | 0 | base (used by Sim) | Shared | SP |

### blocking: O-line/D-line blocking

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **blocking_Pass_Disengage_Angle_QBScrambling** | 120 | 160 | **190** | sim | Defenders vs scrambling QB | ours 3.2.0 (160), **4.2.2** |
| DefensiveDisengages_QBDropBackDistanceToForceEdgeRushersToDisengage | 14.5 | 11 | 11 | sim | AI D-line | ours 3.2.0 |
| BlockingDisengage_PassRushQBPocketCenterXDistToUseScramblingDisengageAngle, Y at x=0 / 0.5 / 1 | 3.6 / 2.8 / 1.6 | 2.4 / 1.8 / 1.0 | 2.4 / 1.8 / 1.0 | base (used by Sim) | AI D-line | ours 3.2.0 |
| …_Contain variant, Y at x=0 / 0.5 / 1 | 3.2 / 2.4 / 1.3 | 2.1 / 1.6 / 0.85 | 2.1 / 1.6 / 0.85 | base (used by Sim) | AI D-line | ours 3.2.0 |

### blocking_win_chance

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| 🆕 **SlowDisengage_DefenderBonusForQBScrambling** | 0.6 | 1.0 | **1.25** | sim | Defenders vs scrambling QB | ours 3.2.0 (1.0), **4.2.1** |

### coachmodifiers: coach-role modifiers (no Simulation copy)

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| BrokenTackleSuccessModifier | 0.1 | 1.5 | 1.5 | base (used by Sim) | Shared | SP (kept in 3.2.0) |

### adaptiveai: CPU adaptive coaching caps (no Simulation copy)

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| AdaptiveCoaching_MaxThreatLvl_Rookie / Pro / AllPro / AllMadden | 2.5 / 5 / 7.5 / 10 | 20 / 20 / 20 / 20 | 20 / 20 / 20 / 20 | base (used by Sim) | CPU defense AI | AC 2.0 |

### tightrope: sideline toe-tap (no Simulation copy)

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---:|---:|---:|---|---|---|
| PLAYER_ABILITY_MODIFIER | 0.05 | 1 | 1 | base (used by Sim) | Shared | SP |

### catching
Identical to stock in both files. They were restored in 🆕 **3.2.7**.

### zonecoverage: CPU zone defenders (no Simulation copy) 🆕 **5.1.0**

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---|---|---|---|---|---|
| 🆕 **Scramble_BreakChance_Balanced** | 0.35 | (not in 3.2.3) | **0.55** | base (used by Sim) | CPU zone defenders vs scrambling QB | ours **5.1.0** |

Most likely the chance a zone defender leaves his zone to chase a scrambling QB. Every other field is stock.

### gameplan: CPU defensive game-plan boosts (no Simulation copy) 🆕 **5.1.0**

These `Defense_QbScramble_*` boosts apply when the CPU defense is playing against a QB it has flagged as a scrambler ("Stop QB Scramble").

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Source |
|---|---|---|---|---|---|---|
| 🆕 **Defense_QbScramble_ZoneBreakQbDistanceFromLOSBonus** | 1.5 | (not in 3.2.3) | **3.0** | base (used by Sim) | CPU defense vs scrambling QB | ours **5.1.0** |
| 🆕 **Defense_QbScramble_BreakOnRunChanceBonus** | 0.5 | (not in 3.2.3) | **0.75** | base (used by Sim) | CPU defense vs scrambling QB | ours **5.1.0** |

Every other field is stock, including Defense_QbScramble_QbSpyYardsCloserToLOS (2).

---

## AI behaviour trees (CPU decisions; there are no game-style copies, so all of these apply on Simulation)

Except for the 3.2.4 DetermineStrategy_Base reorder, every tree below is **byte-identical in 3.2.3 and 4.2.0**. AssessThreatLevels went back to the 3.2.3 (stock QB section) in 4.2.0.

### Defense threat assessment, Balanced / Aggressive / Conservative coaches: AssessThreatLevels
- **AC 2.0:**
  - Threat level when the CPU first spots your run game: 2.5 → 7.5, at 4 spots per coach.
  - Balanced coach notices your RB sooner: rushing-yard triggers 50 → 35, 70 → 45, 120 → 90.
- 🆕 **3.2.4** replaced the QB rushing section with a rushing-yards rule. 🆕 **4.2.0** puts it back to EA stock (scramble counts plus yards-per-carry), same in all 3 coaches. The files are now byte-identical to 3.2.3.

| Node | Stock | 3.2.3 | 4.1.0 | 4.2.0 |
|---|---|---|---|---|
| Scramble rate ≤ 0.12 → threat 0 | 0.12 | 0.12 (stock) | -1 (never fires) | 0.12 (stock) |
| "Scrambles ≥ 5" → QB rushing yards ≥ | bb 81 / 5 | bb 81 / 5 (stock) | bb 2 QB_RushingYards / 80 | bb 81 / 5 (stock) |
| "Scrambles ≥ 4" → rushing yards ≥ | bb 81 / 4 | bb 81 / 4 (stock) | bb 2 / 80 | bb 81 / 4 (stock) |
| "Scrambles ≥ 3" → rushing yards ≥ | bb 81 / 3 | bb 81 / 3 (stock) | bb 2 / 60 | bb 81 / 3 (stock) |
| YPC checks 5.5 / 5.0 / 4.5 | 5.5 / 5 / 4.5 | 5.5 / 5 / 4.5 (stock) | -1000 (always pass) | 5.5 / 5 / 4.5 (stock) |
| Scrambles ≥ 2 | 2 | 2 (stock) | 100000 (never fires) | 2 (stock) |

### Defense strategy choice, 7 coaches: DetermineStrategy_Base
- The 7 coaches are MatchupOriented, ReactiveSchemer, BalancedPressure, FlexiblePlaycaller, SituationalStrategist, ClockAndCushion and System.
- 3.2.3 had EA's stock order (these 7 files weren't in 3.2.3).
- 🆕 **3.2.4**: the top selector is reordered so "Stop QB Scramble" (QB rushing threat ≥ 5) is checked first. Before, it was 7th–12th.
- It still works with the scramble system: "Stop QB Scramble" fires when the QB-run threat is 5+, and the threat now comes from EA's scramble checks again.
- Who: CPU.

### Defense pre-snap and play-call adjustments, AC 2.0 (CPU run adjust)

| File | Change | Who |
|---|---|---|
| balancedcoach_defense_preplayadjustments (7 values) | 0.2–0.4 → 0.65–0.75 | CPU |
| aggressivecoach_defense_preplayadjustments (8) | 0.2–0.43 → 0.65–0.75 | CPU |
| conservativecoach_defense_preplayadjustments (4) | 0.2–0.43 → 0.65–0.75 | CPU |
| balanced / aggressive / conservative _defense_playcalladjustments (3 each) | 0.22 / 0.3 / 0.43 → 0.65 / 0.7 / 0.75 | CPU |
| defensivestrategy_runstop_strategies (3) | 0.25 → 0.75 | CPU |
| defensivestrategy_3rd4th1_aggressive_preplay (4) | 0.25 / 0.4 / 0.5 / 0.25 → 0.65 / 0.75 / 0.85 / 0.65 | CPU |
| defensivestrategy_matchup_strongbox_combinations (4) | 0.35 / 0.35 / 0.5 / 0.35 → 0.7 / 0.7 / 0.8 / 0.7 | CPU |

### Man press: mancoverage_trypress.bt

| Field | Stock | 3.2.3 | 4.1.0 | Who | Source |
|---|---|---|---|---|---|
| Max distance from LOS to press | 5 | 2.5 | 2.5 | User-selected defender (tree gated to human) | AC 2.0 |
| Lock-on press gate (ConstB) | 0 | 1e9 (off) | 1e9 (off) | User | ours 3.2.2 |

### CPU offense answers to the blitz and a loaded box

| File | Change | Who |
|---|---|---|
| offensivestrategy_block_extra_players | Keep an extra blocker in: 0.65 → 1.0 (AC 2.0) | CPU offense |
| offensivestrategy_block_extra_players_situations | Situations 1–4: 0.2 → 0.9. Situation 5: 0.5 → 0.95 (AC 2.0) | CPU offense |
| offensivestrategy_passing_setup_plays | Screens/touch (concepts 28, 29, 30, 62, 60) → quick pass 23 (AC 2.0) | CPU offense |
| offensivestrategy_rushing_setup_plays | Power, Inside Zone, run type 5, Read Option, Outside Zone off (AC 2.0) | CPU offense |
| offensivestrategy_cancelplayaction_scenarios | Cancel PA 0.8 → 1.0. Min QB rating 70 → 0 (AC 2.0). BlitzMan → BlitzManCover0 (ours 3.2.0) | CPU offense |
| balancedcoach_offense_determinestrategy | Cancel PA ahead of Block Extra (ours 3.2.0) | CPU offense |
| offensivestrategy_audible_to_pass | Pass → Pass3Step (ours 3.2.0) | CPU offense |
| offensivestrategy_boxstrength_audibles | Audible vs loaded box at Awareness ≤70 / 71–80 / 81–90 / 91+: 0.10 / 0.33 / 0.65 / 0.85 → 0.35 / 0.60 / 0.85 / 0.95 (AC 0.3) | CPU offense |
| preplayadjustment_offense_smartroute | Smart route → go route (AC 2.0) | AI offense (also your preplay preset) |
| preplayadjustment_offense_slants | TE slant → out. TE route filter -1 → 1 (AC 2.0) | AI offense (also your "Slants" preset) |

### CPU QB scrambling (AC 0.3 / 2.0)

| File | Change | Who |
|---|---|---|
| scramble_basescramblechance_pocketpasser.bt | Default 0.035 → 0.025. vs man 0.05 → 0.035. **vs blitz 0.05 → 0** | CPU QB |
| scramble_basescramblechance_scrambler.bt | Default 0.22 → 0.17. vs man 0.3 → 0.22. vs Cover 4 0.3 → 0.22. 3rd & long 0.1 → 0.075. **vs blitz 0.25 → 0** | CPU QB |

---

## Base file only, not used on Simulation
These are in the mod, but a Simulation game reads its own value from the `_gamestyle_simulation` copy instead. They only matter in Arcade or Competitive.

| File | Field | Base stock | Base 3.2.3 | Base 4.1.0 | What Sim uses instead | Source |
|---|---|---:|---:|---:|---|---|
| ballrules | Catch_KnockoutHitSeverityFactor | 1 | 0.2 | 0.2 | 1 (Sim stock) | SP |
| ballrules | Catch_Tackle_Additional_Defender_Knockout_Chance_Impact | 0.333 | 0 | 0 | 0.49 (Sim stock) | SP |
| ballrules | Catch_KnockoutMidairTackleMod | 0.2 | 0 | 0 | 0.45 (Sim stock) | SP |
| blocking | blocking_Pass_Disengage_Angle_QBScrambling | 150 | 180 | 180 | 190 (see blocking above) | ours 3.2.0 |
| stamina | Stamina_Deduction_Truck_Off | 0.05 | 0 | 0 | 0.05 (Sim stock; the Simulation stamina file isn't in the mod) | SP |

Base ballrules catch difficulty was set back to base stock in 🆕 **4.1.0**, so it's no longer a difference.

---

## Changed in 3.2.3, back at EA stock in 4.2.0
These values were in the 3.2.3 mod but are stock now, so they aren't in the tables above. All read back from both packages.

| Field | Sim stock | 3.2.3 | 6.0.0 on Sim | From | Who | Reverted in |
|---|---:|---:|---:|---|---|---|
| RunPlayExploit Speed / Accel / Strength (run vs pass-committed defense) | 0.15 / 0.15 / 0.15 | 1.0 / 1.0 / 1.0 | 0.15 / 0.15 / 0.15 | sim | Shared | 🆕 **3.2.12** |
| RunPlayExploit Awareness / Agility | 0.15 / 0.15 | 0.15 / 0.15 (base file had 1.0) | 0.15 / 0.15 | sim | Shared | 🆕 **3.2.12** |
| Catching_Contested_Base_Chance | 0.5 | 0.7 | 0.5 | sim | Shared | 🆕 **3.2.7** |
| Catching_Contested_ReceiverWinThreshold | 0.3 | 1.0 | 0.3 | sim | Shared | 🆕 **3.2.7** |
| Catching_Contested_DefenderWinThreshold | 0.7 | 0.0 | 0.7 | sim | Shared | 🆕 **3.2.7** |
| Catch_KnockoutHitSeverityFactor | 1 | 0 | 1 | sim | Shared | 🆕 **3.2.10** |
| Catch_Tackle_Additional_Defender_Knockout_Chance_Impact | 0.49 | 0 | 0.49 | sim | Shared | 🆕 **3.2.10** |
| Catch_KnockoutMidairTackleMod | 0.45 | 0 | 0.45 | sim | Shared | 🆕 **3.2.10** |
| Catch_Difficulty_Medium / Hard / VeryHard / Jumping | 0.9 / 0.8 / 0.6 / 0.95 | 1 / 1 / 1 / 1 | 0.9 / 0.8 / 0.6 / 0.95 | sim | Shared | 🆕 **3.2.10** |
| Base file only (not used on Sim): base Catch_Difficulty Medium / Hard / VeryHard / Jumping / Tipped below waist | 0.9 / 0.8 / 0.6 / 0.95 / 0.5 | 1 / 1 / 1 / 1 / 1 | 0.9 / 0.8 / 0.6 / 0.95 / 0.5 | base | Shared | 🆕 **4.1.0** |
| Base file only (not used on Sim): base contested Receiver / Defender win threshold | 0.3 / 0.5 | 1.0 / 0.0 | 0.3 / 0.5 | base | Shared | 🆕 **3.2.7** |

Every other file is byte-identical between 3.2.3 and 4.2.0, including the 3 AssessThreatLevels trees. 4.2.0 also has 9 files that 3.2.3 didn't have: injury ×2 (3.2.5) and the 7 DetermineStrategy_Base coaches (3.2.4).
