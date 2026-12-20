# Telegram Desktop build benchmark results

Status: partial. One successful AM5 common-settings run is available. The
repeat was stopped at the owner's request before it produced a result. There
is no median or per-machine comparison yet.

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

## Inputs for run 1

Telegram release archive SHA-256:

```text
cf941bdd8045bf5c40e885efa1b36efd803027a3c54e50f2cb6bf19fcd92fac0
```

PKGBUILD input hashes:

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
