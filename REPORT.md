# Checkers

v3 baseline: 1324.57 Elo (2dbab52).
Revision: 1333.00 Elo; trials 1341/1404/1339/1307/1297/1333/1310. 7/7 replay SHA match; no timeouts.

Bitboards, iterative negamax/alpha-beta, bounded TT. Nodes 55k/33k/8k (>10/7-10/<=6 pieces); man/king 100/132.

`/data/home/makefun/checkers-local-tools/run-grade.sh --instances 7 --save /tmp/checkers-repeat --json`
External IPC; entry uses HTTP. Kit unchanged; Node22 hashes differ from server.
