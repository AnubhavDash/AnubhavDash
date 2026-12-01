# Portfolio

![disclosures](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/AnubhavDash/AnubhavDash/main/.github/badge.json)

AI & ML student doing AI-driven security research. I run autonomous auditing pipelines. Focus: L1 consensus clients, VM/sandbox internals, and multimedia codecs.

**Portfolio & research:** [Anubhav Dash](https://anubhavdash.github.io/Helm-of-Darkness/)

### Selected disclosures

Every entry is publicly verifiable: each links to a merged fix or a published advisory. Dates mark when the issue was reported, fixed, or published, matching the linked record.

| Date | Project | Severity | Vulnerability | Reference |
|------|---------|----------|---------------|-----------|
| 2026-10 | klever-go | Moderate | Marketplace buy/settlement skips transfer-policy checks, routing restricted balances | [GHSA-3rvr-m2w2-ggqj](https://github.com/klever-io/klever-go/security/advisories/GHSA-3rvr-m2w2-ggqj) |
| 2026-10 | klever-go | Moderate | ITO purchases move a paused/transfer-restricted currency without applying its transfer controls | [GHSA-vjj9-8392-w5hw](https://github.com/klever-io/klever-go/security/advisories/GHSA-vjj9-8392-w5hw) |
| 2026-10 | klever-go | Moderate | FPR deposit and claim paths skip reward-currency transfer policy, routing restricted balances | [GHSA-h45p-mxgj-59f8](https://github.com/klever-io/klever-go/security/advisories/GHSA-h45p-mxgj-59f8) |
| 2026-10 | klever-go | Moderate | Unauthorized minting: staking-claim supply cap adds two int64s without overflow guard | [GHSA-wx97-fhvf-42vg](https://github.com/klever-io/klever-go/security/advisories/GHSA-wx97-fhvf-42vg) |
| 2026-10 | klever-go | Moderate | Missing `IsRoyaltiesChangeStopped` check in `updateRoyaltiesReceiver` permits post-stop rewrite | [GHSA-344r-g6cw-g546](https://github.com/klever-io/klever-go/security/advisories/GHSA-344r-g6cw-g546) |
| 2026-10 | klever-go | Moderate | Missing `IsNFTMetadataChangeStopped` check in `updateMetadataV2` permits post-stop SFT mutation | [GHSA-54v2-fp39-5w66](https://github.com/klever-io/klever-go/security/advisories/GHSA-54v2-fp39-5w66) |
| 2026-10 | klever-go | **High** | Exponential managed-vector clone amplification causes validator/node DoS | [GHSA-qqr9-92pp-89p7](https://github.com/klever-io/klever-go/security/advisories/GHSA-qqr9-92pp-89p7) |
| 2026-10 | klever-go | **High** | `readKDATransfers` clones one buffer per vector entry before unbounded gas charge | [GHSA-3xw3-gjh2-5j94](https://github.com/klever-io/klever-go/security/advisories/GHSA-3xw3-gjh2-5j94) |
| 2026-10 | klever-go | **High** | Exponential `DeletedAccounts` growth in nested output merges causes validator/node DoS | [GHSA-hw69-3fg8-wrmm](https://github.com/klever-io/klever-go/security/advisories/GHSA-hw69-3fg8-wrmm) |
| 2026-10 | klever-go | Moderate | Unbounded bigint handles cause unmetered `PushState` deep clones | [GHSA-gjm9-w2m6-rmp9](https://github.com/klever-io/klever-go/security/advisories/GHSA-gjm9-w2m6-rmp9) |
| 2026-10 | klever-go | **High** | `BigIntShl` result allocation occurs before result-size gas charging | [GHSA-r2gq-244g-h8p2](https://github.com/klever-io/klever-go/security/advisories/GHSA-r2gq-244g-h8p2) |
| 2026-10 | klever-go | Moderate | Exact-divisibility rounding in `DecreaseAll` adds spurious validator penalties | [GHSA-w99g-8m9m-jrf7](https://github.com/klever-io/klever-go/security/advisories/GHSA-w99g-8m9m-jrf7) |
| 2026-10 | klever-go | Low | Validator fee-split float rounding misallocates integer fee units | [GHSA-x5mg-959h-f66v](https://github.com/klever-io/klever-go/security/advisories/GHSA-x5mg-959h-f66v) |
| 2026-09 | klever-go | **High** | Managed-buffer VM hooks allocate/copy attacker-sized data before bounded gas: OOM via `MBufferSetRandom` | [GHSA-cg9c-gcgh-qgc3](https://github.com/klever-io/klever-go/security/advisories/GHSA-cg9c-gcgh-qgc3) |
| 2026-09 | klever-go | **High** | `MBufferGetByteSlice` int32 overflow bypasses bounds check: VM panic burns all caller gas | [GHSA-vxf6-vgpv-822h](https://github.com/klever-io/klever-go/security/advisories/GHSA-vxf6-vgpv-822h) |
| 2026-09 | klever-go | **High** | `MBufferCopyByteSlice` int32 overflow bypasses bounds check: VM panic burns all caller gas | [GHSA-2m22-3m34-2qxf](https://github.com/klever-io/klever-go/security/advisories/GHSA-2m22-3m34-2qxf) |
| 2026-09 | klever-go | **High** | `MBufferSetByteSlice` int32 overflow bypasses bounds check: VM panic burns all caller gas | [GHSA-wjrx-39g9-j97q](https://github.com/klever-io/klever-go/security/advisories/GHSA-wjrx-39g9-j97q) |
| 2026-09 | klever-go | Moderate | Nil current-block-header dereference in `GetAvailableClaim` crashes node via API | [GHSA-g797-9c85-644m](https://github.com/klever-io/klever-go/security/advisories/GHSA-g797-9c85-644m) |
| 2026-09 | klever-go | **High** | Missing read deadline in `directStreamHandler` pins one goroutine per peer stream: DoS | [GHSA-v8j2-98j2-rqv2](https://github.com/klever-io/klever-go/security/advisories/GHSA-v8j2-98j2-rqv2) |
| 2025-12 | FFmpeg | **High** | Heap overflow in `vf_find_rect.c` via `compare()`: out-of-bounds read | [writeup](https://gist.github.com/AnubhavDash/e7316260e1265d5605f3f3af358dbbcd), [YWH-PGM40646-15](https://github.com/FFmpeg/FFmpeg/commit/12321e5eba32bd07f4c313c7e1eeb84ac2af7953) |
| 2025-12 | FFmpeg | **High** | Heap overflow in `vf_find_rect.c` via `downscale()`: off-by-one heap buffer over-read | [writeup](https://gist.github.com/AnubhavDash/a4074c991d59f38f1e1d13a5c1300d6c), [YWH-PGM40646-17](https://github.com/FFmpeg/FFmpeg/commit/f99df7dbb3043f0b0b1d5de6ce33971645331313) |
| 2025-12 | FFmpeg | Low | Integer overflow in `scale_eval.c:144` via `ff_scale_adjust_dimensions()`: division by 0 | [writeup](https://gist.github.com/AnubhavDash/4ff49ace90894730926818a5839791e7), [YWH-PGM40646-14](https://github.com/FFmpeg/FFmpeg/commit/5bbc8f828e85a4a2ded42f7d46b2ce8e2657433d) |

Upstream credits these reports by name in its release notes and advisory credit records: `@AnubhavDash` is credited on 19 klever-go security advisories across [v1.7.21](https://github.com/klever-io/klever-go/releases/tag/v1.7.21) and [v1.7.22](https://github.com/klever-io/klever-go/releases/tag/v1.7.22).

- **v1.7.21** — 6 advisories credited, plus removal of the unwired `klever-node-auth` path.
- **v1.7.22** — 13 advisories credited, plus 4 accepted fixes shipped without a separate advisory: FPR epoch trim, expired-FPR residual routing, BigInt setter/getter gas ordering, and per-item managed-vector charging.

Additional findings remain under private disclosure or embargo and are added here as fixes ship.

### Research areas

- **L1 consensus & P2P (Go)**: consensus/epoch logic, validator penalties, direct-stream P2P, heartbeat/peer-state, API safety (klever-go)
- **VM & sandbox safety**: managed-buffer gas metering, bigint/managed-vector bounds, gas accounting order (klever-go)
- **Memory & integer safety (C/C++)**: heap overflows, OOB reads/writes, integer and division bugs in multimedia filters (FFmpeg)

### Profiles

- YesWeHack: [An0n99X](https://yeswehack.com/hunters/An0n99X)

---
