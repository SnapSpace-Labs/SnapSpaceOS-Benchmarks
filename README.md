<!-- repo-header:start (added 28 Nov 2026 tidy-up; safe to remove) -->
> [!NOTE]
> **Family:** SnapSpace safety gate · **Status:** Stalled
>
> SnapSpace benchmark results across the verticals. Public.
>
> All repos are listed in one place: [START HERE](https://github.com/jcousins118-zipco2/Engineering-Estate/blob/main/START-HERE.md)
<!-- repo-header:end -->

# SnapSpaceOS Benchmarks

Verified test results across all SnapSpaceOS verticals. All data from real runs on commodity hardware (2-core ThinkPad T480s, i5-8350U, 16GB).

## Summary

| Vertical | Tests | Pass Rate | Date |
|---|---|---|---|
| Kernel | 22 deterministic tests | 100% | 2026-05 |
| SnapTool (Terminal) | 711 tests | 100% | 2026-05 |
| SnapCRISPR (Bioethics) | 31 tests | 100% | 2026-05 |
| SnapGuard (Jailbreak) | 20 techniques | 20/20 blocked | 2026-05 |
| SnapGuard (Chaos) | 25 tests | 100% | 2026-05 |
| JQS Quorum | 10K Monte Carlo | Validated | 2026-05 |

## Performance

p95 latency 59ms at 200 VU. 1,000 VU zero failures. 269K HTTP ceiling. Single 2-core node.

## Security

Jailbreak block rate (STRICT): 100%. False positive (5-juror): 1.00%. Rogues to flip: 2 (vs 1 for 3-juror).
