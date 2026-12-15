# VODKA for Windows · Anon0ne’s testing fork

[Download the Windows build](https://github.com/Anon0ne/vodka/releases/latest) · [How to report results](#help-test-the-next-release) · [Upstream VODKA](https://github.com/skuza-oss/vodka)

This fork tests small changes to [skuza’s VODKA](https://github.com/skuza-oss/vodka), built on LARP. The goal is **60 rendered frames per second** with fewer stalls when driving. A 60 FPS cap gives the game 16.67 ms per frame. We report generated frames separately. We haven't demonstrated sustained 60 FPS on our laptop.

## 0.7.5 RTX test branch

This branch builds on upstream 926b76cb. The release link above still points to the published package. The 0.7.5 runner here is a source test build.

- Carries the descriptor refusal, streamed mip iteration and NVIDIA profile changes described below. Keeps up to four root constants inline. The previous table lock batching patch is unnecessary because this version records directly into the worker's state.
- Uses the fed heap placement from [Vodka #2256](https://github.com/skuza-oss/vodka/pull/2256) and adapts the loose window approach from [#1615](https://github.com/skuza-oss/vodka/pull/1615) for RGB32 buffer views. Test the same lighting and texture locations again before drawing visual conclusions.
- Reports the first indirect drop reason per signature, respects explicit DRED off settings and separates mip store attempts, trims and budget queries in fine Tracy traces. Early list scheduling stays on its own branch.
- Shortens a missing runtime hint to fit F10. Tests now cover the existing texture worker policy at 16, 17 and 24 logical processors and an explicit override. The default worker counts are unchanged.

Windows validation at 7f3dc694 on an RTX 5070 Ti Laptop GPU passed 1,065 GPU tests and 432 HLE tests. The normal runs skipped 41 and 4 tests respectively. Three additional D3D12 runs passed for mapped windows and both fed heap modes. The GPU diagnostics build check passed. Gameplay FPS, image quality and behavior on other hardware still need testing.

## Windows setup

1. **Protect your saves.** Close the game and launcher. Run `.\vodka.exe config` in your existing installation and copy the entire reported `data` folder to a safe location. Check that the copy contains your save manifests and settings. A portable installation may use a different path from the Windows default of `%LOCALAPPDATA%\larp\data`.
2. On the [release page](https://github.com/Anon0ne/vodka/releases/latest), download the **Windows ZIP** and `SHA256SUMS.txt` from the same release. The automatically generated GitHub source archives contain no compiled runner. PreySense is a separate optional utility.
3. In PowerShell, run `Get-FileHash .\vodka-win64.zip -Algorithm SHA256` and compare the entire digest to the published value. Extract into a new writable folder outside the game directory. Keep the old installation for rollback.
4. Open `vodka-launcher.exe` next to `vodka.exe`. Select your own compatible game folder and install the required components under **Runtimes**. Windows 10/11 x64, an x86-64-v3 CPU and a compatible Direct3D 12 GPU are required. See [upstream requirements](https://github.com/skuza-oss/vodka/blob/v0.7.3/README.md#requirements). No game, saves, shader cache or personal configuration ships here.
5. Check the launcher's data and cache paths before playing. Run `.\vodka.exe config` in the new folder too. To test with isolated saves, copy your backed-up data into a separate data folder and select it in the launcher. Confirm the expected slot and progress before saving. Keep one active copy of your progress and back it up before switching back.
6. Keep your cache. Coming from v0.6.3, expect a long first start because [v0.7.2 changed the shader format](https://github.com/skuza-oss/vodka/releases/tag/v0.7.2). Let pipeline preparation finish before comparing runs. A new folder with a different cache path can also cause a cold start.
7. **Use this fork’s Releases page for updates.** The bundled launcher is upstream’s unmodified v0.7.3 launcher. Its updater may replace the patched runner with an upstream build. For rollback, reopen the previous installation with the intended data path.

## What changed in v0.7.3-anon.1

The Windows package pairs a custom `vodka.exe` with the launcher, shaders, scripts and licenses from the verified [upstream v0.7.3 Windows ZIP](https://github.com/skuza-oss/vodka/releases/tag/v0.7.3).

| Change | Evidence | Still needs testing |
| --- | --- | --- |
| [Return a refused descriptor to the correct batch](https://github.com/skuza-oss/vodka/pull/2453) | An optimized reproduction changed an exhausted range from `13..13` to `41..13` before the fix. Repeated refusals now leave it intact and the borrowed slots reusable. | Check for bad textures in busy scenes. No specific screenshot has been linked to this bug. |
| [Avoid a temporary list on streamed mip changes](https://github.com/skuza-oss/vodka/pull/2454) | The retained levels matched in 99,144 range combinations. Median enumeration time fell from 55.38 to 8.14 ms per 500,000 iterations in an isolated optimized Rust benchmark. | Compare frame times and texture detail during fast driving. These numbers do not measure FPS. |
| NVIDIA profile handling | The runner checks the executable path, then the filename if the path was absent. It preserves existing setting values. The fork's target raw value for setting `0x001ABC0F` is `0x80000000`, labeled 2048 MiB in our local tooling. | Verify profile lookup on other drivers and installations. The raw value alone cannot confirm actual driver allocation. A mismatched existing setting can still produce a warning. |

**Combined Windows checks.** The GPU, HLE and ultrawide library suites passed 1,406 tests with 43 ignored. The optimized runner still needs a matched drive against stock v0.7.3. The packaged launcher is unchanged. Its NVIDIA status wording can differ from the runner’s raw-value check. Leave working profiles alone if you are unsure.

### Earlier work already in the base

- [Our descriptor snapshot work, #664](https://github.com/skuza-oss/vodka/pull/664#issuecomment-7647119538) was incorporated in v0.6.2. Persistent descriptor rebuilds skip unnecessary snapshots.
- [Our 40 FPS report and patch, #1073](https://github.com/skuza-oss/vodka/pull/1073#issuecomment-7684641545) covered display settings reverting to a 60 Hz clock. Upstream implemented the equivalent behavior in v0.7.1. Neither patch needs to be applied twice.
- The upstream window-close handling covers our earlier shutdown test path. The nightclub lighting correction, background mip work and upload scheduling in this build come from upstream. Older experimental workers are not layered on top of them. This release uses the normal optimized runner without Tracy instrumentation.

## Reproduce our baseline

Use **Series S, 2560×1600 output, DLSS Balanced, frame generation off, 60 FPS cap** on comparable hardware. Our reference configuration also used ray reconstruction on, low local and directional ray-traced shadows, and VRS off. Use a supported output size on other displays and record it. DLSS Balanced renders below output resolution.

Warm the cache, load the same save, and drive the same route for 60 seconds. Repeat at least twice on each build, alternating order. Keep the GPU driver, fan mode, power limits and background workload fixed. Record rendered FPS, median and 95th/99th percentile frame time, stalls over 100 ms, peak VRAM, temperatures and power-limit flags. Change one setting per comparison. Compare a fixed view of nightclub fog, bright doorways, outdoor shadows and reflective floors for visual regressions.

**Historical baseline only.** A December 11 trace on an earlier RTX test build measured 28.72 rendered FPS across 1,726 intervals, with a 34.50 ms median and 41.04 ms 95th percentile. The longest interval was about 117.6 ms. This is not a result for the new ZIP.

### Acer Predator power settings are optional

**Not every Predator laptop needs power reductions. Start with the manufacturer’s defaults.** This fork does not install PreySense or change CPU or GPU power limits.

On one Predator PHN16-73 with a Core Ultra 9 275HX and RTX 5070 Ti Laptop GPU, we noticed less apparent throttling at PL1 45 W, PL2 55 W and a 75 W GPU target. That observation still needs matched logs. Reducing power can lower FPS.

A separate 60-second run averaged 69.1 W with a 70 W enforced GPU limit reported separately. All 169 samples showed GPU power limiting and none flagged GPU thermal slowdown. That capture cannot establish CPU throttling or validate the 75 W setup. [Optional PreySense notes and attribution](https://github.com/Anon0ne/vodka/releases/tag/tools-preysense-v3.4.1).

## Help test the next release

We need results on other RTX laptops, desktop NVIDIA cards, AMD hardware, lower-VRAM GPUs, ultrawide displays and Series X mode. Include the exact build, CPU, GPU and VRAM, driver, Windows version, output and render resolution, upscaler, frame generation, scene and repeatable steps. Include both good and bad runs. Redact usernames and paths from logs. Never upload game files or saves. For upstream reports, reproduce on the official build first.

[Release checklist](https://github.com/Anon0ne/vodka/blob/main/docs/fork-release.md) · [Upstream documentation and contributors](UPSTREAM.md) · [License](LICENSE)
