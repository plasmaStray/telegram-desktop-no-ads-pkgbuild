# Telegram Desktop build benchmark plan

Status: partial; one successful common N=4 run is recorded in
`BENCHMARK_RESULTS.md`. A second run was stopped at the owner's request, so no
median or comparison is available yet.

## Baseline candidate

- Repository branch: `custom_patch`
- Baseline commit: `3f8302f73b39a90fae08c4eec87bd00a114a7d36`
- Package version: `telegram-desktop-no-ads 7.5.2-2`
- The baseline commit is the same on both machines. It does not establish that
  their build inputs are identical.

Before a run, prepare a fresh source snapshot from this baseline and record a
manifest of the PKGBUILD, patches, all resolved source revisions or archive
hashes, and build configuration. Do not reuse the existing source or build
trees. In particular, record the resolved revisions for sources not pinned to
a commit in the PKGBUILD. Keep build artifacts out of the manifest.

## Scenarios

### Common settings

- Use `CMAKE_BUILD_PARALLEL_LEVEL=4` and `CARGO_BUILD_JOBS=4` on both machines.
- Keep the baseline LTO configuration unchanged. The PKGBUILD currently adds
  `-flto=1 -flto-partition=balanced --param=lto-partitions=8
  -Wl,--no-keep-memory` to the main Telegram link when LTO is enabled. Record
  effective flags for each build phase; do not assume the main-link cap applies
  to every CMake or Cargo phase.
- Match compiler, CMake, Ninja, Cargo/Rust and other relevant tool versions.
- Do not add a cgroup memory cap to this scenario. Start only from an idle
  system and record available memory and swap state because swap setups differ.

### Per-machine settings

- First candidate: `CMAKE_BUILD_PARALLEL_LEVEL=6` and `CARGO_BUILD_JOBS=6`,
  retaining the baseline LTO settings.
- Consider `N=8` only after a successful `N=6` run with clear memory headroom.
- These are candidates, not proven optima. Select the final per-machine
  setting from successful measurements and peak-memory data.

## Run protocol

- Use a new, empty build tree for every run and disable/verify the absence of
  ccache or another compiler cache.
- Measure elapsed wall time in seconds with `/usr/bin/time -v`. Keep source
  download/preparation outside the compile timer and record it separately if
  measured.
- Record baseline and source-manifest hashes, effective tool versions and
  flags, jobs, LTO settings, exit status, peak memory, and machine load state.
- Run two successful repetitions per scenario. Report both times and their
  median. If the range relative to the median is over 5%, run a third and
  report the median of all successful repetitions.
- Mark an OOM or other failed run invalid, retaining a scrubbed summary of its
  cause and status. Discard its build tree; the next attempt starts clean with
  safer parameters. Never reuse partial artifacts.

## Publication

Keep the method and scrubbed results on `bench/docs`. Review all content before
publishing to the public fork. Do not publish raw logs, local paths, host
identifiers, or other sensitive information. If a PKGBUILD change proves
necessary, use separate `bench/pkgbuild-pc` and `bench/pkgbuild-am5` branches
from the same baseline with only the minimum machine-specific changes, and
record each diff and the effective flags.

## Approval gate

Do not run a build or pilot until Dmitry explicitly authorizes builds in the
Buzz channel.
