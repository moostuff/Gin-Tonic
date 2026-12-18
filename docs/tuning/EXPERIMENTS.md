# Opt-in experiments for 12 GB cards with 32 GB RAM

Branch `claude/experiment-12gb-optin`. With nothing set, the game behaves exactly as v0.7.7 does.
Every experiment below is off until you turn it on. None of them has been measured yet, so each one is a hypothesis.

Start from the `rtx-12gb-60fps` profile (README.md). Change ONE thing per comparison.
Take 3 or more complete runs per arm on the same route (fast-drive at 180 km/h plus a city route), in alternating order.
Compare p50/p95/p99 and hitches per minute at 50 and 100 ms, not just mean FPS (docs/development/performance.md).
A run that ends early or loses the device voids the comparison (lessons.md ENG-0001, ENG-0003).

## How to set a variable

These are user environment variables. The launcher passes unmanaged `LARP_*` variables through to the game.
Restart the launcher after setting or clearing one.

```powershell
[Environment]::SetEnvironmentVariable('LARP_DSTORAGE_STAGING_MB', '192', 'User')   # on
[Environment]::SetEnvironmentVariable('LARP_DSTORAGE_STAGING_MB', $null, 'User')   # off
```

None of the variables below changes the warm pipeline manifest's identity (`larp-gpu` `pipeline/manifest.rs`).
So turning one on or off does not cost a pipeline re-translation at startup.

## E1: DirectStorage staging (new on this branch)

`LARP_DSTORAGE_STAGING_MB=<MiB>` replaces the RAM-tier staging floor, which is 96 MiB on 20 GB or more of RAM. It is clamped to 32..1024.
Staging limits how many bytes of decompression and large reads are in flight at once, across the 12 DStorage workers.
Hypothesis: on 32 GB, 192 or 256 lets more of the 12 workers decode at once during fast driving, which means fewer texture-streaming hitches and faster loads.
Risk: more RAM in flight during bursts. Watch the F10 `LOW MEMORY` warning.
Look for `dstorage: staging floor from LARP_DSTORAGE_STAGING_MB` in the log to confirm it took effect.

## E2: kept mip ceiling (existing switch, new profile)

Import `rtx-12gb-60fps-kept1024.json`. It is the base profile plus a kept-mips limit of 1024 MB.
By default the ceiling is target/24, about 430 MB on a 12 GB card.
Kept textures are released streamed textures held on the card in case they are needed again. They are dropped first under memory pressure.
Hypothesis: fewer re-reads when you turn back or drive a loop.
Risk: less VRAM headroom. Watch the F10 `VRAM NEARLY FULL` warning.

## E3: decoded zlib working set (existing switch)

`LARP_INFLATE_CACHE_MB=1024`. The default is 512 MiB on 24 to 47 GB of RAM, and the code caps it at 2048.
Hypothesis: fewer repeated zlib decodes on revisits. Risk: about 0.5 GB more RAM.

## E4: DirectStorage worker count (existing switch, fixed on this branch)

`LARP_DSTORAGE_WORKERS=16`. The default is 12 on 25 to 32 GB of RAM.
Before this branch, setting this variable also discarded the warm pipeline manifest, which slowed the next startup. It is now treated as runtime-only.
Hypothesis: more parallel reads and decodes on 8C/16T. Risk: competing with the title's own threads, which can mean worse frame tails.

## Do not try

- `LARP_PIPELINE_WORKERS` above 8 on 32 GB: #244 ran out of RAM.
- `LARP_ASYNC_CLOSE`, `LARP_COPY_SLAB_BINS` and `LARP_CBV_SCRATCH_REUSE`: worse streaming tails (ENG-0004).
- Raising `LARP_DSTORAGE_CACHE_GB`: it is a disk budget with a 256 GiB default.

Report a winner only with matched runs and a visual check (frames plus a motion clip) against an unchanged control.
