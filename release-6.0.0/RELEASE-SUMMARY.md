# ANTICHEESEMOD 6.0.0: what changed since 5.0.0

6.0.0 has the same game values as 5.1.5. Every value below is for the Simulation game style.

**Wear and Tear must be ON in the dynasty for in-game injuries to happen.**

- **More injuries now keep players out of games (5.1.1 to 5.1.5).** By the severity weights, about 60% of real injuries (anything past wear) cost games, up from about 50%. On hard hits, 60% of severity rolls are now a real injury, up from 20%. Career-ending injuries stay off.
- **Injury rate:** tuning_factor is 6 in both injury files. 5.0.0 had 6 in the Simulation file but 1 (EA stock) in the base file.
- **CPU zone defenders break off coverage to chase a scrambling QB sooner (5.1.0):**
  - zonecoverage Scramble_BreakChance_Balanced 0.35 → 0.55
  - gameplan Defense_QbScramble_ZoneBreakQbDistanceFromLOSBonus 1.5 → 3.0
  - gameplan Defense_QbScramble_BreakOnRunChanceBonus 0.5 → 0.75
- **Mod icon added (5.0.1).**
- Reduce user cheese attributes by 20.

## Injury severity weights
Same tables in the Simulation and base files.

| Severity table | Wear minor / moderate / severe | Couple plays / couple quarters / game ending | Couple games / several games / season ending / career ending |
|---|---|---|---|
| Low-impact hits, 5.0.0 | 10 / 5 / 5 | 16.13 / 14.84 / 9.03 | 26.4 / 11 / 2.6 / 0 |
| Low-impact hits, **6.0.0** | 10 / 5 / 5 | 12.9 / 11.87 / 7.23 | 31.68 / 13.2 / 3.12 / 0 |
| Medium-impact hits, 5.0.0 | 10 / 7.5 / 7 | 14.3 / 14.3 / 9.16 | 24.91 / 10.38 / 2.45 / 0 |
| Medium-impact hits, **6.0.0** | 10 / 7.5 / 7 | 11.44 / 11.44 / 7.32 | 29.9 / 12.46 / 2.94 / 0 |
| High-impact hits, 5.0.0 | 40 / 20 / 20 | 6.25 / 2.19 / 1.56 | 6.6 / 2.75 / 0.65 / 0 |
| High-impact hits, **6.0.0** | 20 / 10 / 10 | 15 / 5.25 / 3.75 | 23.76 / 9.9 / 2.34 / 0 |
