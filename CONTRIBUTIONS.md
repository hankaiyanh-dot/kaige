# Development & Open-Source Contributions

> Last reviewed: 2026-11-29  
> Account: [hankaiyanh-dot](https://github.com/hankaiyanh-dot)

This page separates independently developed projects, work carried in a personal fork, and changes actually submitted to an upstream maintainer. A commit in a fork is not the same as an upstream-merged contribution; a successful synthetic test is not the same as a real-game or device acceptance.

## 1. Independent projects

### Nebula Flow · 星云流

- Repository: [hankaiyanh-dot/nebula-flow](https://github.com/hankaiyanh-dot/nebula-flow)
- Public web release: [GitHub Pages](https://hankaiyanh-dot.github.io/nebula-flow/)
- Published version: v1.5.0.
- Stack: HTML, CSS, JavaScript, Canvas 2D.
- Features: six particle scenes, mouse/touch interaction, scene and rendering controls, fullscreen and a self-contained build.
- Publication status: GitHub Pages is public; itch.io remains an unsubmitted draft blocked by email verification; Wallpaper Engine publication remains gated on final desktop input regression.

The v1.6.0 local-analytics candidate is tracked separately in [Draft PR #1](https://github.com/hankaiyanh-dot/nebula-flow/pull/1). It adds browser-local usage and rendering diagnostics, JSON/CSV export and documentation. It is not merged or published. Static inspection of its analytics implementation found no fetch, XMLHttpRequest, sendBeacon or WebSocket calls; this is not a complete security audit. Browser, physical mobile and Wallpaper Engine regression remain outstanding.

### Nebula Defense · 星云防线

- Source: [kaige/games/nebula-defense](https://github.com/hankaiyanh-dot/kaige/tree/main/games/nebula-defense)
- Stack: JavaScript, HTML5 Canvas, CSS and Web Audio API.
- Features: auto-shooting, weapon upgrades, wingmen, elite enemies, boss encounters, combo scoring, waves and roguelite upgrades.
- License: the game directory has its own MIT license. Do not assume it licenses other directories or repositories.

## 2. Upstream open-source contribution

### nxnative — Apple M6 benchmark for Need for Speed: Hot Pursuit Remastered

- Upstream project: [seedds/nxnative](https://github.com/seedds/nxnative)
- Accepted direction / maintainer response: [Issue #706](https://github.com/seedds/nxnative/issues/706)
- Submitted implementation: [PR #852](https://github.com/seedds/nxnative/pull/852)
- Change: 1 commit, 2 files, 45 additions.
- Contents: a repeatable Grand Ocean Road driving route, starting-state instructions and initial M6 benchmark results.
- Initial three-run results: 59.9 / 59.8 / 59.8 FPS.

The maintainer responded positively to the benchmark proposal and asked for one PR containing the route, setup instructions and initial results.

A refreshed current-upstream branch was prepared on 2026-11-29: [codex/nfs-m6-bench-upstream-20261129](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-m6-bench-upstream-20261129). It starts from upstream `main` commit `2c3702e`, compares as 3 commits ahead / 0 behind, and changes only the same two files (`README.md` and `bench.tsv`). The current benchmark parser and after-window screenshot default were checked. It is **not yet an upstream PR**: the connected GitHub integration denied creating or updating a new cross-repository PR, and the original PR #852 remains on its older head branch. A current-main M6 rerun is also still outstanding. The PR is still **Draft and unmerged** as of 2026-11-29; no formal review or approval is recorded. The initial report explicitly discloses in-window screenshot capture, occasional long frames, route-position drift and the absence of a proven cause for all hitches. These figures are not evidence of constant 16.67 ms frame pacing or an M4-to-M6 uplift.

## 3. Personal-fork engineering experiments

Repository: [hankaiyanh-dot/nxnative](https://github.com/hankaiyanh-dot/nxnative), a fork of [seedds/nxnative](https://github.com/seedds/nxnative).

The following experiments are present on personal branches. They are not merged into the fork's `main`, and no pull request from these branches was found in the fork at the time of review.

### A. Game-specific sampler experiment

- Branch: [codex/nfs-graphics-experimental-20261101](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-graphics-experimental-20261101)
- Authored commits on this branch relative to the fork's `main`: 8.
- Scope: a disabled-by-default, build-gated NFS sampler experiment; rewrite-cache fingerprinting; documentation and asset-free tests.
- Validation recorded in the branch: 31 focused sampler/registry/documentation/environment checks passed; 2,154 shader libraries were built for the recorded chain; runtime sampler binding records confirmed the experiment reached real bound samplers.

Important limitations: the first gameplay comparison was rejected because pacing conditions differed; later exploratory runs did not use matched race positions and do not establish a performance or image-quality gain. Audio continuity was not fully validated. The work changes filtering/mip selection, not source texture resolution, and is not an HD texture pack or an antialiasing implementation.

### B. Resolution-scaling integration

- Branch: [codex/nfs-resolution-aa-20261101](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-resolution-aa-20261101)
- Authored commit: 1.
- Commit: [f0b5cb32](https://github.com/hankaiyanh-dot/nxnative/commit/f0b5cb32d6c1bedd6e2cac418256f4d9b098f088)
- Scope: integrated the existing upstream internal-resolution work (PR #405) onto the then-current fork base for isolated NFS resolution trials.

This is an integration and experiment branch, not an independently authored implementation of all underlying resolution-scaling code.

### C. Combined sampler and resolution trial

- Branch: [codex/nfs-integrated-graphics-20261102](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-integrated-graphics-20261102)
- Authored commits: 2, including the resolution integration commit above.
- Additional commit: [1c056232](https://github.com/hankaiyanh-dot/nxnative/commit/1c0562322fac125e92c800f3e31ebd0327f6e64b)
- Scope: combined the game-specific sampler switch with resolution scaling while retaining stock sampler and 1x-resolution defaults.
- Recorded static-scene trial: three single runs held 60 FPS; GPU time increased for the combined variant. The report explicitly says one stationary run per variant is insufficient to establish a performance gain or driving-workload cost.

### D. Metal presentation SSAA / spatial resolve experiment

The following branches are successive stages of one experiment, not separate deliverables:

1. [codex/nfs-ssaa-resolve-20261102](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-ssaa-resolve-20261102)
2. [codex/nfs-ssaa-toggle-20261102](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-ssaa-toggle-20261102)
3. [codex/nfs-ssaa-m6-validation-20261102](https://github.com/hankaiyanh-dot/nxnative/tree/codex/nfs-ssaa-m6-validation-20261102)

- Unique authored commits in this branch chain, including the shared resolution integration commit: 11.
- Main implementation files: `dm/gfx/msl/present.metal`, `dm/gfx/nvn/nvn_mtl.m`, focused Metal tests and NFS validation documentation.
- Scope: a reversible, opt-in bounded spatial resolve, retaining the original bilinear path as the default and fallback; the host computes tap counts from actual crop/viewport dimensions.
- Test evidence recorded: six separate selector/failure-mode processes each passed 133 checks; off/on paths also passed with Metal validation enabled; the existing crop suite passed 88 checks under each toggle; 20 focused Python tests passed.
- Frozen-image comparison: 24 unchanged 3840×2160 source images were exercised through the offscreen encoders. At 3:1, enabled output matched an independent encoded-byte 3×3 area mean within 0.445 byte; at 2:1, the difference was at most one byte. This validates controlled spatial-resolve behavior, not perceptual quality or temporal antialiasing.
- Visible M6 smoke pair: one 2x/off run and one 2x/on run each recorded 60.0 FPS, with no discarded frames in the measured window. Frame P95 was 21.10 ms off and 21.05 ms on; frame P99 was 21.24 ms off and 21.17 ms on. Main GPU P50/P95 was 7.13/7.35 ms off and 7.41/7.78 ms on. This is an initial visible-window integrity/smoke gate, not proof of a performance improvement.

Still open: the full six-cell game matrix, combined 8x sampler + SSAA, longer driving/thermal tests, audio checks and cross-game regression. Only NFS was locally installed, and the existing regression harness was incomplete. Static impact estimates are not runtime proof. This remains an experimental fork.

### Attribution and commit accounting

A comparison of the six graphics/resolution experiment branches against the fork's `main`, deduplicated by commit SHA and author, found **20 unique commits authored by `hankaiyanh-dot`** across the sampler, resolution integration, combined trial and SSAA work. This count excludes commits authored by upstream maintainer `seedds` and avoids double-counting the same commit appearing in later branch tips.

The branches also contain upstream-maintainer commits that were not on the fork's `main` at the time. Those commits are not counted as personal work.

## 4. NFSMW2012-ARM64 research project

- Repository: [NFSMW2012-ARM64](https://github.com/hankaiyanh-dot/NFSMW2012-ARM64)
- Seven open Draft PRs: [#1–#7](https://github.com/hankaiyanh-dot/NFSMW2012-ARM64/pulls).
- Scope: read-only PE32 analysis, guest memory and ABI experiments, cross-platform synthetic tests, Android APK/OBB preflight.
- CI evidence: PR #4 and PR #7 have successful GitHub Actions runs for their stated build and synthetic-test scopes.

These PRs are unmerged. They do not establish full Win32 API coverage, native x86 game execution, a complete game port, a playable Android build or Redmi K60 gameplay compatibility. The README records their dependency chain and validation limits.

## 5. Team-collaboration contribution

### 医文智链 · 中文随访信息抽取语义归属评测系统

- Repository owner: [maodouxiaozi/yiwen-semantic-eval](https://github.com/maodouxiaozi/yiwen-semantic-eval). This is a collaborator-owned repository, not a personal repository.
- Verified permission: `write`.
- Personal branch: [dev/b-core](https://github.com/maodouxiaozi/yiwen-semantic-eval/tree/dev/b-core).
- Authored commits: 6, dated 2026-11-18 to 2026-11-19.
- Branch difference from `main` at review time: 6 commits, 30 added files (+4,352 lines, 0 deletions).
- Role documented in the branch: **B / 02 — data pipeline and system integration**.

Work represented by the six commits and branch contents:

1. Repository inspection and progress / push-verification records.
2. Baseline data pipeline: dataset import, validation, persistence and test scaffolding.
3. Integration with A's scoring contract: a dedicated `a_scoring.py` adapter that discovers and calls `validate_dataset`, `validate_prediction` and `score_run`, without copying or replacing A's scoring implementation.
4. Run import and normalization: preserve `ok`, `parse_error`, `call_error` and `missing` states.
5. Dataset freeze and provenance: approved-only model input, SHA-256 snapshots, manifests, traceable imports, atomic writes, idempotent scoring and restart recovery.
6. Fixed service interfaces and A+B integration reports for C's UI layer.

The B handover and integration reports record **28 passing unittest cases** for the final B+A integration revision. The report also records a real-data gate: A's five official sample groups were all still `pending`, so formal dataset preparation was correctly blocked. Tests used a clearly separated synthetic approved fixture; no real-model run was claimed (0 records). A's scoring implementation was imported from the separate `dev/a-data-scoring` branch at `900fdde` for local integration and was not committed as B-owned code.

**Review status:** `dev/b-core` is a collaboration branch, not merged into `main`. The repository currently has a Draft PR #1 from `mimi440` for the separate C/UI work; that PR is not your B contribution and should not be attributed to you. No B pull request was present in the repository's PR list at the time of review.

Evidence:
- [B handover](https://github.com/maodouxiaozi/yiwen-semantic-eval/blob/dev/b-core/docs/handovers/B_%E4%BA%A4%E4%BB%98%E8%AF%B4%E6%98%8E.md)
- [A+B integration test report](https://github.com/maodouxiaozi/yiwen-semantic-eval/blob/dev/b-core/docs/progress/B/07_A_B%E8%81%94%E5%90%88%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A.md)
- [B final handover report](https://github.com/maodouxiaozi/yiwen-semantic-eval/blob/dev/b-core/docs/progress/B/09_B%E6%9C%80%E7%BB%88%E4%BA%A4%E4%BB%98%E6%8A%A5%E5%91%8A.md)

## 6. Current contribution status and maintenance notes

| Work | Current status | What can be claimed |
|---|---|---|
| Nebula Flow v1.5.0 | Public release | Independently developed public web artwork |
| Nebula Defense v2.0 | Project source in personal repository | Independently developed HTML5 game |
| Nebula Flow v1.6.0 | Draft PR #1 | Candidate implementation, pending real-platform regression |
| nxnative PR #852 | Upstream Draft PR | Submitted benchmark contribution; not merged |
| nxnative graphics branches | Personal-fork branches | 20 unique authored experimental commits; not merged upstream |
| NFSMW2012-ARM64 PR #1–#7 | Draft PRs | Experimental code and CI evidence; no completed game port |
| yiwen-semantic-eval `dev/b-core` | Collaboration branch | 6 authored commits; 28-test B+A integration report; not merged into main |

The personal fork `hankaiyanh-dot/nxnative` is based on an older upstream snapshot. On 2026-11-29, the upstream `seedds/nxnative` main was 1,931 commits ahead of the fork's `main`. Do not merge or rebase old experimental branches mechanically: first compare the affected Metal, host, game-profile and test files against current upstream, then rebuild and rerun acceptance tests.

## 7. Recommended public-facing wording

Accurate summary for a profile, portfolio or resume:

> Develops self-contained Canvas-based interactive projects and HTML5 games. Conducts Apple Silicon game-compatibility and graphics experiments, including Metal presentation filtering, spatial resolve, reproducible M6 benchmarks and synthetic regression tests. Has submitted an M6 benchmark contribution to nxnative upstream; the PR remains under review as a Draft. Maintains separate PE32/Android preflight research with explicit test and compatibility boundaries.

Avoid claiming that the nxnative PRs or NFSMW experiments have been merged, that the SSAA work proves a performance uplift, or that a complete NFS game port has been delivered.


Latest detail: [2026-11-29 nxnative upstream re-audit](NXNATIVE-UPSTREAM-AUDIT-2026-11-29.md).
