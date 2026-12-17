# Test results — u-tidy-panda-57-1115-free-solana-e325f39e, e5

Build only. Nothing submitted, no GitHub repo created, no state
touched, no prepare run.

## Official kit grade-local (dev window)

`node cli/makefun.mjs grade-local --kit . --bot <e5> --driver
process --worktree` against this slug's kit (dataset
`solana-bars-1h-01-dev`, re-derived from pool-state samples by
the kit itself): finished, 254 trades over 7 symbols, max
drawdown 0.003986023, 0 rejected, guardrails met (trades,
symbols, drawdown), L1 regrade reproduced byte for byte. The
process driver ran the bot on this machine's Python 3.12 under a
`python3.13` shim (no Python 3.13 or Docker in this session);
the bot is standard-library only and uses no 3.13-specific
behavior, but the parent should re-run grade-local/check in the
pinned environment before submit. Numbers from grade-local are
dev-window iteration only — not a board score, a gap to cutoff,
a rank prediction, or a candidate claim. Server board
2026-12-17 11:44Z: n=4185, rank 10 cutoff +$3,116.497, rank 11
+$3,082.041; our entries are not on the board yet (e2/e3/e4
check 16/0 queued for the 18 Dec reset waiter), so distance to
that cutoff is unproven. Paid places are decided on the unseen
72-hour final window.

## Internal exact simulator

Own simulator implementing the kit harness fill model (pool
walk sell-then-buy per symbol, decision checks on cash and
weight, flatten at last close). On the e4 table it reproduces
e4's grade-local drawdown exactly (0.330%); on the e5 table it
gives the same form as grade-local above (254 trades counting
the harness way, drawdown 0.399%), which is why it was trusted
as the population objective.

- Schedule table in `main.py` decodes cell for cell to the
  optimizer output: 477 buy cells, 616 sell cells, busiest bar
  14 active cells, largest bar buy total 13451 bp. 543 buy
  cells and 621 sell cells differ from e4's table.
- Rider mode (fingerprint withheld) on 72-bar sub-windows of
  the dev bars (starts 0/8/16/24/32/40/48/56/64), approximate
  local driver: trade counts 48, 40, 28, 18, 19, 19, 19, 19,
  22 — identical to e4's rider on the same driver and windows.
  The second-leg sleeve at its shipped +0.8% bounce trigger and
  the drawdown brake never bind on these windows; they are
  final-window guards, not dev-window tuning. A +0.3% bounce
  trigger did bind and cut into core cash on the first two
  windows, and was rejected for that reason.
- `python3 -m py_compile main.py` clean. Standard library only
  (`json`, `statistics`, `sys`). Protocol smoke test over
  stdin/stdout returns a well-formed reply. `main.py` was
  written through `muse.write` plus `muse.write` append chunks
  in separate messages, with method comments throughout;
  1190 lines, 53,678 bytes.

## Not run in this build

The official kit check (0 failed) was not run: it needs the
GitHub repo and the transcripts bundle, which are the parent's
to create. README badges already carry owner `Unicatsolana`
and repo `free-solana-e325f39e-e5`, and `.makefun/owner.json`
carries the same wallet pattern as e4. Nothing submitted, no
repo created, no state touched, no prepare run in this build.
