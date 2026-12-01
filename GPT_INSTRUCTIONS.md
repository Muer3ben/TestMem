# GPT Instructions — TestMem / Foxhound memory-residency work

> **Primary handoff document. Read this file first at the start of every work session.**
> It is the working contract for AI-assisted changes in this repository. The focused
> technical record remains in `docs/ram-vram-residency.md`; architecture details remain
> in `docs/architecture.md`. Keep this document and those specific Markdown records
> synchronized whenever the implementation or validation status changes.

Last updated: 2026-12-01 (UTC)  
Repository: [Muer3ben/TestMem](https://github.com/Muer3ben/TestMem)  
Working branch: `main`  

---

## 1. Mission and non-negotiable constraints

The goal is to reduce excessive system-RAM/commit pressure and improve RAM↔VRAM
resource management **without sacrificing frame rate, frame-time consistency,
visual correctness, or stability**.

The current priority order is:

1. Establish correct execution and visual correctness; texture flicker is a blocker.
2. Recover and preserve performance while correctness is maintained.
3. Identify which subsystem owns the memory before changing its policy.
4. Reduce genuinely unnecessary retention and duplicate storage.
5. Reuse allocations safely where lifetimes permit.
6. Consider more advanced residency/placement only after access patterns and
   synchronization are proven.

A reduction in RAM is not a success if it causes repeated allocation, detiling,
uploads, copies, paging, PCIe traffic, or GPU stalls that lower FPS.

### Target machine — use only this hardware

- OS: Windows 11.
- CPU: Intel Core i9-13900HX.
- GPU: NVIDIA GeForce RTX 4070 Laptop GPU.
- Memory architecture: discrete GPU; system RAM and dedicated VRAM are separate.
  Shared GPU memory/L0 is a fallback backed by system memory, **not extra VRAM**.

Do not use, cite, or infer results from other rigs as if they were this machine.
Do not reintroduce old test configurations or hardware from historical repository
notes. If a historical document mentions another rig, label it historical and
irrelevant to current validation.

The latest user-reported synthetic validation was performed **without pipelines**:
approximately 15–18 FPS with stable execution, but texture flicker remains.
Keep pipeline-disabled tests, pipeline compilation/warmup, and pipeline-enabled
runtime tests as separate test classes. Never merge their results. Visual
correctness is now the immediate blocker; do not cut texture memory further
until the flicker is resolved.

### Work style

- Work directly in this GitHub repository and on `main`, as authorized.
- Do not create branches, local patches, or ask the user to clone/copy files unless
  a technical blocker makes that unavoidable.
- Do not make speculative quick fixes, arbitrary caps, or broad rewrites.
- Do not claim a build, test, benchmark, visual inspection, or runtime result unless
  it was actually performed on the relevant environment.
- Prefer a narrow, reviewable change with tests and a clear rollback path.
- Before modifying code, inspect the current implementation and relevant commit
  history. Verify exact file paths, current blob SHAs, and the active branch.
- Never overwrite a file using a stale blob SHA. For sequential updates to one file,
  fetch the new SHA after each successful write.
- After a code change, update this handoff document and the relevant specific
  Markdown document in a separate commit when useful. Record what is implemented
  versus merely proposed.
- Report concisely: what changed, why, commit link, what is and is not verified,
  and the single next validation action.

## 2. Current state and latest changes

The following commits are in the current `main` history, newest first:

| Commit | Status | What it does |
|---|---|---|
| [`07907ed`](https://github.com/Muer3ben/TestMem/commit/07907ed4853791501c3ac3628be88f5b16125290) | Active | Documents the staging-retention timeout test and validation caveats. |
| [`686ead7`](https://github.com/Muer3ben/TestMem/commit/686ead718229b15d5d9af8e1f56d8e42d30b1713) | Active | Adds a unit test proving the 30 s cap preserves shorter 2/5/10 s pressure timeouts. |
| [`2d1efe3`](https://github.com/Muer3ben/TestMem/commit/2d1efe35fb394c848188b39cb25fe54a7f1feb07) | Active | Records the user-reported crash excerpt and bounded staging-retention policy. |
| [`0e92356`](https://github.com/Muer3ben/TestMem/commit/0e92356643cf11c5e31044b67c691045d0184a6e) | Active | Restores prelude uploads to opt-in and caps idle texture-staging retention at 30 s while preserving more aggressive pressure bands. |
| [`5dcc048`](https://github.com/Muer3ben/TestMem/commit/5dcc04831f432c72d3ab0a1d22e5b2bcb03fea2f) | Superseded default | Introduced prelude uploads and the claim-state test; its default-on behavior was rolled back after the user reported a crash. The feature remains opt-in. |
| [`b2eb0b8`](https://github.com/Muer3ben/TestMem/commit/b2eb0b87086ef8b13b4cfcb76b0c6e9af957f53c) | Active | Documents the pressure-triggered cache-churn audit and mitigation in `docs/ram-vram-residency.md`. |
| [`1c2f098`](https://github.com/Muer3ben/TestMem/commit/1c2f0980f84863d99cf882b1c6596bab20b5061f) | Active | Changes pressure-based idle-cache retention from a universal 2 s to severity-aware 2/5/10 s. |
| [`74cc7b8`](https://github.com/Muer3ben/TestMem/commit/74cc7b8e60488b154d137dd582c79ea4e6ff0431) | Active revert | Restores the previous shader-write snapshot reuse behavior after the adaptive snapshot-pool change. |
| [`f278875`](https://github.com/Muer3ben/TestMem/commit/f2788751e617b5ecc123db9d3e7fab5702d98003) | Reverted | Adaptive snapshot-pool behavior under host-RAM pressure. Do not treat its zero-cap/trim behavior as active. |
| [`2b33f4c`](https://github.com/Muer3ben/TestMem/commit/2b33f4c207f776befe8831b67abc583f60549ae3) | Active | Documents process-memory telemetry. |
| [`13d89d5`](https://github.com/Muer3ben/TestMem/commit/13d89d52f50237b660a8db86252285b2327ac808) | Active | Logs process working set/private committed bytes on pressure entry. |
| [`d0ce01d`](https://github.com/Muer3ben/TestMem/commit/d0ce01d04de02ef72cf6d5ffa13498b232508ba8) | Active | Exposes process RAM usage telemetry. |
| [`91b7aa8`](https://github.com/Muer3ben/TestMem/commit/91b7aa8488395c5a5d1232d870aefa0fe91ea918) | Active | Logs live L0 bytes during RAM pressure. |
| [`d6754b0`](https://github.com/Muer3ben/TestMem/commit/d6754b0f5455b0a0912e1f5a99b9fbd0472d73ce) | Active | Exposes the live L0 byte counter for telemetry. |
| [`a558a84`](https://github.com/Muer3ben/TestMem/commit/a558a84472e0c25e54a9315279c5ad1988a6143b) | Active | Documents adaptive RAM-pressure policy. |
| [`7913bd9`](https://github.com/Muer3ben/TestMem/commit/7913bd972c8b0255b7efaf7c229cfafe173a18e50) | Active | Scales commit-pressure thresholds against the Windows commit limit. |
| [`54ed1b2`](https://github.com/Muer3ben/TestMem/commit/54ed1b2bccd2f3a9e56f0d121f7a163484842ec7) | Active, modified by 1c2f098 | Adds pressure-aware idle host-cache retention. Its original universal 2 s behavior was corrected by 1c2f098. |
| [`5624656`](https://github.com/Muer3ben/TestMem/commit/56246564767c3ed158be3756d6ed3945f0bcb092) | Active | Makes physical-RAM pressure thresholds scale with installed RAM. |

The earlier L0 fallback soft-cap implementation also remains active. Its design,
limits, and caveats are documented in `docs/ram-vram-residency.md`.

### Active pressure policy

- Global pressure enters when either available physical RAM or available Windows
  commit headroom falls below 15% of its respective total, subject to absolute
  floors: 3 GiB physical RAM and 4 GiB commit headroom.
- Pressure clears only when both headrooms recover to 20% or their recovery floors:
  5 GiB physical RAM and 6 GiB commit headroom.
- Idle host-cache retention while pressure is active is now:
  - less than 2 GiB available physical RAM: 2 seconds;
  - 2 GiB to less than 4 GiB: 5 seconds;
  - 4 GiB or more, or unavailable physical-RAM reading: 10 seconds.
- Outside pressure, the existing normal severity bands remain in force, including
  the 300-second keep policy when configured and at least 12 GiB is available.
- This retention policy is not a hard memory quota and does not directly free live
  title resources or driver-owned allocations.

Important nuance: the pressure signal can be triggered by **commit headroom** even
when physical RAM headroom is relatively comfortable. The 2/5/10 s retention
selection currently uses available physical RAM. Do not silently describe it as
a unified physical-plus-commit severity score.

### Reported performance regression

The user reported a drop from approximately **17 FPS to 6 FPS**, while system RAM
use fell by roughly **2 GiB** from a near-limit 32 GiB condition. This trade-off is
unacceptable.

The adaptive snapshot-pool commit (`f278875`) was suspected of causing allocation
churn and was reverted by `74cc7b8`. The revert restores snapshot reuse behavior;
it does **not** revert the other pressure-policy changes.

A source audit then found another credible churn path: the earlier pressure policy
made both `texture::let_go_idle` and `shadow::let_go_idle` eligible to discard idle
caches after two seconds for **any** global pressure state. Rebuilding texture
staging can require reallocation, detiling and upload. The source comments document
a prior run with 2,246 staging buffers / 2.1 GB, but this is not a measurement of
the current laptop run. Commit `1c2f098` changes this to severity-aware retention.

**Causality is not proven.** Neither the snapshot-pool revert nor the retention
correction has yet been validated against the user's same-scene FPS/RAM test.
Do not state that either fix restored performance until the user measures it.

## 3. Relevant implementation map

Start with these files before changing memory behavior:

| File | Responsibility / audit questions |
|---|---|
| `crates/victory-gpu/src/residency.rs` | Physical RAM and commit pressure state, hysteresis, local/shared GPU budget sampling, L0 fallback admission. |
| `crates/victory-gpu/src/host.rs` | Idle host-cache lifetime, process/system telemetry, scratch retention, command-list/host-side allocation behavior. |
| `crates/victory-gpu/src/texture.rs` | Texture staging memory, reuse and `let_go_idle`; rebuilding can trigger detile/upload work. |
| `crates/victory-gpu/src/shadow.rs` | CPU shadows/mirrors and exact buffer-view copies; distinguish live, quarantined and reusable storage. |
| `crates/victory-gpu/src/pool.rs` | Staging/upload/texture pool capacity, free-block retention, allocation growth/backoff and fragmentation. |
| `crates/victory-gpu/src/resource.rs` | Resource allocation and local-VRAM versus L0 fallback lifetimes/accounting. |
| `crates/victory-gpu/src/draw.rs` | Per-frame staging budgets, speculative prefetch and allocation/admission decisions. |
| `crates/victory-gpu/src/dxgi.rs` | Host adapter/budget reporting; distinguish host GPU budgets from any emulated console adapter. |

The code already has multiple mechanisms: pressure detection, speculative upload
throttling, staging admission, pool trimming, scratch trimming, idle cache reclaim,
L0 fallback admission, and process/L0 telemetry. Do not add another overlapping
controller before understanding the interactions.

## 4. Required engineering approach

### Phase A — restore performance before further memory cuts

1. Keep the current snapshot-pool revert and severity-aware retention correction.
2. Have the user rebuild and repeat the **same pipeline-disabled scene/test**, with
   the same settings and measurement method as the 17 FPS baseline.
3. Compare average FPS and, preferably, frame-time percentiles alongside RAM.
4. If performance recovers, treat that as evidence of an interaction, not proof
   which individual change caused it; isolate changes only if needed.
5. If performance remains near 6 FPS, audit the remaining active changes and
   revert or narrow the next most likely churn mechanism. Do not ask for a large
   collection of unrelated files.

Do not make additional performance-sensitive memory-policy changes before this
comparison unless a correctness or crash bug requires it.

### Phase B — inventory memory before designing a new policy

Build a low-overhead accounting model that distinguishes at least:

- live title-owned CPU memory;
- active texture staging;
- live shadow/mirror buffers;
- exact buffer-view copies;
- quarantined buffers awaiting safe GPU retirement;
- ready reusable pool bytes;
- scratch/command-list allocations;
- unused capacity and fragmentation inside pools;
- live L0/shared-memory textures;
- process working set and private commit;
- host GPU local and non-local budget/use where available.

For every counter define ownership, allocation/free points, whether it is live or
reclaimable, and whether the bytes are already included in another counter. Avoid
double-counting. Prefer existing counters and once-per-second/pressure-transition
reporting; do not add per-draw logging, hot-path allocations, or contended locks.

A memory reduction must name the exact byte category it reduces and the work that
will be repeated when those bytes are needed again.

### Phase C — optimize by lifetime and access pattern

Preferred order:

1. Reuse CPU buffers and pools when their size/access pattern matches; avoid
   allocate/free churn.
2. Reclaim only idle resources whose references and GPU submissions have retired.
3. Use fence-aware rings/pools for transient uploads and scratch only when the
   ownership and retirement model is proven.
4. Investigate placed-resource reuse and aliasing only where resource lifetimes
   provably do not overlap, with required aliasing barriers and fence safety.
5. Investigate reserved/tiled/partial residency only for supported resource types
   and a demonstrated streaming use case.
6. Consider `D3D12_HEAP_TYPE_GPU_UPLOAD` only for CPU-write/GPU-read buffers whose
   access pattern is compatible. It consumes local VRAM; mapped memory is
   write-combined and must not be CPU-read. Do not confuse it with ordinary
   `D3D12_HEAP_TYPE_UPLOAD`.
7. Do not move frequently sampled textures to L0/shared memory as a generic RAM
   optimization. On this discrete RTX laptop, GPU access over the system bus can
   damage frame time.

Never free or recycle a resource while a recorded command list or in-flight GPU
submission can still reference it. D3D12 resource lifetime and synchronization
are the application's responsibility.

## 5. Validation protocol and reporting rules

For each controlled comparison, hold constant:

- exact game build and save/scene;
- resolution, graphics settings, DLSS/FG settings, frame cap;
- pipeline state (disabled/unwarmed/warmed — record explicitly);
- shader and pipeline caches;
- duration and point at which measurement starts;
- background workload and power mode where practical.

Record at minimum:

- average FPS and frame-time median/p95/p99 (not average FPS alone);
- process working set and private commit;
- system physical RAM available and Windows commit headroom;
- dedicated VRAM use/budget and shared GPU memory use/budget;
- relevant subsystem byte counters and pressure transitions;
- visual correctness, missing textures/draws, crashes or device removal.

Do not compare results from different scenes or pipeline states as if controlled.
Do not interpret a lower working set as lower total memory use without checking
commit, driver/shared GPU memory, and the subsystem counters.

### Status labels for reports

- **CONFIRMED:** directly established by source, tool output, or an actual test.
- **PROBABLE / INFERENCE:** technically supported but not causally isolated.
- **UNVERIFIED:** not measured or independently checked.
- **UNKNOWN:** insufficient evidence.

Never claim tests passed merely because test code was added. If no CI/build result
exists, say that explicitly.

## 6. Current validation status and next action

Latest user-reported synthetic test before the latest patch:
- 🟢 Stable execution, approximately 15–18 FPS.
- 🔴 Texture flicker was present; visual correctness was not established.
- 🟡 Test was performed without pipelines.
- 🟠 Exact RAM/VRAM/commit and frame-time percentiles were not supplied.

Crash report after testing the default-on prelude patch:
- The supplied log excerpt contains Breakpad metadata/upload telemetry only.
- It does not include the exception code, fault address, crashing stack, or
  D3D12 device-removed reason. It cannot identify the crash cause.
- Temporal association with `5dcc048` is not proof of causality.

Latest implementation:
- 🟢 `0e92356` restores `VICTORY_PRELUDE_UPLOADS` to opt-in
  (`=1` enables; unset disables), reducing risk while the prelude path remains
  unvalidated on the target.
- 🟢 The same commit caps idle texture-staging retention at 30 seconds in
  healthy conditions. Existing RAM-pressure timeouts remain more aggressive
  (2/5/10 seconds). The existing four-frame idle test and `Arc` ownership
  check still protect recorded/in-flight list references.
- 🟢 `686ead7` adds a unit test for the 30 s cap and preservation of shorter
  pressure timeouts. The test has not been executed.
- 🟢 `2d1efe3` documents the crash evidence and memory trade-off.
- 🟠 No build, automated test, runtime visual validation, FPS comparison, or
  RAM measurement has been performed after these commits.

**Next action:** rebuild current `main` with `VICTORY_PRELUDE_UPLOADS` unset
and repeat the same pipeline-disabled scene. Check crash-free execution and
texture correctness first, then FPS and RAM. Do not enable the prelude path
again until the failure is isolated.

## 7. Documentation hierarchy

This is the primary AI handoff and execution-instructions document.

Read and maintain the focused records as needed:

- [RAM ↔ VRAM residency work](docs/ram-vram-residency.md) — detailed memory
  changes, policies, known behavior, validation and next memory work.
- [Architecture](docs/architecture.md) — crate boundaries and subsystem flow.
- [Findings](docs/findings.md) — historical profiling observations and experiments;
  check dates and hardware before treating any measurement as current.
- [Bug journal](docs/bug-journal.md) — chronological investigation notes; it may
  contain unrelated historical rigs and must not override the target-machine
  constraints in this file.

When documents conflict, use this order:

1. Current source code and current commit history for what is implemented.
2. This `GPT_INSTRUCTIONS.md` for scope, priorities, current status and workflow.
3. The relevant focused document for technical detail.
4. Historical findings/journals only as dated evidence, never as current-machine
   measurements unless explicitly validated again.

Every future session should update this file's HEAD, latest changes, validation
status and next action after meaningful repository changes.
