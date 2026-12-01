# RAM ↔ VRAM residency work

## Scope and test machine

This work targets the Windows 11 laptop configuration used for the current
validation: Intel Core i9-13900HX and NVIDIA GeForce RTX 4070 Laptop GPU.
System RAM and dedicated VRAM are separate memory pools; shared GPU memory
(L0) is a fallback, not additional dedicated VRAM.

Do not carry over measurements or hardware assumptions from earlier rigs.
The current validation does not include a pipeline-warmup or precompiled
pipeline phase.

## Iteration 1 — bound the shared-memory texture fallback

Commits:
- `efef5732`: account for live L0-backed host textures and impose a soft cap.
- `2e9aa2ac`: extract and test the fallback-admission policy.
- `45250a48`, `5a7a48e6`: clarify the cap's soft-bound and accounting scope.

The L0 fallback is admitted only when:
- the fallback is enabled;
- host-memory pressure and critical commit pressure are absent;
- DXGI reports both local and shared-memory budgets;
- shared-memory use is below 75% of its budget; and
- live L0 texture bytes are below the soft ceiling.

The ceiling is:

`min(local_budget / 8, shared_budget / 4, 1 GiB)`

Live resource bytes are counted, not unused slack in pooled 16 MiB heaps.
One individual texture can cross the ceiling; subsequent L0 allocations
are refused. This is deliberately a soft admission limit, not a hard allocator
quota. L0 textures remain a correctness fallback and can be slower to sample
because the GPU accesses system memory over the bus.

The draw pass rechecks admission before each fallback allocation. L0-backed
resources are counted while alive and subtracted when their host texture is
dropped. Unit tests cover the budget calculation and pressure/missing-budget/
full-cache admission cases.

## Synthetic validation — iteration 1

**User-reported results (2026-11-30 to 2026-12-01):**
- The synthetic test remained stable, with approximately **15–18 FPS**.
- Texture flicker was observed; visual correctness is therefore **not yet
  achieved**.
- The tests were performed **without pipelines**.
- No exact RAM/VRAM/commit measurements or frame-time percentiles were supplied.

Assessment:
- Stability and the approximate FPS are useful user-reported observations,
  not a completed correctness validation.
- Texture flicker is a blocking correctness issue. Do not trade it for lower
  RAM use or treat stable execution as proof that texture uploads are correct.
- Pipeline warmup and runtime pipeline creation remain a separate validation
  phase; do not mix them with this pipeline-disabled result.

## Existing memory-management paths

The current code already has several independent mechanisms:
- `residency.rs` samples physical RAM and Windows commit headroom, throttles
  speculative texture work, and blocks staging-pool growth when commit is low.
- `draw.rs` caps texture staging per frame and reduces speculative prefetch
  when pressure is reported.
- `pool.rs` reclaims idle texture, staging, and L0 pool blocks; under pressure
  it reduces retained empty blocks.
- `host.rs` shortens retention for idle host objects and trims spare scratch
  chunks.
- `resource.rs` tracks the L0 texture fallback and lets go of L0 copies when
  local VRAM becomes available again.

These mechanisms do not make live game allocations disappear. They can only
throttle speculative work or release memory that is no longer referenced and
safe to reclaim. A high process/system RAM reading therefore needs to be
separated into live title memory, staging buffers, shadow/mirror storage,
scratch allocations, pooled slack, and driver-managed shared memory before
choosing a more aggressive policy.

## Iteration 2 — proactive host-memory pressure response

Commits:
- `56246564`: make pressure thresholds proportional to installed RAM.
- `7913bd97`: scale commit thresholds against the Windows commit limit,
  independently of physical RAM.
- `54ed1b2b`: reduce idle host-cache retention to two seconds while pressure
  is active.

The pressure signal now enters when either available physical RAM or available
commit headroom falls below 15% of its corresponding total, subject to
absolute floors (3 GiB physical, 4 GiB commit). It clears only after both
headrooms recover to 20% or their absolute floors (5 GiB physical, 6 GiB
commit). This preserves hysteresis while scaling to the actual machine and
page-file configuration.

While pressure is active, the existing once-per-second sweep now treats idle
host caches as reclaimable after two seconds, even when free RAM remains above
the previous fixed 4 GiB band. Existing pool trimming and speculative upload
throttling continue to apply. The pressure-transition log also reports the
process working set and private committed bytes, plus live L0 texture bytes
alongside staging, shadow/mirror, scratch, and title-filled GPU texture
counters. This separates total-system pressure from the process's own footprint.

Unit tests were added for 16, 32, and 64 GiB physical/commit configurations,
independent physical-versus-commit pressure, hysteresis, and cache retention.
They are committed but have **not yet been executed in the user's environment**.

This is a policy improvement, not proof that total RAM use will fall by a
specific amount. Live title allocations and driver-owned allocations cannot
be reclaimed by the idle-cache sweep.

## Performance audit — pressure-triggered cache churn

Source audit found a concrete high-risk interaction in the previous pressure
policy:

