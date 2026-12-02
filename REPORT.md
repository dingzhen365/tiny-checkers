# Checkers engine report

## Validation status

The engine's source compiles, its initial position generator returns the expected seven legal moves, and the move selector returns a move from the supplied legal list. `main.py` is 2,346 bytes; the two delivered files total 3,143 bytes.

Practice Elo and W/D/L are **unavailable**. I ran the requested `grade-local` trial-0 twice with the process driver. Both live passes were voided before the bot started because the env exited during startup (exit code 1). The first attempt also exposed a local `spawnSync git EPERM`; the retry adapter and `--worktree` got past that issue. Trial-0 still failed at env startup. Trials 1–6 were not run. No game, score, replay result, or elapsed game time was produced, so the target against depth-7/depth-8 cannot be confirmed.

| Practice trial | Elo | Wins / draws / losses | Runtime | Status |
|---|---:|---:|---:|---|
| 0 | — | — | — | Env startup void (twice), no game started |
| 1–6 | — | — | — | Not run |

## Engine design

The standalone Python engine parses the 32 playable squares, generates compulsory captures and complete same-piece jump routes, stops a route when a man crowns, and generates ordinary moves only when no capture exists. It uses iterative-deepening negamax alpha-beta with a transposition table, TT-move/capture/crown/killer/history ordering, and capture-only quiescence. Evaluation values men at 100 and kings at 132, adds advancement and center terms, and scales material differences in sparse endings. Search is deterministic and uses a fixed 26,000-node iteration cap; it does not size searches from clock fields or use randomness.

## Known limits

The requested full practice ladder run and replay check could not be completed because the local env did not become ready. Strength is therefore unmeasured. The fixed node cap bounds normal search work, but the process driver and Python runtime on this machine may differ from the contest image. The current evaluator is intentionally compact and does not model repetition (which this game does not adjudicate).
