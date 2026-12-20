# Telegram Desktop build benchmark results

Status: three successful AM5 common-settings runs are available. Their median
is recorded below. No per-machine comparison is available yet.

## AM5 common settings, run 1

- Baseline: `custom_patch` commit
  `3f8302f73b39a90fae08c4eec87bd00a114a7d36`
- Package: `telegram-desktop-no-ads 7.5.2-2`
- CPU: AMD Ryzen 5 7400F, 6 cores / 12 threads
- Jobs: CMake 4; Cargo 4
- Result: success, exit status 0; package built, not installed
- Measured elapsed time: 5230.781 seconds
- Sampled peak RSS of the build process tree: 23,181,456 KiB (about 22.1 GiB)
- Sampled peak RSS of one process: 16,086,276 KiB (about 15.3 GiB)
- Start state: 27,331,172 KiB MemAvailable; 8,388,604 KiB SwapFree
- Compiler/toolchain: GCC 16.2.1, CMake 4.5.1, Ninja 1.13.2,
  Rust/Cargo 1.100.1
- ccache disabled with `CCACHE_DISABLE=1`; no compiler cache wrapper was
  present. The system makepkg LTO option and baseline LTO linker flags were
  retained.
- Source download, extraction and `prepare()` completed before the timer.
  The timed command was `makepkg -se -e --noconfirm` with the job environment
  above.

The host did not have `/usr/bin/time`. Elapsed time and RSS were measured by a
local process-tree sampler polling `/proc` every 100 ms. Treat these numbers as
preliminary: the peak is sampled, and the monitor adds some process overhead.
Raw logs and package artifacts remain local and are not published.

## AM5 common settings, run 2

Stopped by the owner at about 17:44 local time on 2026-12-20, during the Rust
build phase. The run did not reach the Telegram C++ build and has no benchmark
time or memory result. It must start from a fresh build tree when resumed.

## AM5 common settings, run 3

- Baseline and package inputs: same as run 1; fresh build tree and source
  extraction, with floating nested revisions pinned to the recorded run 1
  revisions.
- Jobs: CMake 4; Cargo 4; LTO settings unchanged.
- Result: success, exit status 0; package built, not installed
- Measured elapsed time: 4032.539 seconds
- Sampled peak RSS of the build process tree: 23,186,804 KiB (about 22.1 GiB)
- Sampled peak RSS of one process: 16,090,880 KiB (about 15.3 GiB)
- Start state: 26,484,576 KiB MemAvailable; 8,388,604 KiB SwapFree

## AM5 common settings, run 4

- Baseline and package inputs: same as run 1; fresh build tree and source
  extraction, with floating nested revisions pinned to the recorded run 1
  revisions.
- Jobs: CMake 4; Cargo 4; LTO settings unchanged.
- Result: success, exit status 0; package built, not installed
- Measured elapsed time: 4013.256 seconds
- Sampled peak RSS of the build process tree: 23,171,708 KiB (about 22.1 GiB)
- Sampled peak RSS of one process: 16,076,000 KiB (about 15.3 GiB)
- Start state: 26,630,584 KiB MemAvailable; 8,089,232 KiB SwapFree;
  load average 0.86, 1.02, 1.52

## Summary

Successful elapsed times: 5230.781, 4032.539, and 4013.256 seconds.
The median is 4032.539 seconds (67.2 minutes). The range is 1217.525 seconds,
or 30.2% of the median, so the repetitions show substantial variation. The
three-run protocol is complete; investigate run conditions before treating
this as a stable estimate. These AM5 numbers alone do not compare machine
performance.

## Inputs for run 1

Telegram release archive SHA-256:

```text
cf941bdd8045bf5c40e885efa1b36efd803027a3c54e50f2cb6bf19fcd92fac0
```

PKGBUILD input hashes for run 1:

```text
e3265a7c2ab16532b91031c14bb38ba4791f7fdbebb72040e5f665ba8e98976e  PKGBUILD
3495933b6afca2e6bdefde9c24cef3ed1b9e42c1805a2a968cad0c84fde046c1  remove-ads.patch
9c4e9d9a3eea9e0032a4126f289076f8bd3b6b7b350132061c8becbc21a5b228  tdesktop-rust.lib.rs
```

Resolved git revisions:

```text
td         d18edaa2992e9caf2968d44b5fb8bec52ebd1e66
tg_owt     3c0cd50d09e268004a9b83702692760da415e3e4
libyuv     a04e4f87fbf40405707b1d0ae9fcba8fc93f7856
sframe     6a37f061f4eda0c6594c91ecf99b5ff498c8c124
tlottie    92df98dc209bc39b1e567ec74a8c86a0af5239de
wallet-engine e59e0d89d7ee90c388bf36e3334c5b276f396697
tinyasr    e034289132667fa8e87dd8d474a4dc59d447b2dc
tinylid    dc720ee2289ff0cbf5959a888294be1b928ac072
tmath      07d318749f99f6fb876d94191fb816595eb32eb3
tmarkdown  dd7cf4866be733acc1e22becc257143f4720c198
```

Runs 3 and 4 used the same pinned `PKGBUILD`, patch and Rust shim inputs:

```text
43e7090b3e5b064035ff0206f2a3ae8bbd3362e5370c9b25b2f2d28903e89cdf  PKGBUILD
3495933b6afca2e6bdefde9c24cef3ed1b9e42c1805a2a968cad0c84fde046c1  remove-ads.patch
9c4e9d9a3eea9e0032a4126f289076f8bd3b6b7b350132061c8becbc21a5b228  tdesktop-rust.lib.rs
```
