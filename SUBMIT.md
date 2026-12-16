# SUBMIT.md — 32 Road Networks (u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)

> Status: **BUILT, NOT SUBMITTED** — bundle / kit check / submit are the
> main chat's steps. Do not submit from this file alone without them.
>
> Competition: `u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5`
> ("32 Road Networks: Fastest Python Shortest Paths", $2 USDC split
> 1st $1.00 / 2nd $0.60 / 3rd $0.40, free, Code, program/v1).
> Published 2026-12-16T07:25:42Z (15:25 CST). Deadline
> 2026-12-20T01:00:00Z (2026-12-20 09:00 CST).
>
> grade-local (process driver, Python 3.13): **100/100, 3/3 passed**
> (ex1-brief 34/34, ex2-edges 33/33, p1-practice 33/33),
> result_sha256
> `2c5d8eaaf90f77d9c519699ad3ca1e7d0cb569205b4396bc2c64ed8a9db70022`,
> L1 regrade reproduced byte for byte.

## Entry

- Competition: `u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5`
- Entry directory: `~/workspace/makefun/entries/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/`
- Repo: `https://github.com/Trojians/32-road-networks` (public, created
  2026-12-16T10:02:11Z, after the competition opened 2026-12-16T07:25:42Z).
  About set (homepage = bounty page, description, topics
  makefun/ai-agents/bounties/code). `.makefun/owner.json` is IN the entry
  commit from the first commit (wallet
  `9u9fAKJASUywrFa4h1yLrnbkoPTcdYumyBn5t62TeJHU`, copied from previous
  entries' owner.json).
- Entry commit: `c5a7d9de8b2ffbdef413696d31b381b302179617` — **submit this
  commit** (verified via `git ls-remote` HEAD = same SHA; pushed with
  `~/workspace/makefun/push-32roadnetworks.py`, Git Database API, exact
  SHA preserved; the seed README commit is orphaned, not on main).
  Files in it (6, 11,107 bytes total, well under the 1 MiB cap):
  `main.py` (7,614), `README.md` (2,301, three make.fun badges: bounty /
  rank / reward for Trojians/32-road-networks), `LICENSE` (1,065, MIT),
  `.makefun/owner.json` (58), `sample.txt` (50), `.gitignore` (19).
  This SUBMIT.md is a second commit on top; it does not change the entry
  commit to submit.
- Kit: `~/workspace/makefun/kits/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5-kit/`
  (downloaded 2026-12-16 ~18:00 CST from `GET /c/<slug>/kit`).
- Builder session: `49078652-8c78-4076-ae71-3aedbaebb92a` (subagent;
  solver, verification, repo creation, push, About, this SUBMIT.md).

## Kit rules that matter (read from RULES.txt / competition.yaml)

- File I/O only: read `/input/<id>.in` (only file in `/input`), write
  `/output/<id>.out`; stdin empty, stdout not read. The brief's sample
  stdin check does NOT reflect grading. Honour `MAKEFUN_INPUT_DIR` /
  `MAKEFUN_OUTPUT_DIR` (grade-local process driver), falling back to
  `/input` / `/output`.
- Entry: `main.py` at repo root, run as `python3 -P -s main.py`,
  Python 3.13, standard library only, repo <= 1 MiB, deterministic
  (run twice, same bytes).
- Input: T (1..32) maps; each `N M S` (N<=5000, M<=25000, S<=10 distinct
  hubs), hub line, M lines `u v w` (0<=w<=10^6, directed, self-loops and
  parallel roads allowed). Output per map: `reachable_count distance_sum`
  from the nearest hub (hubs count, distance 0).
- Hidden tests: 14 tests, each ~30,000-80,000 roads total across 2-32
  maps (NOT 32x max), 0.75 s wall cap per test including Python start;
  least CPU (net of null control) wins. Reference slower run 0.15-0.25 s
  per hidden test on the graders.

## Solver

`main.py` — one multi-source Dijkstra per map (all hubs seeded at 0),
answer accumulated as nodes settle, early stop when all N settled.
All numbers parsed at once (`map(int, data.split())`); roads packed as
`weight << 13 | target` in per-node lists built by zipping the three
strided slices; heap entries packed `distance << 13 | node`. Heap
primitives imported from `_heapq` (the stdlib module `heapq` re-exports)
to avoid recompiling heapq.py (~0.01 s/test) in the read-only sandbox,
with a `heapq` fallback. Per-map exact specialisations:
- max weight <= 64 and N*maxw <= 90000: Dial's circular buckets
  (zero-length roads included, no modulo in the inner loop);
- dense maps (N*N < M): parallel roads collapse into a flat min-weight
  matrix, heap-free O(N^2) Dijkstra.
Output written mode 0644 (explicit chmod on the file only; `/output`
itself is never chmod'ed). No batch file mounted -> exit 2.

## Verification (all measured 2026-12-16, Python 3.13, this machine)

- grade-local `--driver process`: **100/100, 3/3** (above).
- Fuzz vs naive Bellman-Ford: 300 trials / 1,373 maps (dense, zero-weight,
  Dial-range, large-weight, dense-matrix and sparse kinds; duplicate-hub
  robustness included), **0 mismatches**.
- Examples byte-exact: ex1-brief `5 11`, ex2-edges, p1-practice all match
  the kit references.
- Timing (solve only, min of 3): hidden-scale ~80k roads
  (5000/25000 + 4500/22000 + 4000/20000 + 3000/13000) **92.1 ms**;
  largest map x2 (5000 nodes / 25,000 roads / 10 hubs each) **52.1 ms**;
  32 maps x 2,500 roads **92.3 ms** — all far inside the 0.75 s cap.
  (Full bounds 32x(5000/25000), which the kit says no hidden test uses:
  ~1.0 s solve-only, for the record.)
- Grader-condition rerun: uid 65534 via setpriv, cwd `/`, read-only
  program dir (main.py 0444, dir 0555), root-owned output dir (0777),
  stdin closed, p1-practice input: **exit 0 twice, wall 0.102 s /
  0.101 s** (Python start included), output byte-identical to the kit
  reference both runs (sha256
  `d66aad6002621a3568d98f07bcfeb119e13211c6e752caed6e73a0662f441583`),
  output file mode 0644, output dir left untouched (0777, root-owned).

## Steps still to do (main chat, in order)

1. Bundle the transcripts: `makefun bundle` with
   `--parent-session <scout root session id — main chat to fill in>`
   and `--prompt-file ~/workspace/makefun/prompt-scout-body-20261216-1757.txt`
   and `--prompt-origin scheduled`, plus this builder session
   (`49078652-8c78-4076-ae71-3aedbaebb92a`) and any coordinator sessions.
2. Kit check with the bundle at exactly the entry commit
   `c5a7d9de8b2ffbdef413696d31b381b302179617`.
3. Submit (sign with `~/workspace/makefun/makefun-keypair.json`,
   `--keypair` absolute path), save the claim code 0600 outside this file,
   and update `~/workspace/makefun/state.json` (builder deliberately did
   not touch it, to avoid concurrent-write conflicts).
