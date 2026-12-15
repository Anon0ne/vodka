# Testing deferred command recording on Windows

The test runner uses the v0.7.3-anon.1 code and shader pack with two CPU changes at `ec91779`. The regular release remains available for comparison. The test branch has no changes to GPU clocks, shader output, the save format, or the pipeline cache format.

## Changes

- Record up to four root constant words in the existing 24-byte x64 root entry. Larger payloads use a vector and keep their storage on subsequent writes. Preserve partial writes, zero-filled gaps and the logical length.
- Acquire the draw state lock once for consecutive table and root view bindings on the deferred path. Replay each binding in order. Stop at a different operation, a chunk boundary, or before the next 64-call abandonment check. This targets the v0.7.3 implementation. Upstream v0.7.5 has a different state access path.

## Evidence before gameplay validation

The GPU library suite passed 967 tests on Windows x64 with 39 ignored. The diagnostics feature passed cargo check. The root tests compare against vector behavior for 729 combinations of initial length, offset and write length. An optimized standalone test of the extracted setters counted 100,000 allocations for 100,000 fresh four-word bindings before the change and zero after. Reusing an existing four-word binding dropped from one allocation to zero for the whole run. Fresh writes beyond four words still allocate.

In a separate synthetic timing run with the system allocator, fresh four-word writes went from 25.43 to 2.14 ns per write. Reusing a four-word slot went from 1.64 to 2.23 ns. The test used 11 measured passes of 100,000 writes with a build running concurrently. The game uses a different allocator. The frequency of fresh versus reused slots in gameplay still needs measurement.

An order check used seven synthetic streams of 100,000 commands each with bind runs from 1 to 1,000. In the four-bind case the decoder grouped 80,000 bindings into 20,938 lock scopes. Isolated bindings had no reduction. These are synthetic counts. No FPS improvement has been measured for this patch.

## Same-route comparison

1. Back up the complete data directory with the game closed. Keep the existing game files, driver, shader pack, cache directory and save slot.
2. Use the same 2560 x 1600 output, DLSS Performance (0.50), frame generation off, eight translation workers and 60 FPS cap. Verify the NVIDIA shader heap for the runner filename. Keep the laptop power and fan profile fixed and let temperatures settle.
3. Drive the same three-minute route after loading. Compare samples with at least 5,000 draws per frame, separating low-draw menus and transitions. Compare similar draw counts and check for different thermal conditions. Watch for missing geometry, broken lighting and crashes.
4. Compare hitches per minute, time waiting on command translation and FPS. Repeat in reverse order before attributing any change to the code. If a regression appears, switch back to the original runner and isolate the two changes.

The unpatched RTX 5070 Ti Laptop GPU Performance run averaged 28.65 FPS across 161 busy samples. It logged 18 busy frames at or above 65 ms, including 15 with more than 20 ms of deferred translation wait. This is a baseline for one laptop and route.
