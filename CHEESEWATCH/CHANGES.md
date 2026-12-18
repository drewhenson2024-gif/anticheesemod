# CHEESEWATCH 3.0.0

3.0.0 = 2.2.0 uploaded (first number +1 on each online upload). The no-huddle fix and booth view zoom are not tested in game yet.

Optional watch mode for ANTICHEESEMOD leagues. Tick it in Mod Manager to watch a game, untick it to play. ANTICHEESEMOD is not touched.

Reduce user cheese attributes by 20.

2.2.0 = 2.1.0 plus the user team staying out of no-huddle. New file edited, so the second number went up. Not tested in game yet.

## New in 2.2.0: no no-huddle for the user team

Problem: with CPU play calling on, the CPU calls the user team's plays, but when the offense script picks no-huddle the game waits for the human to choose the play.

File: common/luascripts offense.lua (legacy file). Changes:
- New helper CheeseWatch_AllowNoHuddle() at the top. It calls the game function GETAITEAM() (no stock script uses it) and returns false only when it answers 0 (or false). If the call fails, no-huddle stays allowed (stock behaviour).
- All 25 no-huddle calls (SETPLAY(NOHUDDLEHURRYUP) in the late-half / losing sections, SETPLAY(NOHUDDLEOFF) in the tempo-coach sections) now run only when the helper allows it. When it doesn't, the script carries on to the normal play-call choice in the huddle.
- Nothing else in the script changed.

Assumption to check in game: GETAITEAM() = 1 for a CPU-controlled team and 0 for a human-controlled one.
- Works: your team never goes no-huddle and never stalls; the CPU team still goes no-huddle late in halves.
- Wrong guess: no-huddle still stalls your team, or the CPU team also stops going no-huddle (then the function means something else, and the fallback is no no-huddle for both teams in watch mode).

Timeouts for the user team in Coach Mode: not in this build. The game doesn't run the timeout script for the human side, so no script edit can fix it.

## New in 2.1.0: Coach Mode booth view

Same booth spot, longer lens: players about 1.5x bigger.

| Asset (content/cameras/actiontrees/) | Offset | Field (inferred) | Stock | New | Used for |
|---|---|---|---|---|---|
| sidelinecam_coach_boothview | 2024 | lens focal length, mm | 43 | 65 | booth view during the play |
| sidelinecam_coach_boothviewpreplay | 1176 | lens focal length, mm | 43 | 65 | booth view before the snap |
| sidelinecam_coach_boothviewshake | 1696 | lens focal length, mm | 43 | 65 | booth view when the camera shakes |

Why these: A stock screenshot, measured from the yard lines, gives a 43.2 mm lens at the stadium's booth position (81.8 m from midfield, 32.8 m high). These assets store exactly 43. The coach_50yd_1 shots edited in 1.1.0/2.0.0 are a different camera (still edited, unchanged from 2.0.0).

Estimated width in view with the ball near midfield (yards): near sideline 61 -> 40, middle of field 81 -> 53, far sideline 101 -> 67.

Left stock: the booth zoom views (sidelinecam_coach_boothviewzoom, zoompreplay, zoomshake) already use an 85 mm lens.

Limit: the camera position is one fixed spot per stadium near the 50 and only turns to follow the ball. It looks straight across near midfield and at an angle near the goal lines. This build does not change that.

## What it changes vs stock

| Camera setting in game | Now shows | Main values (metres) |
|---|---|---|
| Wide | All-22: high behind the offense, all 22 in frame | height 8-9.5 -> 28, distance behind ball 12-21 -> 35, framed size 38 (48 in the pre-snap coach cam) |
| Zoom | End zone view behind the offense | height 2-7 -> 13, distance behind ball 4-25 -> 28, framed size 16-28 |
| Broadcast | Low sideline view | height 20-25 -> 4, moved from 50 behind the ball to the sideline (30 from midfield), framed size 10-26 |
| Coordinator | Same spot, zoomed in | framed size x0.8 on every shot (pre-snap 19 -> 15.2), FOV value 70 -> 56 |

CPU play calling (common/database/json/ingameconfig_defaults.json, legacy file): Rules.GameBehavior.GPCF_ENABLE_CPU_PLAYCALL false -> true. Use with Coach Mode on (Auto QB and Auto Snap on).

## How sure each part is

- Field names are worked out from raw bytes, not read from the game. Height, distance and framed size were cross-checked: stock shots with a stored FOV match FOV = 2*atan(framed size * 16/9 / 2 / distance) (Zoom pre-snap 62 = 62, Zoom coach 98 = 98).
- Coordinator: position comes from each stadium's own broadcast camera. Only zoom is edited. The exact zoom amount needs an in-game look.
- Broadcast: the sideline may switch when possession changes. Not tested.
- Not tested in game yet.

