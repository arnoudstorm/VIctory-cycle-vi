# Merge of laptop/onefile into main (2026-11-28): regression audit

`main` (Cycle VI, 42ae4dc) and `laptop/onefile` (upstream trustno1-coder/VIctory-NVIDIA
63b902f plus four laptop commits, dcfc836) split at a803c87. `main` had 173 commits
the branch did not have, and the branch had 1,257 that `main` did not. The upstream line
had already taken in its own versions of most of Cycle VI's subjects: ambient light, tiles,
in-place windows, lazy lists, prelude pooling, the pipeline book and `victory warm`, plane
composition, the keyboard stand-in pad and the translator fingerprint. In each of the 42
files with conflicts, the upstream (branch) side was taken. `main`'s changes that merged
without conflict were kept. After that, these were checked one by one:

Backups before the merge: `backup/main-before-merge-20261128` (42ae4dc) and
`backup/laptop-onefile-20261128` (dcfc836). Every dropped commit is still in history
there.

## Restored after the merge

| What | From | Why |
|---|---|---|
| 64-bit integer compares on their dwords (`v_cmp_{lt,le,gt,ge}_{i64,u64}`) | 9b8ab0b | AMD's D3D12 compiler orders shared-dword i64 compares wrongly (RX 9070, gfx1036); the test from `main` failed on the merge. Ported onto upstream's `src64` rules (literals of `_i64` sign-extended). |
| `VICTORY_PATCH=rva=bytes:expected` | f67d3c9 | Opt-in, self-contained; refuses unless the original bytes match. Loads unencrypted saves converted from other consoles. |
| `VICTORY_FOCUS_ON_START=1` | f69d42f | Opt-in normal foreground request for unattended test runs. |

## Removed on purpose (28 opt-in switches, all off by default in `main`)

| Switch | Commit | Purpose | Status / replacement |
|---|---|---|---|
| `VICTORY_FFX_BUILTIN` | 1272861 | Built-in upscaler answering the title's FidelityFX calls | Upstream rewrote `fidelityfx.rs` as an import interposer (the title's own FidelityFX runs; DLSS/FSR frame generation via `VICTORY_DLSS`, `VICTORY_FSR_FRAMEGEN`). Not compatible without a rewrite. The world is reached without it (3 of 3 paging-guard runs). |
| `VICTORY_FFX_FILTER`, `VICTORY_FFX_SHARPEN` | f8985e4 | Bicubic sharpened upscale for the built-in upscaler | Depends on `VICTORY_FFX_BUILTIN`. |
| `VICTORY_FFX_TEMPORAL` | 0a45499 | Temporal pass using the title's motion vectors | Depends on `VICTORY_FFX_BUILTIN`. |
| `VICTORY_AMBIENT_TINT`, `VICTORY_AMBIENT_FILE` | b7a122d | Tint / per-area file for Cycle VI's ambient floor | Upstream ambient (`VICTORY_AMBIENT`, `_AIR`, `_SHADE`, `_SPECULAR`, `_ONCE`). |
| `VICTORY_COMPILE_MIN_AVAIL_MB` | 103eecd | Hold driver compiles back on short physical RAM | `main`'s own 4cc56b8: "Neither gate is shown to help". Upstream keeps the commit-room gate (`VICTORY_COMPILE_HEADROOM_MB`); laptop profile uses `VICTORY_PIPELINE_WORKERS=2`. |
| `VICTORY_EARLY_MIN_AVAIL_MB` | 6e4807d | Pause early pipelines on short RAM | Same finding (4cc56b8). Replaced by `VICTORY_EARLY_PIPELINES=0` (laptop profile). |
| `VICTORY_WARM_MIN_AVAIL_MB` | 098c7c3 | RAM floor for `main`'s `victory warm` | Upstream has its own `victory warm`. |
| `VICTORY_ALIAS_GUARD` | be1ca82 | Guard other views of aliased textures | Test #41 (1cf16af): "the alias guard was the slowdown". Upstream: `VICTORY_ALIAS_COPY`. |
| `VICTORY_SHARE_WINDOWS` | a978399 | Buffer view slots share a covering window | E17: merging windows removed the device twice. |
| `VICTORY_TILED_WINDOWS` | 8b5c8bf | Windows backed by tiled resources | Upstream window code (`VICTORY_WINDOW_KB`, `_TAILS`, `VICTORY_WINDOWS_OWN`, `_BUILD`). |
| `VICTORY_SHARED_TILES` | 4e9052e | Windows over the same pages share pool tiles | Test #31: run stopped before it had work; upstream tiles.rs rewritten. |
| `VICTORY_MAPPED_GEOMETRY_WINDOWS`, `VICTORY_WINDOW_BACKING_FIXTURE` | 34d79c8 | Reuse mapped geometry views; test fixture | Measurement only (cacbb35: "without changing baseline selection"). `VICTORY_WINDOW_BACKING_LOG` kept. |
| `VICTORY_INPLACE_RUNS` | d745458 | Page-pool runs in place through a second view | E9: covers at most a tenth of asked memory. Upstream `VICTORY_INPLACE`, `_MB`, `_PROBE`. |
| `VICTORY_POOL_COMMIT` | 92c0f07 | Title page pool used in place | Upstream in-place path (`VICTORY_INPLACE`, `VICTORY_POOL_SMALL`). |
| `VICTORY_LAZY_LIST_OBJECTS` | 17a7dd9 | Defer unused list objects | Upstream `VICTORY_LAZY_LISTS` (laptop profile on). |
| `VICTORY_STAGING_MARK_ALL` | 4670d62 | Fallback to marking every staging buffer in flight | Upstream staging/texture queue code. |
| `VICTORY_DRAW_TEXTURE_BOUND` | b29cec7 | A draw leaves a title-filled texture waiting on short memory | Test #51 (849259d): engaged 90 times, did not bound memory. |
| `VICTORY_BACKGROUND_TEXTURE_RESERVE_MB` | 1fe219c | Background texture headroom | Upstream `VICTORY_TEXTURE_MIN_FREE_MB`, `_BUDGET_MB`, `_ROOM_PERCENT`. |
| `VICTORY_COPIED_READ_UNLOCK` | 063bd97 | Shorter mapping-guard scope for owned copies | Experiment; upstream texture.rs rewritten. |
| `VICTORY_REFRESH_INTERVALS` | 3a656f1 | Bounded disjoint refresh experiment | Upstream `VICTORY_REFRESH_AHEAD`, `_CHECK`, `_FRONT`. |
| `VICTORY_ALLOCATION_LOG` | 17a7dd9 | Startup memory samples (copystat) | `VICTORY_GPU_ALLOCATION_LOG`, `VICTORY_MEMORY_EVENTS`, `VICTORY_MEMORY_REGIONS` kept. |
| `VICTORY_INPUT_LOG` | 67ea323 | Keyboard merged into pad 0, pad logging | Upstream stand-in pad (keyboard by key position, F1 menu). |
| `VICTORY_SHADER_TRANSLATOR_FINGERPRINT` | 8f8f16f | Shader cache keyed by translator source | Upstream `build.rs` `VICTORY_TRANSLATOR` fingerprint. |

