<img src="anticheesemod-icon.png" alt="ANTICHEESEMOD logo: cheese with a red X" width="96">

# ANTICHEESEMOD 6.0.0 (College Football 27)

Made by project-cfb-final in partnership with **SnowballPudi**, who gave permission to include his gameplay mods.

## What it is
One `.fbmod` for MMC Mod Manager that combines:
- **ANTICHEESEMOD 2.0.0** (project-cfb-final): CPU QB lock-on time by awareness, loaded-box audibles, no scrambling against the blitz, Cover 0 / man blitz answers (max protect, quick passes, no play action), a CPU run defense that adjusts, and fewer press-man jams.
- **SnowballPudi's gameplay mods**, merged in and shared with his permission as a project partner. Credit for those values goes to **SnowballPudi**.

Since 3.1.0, SnowballPudi's passing changes (QB Read Progression, BLT Pass Trajectory) and ANTICHEESEMOD's QB changes share one passing file, so both are in.

3.2.0 removes the user O-line blocking boost and the faster QB drop-back / scrambling boost, makes the CPU cancel play action against man blitzes and audible to a quick pass, and makes CPU D-linemen shed blocks faster against a scrambling QB. 3.2.1 to 3.2.3 slow down QB scrambling, weaken user press and lock-on coverage, and make the player you control slower.

5.0.0 (all values for the Simulation game style):
- Built-in injury tuning: more injuries that cost games, no career-ending injuries, injuries still happen in blowouts, overall injury rate up.
- Contested catches, catch knockouts and catch difficulty back to EA stock, so defenders swat more balls; fewer contested balls become interceptions (0.15 to 0.10).
- User deep balls less accurate with precision passing; QB scramble top speed lowered again (0.7 to 0.6).
- Less coverage help for the defender you control, and a weaker user DB press.
- EA's "run against a pass-committed defense" rule back to stock, which should stop CPU defenders slowing down on runs against prevent.
- CPU QB-run threat back to EA's scramble-count system, with "Stop QB Scramble" checked first.
- Pass rushers shed blocks more easily against a scrambling QB (bonus 1.25, stock 0.6) and can peel off from a wider angle (190, stock 120).

6.0.0 (all values for the Simulation game style):
- More injuries now keep players out of games: new severity tables, and the injury rate (6) is now set in both injury files. **Wear and Tear must be ON in the dynasty for in-game injuries to happen.**
- ANTICHEESEMOD icon in Mod Manager.
- Reduce user cheese attributes by 20.

What changed since 5.0.0: `release-6.0.0/RELEASE-SUMMARY.md`. Every value compared with EA stock: `release-6.0.0/ALL-CHANGES-vs-stock.md`.

**Want to watch games instead of playing?** [CHEESEWATCH](CHEESEWATCH/README.md) is a separate optional download: CPU play calling plus All-22, end zone and sideline cameras.

## Version numbers
- First number goes up with each online release.
- Second number goes up when a build edits a new value or puts one back to stock.
- Third number goes up when a build only changes the number of a value already edited.

## Install
1. Download `ANTICHEESEMOD-6.0.0.fbmod` from the latest Release.
2. Put it in `MMC_ModManager\Mods\CollegeFB27`.
3. Open Mod Manager, tick ANTICHEESEMOD 6.0.0 (untick older versions), untick other gameplay mods that change the same files, and apply.
4. Launch the game from Mod Manager.

Built for the current Steam version of CFB 27 (Dec 2026). A game update may need a rebuild.