- `residency::refresh` enters global pressure when either physical RAM
  or Windows commit headroom falls below 15% of its total (subject to floors).
- `host::ram_idle_for` previously converted *every* pressure state into
  a 2-second idle timeout, regardless of how much headroom remained.
- `texture::let_go_idle` uses that timeout to drop staging buffers. These
  buffers can be as large as the source textures; the source documents 2,246
  retained staging buffers totaling 2.1 GB. Recreating one requires allocating
  staging memory, detiling the texture and uploading it again.
- `shadow::let_go_idle` uses the same timeout for reusable host copies
  of title-memory windows. Dropping them can force later copies and refreshes.

This creates a credible RAM-versus-frame-time failure mode: a relative pressure
signal can evict large, expensive-to-rebuild caches after only two seconds,
even when the machine still has several GiB of headroom. The code's own
comments document the 2.1 GB staging footprint and the re-detile/re-upload
cost. This is a source-level causal hypothesis, not yet a measured attribution
for the reported 17-to-6 FPS regression.

### Corrective change

Commit: `1c2f0980` — `fix(memory): avoid premature cache churn under pressure`.

Pressure now applies severity-aware retention:
- less than 2 GiB effective headroom: 2 seconds;
- 2–4 GiB: 5 seconds;
- 4 GiB or more, including relative pressure on larger machines: 10 seconds.

This preserves aggressive reclamation for critical headroom while preventing
the 15% pressure threshold alone from turning every cache older than two
seconds into a rebuild candidate. Speculative upload throttling, critical
commit handling, L0 admission blocking, spare-scratch trimming, and safe
GPU-retirement rules remain unchanged.

The policy tests were updated for all three pressure severities and missing
headroom. They are committed but have **not been executed here**. No build,
runtime test, FPS measurement, or memory benchmark has been claimed.

## Texture upload prelude — opt-in pending target validation

Commit `5dcc0483` introduced the submission-prelude upload path, ported from
Belobug/VIctory-Belobug-AMD. It refreshes staging at submission and places a
copy before the list that samples the texture, addressing a documented
one-frame stale-content ordering case.

The path was briefly made default-on in `5dcc0483`. The user subsequently
reported a crash after testing that patch. The supplied excerpt contains only
Breakpad upload telemetry, not the exception, fault address, D3D12 device
removal reason, or crashing stack. It reports the game's Xbox Series S target
metadata and memory telemetry, but does not establish a cause. Temporal
association is not proof that the prelude caused the crash.

Commit `0e923566` restores the conservative behavior: prelude uploads are
disabled unless `VICTORY_PRELUDE_UPLOADS=1` is explicitly set. The path remains
available for isolated validation; it is not the default until the crash is
explained and the target confirms stability. The one-time claim unit test
remains source-only and has not been executed here.

## RAM optimization — bounded idle texture staging retention

Commit `0e923566` also caps the idle-retention timeout for texture staging
buffers at **30 seconds**. The existing global RAM policy remains authoritative
when more aggressive reclamation is needed: its 2/5/10-second pressure bands
are preserved. The staging sweep still requires the texture to have been idle
for at least four frames and checks `Arc::strong_count` before removing it
from the staging map. A recorded list or in-flight owner therefore continues
to hold the staging object and its pool piece; this change does not manually
free GPU resources or recycle memory still referenced by a list.

Rationale: staging is a full CPU-side copy of texture contents, not merely
small metadata. Source comments document 2,246 idle staging buffers totaling
about 2.1 GB in a prior run. Capping the healthy-state five-minute retention
to 30 seconds allows long-idle textures to release that backing sooner while
retaining a short reuse window for recently sampled textures. If sampled again
after reclamation, the staging buffer must be recreated and detiled/uploaded;
that is the explicit memory-versus-rebuild trade-off.

A unit test covers the timeout cap while preserving shorter pressure
timeouts; it is committed but has not been executed here. This is a bounded
cache policy, not proof of a specific RAM reduction or FPS outcome. No runtime
benchmark or build has been run here. Validate visual correctness, average and
percentile frame times, and RAM under the same pipeline-disabled scene before
further shortening the timeout.

## Next optimization — identify and bound live RAM consumers

The next step is to use the pressure-transition telemetry and targeted counters
to distinguish live title memory from staging, shadow/mirror storage, scratch,
pooled slack, and driver-managed shared memory. Only after that breakdown
should a hard cap or eviction policy be added; reclaiming live resources
without proving their command-list lifetime would risk corruption or device
loss.

Preserve the following invariants:
- never release resources still referenced by a recorded or in-flight command
  list;
- never evict live title resources just to improve a memory counter;
- keep required uploads and one-shot bakes correct; throttle speculative
  prefetch first;
- do not mistake shared GPU memory for dedicated VRAM;
- avoid rapid evict/recreate loops that trade RAM usage for frame-time spikes.

The next validation should record physical free RAM, available commit,
staging bytes, scratch bytes, shadow/mirror bytes, L0 live bytes, and the
pressure transitions. Keep pipeline-disabled results separate from any later
pipeline-enabled run.
