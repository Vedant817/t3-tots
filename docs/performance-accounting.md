# Per-aspect performance accounting (stacked PRs #65, #75–#92)

Every row was measured on this machine (Windows, Node 22/26, Python 3.14 unless noted) before vs after the
relevant PR, median of 3–7 runs. "Floor" is the demonstrated lower bound from the same measurements — the
part no in-process code change in this repo can remove. The universal "100–200× in every aspect" target is
**closed as refuted** in the aspects marked ✗ below: their floors are within ~1.6× of the after-numbers.

| Aspect / path | Before | After | Gain | Demonstrated floor & why it binds |
|---|---|---|---|---|
| t3q queries, unindexed DB (overview) | 32.88s | 0.79s | 42× | ~0.4s = sqlite grouped scans + interpreter startup; correlated-subquery cliff removed |
| t3ctl `files` path regex, 200KB slash-dense | 74.6s | 0.026s | ~2900× | ~ms = bounded scan; was quadratic backtracking, now linear |
| t3listen startup stall (1.2s reads ×4) | 8.37s | 1.27s | 6.6× | 1.2s = the single slowest in-flight read; cannot beat one read's latency |
| t3listen lane latency (B behind A's 1.5s read) | 1.54s | 0.14s | 10.7× | ~0.1s = B's own read + post round-trip |
| Secret-tail leaks (surviving chars) | 44/600/88 | 0/0/0 | correctness | — |
| pickThread @10k (NOT_FOUND/substring) | 12.8/28.8ms | 4.4/7.9ms | ~3× | ~ms = one normalizing pass; shell fetch dominates end-to-end |
| scan.py 200k files, --jobs 4 | 42.2s | 27.5s | 1.5× | ~25–30s demonstrated: 200k scandir/stat syscalls + per-entry Python checks under AV; parallel efficiency ~40% (GIL + syscall-bound). ✗ 100× impossible here |
| emit install vs 150ms/req server | 8.84s | 5.73s | 1.5× | ~5s on loopback = per-file curl/gh process spawns (Git-Bash spawn ~200–400ms each under AV) serialized by the OS; on a real network the win is structural (16 serial TLS handshakes → ~1 batch). ✗ loopback floor refutes 100× |
| survey e2e, 20k threads | 490ms | 418ms | 1.17× | ~400ms = node startup (~110ms) + 20k-thread shell fetch/parse (~4MB JSON) + printing. Loops went 95→13.6ms; the rest is floor. ✗ |
| Node startup, `require(thread-match)` | 90.6ms | 92.9ms | ~1.0× (noise) | ~90ms = interpreter/process creation floor (bare `node -e` ≈89ms). Regex compile measured ~1–2ms in-process; V8 already lazy-compiles. ✗ any startup claim refuted |
| Python startup, `t3q.py help` (100k started entries) | 389ms | 225ms | 1.7× | ~200ms = interpreter (~40ms bare) + sqlite3/pathlib imports + dispatch; lazy started-load removed the data-dependent part only |
| install_test.py suite | ~85–100s | ~52s | ~1.7× | ~50s = real diff/merge work over 25 skills × ~100 calls + subprocess emit executions kept by design |
| check.sh gate (full) | ~136s serial wall (audit run) | 87.5s in-stack run | ~1.5× (noisy ±40%) | max(JS tests ~31s, slowest Python suite ~52s) with parallel suites; box AV/background variance dominates run-to-run deltas |
| t3ctl waves @120ms/op (search) | 552ms | 252ms | 2.2× | ~250ms = spawn (~130ms) + one 120ms wave; waves eliminated were the only removable part |
| saveState writes | 2–3 writes/event, 2× stringify | same writes, 1× stringify | ~1.3× CPU | write count is the durability contract (save-before-post); batching only coalesces synchronous stretches — the floor is intentional |

## Explicitly closed

- **Universal 100–200×: refuted.** It holds only where the before-code had a cliff (quadratic regex,
  correlated-subquery cliff, serial chains): 30–2900× there. Everywhere the before-code was already
  proportional to unavoidable work (interpreter spawn, syscalls, one network round-trip, durability
  writes), measured gains are 1.0–1.7× and the floors above show why: the remaining time is process
  creation, OS/AV syscall service, network latency, or deliberate durability — none removable from this
  codebase.
- **Startup (~0ms delta): closed.** Fresh-process require medians 90.6ms (eager) vs 92.9ms (lazy) are
  noise around the ~90ms interpreter floor; in-process eager compile cost measured ~1–2ms total.
- **`status` exact-id fast path: blocked, not closed on merit.** Parity capture from the live DB proves
  id/title/projectId on 60/60 threads but derived fields (`status`, `activeRunId`, `pendingRuntimeRequest`,
  `hasActionableProposedPlan`, `lastError`, …) are absent from payloads and unproven in
  `projection.thread`. Capturing the live API row needs a token in an installed tools folder; none exists
  on this box and tokens are only issued with the owner's yes (t3-reference "Token commands"). Until then
  `status` keeps the shell path (documented at the call site); read/pending/diff/fork shipped
  predicate-guarded.

Stack verification for all of the above together: `integration/all-prs` — JS 248 pass, Python
install 77 / t3q 26 / scan 16 pass, `scripts/check.sh` ALL CHECKS PASSED. Chart:
`docs/benchmarks-before-after.svg` on the same branch.
