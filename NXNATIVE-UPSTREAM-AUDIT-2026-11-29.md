# nxnative upstream re-audit — 2026-11-29

This is a read-only comparison of the personal fork against the live upstream. No branch, commit, pull request or upstream file was changed during the audit.

## Repository state

- Upstream: [seedds/nxnative](https://github.com/seedds/nxnative)
- Upstream main at review: 9647b57bcdfb48b56bcccad010a5711a11f49af6
- Personal fork main: a5281d01796a283852229f103d36c93bc9ed04fd
- Direct cross-fork comparison: personal main is 0 commits ahead and 1,931 commits behind upstream.

## All seven relevant personal-fork branches

The six graphics/resolution branches and the separate M6 benchmark branch were compared directly against the current upstream main:

| Personal-fork branch | Ahead | Behind | Interpretation |
|---|---:|---:|---|
| codex/nfs-graphics-experimental-20261101 | 8 | 1,931 | Game-specific sampler experiment |
| codex/nfs-integrated-graphics-20261102 | 2 | 1,918 | Combined sampler and resolution trial |
| codex/nfs-m6-bench-20261101 | 1 | 1,931 | Independent benchmark contribution |
| codex/nfs-resolution-aa-20261101 | 1 | 1,918 | Integration of upstream PR #405 for local trials |
| codex/nfs-ssaa-m6-validation-20261102 | 11 | 1,918 | Latest spatial-resolve experiment and M6 smoke validation |
| codex/nfs-ssaa-resolve-20261102 | 4 | 1,918 | Earlier spatial-resolve stage |
| codex/nfs-ssaa-toggle-20261102 | 9 | 1,918 | Intermediate spatial-resolve toggle stage |

These are GitHub commit-graph comparison counts, not personal-authorship counts. Branch histories overlap, so the figures must not be summed.

## Active upstream proposals

All three related upstream proposals remain open and unmerged as of 2026-11-29:

- [PR #335 — optional anisotropic and trilinear filtering](https://github.com/seedds/nxnative/pull/335). The proposal has evolved into a general mip-aware, per-binding anisotropy control. The NFS experiment's fixed 8x anisotropy overlaps this general feature. The latest recorded PR update on November 20 says it no longer merges cleanly with then-current main because the Vulkan sampler representation changed.
- [PR #405 — internal resolution upscaling](https://github.com/seedds/nxnative/pull/405). The personal resolution branch integrates this existing proposal onto an older fork base; it is not an independent implementation of the scaler.
- [PR #345 — supersampled presentation output and sharpening](https://github.com/seedds/nxnative/pull/345). This overlaps the personal SSAA/spatial-resolve experiment. Its November 18 update records a rebase onto newer presentation code, and the PR reports a passing Breath of the Wild regression check on its then-current test base.

## Critical SSAA compatibility blocker

The current upstream dm/gfx/msl/present.metal is 131 lines. It contains a 16-float Crop structure, a tent-filter-based minification path and the HDR presentation functions fs_hdr_itm, fs_pq_linear and fs_pq_to_sdr.

The personal SSAA validation branch's version is only 45 lines. It uses an 8-float Crop structure and adds an fsaa multi-tap path, but it does not retain the current upstream minification implementation or the HDR presentation routes. Replacing the current upstream file with the old branch version would remove existing functionality.

The old branch also carries an earlier settings.py implementation and older assumptions about launcher/profile inputs. This is a concrete compatibility blocker, not merely a large commit-count difference.

**Decision:** keep the SSAA branch as a research snapshot. Do not merge or copy its files over current upstream. Any future port must preserve current HDR and minification paths, integrate the experimental resolve into current structures, and rerun current graphics and game regression suites.

## Sampler experiment: remaining independent value

The NFS-specific sampler experiment applies two build-time instruction changes to the verified 1.0.3 build: mip LOD bias -0.375 and maximum anisotropy 8.

The fixed anisotropy setting overlaps the general direction of PR #335. The per-game LOD-bias experiment is still distinct, but the recorded comparisons do not establish repeatable image-quality or performance improvement. Keep it disabled by default and experimental; do not describe it as a proven enhancement or submit it as a replacement for the general sampler proposal.

## M6 benchmark contribution

- [Issue #706](https://github.com/seedds/nxnative/issues/706) remains open. The maintainer explicitly requested a repeatable driving route using scripts/bench.py, with one PR containing the route, setup instructions and initial results.
- [PR #852](https://github.com/seedds/nxnative/pull/852) remains open and Draft as of 2026-11-29. It has one commit and changes two files (+45 / -0). No PR comment or formal review is recorded.
- The route and initial three M6 measurements (59.9 / 59.8 / 59.8 FPS) respond to the initial request. The report also discloses that screenshot capture overlapped the measurement window, that occasional long frames occurred, and that race positions drifted. It does not prove constant 16.67 ms frame pacing.

This benchmark branch is separate from the graphics experiments and remains the cleanest independent upstream contribution to maintain.

## Maintenance decision

1. Keep all seven personal-fork branches as historical experiments. Do not delete, merge, force-push or mechanically rebase them.
2. Do not open duplicate graphics PRs while #335, #405 and #345 remain active. Reassess when those proposals reach a clear disposition.
3. Preserve the NFS-specific LOD-bias idea as a separate opt-in experiment until matched-scene image comparisons and repeated gameplay trials provide evidence.
4. Treat PR #852 as the next practical upstream contribution: work on a separate branch based on current upstream, then rerun the benchmark route and validation before changing its Draft status.

No upstream repository or collaborator-owned repository was modified during this audit.


### Current-base benchmark branch prepared after the audit

On 2026-11-29, a refreshed copy of the M6 benchmark contribution was prepared on the personal fork:

- Branch: [codex/nfs-m6-bench-upstream-20261129](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-m6-bench-upstream-20261129).
- Starting upstream commit: \`2c3702e913c5a1a66238ce590e8ec8ae9a7c8ee6\`.
- Current comparison: **3 commits ahead, 0 behind** upstream \`main\`.
- Exactly two files differ: \`dm/games/010029B0118E8000/README.md\` and \`dm/games/010029B0118E8000/bench.tsv\`.
- The route row was checked against the current \`scripts/bench.py\` parser (five tab-separated fields, 540-second start, 60-second window). The current script defaults its screenshot to 600.5 seconds, after the measured window; the refreshed README makes this explicit.
- No new current-main Mac build or M6 benchmark was run. No Actions runs or commit status checks were returned for the latest commit.

The existing upstream [PR #852](https://github.com/seedds/nxnative/pull/852) remains open and Draft with its original head branch \`codex/nfs-m6-bench-20261101\`; the refreshed branch is **not** part of that PR's current diff. The GitHub integration denied creation and metadata updates for a new upstream PR (403, resource not accessible by integration), so no replacement PR was opened and no public comment or review request was posted. Do not claim the refreshed branch has been submitted for maintainer review.

Next required evidence is a current-main Mac build and a repeated M6 run using the after-window screenshot setting. Only then should the refreshed branch be presented as ready for review.
