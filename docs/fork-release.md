# Fork release checklist

Update the fork README and the GitHub release notes together for each published runner. Leave the last known-good ZIP online for rollback.

- Identify the exact upstream version, fork commit, runner build ID and supported platforms. Distinguish fork changes, equivalent upstream fixes and retired experiments. Link each relevant issue or PR and credit the original work.
- List the tests actually run, their outcomes and limitations. Record hardware, driver, profile, resolution, frame generation and route for gameplay comparisons. Separate historical numbers, isolated benchmarks and measurements of the shipping binary.
- State which hardware, scenes, performance claims and visual fixes remain unverified. Include cache compatibility, save backup, setup and rollback steps. Laptop power changes are optional. Never imply that all Predators need them.
- Build from a clean checkout. Package the runner with a matching verified launcher and shader pack. Include the license, documentation, build ID and checksums. Exclude saves, settings, diagnostic captures, personal paths, game files and proprietary runtimes.
- Validate the extracted ZIP in a clean folder. Confirm the published asset digest, tag and links. Keep tools such as PreySense in separate releases.

## Windows build for v0.7.3-anon.1

The executable was compiled from commit [c303a4331f3c](https://github.com/Anon0ne/vodka/commit/c303a4331f3c514afea1076039ef9779a328f40e). The later documentation commit leaves the runner source unchanged. Use an x64 Windows Rust MSVC toolchain, C++ Build Tools, and the Windows SDK with DXC installed. Set DXC to the path of the SDK's x64 dxc.exe.

```powershell
$env:RUSTFLAGS = '-C target-cpu=x86-64-v3'
$env:CARGO_PROFILE_RELEASE_LTO = 'fat'
$env:CARGO_PROFILE_RELEASE_CODEGEN_UNITS = '1'
$env:VODKA_BUILD_ID = (git rev-parse --short=12 HEAD) + '-' + (Get-Date).ToUniversalTime().ToString('yyyyMMddHHmmss')
cargo build --release --locked -p larp --target x86_64-pc-windows-msvc
```

Use a fresh extraction of the upstream v0.7.3 Windows ZIP with SHA-256 `6fc2091e7f894448ae57934873c2848472aa63996b9678ff5eb25769fbb61047`. Replace only vodka.exe with the compiled runner. Keep the original README as UPSTREAM.md, add this fork's README and BUILD.txt, then verify all other payload entries against the source ZIP. Run the config smoke test without a game. Distinct build IDs mean separate builds need not have identical executable hashes.