## Left stock

Kick-in-flight shots, user touchdown celebration, the Zoom kick-return zone shots, and shots no gameplay camera tree uses:
gp_bcast_kickoff, gp_bcast_kickoff_kick_lfoot, gp_bcast_kickoff_kickinair, gp_bcast_kickoff_snaptokick_lfoot, gp_bcast_postplayneg, gp_bcast_pp_usertd, gp_bcast_preplay2, gp_bcast_preplaycoach_transout, gp_wide_kickoff, gp_wide_kickoff_kick_lfoot, gp_wide_kickoff_kickinair, gp_wide_kickoff_snaptokick_lfoot, gp_wide_postplayneg, gp_wide_pp_usertd, gp_wide_preplay2, gp_wide_preplay_hfa_away, gp_wide_preplay_hfa_home, gp_wide_preplaycoach_hfa_away, gp_wide_preplaycoach_hfa_away_transin, gp_wide_preplaycoach_hfa_away_transout, gp_wide_preplaycoach_hfa_home, gp_wide_preplaycoach_hfa_home_transin, gp_wide_preplaycoach_hfa_home_transout, gp_wide_preplaycoach_transin, gp_wide_preplaycoach_transout, gp_wide_punt_dropback, gp_zoom_kickoff, gp_zoom_kickoff_kick_lfoot, gp_zoom_kickoff_kickinair, gp_zoom_kickoff_snaptokick_lfoot, gp_zoom_kickoff_waiting_zone_left_far_truckin, gp_zoom_kickoff_waiting_zone_left_hi_dutch, gp_zoom_kickoff_waiting_zone_left_high, gp_zoom_kickoff_waiting_zone_left_low_dutch, gp_zoom_kickoff_waiting_zone_left_very_hi_dutch, gp_zoom_kickoff_waiting_zone_left_very_high_dutch, gp_zoom_kickoff_waiting_zone_right_far_truckin, gp_zoom_kickoff_waiting_zone_right_high, gp_zoom_kickoff_waiting_zone_right_high_dutch, gp_zoom_kickoff_waiting_zone_right_low_dutch, gp_zoom_kickoff_waiting_zone_right_very_high_dutch, gp_zoom_postplayneg, gp_zoom_pp_usertd, gp_zoom_preplay2, gp_zoom_preplay_hfa_away, gp_zoom_preplay_hfa_home, gp_zoom_preplaycoach_hfa_away, gp_zoom_preplaycoach_hfa_away_transin, gp_zoom_preplaycoach_hfa_away_transout, gp_zoom_preplaycoach_hfa_home, gp_zoom_preplaycoach_hfa_home_transin, gp_zoom_preplaycoach_hfa_home_transout, gp_zoom_preplaycoach_transout

Version rule: first number +1 on each online upload; second +1 when a build edits a new variable or removes one; third +1 when it only changes the value of an already-edited variable.

## Every value

Assets are in presentation/director/cameras/gameplay/. Offset = byte position in the .ebx file (camera-research "@N" + 32).

