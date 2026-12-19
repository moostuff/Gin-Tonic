# Tuning for a 12 GB RTX card at 60 FPS

`rtx-12gb-60fps.json` is a launcher profile (Profiles > Import). It imports as "RTX 12 GB 60 FPS".
It sets the cheaper choices for each GPU-heavy control and leaves frame generation off:

| Control | Value | Why |
|---|---|---|
| Frame-rate cap | 60 | The title also sets its game-clock step from this cap |
| Console | Series S | Resolution Auto follows your display up to 2560x1440 (0.8.1). DLSS Quality renders at 2/3 of that: 1707x960 on a 1440p display, 1280x720 on 1080p |
| DLSS preset | K | The launcher already advises K over the heavier M and L presets |
| Ray Reconstruction, Neural Rendering, Frame Warp | off | Experimental, with their own GPU and VRAM cost |
| Frame generation | off | Base frames only |
| Reflex | on | Lower latency, no change to frame rate |

Importing it resets the other launch options to their defaults. Local fields such as DLC entitlements and language are kept.

`launcher/src-tauri/src/profiles.rs` has a test, `shipped_rtx_12gb_profile_imports_and_fits_a_12_gb_card`.
It imports the file through the launcher's real import path and checks it against the launcher's VRAM model for an RTX 5070 (12227 MiB).
That model gives a "fits" verdict for 12 GB in every combination checked, Series X at 4K with all experimental features included.

## What the runtime already chooses on 12 GB and 8C/16T, 32 GB

- No streaming category clamp and full-size heaps. Both cutoffs are below 10 GiB (`larp-gpu` `pager.rs`, `heaps.rs`).
- 8 recording threads, the maximum (`apps/larp/src/subrender.rs`).
- 12 DStorage workers, a 96 MiB staging buffer and a 512 MiB zlib working set (`larp-hle` `dstorage.rs`, `inflate_cache.rs`).
- At most 8 pipeline compile workers on 32 GB. This is a RAM guard (#239, #244), so do not raise `LARP_PIPELINE_WORKERS`.
- The adapter is picked with `DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE`, so an enabled CPU iGPU is not chosen.

## Optional, unmeasured

- `LARP_INFLATE_CACHE_MB=1024` keeps more decoded zlib data in RAM for revisits. The code caps it at 2048.
- `LARP_DSTORAGE_CACHE_GB` is a disk budget (256 GiB by default), not a RAM setting. Leave it unset.
- The ENG-0004 opt-ins (`LARP_ASYNC_CLOSE`, `LARP_COPY_SLAB_BINS`, `LARP_CBV_SCRATCH_REUSE`) lost on streaming tails. Keep them off.

If FPS stays under 60 with this profile, read the F10 overlay.
`VRAM NEARLY FULL` or `PREPARING PIPELINES` there points away from settings cost.
A frame rate that does not change between Series S Quality and Performance points to the CPU side of the translation.
If a 1440p display leaves you GPU-bound, set Resolution to 1920x1080 or DLSS to Balanced before changing anything else.
Compare changes with matched runs (docs/development/performance.md).
