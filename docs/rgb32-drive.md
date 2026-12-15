# RGB32 and indirect command test build

Compare 3c75966 with ec91779 on the v0.7.3 root binding branch. The early-list scheduling experiment stays separate. Use the same GPU power settings, warm cache, 2560 × 1600 DLSS Performance, eight workers, frame generation off and hardware-only DRED for both runs.

## What changed

- The baseline reported a null 12-byte buffer view at offset 66,176 about seven seconds into the drive. A view starting at 0 or 65,536 cannot represent that offset as a whole number of 12-byte elements. Two prefix lines let an alias reach the same physical bytes. The fed heap adds 128 KiB per heap using [#2256](https://github.com/skuza-oss/vodka/pull/2256). Loose windows reuse the existing slack following [#1615](https://github.com/skuza-oss/vodka/pull/1615). The original warning did not identify the backing type.
- At about 70 seconds the baseline dropped a single indirect mesh dispatch. Its recorded range passes validation. A repeat now logs a reason on the first drop per signature. All command checks remain in place. Release builds skip formatting unused pipeline mismatch details.
- Explicit 0, off, false and no values for LARP_D3D12_DRED no longer request full command markers. The reference run used hw, so this setting change cannot explain the previous frame times.

## Checks on Windows with an RTX 5070 Ti Laptop GPU

The GPU library suite passed 970 tests with 41 ignored. Three targeted D3D12 runs also passed. The mapped window test compared known bytes at five offsets. The fed heap test created the recorded view with direct mapping disabled and enabled. These checks do not establish visual correctness in game.

## Next drive

Repeat the same three-minute route after loading. Capture the entire process log since the warnings are rate limited. Compare the same locations and lighting, check for a repeat at offset 66,176 and record the reason for any dropped mesh command. Neither warning coincided with the six baseline hitches. No gameplay speedup or lighting repair has been measured yet.