| Camera slot | Shot | Offset | Field (inferred) | Stock | New |
|---|---|---|---|---|---|
| Broadcast = Low sideline | gp_bcast_ballspot | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_ballspot | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_ballspot | 196 | look-at height min | 3 | 1.5 |
| Broadcast = Low sideline | gp_bcast_ballspot | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_ballspot | 556 | framed size (zoom) | 12 | 18 |
| Broadcast = Low sideline | gp_bcast_ballspot | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_ballspot | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_ballspot | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_ballspot | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_ballspot | 840 | look-at height offset | 3 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 556 | framed size (zoom) | 38.6 | 18 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_dropback | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 196 | look-at height min | 1 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 212 | look-at height max | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 728 | camera side offset (key 2) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 832 | camera distance behind ball (Z) (key 1) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 864 | camera distance behind ball (Z) (key 2) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 968 | look-at height offset (key 1) | 4 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball | 1000 | look-at height offset (key 2) | 3 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 196 | look-at height min | 3 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 728 | camera side offset (key 2) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 832 | camera distance behind ball (Z) (key 1) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 864 | camera distance behind ball (Z) (key 2) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 968 | look-at height offset (key 1) | 4 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_hasball_fake | 1000 | look-at height offset (key 2) | 3 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 556 | framed size (zoom) | 13 | 16 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_pass | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 196 | look-at height min | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 556 | framed size (zoom) | 8 | 10 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 728 | camera side offset (key 2) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 832 | camera distance behind ball (Z) (key 1) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 864 | camera distance behind ball (Z) (key 2) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_runzoom | 968 | look-at height offset (key 1) | 4 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 80 | camera side limit min | -100 | -30 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 96 | camera side limit max | 100 | 30 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 556 | framed size (zoom) | 14 | 18 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 728 | camera side offset (key 2) | 35.35 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 760 | camera side offset (key 3) | 50 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 792 | camera side offset (key 4) | 35.35 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 824 | camera side offset (key 5) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 1024 | camera distance behind ball (Z) (key 1) | 50 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 1056 | camera distance behind ball (Z) (key 2) | 35.35 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 1120 | camera distance behind ball (Z) (key 4) | -35.35 | 0 |
| Broadcast = Low sideline | gp_bcast_duringplay_turnovertrans | 1152 | camera distance behind ball (Z) (key 5) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 196 | look-at height min | 2.5 | 1.5 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 212 | look-at height max | 2.5 | 1.5 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_fgpat_presnap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 196 | look-at height min | 5 | 1.5 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 556 | framed size (zoom) | 10 | 20 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_fgpat_snap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_kick | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_kick | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_kick | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_kick | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_kick | 556 | framed size (zoom) | 28 | 20 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 556 | framed size (zoom) | 28 | 20 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_kickoff_presnap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 556 | framed size (zoom) | 28 | 20 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_kickoff_snaptokick | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 728 | camera side offset (key 2) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 832 | camera distance behind ball (Z) (key 1) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 864 | camera distance behind ball (Z) (key 2) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 968 | look-at height offset (key 1) | 10 | 0 |
| Broadcast = Low sideline | gp_bcast_kickoff_waiting | 1000 | look-at height offset (key 2) | 4 | 0 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 196 | look-at height min | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 212 | look-at height max | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair | 696 | camera side offset | -50 | -60 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 196 | look-at height min | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 212 | look-at height max | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_oskickoff_kickinair_lfoot | 696 | camera side offset | 50 | -60 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap | 696 | camera side offset | -50 | -60 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_oskickoff_presnap_lfoot | 696 | camera side offset | 50 | -60 |
| Broadcast = Low sideline | gp_bcast_postplay | 84 | camera height min | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_postplay | 100 | camera height max | 25 | 4 |
| Broadcast = Low sideline | gp_bcast_postplay | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_postplay | 212 | look-at height max | -5 | 1.5 |
| Broadcast = Low sideline | gp_bcast_postplay | 556 | framed size (zoom) | 8 | 10 |
| Broadcast = Low sideline | gp_bcast_postplay | 696 | camera side offset (key 1) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_postplay | 728 | camera side offset (key 2) | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_postplay | 968 | look-at height offset (key 1) | 1.5 | 0 |
| Broadcast = Low sideline | gp_bcast_postplay | 1000 | look-at height offset (key 2) | -1 | 0 |
| Broadcast = Low sideline | gp_bcast_preplay | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay | 556 | framed size (zoom) | 28 | 18 |
| Broadcast = Low sideline | gp_bcast_preplay | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplay | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 556 | framed size (zoom) | 28 | 18 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier1 | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 556 | framed size (zoom) | 28 | 18 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplay_hfa_tier2 | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 556 | framed size (zoom) | 20 | 18 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplay_regfakesnap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 556 | framed size (zoom) | 38.6 | 26 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplaycoach | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 556 | framed size (zoom) | 38.6 | 26 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier1 | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 556 | framed size (zoom) | 38.6 | 26 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_hfa_tier2 | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 556 | framed size (zoom) | 28 | 18 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_preplaycoach_transin | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 80 | camera side limit min | -35 | -30 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 96 | camera side limit max | 35 | 30 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 556 | framed size (zoom) | 25 | 20 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 588 | framing X | 0.67 | 0.5 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 596 | framing Y | 0.7 | 0.5 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_punt_dropback | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_punt_kickinair | 84 | camera height min | 5 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_kickinair | 100 | camera height max | 5 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_kickinair | 556 | framed size (zoom) | 13 | 20 |
| Broadcast = Low sideline | gp_bcast_punt_kickinair | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_punt_kickinair | 768 | camera distance behind ball (Z) | -15 | 0 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 196 | look-at height min | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 212 | look-at height max | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 556 | framed size (zoom) | 30 | 20 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_punt_presnap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 196 | look-at height min | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 212 | look-at height max | 2 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 556 | framed size (zoom) | 30 | 20 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_punt_snap | 768 | camera distance behind ball (Z) | -50 | 0 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 80 | camera side limit min | -22 | -30 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 84 | camera height min | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 96 | camera side limit max | 22 | 30 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 100 | camera height max | 20 | 4 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 196 | look-at height min | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 212 | look-at height max | 4 | 1.5 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 696 | camera side offset | 0 | -60 |
| Broadcast = Low sideline | gp_bcast_punt_waiting | 768 | camera distance behind ball (Z) | -50 | 0 |
| Coordinator (zoomed in) | coach_50yd_1 | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1 | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1 | 556 | framed size (zoom) | 17 | 13.6 |
| Coordinator (zoomed in) | coach_50yd_1_dropback | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_dropback | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_dropback | 556 | framed size (zoom) | 28 | 22.4 |
| Coordinator (zoomed in) | coach_50yd_1_hasball | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hasball | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hasball | 556 | framed size (zoom) | 15 | 12 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier1 | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier1 | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier1 | 556 | framed size (zoom) | 19 | 15.2 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier2 | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier2 | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_hfa_tier2 | 556 | framed size (zoom) | 19 | 15.2 |
| Coordinator (zoomed in) | coach_50yd_1_preplay | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_preplay | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_preplay | 556 | framed size (zoom) | 19 | 15.2 |
| Coordinator (zoomed in) | coach_50yd_1_preplaykick | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_preplaykick | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_preplaykick | 556 | framed size (zoom) | 17 | 13.6 |
| Coordinator (zoomed in) | coach_50yd_1_punt | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_punt | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_punt | 556 | framed size (zoom) | 19.5 | 15.6 |
| Coordinator (zoomed in) | coach_50yd_1_wide | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_wide | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_wide | 556 | framed size (zoom) | 19.5 | 15.6 |
| Coordinator (zoomed in) | coach_50yd_1_zoom | 548 | start FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_zoom | 552 | max FOV | 70 | 56 |
| Coordinator (zoomed in) | coach_50yd_1_zoom | 556 | framed size (zoom) | 7 | 5.6 |
| Wide = All-22 | gp_wide_duringplay_dropback | 84 | camera height min | 9.5 | 28 |
| Wide = All-22 | gp_wide_duringplay_dropback | 100 | camera height max | 9.5 | 28 |
| Wide = All-22 | gp_wide_duringplay_dropback | 556 | framed size (zoom) | 40.1 | 38 |
| Wide = All-22 | gp_wide_duringplay_dropback | 768 | camera distance behind ball (Z) | -16 | -35 |
| Wide = All-22 | gp_wide_duringplay_hasball | 84 | camera height min | 9 | 28 |
| Wide = All-22 | gp_wide_duringplay_hasball | 100 | camera height max | 9 | 28 |
| Wide = All-22 | gp_wide_duringplay_hasball | 556 | framed size (zoom) | 15.5 | 38 |
| Wide = All-22 | gp_wide_duringplay_hasball | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_hasball | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_hasball | 768 | camera distance behind ball (Z) | -16 | -35 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 84 | camera height min | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 100 | camera height max | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 556 | framed size (zoom) | 14 | 38 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_hasball_fake | 768 | camera distance behind ball (Z) | -12 | -35 |
| Wide = All-22 | gp_wide_duringplay_pass | 84 | camera height min | 8.5 | 28 |
| Wide = All-22 | gp_wide_duringplay_pass | 100 | camera height max | 8.5 | 28 |
| Wide = All-22 | gp_wide_duringplay_pass | 556 | framed size (zoom) | 16 | 38 |
| Wide = All-22 | gp_wide_duringplay_pass | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_pass | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_pass | 768 | camera distance behind ball (Z) | -14 | -35 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 84 | camera height min | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 100 | camera height max | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 556 | framed size (zoom) | 12 | 32 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_duringplay_runzoom | 768 | camera distance behind ball (Z) | -15 | -35 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 84 | camera height min | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 100 | camera height max | 8 | 28 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 556 | framed size (zoom) | 15 | 38 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 728 | camera side offset (key 2) | 8.485 | 24.7479 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 760 | camera side offset (key 3) | 12 | 35 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 792 | camera side offset (key 4) | 8.485 | 24.7479 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 1024 | camera distance behind ball (Z) (key 1) | 12 | 35 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 1056 | camera distance behind ball (Z) (key 2) | 8.485 | 24.7479 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 1120 | camera distance behind ball (Z) (key 4) | -8.485 | -24.7479 |
| Wide = All-22 | gp_wide_duringplay_turnovertrans | 1152 | camera distance behind ball (Z) (key 5) | -12 | -35 |
| Wide = All-22 | gp_wide_fgpat_presnap | 84 | camera height min | 5 | 28 |
| Wide = All-22 | gp_wide_fgpat_presnap | 100 | camera height max | 5 | 28 |
| Wide = All-22 | gp_wide_fgpat_presnap | 556 | framed size (zoom) | 24 | 38 |
| Wide = All-22 | gp_wide_fgpat_presnap | 768 | camera distance behind ball (Z) | -20 | -35 |
| Wide = All-22 | gp_wide_fgpat_snap | 84 | camera height min | 5 | 28 |
| Wide = All-22 | gp_wide_fgpat_snap | 100 | camera height max | 5 | 28 |
| Wide = All-22 | gp_wide_fgpat_snap | 556 | framed size (zoom) | 18 | 38 |
| Wide = All-22 | gp_wide_fgpat_snap | 768 | camera distance behind ball (Z) | -15 | -35 |
| Wide = All-22 | gp_wide_kickoff_kick | 84 | camera height min | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_kick | 100 | camera height max | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_presnap | 84 | camera height min | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_presnap | 100 | camera height max | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_presnap | 732 | camera height offset | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_presnap | 768 | camera distance behind ball (Z) | -21 | -35 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 84 | camera height min | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 100 | camera height max | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 764 | camera height offset (key 1) | 4 | 28 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 796 | camera height offset (key 2) | 3 | 28 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 832 | camera distance behind ball (Z) (key 1) | -21 | -35 |
| Wide = All-22 | gp_wide_kickoff_snaptokick | 864 | camera distance behind ball (Z) (key 2) | -10 | -35 |
| Wide = All-22 | gp_wide_kickoff_waiting | 84 | camera height min | 4.5 | 28 |
| Wide = All-22 | gp_wide_kickoff_waiting | 100 | camera height max | 4.5 | 28 |
| Wide = All-22 | gp_wide_kickoff_waiting | 556 | framed size (zoom) | 18 | 38 |
| Wide = All-22 | gp_wide_kickoff_waiting | 768 | camera distance behind ball (Z) | -10 | -35 |
| Wide = All-22 | gp_wide_oskickoff_kickinair | 84 | camera height min | 4 | 28 |
| Wide = All-22 | gp_wide_oskickoff_kickinair | 100 | camera height max | 4 | 28 |
| Wide = All-22 | gp_wide_oskickoff_kickinair | 556 | framed size (zoom) | 9 | 38 |
| Wide = All-22 | gp_wide_oskickoff_kickinair | 768 | camera distance behind ball (Z) | -3 | -35 |
| Wide = All-22 | gp_wide_oskickoff_kickinair_lfoot | 84 | camera height min | 4 | 28 |
| Wide = All-22 | gp_wide_oskickoff_kickinair_lfoot | 100 | camera height max | 4 | 28 |
| Wide = All-22 | gp_wide_oskickoff_kickinair_lfoot | 556 | framed size (zoom) | 9 | 38 |
| Wide = All-22 | gp_wide_oskickoff_kickinair_lfoot | 768 | camera distance behind ball (Z) | -3 | -35 |
| Wide = All-22 | gp_wide_oskickoff_presnap | 84 | camera height min | 5 | 28 |
| Wide = All-22 | gp_wide_oskickoff_presnap | 100 | camera height max | 5 | 28 |
| Wide = All-22 | gp_wide_oskickoff_presnap | 556 | framed size (zoom) | 10 | 38 |
| Wide = All-22 | gp_wide_oskickoff_presnap | 768 | camera distance behind ball (Z) | -6 | -35 |
| Wide = All-22 | gp_wide_oskickoff_presnap_lfoot | 84 | camera height min | 5 | 28 |
| Wide = All-22 | gp_wide_oskickoff_presnap_lfoot | 100 | camera height max | 5 | 28 |
| Wide = All-22 | gp_wide_oskickoff_presnap_lfoot | 556 | framed size (zoom) | 10 | 38 |
| Wide = All-22 | gp_wide_oskickoff_presnap_lfoot | 768 | camera distance behind ball (Z) | -6 | -35 |
| Wide = All-22 | gp_wide_postplay | 84 | camera height min | 8 | 28 |
| Wide = All-22 | gp_wide_postplay | 100 | camera height max | 8 | 28 |
| Wide = All-22 | gp_wide_postplay | 556 | framed size (zoom) | 5 | 30 |
| Wide = All-22 | gp_wide_postplay | 768 | camera distance behind ball (Z) | -12 | -35 |
| Wide = All-22 | gp_wide_preplay | 84 | camera height min | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplay | 100 | camera height max | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplay | 556 | framed size (zoom) | 28.1 | 38 |
| Wide = All-22 | gp_wide_preplay | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplay | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplay | 768 | camera distance behind ball (Z) | -20.9 | -35 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 84 | camera height min | 8.5 | 28 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 100 | camera height max | 8.5 | 28 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 556 | framed size (zoom) | 28.1 | 38 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplay_hfa_tier1 | 768 | camera distance behind ball (Z) | -16.9 | -35 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 84 | camera height min | 8.5 | 28 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 100 | camera height max | 8.5 | 28 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 556 | framed size (zoom) | 28.1 | 38 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplay_hfa_tier2 | 768 | camera distance behind ball (Z) | -16.9 | -35 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 84 | camera height min | 8 | 28 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 100 | camera height max | 8 | 28 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 556 | framed size (zoom) | 15 | 38 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplay_regfakesnap | 768 | camera distance behind ball (Z) | -16 | -35 |
| Wide = All-22 | gp_wide_preplaycoach | 84 | camera height min | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach | 100 | camera height max | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach | 556 | framed size (zoom) | 57.4 | 48 |
| Wide = All-22 | gp_wide_preplaycoach | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach | 768 | camera distance behind ball (Z) | -20.9 | -35 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 84 | camera height min | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 100 | camera height max | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 556 | framed size (zoom) | 57.4 | 48 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier1 | 768 | camera distance behind ball (Z) | -18.9 | -35 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 84 | camera height min | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 100 | camera height max | 9.5 | 28 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 556 | framed size (zoom) | 57.4 | 48 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Wide = All-22 | gp_wide_preplaycoach_hfa_tier2 | 768 | camera distance behind ball (Z) | -18.9 | -35 |
| Wide = All-22 | gp_wide_punt_kickinair | 84 | camera height min | 5 | 28 |
| Wide = All-22 | gp_wide_punt_kickinair | 100 | camera height max | 5 | 28 |
| Wide = All-22 | gp_wide_punt_kickinair | 556 | framed size (zoom) | 10 | 38 |
| Wide = All-22 | gp_wide_punt_kickinair | 768 | camera distance behind ball (Z) | -15 | -35 |
| Wide = All-22 | gp_wide_punt_presnap | 84 | camera height min | 3.5 | 28 |
| Wide = All-22 | gp_wide_punt_presnap | 100 | camera height max | 3.5 | 28 |
| Wide = All-22 | gp_wide_punt_presnap | 556 | framed size (zoom) | 30 | 38 |
| Wide = All-22 | gp_wide_punt_presnap | 768 | camera distance behind ball (Z) | -20 | -35 |
| Wide = All-22 | gp_wide_punt_snap | 84 | camera height min | 3.5 | 28 |
| Wide = All-22 | gp_wide_punt_snap | 100 | camera height max | 3.5 | 28 |
| Wide = All-22 | gp_wide_punt_snap | 556 | framed size (zoom) | 30 | 38 |
| Wide = All-22 | gp_wide_punt_waiting | 84 | camera height min | 6 | 28 |
| Wide = All-22 | gp_wide_punt_waiting | 100 | camera height max | 6 | 28 |
| Wide = All-22 | gp_wide_punt_waiting | 556 | framed size (zoom) | 20 | 38 |
| Wide = All-22 | gp_wide_punt_waiting | 768 | camera distance behind ball (Z) | -12 | -35 |
| Wide = All-22 | gp_wide_safetypunt_presnap | 84 | camera height min | 3.5 | 28 |
| Wide = All-22 | gp_wide_safetypunt_presnap | 100 | camera height max | 3.5 | 28 |
| Wide = All-22 | gp_wide_safetypunt_presnap | 556 | framed size (zoom) | 17 | 38 |
| Wide = All-22 | gp_wide_safetypunt_presnap | 768 | camera distance behind ball (Z) | -20 | -35 |
| Zoom = End zone | gp_zoom_duringplay_catch | 84 | camera height min | 2.238 | 13 |
| Zoom = End zone | gp_zoom_duringplay_catch | 100 | camera height max | 2.038 | 13 |
| Zoom = End zone | gp_zoom_duringplay_catch | 556 | framed size (zoom) | 5 | 20 |
| Zoom = End zone | gp_zoom_duringplay_catch | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_catch | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_catch | 768 | camera distance behind ball (Z) | -3.5 | -28 |
| Zoom = End zone | gp_zoom_duringplay_dropback | 84 | camera height min | 5.838 | 13 |
| Zoom = End zone | gp_zoom_duringplay_dropback | 100 | camera height max | 5.838 | 13 |
| Zoom = End zone | gp_zoom_duringplay_dropback | 556 | framed size (zoom) | 24 | 20 |
| Zoom = End zone | gp_zoom_duringplay_dropback | 768 | camera distance behind ball (Z) | -15.5 | -28 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 84 | camera height min | 3.438 | 13 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 100 | camera height max | 3.438 | 13 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 556 | framed size (zoom) | 5 | 18 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_hasball | 768 | camera distance behind ball (Z) | -10 | -28 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 84 | camera height min | 3.438 | 13 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 100 | camera height max | 3.438 | 13 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 556 | framed size (zoom) | 5 | 18 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_hasball_fake | 768 | camera distance behind ball (Z) | -10 | -28 |
| Zoom = End zone | gp_zoom_duringplay_pass | 84 | camera height min | 3.75 | 13 |
| Zoom = End zone | gp_zoom_duringplay_pass | 100 | camera height max | 3.75 | 13 |
| Zoom = End zone | gp_zoom_duringplay_pass | 556 | framed size (zoom) | 12 | 20 |
| Zoom = End zone | gp_zoom_duringplay_pass | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_pass | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_pass | 768 | camera distance behind ball (Z) | -12.5 | -28 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 84 | camera height min | 2.238 | 13 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 100 | camera height max | 1.838 | 13 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 556 | framed size (zoom) | 12 | 20 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_passcam | 768 | camera distance behind ball (Z) | -4.3 | -28 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 84 | camera height min | 2.238 | 13 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 100 | camera height max | 1.838 | 13 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 556 | framed size (zoom) | 12 | 20 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 728 | camera side offset (key 2) | 2.687 | 19.7989 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 760 | camera side offset (key 3) | 3.8 | 28 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 792 | camera side offset (key 4) | 2.687 | 19.7989 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 1024 | camera distance behind ball (Z) (key 1) | 3.8 | 28 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 1056 | camera distance behind ball (Z) (key 2) | 2.687 | 19.7989 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 1120 | camera distance behind ball (Z) (key 4) | -2.687 | -19.7989 |
| Zoom = End zone | gp_zoom_duringplay_passcam_turnovertrans | 1152 | camera distance behind ball (Z) (key 5) | -3.8 | -28 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 84 | camera height min | 3.138 | 13 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 100 | camera height max | 3.138 | 13 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 556 | framed size (zoom) | 4.5 | 16 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_duringplay_runzoom | 768 | camera distance behind ball (Z) | -9 | -28 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 556 | framed size (zoom) | 7 | 20 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 728 | camera side offset (key 2) | 7.071 | 19.7988 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 760 | camera side offset (key 3) | 10 | 28 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 792 | camera side offset (key 4) | 7.071 | 19.7988 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 1024 | camera distance behind ball (Z) (key 1) | 10 | 28 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 1056 | camera distance behind ball (Z) (key 2) | 7.071 | 19.7988 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 1120 | camera distance behind ball (Z) (key 4) | -7.071 | -19.7988 |
| Zoom = End zone | gp_zoom_duringplay_turnovertrans | 1152 | camera distance behind ball (Z) (key 5) | -10 | -28 |
| Zoom = End zone | gp_zoom_fgpat_presnap | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_fgpat_presnap | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_fgpat_presnap | 556 | framed size (zoom) | 13.8 | 24 |
| Zoom = End zone | gp_zoom_fgpat_presnap | 768 | camera distance behind ball (Z) | -21 | -28 |
| Zoom = End zone | gp_zoom_fgpat_snap | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_fgpat_snap | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_fgpat_snap | 556 | framed size (zoom) | 13.8 | 24 |
| Zoom = End zone | gp_zoom_fgpat_snap | 768 | camera distance behind ball (Z) | -21 | -28 |
| Zoom = End zone | gp_zoom_kickoff_kick | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_kick | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_presnap | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_presnap | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_presnap | 732 | camera height offset | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_presnap | 768 | camera distance behind ball (Z) | -21 | -28 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 764 | camera height offset (key 1) | 4 | 13 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 796 | camera height offset (key 2) | 3 | 13 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 832 | camera distance behind ball (Z) (key 1) | -21 | -28 |
| Zoom = End zone | gp_zoom_kickoff_snaptokick | 864 | camera distance behind ball (Z) (key 2) | -10 | -28 |
| Zoom = End zone | gp_zoom_kickoff_waiting | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_kickoff_waiting | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_kickoff_waiting | 556 | framed size (zoom) | 8 | 24 |
| Zoom = End zone | gp_zoom_kickoff_waiting | 768 | camera distance behind ball (Z) | -8 | -28 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair | 556 | framed size (zoom) | 9 | 24 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair | 768 | camera distance behind ball (Z) | -3 | -28 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair_lfoot | 84 | camera height min | 4 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair_lfoot | 100 | camera height max | 4 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair_lfoot | 556 | framed size (zoom) | 9 | 24 |
| Zoom = End zone | gp_zoom_oskickoff_kickinair_lfoot | 768 | camera distance behind ball (Z) | -3 | -28 |
| Zoom = End zone | gp_zoom_oskickoff_presnap | 84 | camera height min | 5 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_presnap | 100 | camera height max | 5 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_presnap | 556 | framed size (zoom) | 10 | 24 |
| Zoom = End zone | gp_zoom_oskickoff_presnap | 768 | camera distance behind ball (Z) | -6 | -28 |
| Zoom = End zone | gp_zoom_oskickoff_presnap_lfoot | 84 | camera height min | 5 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_presnap_lfoot | 100 | camera height max | 5 | 13 |
| Zoom = End zone | gp_zoom_oskickoff_presnap_lfoot | 556 | framed size (zoom) | 10 | 24 |
| Zoom = End zone | gp_zoom_oskickoff_presnap_lfoot | 768 | camera distance behind ball (Z) | -6 | -28 |
| Zoom = End zone | gp_zoom_postplay | 84 | camera height min | 3.2 | 13 |
| Zoom = End zone | gp_zoom_postplay | 100 | camera height max | 3.2 | 13 |
| Zoom = End zone | gp_zoom_postplay | 556 | framed size (zoom) | 5 | 15 |
| Zoom = End zone | gp_zoom_postplay | 768 | camera distance behind ball (Z) | -5 | -28 |
| Zoom = End zone | gp_zoom_preplay | 84 | camera height min | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay | 100 | camera height max | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay | 556 | framed size (zoom) | 9.5 | 20 |
| Zoom = End zone | gp_zoom_preplay | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplay | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplay | 768 | camera distance behind ball (Z) | -13.5 | -28 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 84 | camera height min | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 100 | camera height max | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 556 | framed size (zoom) | 9.5 | 20 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier1 | 768 | camera distance behind ball (Z) | -13.5 | -28 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 84 | camera height min | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 100 | camera height max | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 556 | framed size (zoom) | 9.5 | 20 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_hfa_tier2 | 768 | camera distance behind ball (Z) | -13.5 | -28 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 84 | camera height min | 4.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 100 | camera height max | 4.83 | 13 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 556 | framed size (zoom) | 15 | 20 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplay_regfakesnap | 768 | camera distance behind ball (Z) | -18.5 | -28 |
| Zoom = End zone | gp_zoom_preplaycoach | 84 | camera height min | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach | 100 | camera height max | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach | 556 | framed size (zoom) | 34.5 | 28 |
| Zoom = End zone | gp_zoom_preplaycoach | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach | 768 | camera distance behind ball (Z) | -25.5 | -28 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 84 | camera height min | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 100 | camera height max | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 556 | framed size (zoom) | 34.5 | 28 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier1 | 768 | camera distance behind ball (Z) | -25.5 | -28 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 84 | camera height min | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 100 | camera height max | 6.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 556 | framed size (zoom) | 34.5 | 28 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_hfa_tier2 | 768 | camera distance behind ball (Z) | -25.5 | -28 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 84 | camera height min | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 100 | camera height max | 3.83 | 13 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 556 | framed size (zoom) | 9.5 | 20 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_preplaycoach_transin | 768 | camera distance behind ball (Z) | -13.5 | -28 |
| Zoom = End zone | gp_zoom_punt_dropback | 84 | camera height min | 5 | 13 |
| Zoom = End zone | gp_zoom_punt_dropback | 100 | camera height max | 5 | 13 |
| Zoom = End zone | gp_zoom_punt_dropback | 556 | framed size (zoom) | 12 | 24 |
| Zoom = End zone | gp_zoom_punt_dropback | 588 | framing X | 0.67 | 0.5 |
| Zoom = End zone | gp_zoom_punt_dropback | 596 | framing Y | 0.7 | 0.5 |
| Zoom = End zone | gp_zoom_punt_dropback | 768 | camera distance behind ball (Z) | -13 | -28 |
| Zoom = End zone | gp_zoom_punt_kickinair | 84 | camera height min | 5 | 13 |
| Zoom = End zone | gp_zoom_punt_kickinair | 100 | camera height max | 5 | 13 |
| Zoom = End zone | gp_zoom_punt_kickinair | 556 | framed size (zoom) | 10 | 24 |
| Zoom = End zone | gp_zoom_punt_kickinair | 768 | camera distance behind ball (Z) | -15 | -28 |
| Zoom = End zone | gp_zoom_punt_presnap | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_presnap | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_presnap | 556 | framed size (zoom) | 30 | 24 |
| Zoom = End zone | gp_zoom_punt_presnap | 768 | camera distance behind ball (Z) | -20 | -28 |
| Zoom = End zone | gp_zoom_punt_snap | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_snap | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_snap | 556 | framed size (zoom) | 30 | 24 |
| Zoom = End zone | gp_zoom_punt_waiting | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_waiting | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_punt_waiting | 556 | framed size (zoom) | 12 | 24 |
| Zoom = End zone | gp_zoom_punt_waiting | 768 | camera distance behind ball (Z) | -10 | -28 |
| Zoom = End zone | gp_zoom_safetypunt_presnap | 84 | camera height min | 3.5 | 13 |
| Zoom = End zone | gp_zoom_safetypunt_presnap | 100 | camera height max | 3.5 | 13 |
| Zoom = End zone | gp_zoom_safetypunt_presnap | 556 | framed size (zoom) | 14.7 | 24 |
| Zoom = End zone | gp_zoom_safetypunt_presnap | 768 | camera distance behind ball (Z) | -20 | -28 |