Kept from `main` without conflict: diagnostics memory events/regions, DirectStorage
scratch reuse (`VICTORY_DSTORAGE_REUSE`, opt-in), `VICTORY_NO_WATCHDOG`, the structurizer
memo cap, f32_to_half NaN/ties-to-even, the precompiled-pipeline slot notes, thin LTO with
one codegen unit for release builds, and `main`'s docs.

## Tests

`cargo test --workspace --release --no-fail-fast`: 1,131 passed, 2 failed, 51 ignored.
The two failures (`descriptor::host::tests::views_are_made_beside_the_heap_and_copied_in`,
`indirect::tests::host_list_records_held_runs`) fail the same way on upstream 63b902f and on
laptop/onefile, so they are not from the merge. Before the 64-bit compare fix was ported,
`emit::valu_tests::v_cmp_u64_and_i64_order_by_the_high_dword` failed too; it passes now.

## Laptop (Radeon 780M) settings in the merge

Every laptop/onefile source file is byte-identical in the merge except `host.rs` (the
restored `VICTORY_FOCUS_ON_START`). Still in place: the low-RAM profile in `play.rs`
(≤ 20 GB RAM: `VICTORY_BUFFERS_AHEAD=0`, `VICTORY_PIPELINE_WORKERS=2`,
`VICTORY_EARLY_PIPELINES=0`, lazy lists, evict shown, in-place, window 256 KiB, …), the
`VICTORY_EARLY_PIPELINES` switch in `pipeline/library.rs`, `LazyList::set_allocator`, and the
README run line. The paging-aware guard is part of the test harness, not of the source tree.

## Runtime comparison (Radeon 780M, 16 GB, paging-aware guard, settings from each exe)

D = this merge (release, SHA-256 050a5bc0…cef424); C = laptop/onefile f1c5abb. Run in the
order D, C, D, C. Round 27 left the title's account prompt ("Player A") unanswered: three of
the four runs waited on it for the whole 4 minutes, D and C alike (title screen: D 5.47-5.53
GB private, 1.20 GB GPU shared; C 5.50-5.52 GB, 1.20 GB). Round 28 answered it
(`VICTORY_KEYS=15:Enter,25:Enter,35:Enter`):

| Run | Private 20 s / 40 s / 60 s (GB) | World (> 500 draws) | Max draws | Peak private | End |
|---|---|---|---|---|---|
| D-1 | 5.45 / 5.86 / 7.38 | 88 s | 1,211 | 12.05 GB | device removed, 111 s |
| C-1 | 5.52 / 6.21 / 7.10 | 88 s | 3,444 | 13.92 GB | device removed, 105 s |
| D-2 | 5.81 / 6.17 / 6.60 | 77 s | 6,236 | 13.79 GB | device removed, 101 s |
| C-2 | 5.52 / 6.26 / 6.84 | not reached | 41 | 11.63 GB | out of memory, 101 s |

The memory reduction is the same in both builds (5.5-5.8 GB private at 20 s; upstream 63b902f
had 7.8-8.0 GB), and D reached the world in 2 of 2 runs (C 1 of 2). The end screenshots of
round 28 show blank frames at 0.5-0.8 fps for both builds while the system pages, so the
picture is not verified in this round for either one. The device loss in the world, with the
card's memory at its budget (~7.2-7.5 of 7.5 GB), happens with both builds; it was known
before the merge.
