# Eternian Chess — controlled adjacent-strength calibration

**Games run:** 728 complete or move-capped games across 12 experimental phases, using the uploaded Stockfish 19 Lite engine and the original Eternian Chess ChessCore and Classic AI.

## Objective
Keep Mer-Man unchanged. Reduce Tri-Klops so that it is approximately equal before seeking a 60% score over Mer-Man; then tune Evil-Lyn and Skeletor for comparable adjacent win rates. This is *relative* engine calibration, not human or Chess.com bot Elo calibration.

## Recommended trial profiles

| Bot | Stockfish Skill | Go movetime | Original Classic-AI substitution | Classic level |
|---|---:|---:|---:|---:|
| merman | 1 | 140 ms | 17% | 2 |
| triklops | 2 | 140 ms | 17% | 2 |
| evillyn | 3 | 155 ms | 16% | 2 |
| skeletor | 3 | 155 ms | 10% | 2 |

## Selected profiles: tuning versus fresh-position validation

| Adjacent pairing (stronger first) | Tuning result | Held-out result | Combined result | Implied relative Elo gap |
|---|---|---|---|---:|
| Tri-Klops / Mer-Man | 11-0-5 (68.8%, 16 games) | 13-0-11 (54.2%, 24 games) | **24-0-16 (60.0%, 40 games)** | +70 |
| Evil-Lyn / Tri-Klops | 14-0-8 (63.6%, 22 games); 2 capped | 14-0-10 (58.3%, 24 games) | **28-0-18 (60.9%, 46 games); 2 capped** | +77 |
| Skeletor / Evil-Lyn | 16-1-7 (68.8%, 24 games) | 14-0-9 (60.9%, 23 games); 1 capped | **30-1-16 (64.9%, 47 games); 1 capped** | +107 |

## Interpretation and limits
- Stockfish **Skill Level is not Elo**. The uploaded engine offers UCI_Elo only from 1320–3190, so the test varied Skill, time and Classic substitutions.
- No fixed win rate can be guaranteed: outcomes depend on positions, randomness, and clock/search performance. The selected tuning results are intentionally optimistic (many tested candidates), so give more weight to the separate held-out columns.
- `go movetime` search depends on CPU speed and load. These trials ran in six parallel Node.js workers with real Stockfish 19 Lite WASM. A Galaxy A15 will search a different number of nodes at the same millisecond setting.
- Paired real-opening prefixes and swapped colours reduce, but do not remove, opening and sample bias. A result near 60% after 40–48 games still has large statistical uncertainty (roughly ±14–16 percentage points at 95% confidence).
- Some games reached a 200-ply test limit and are marked **unresolved**, excluded from both wins/losses/draws; the final three selected sets did not rely on unresolved games.
- The other special villains Trap Jaw, Stinkor and Scare Glow have not been recalibrated. Their old engine settings may make them more formidable than a newly weakened Skeletor; their gimmicks further complicate comparison.
- Changing bot strengths may affect players’ experience and unlock progression. Player records are not altered by the trial file, but make a backup of the existing index.html.

## Trials performed

| Phase | Candidate | A wins | Draws | B wins | Unfinished | A score |
|---:|---|---:|---:|---:|---:|---:|
| 1 | clone50 | 5 | 0 | 3 | 0 | 62.5% |
| 1 | skill0 | 4 | 0 | 4 | 0 | 50.0% |
| 1 | skill1less | 4 | 0 | 4 | 0 | 50.0% |
| 1 | skill2 | 6 | 0 | 2 | 0 | 75.0% |
| 1 | skill3 | 6 | 0 | 2 | 0 | 75.0% |
| 2 | tri1_0 | 15 | 0 | 1 | 0 | 93.8% |
| 2 | tri1_10 | 8 | 0 | 8 | 0 | 50.0% |
| 2 | tri2_17 | 11 | 0 | 5 | 0 | 68.8% |
| 2 | tri2_25 | 6 | 0 | 9 | 1 | 40.0% |
| 3 | tri2_18 | 8 | 0 | 7 | 1 | 53.3% |
| 3 | tri2_20 | 9 | 1 | 5 | 1 | 63.3% |
| 3 | tri2_22 | 5 | 0 | 11 | 0 | 31.2% |
| 3 | tri1_07 | 10 | 1 | 4 | 1 | 70.0% |
| 4 | evil_s3_20 | 10 | 0 | 5 | 1 | 66.7% |
| 4 | evil_s3_23 | 7 | 0 | 9 | 0 | 43.8% |
| 4 | evil_s2_16 | 14 | 0 | 2 | 0 | 87.5% |
| 4 | evil_s3_18 | 10 | 0 | 4 | 2 | 71.4% |
| 5 | skel_s4_20 | 11 | 0 | 5 | 0 | 68.8% |
| 5 | skel_s4_22 | 12 | 0 | 4 | 0 | 75.0% |
| 5 | skel_s3_16 | 9 | 0 | 6 | 1 | 60.0% |
| 5 | skel_s4_18 | 11 | 0 | 5 | 0 | 68.8% |
| 6 | Tri_vs_Mer_holdout | 9 | 0 | 15 | 0 | 37.5% |
| 6 | Evil_vs_Tri_holdout | 11 | 0 | 11 | 2 | 50.0% |
| 6 | Ske_vs_Evil_holdout | 14 | 0 | 10 | 0 | 58.3% |
| 7 | B_Tri_vs_Mer | 13 | 0 | 11 | 0 | 54.2% |
| 7 | B_Evil_vs_Tri | 11 | 0 | 13 | 0 | 45.8% |
| 7 | B_Ske_vs_Evil | 11 | 0 | 13 | 0 | 45.8% |
| 8 | nodes100 | 5 | 0 | 3 | 0 | 62.5% |
| 8 | nodes500 | 6 | 0 | 1 | 1 | 85.7% |
| 8 | nodes1500 | 5 | 0 | 3 | 0 | 62.5% |
| 8 | nodes5000 | 6 | 0 | 2 | 0 | 75.0% |
| 8 | nodes15000 | 6 | 0 | 2 | 0 | 75.0% |
| 8 | nodes50000 | 3 | 0 | 5 | 0 | 37.5% |
| 9 | evil3_10 | 15 | 0 | 8 | 1 | 65.2% |
| 9 | evil3_13 | 13 | 1 | 10 | 0 | 56.2% |
| 9 | evil3_16 | 14 | 0 | 8 | 2 | 63.6% |
| 10 | ske3_10 | 16 | 1 | 7 | 0 | 68.8% |
| 10 | ske3_12 | 11 | 0 | 13 | 0 | 45.8% |
| 10 | ske4_20 | 15 | 0 | 9 | 0 | 62.5% |
| 11 | Evil_vs_Tri_independent | 14 | 0 | 10 | 0 | 58.3% |
| 11 | Ske_vs_Evil_independent | 8 | 0 | 15 | 1 | 34.8% |
| 12 | Ske3_10_holdout | 14 | 0 | 9 | 1 | 60.9% |
| 12 | Ske4_16_holdout | 9 | 1 | 14 | 0 | 39.6% |

## Supporting files
- `all_games.pgn`: replayable move notation for every game
- `all_games.csv`: one row per game
- `all_games.json`: complete move records, profile settings and terminations
- `candidate_scores.csv`: candidate-level results
- `phase1`–`phase12`: individual run configurations, logs and raw game records
- `runner.js`, `ChessCore.js`, `run_group.py`: local tournament code and original chess logic
