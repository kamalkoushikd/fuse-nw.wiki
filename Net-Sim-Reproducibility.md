# Reproducibility

Everything needed to rerun this benchmark and check the numbers
independently: exact environment, exact build configuration, exact
commands, and where the raw data lives.

## Environment this benchmark ran on

| | |
|---|---|
| CPU | Intel Xeon W-1290P @ 3.70GHz, 10 cores / 20 threads, 1 socket |
| RAM | 62 GiB |
| OS | Fedora Linux 44 |
| Kernel | 7.2.4-200.fc44.x86_64 |
| podman | 5.8.4 |
| curl | 8.18.0 (libcurl/8.18.0, OpenSSL 3.5.8, ngtcp2/1.22.1, nghttp3/1.18.0 - HTTP/3 feature compiled in) |
| caddy | v2.10.2 (Fedora package) |
| GCC | 16.2.1 20260819 (Red Hat 16.2.1-2) |
| wolfSSL | linked as `libwolfssl.so.45` (confirmed via `ldd` on the built binaries) |

**On quic-go** (caddy's underlying QUIC implementation): not independently
version-pinned or source-audited. Caddy reports `v2.10.2`; the embedded
`quic-go` version wasn't extractable from the stripped binary by inspection.
Unlike fuse (below), quic-go's congestion control was treated as a black
box, consistent with this comparison's framing - "tuned custom protocol vs.
off-the-shelf general-purpose implementation," not an apples-to-apples
implementation-internals comparison.

## fuse build configuration

Built via `cmake --build --preset default`. Ground truth from
`build/CMakeCache.txt`, not just the preset name:

```
CMAKE_BUILD_TYPE:STRING=RelWithDebInfo
CMAKE_CXX_FLAGS_RELWITHDEBINFO:STRING=-O2 -g -DNDEBUG
```

`-O2`, optimizations on, debug symbols retained, assertions compiled out
(`NDEBUG`). Not a `-O3 Release` build and not a `Debug` build - worth
knowing if you rerun this and get different numbers on a different build
type.

## Exact commands to reproduce

```sh
# 1. Build fuse (from the repo root)
cmake --build --preset default

# 2. Run both protocols N times each (100 by default) - ONE password
#    prompt for the whole sweep (see Design Decisions #3, #12), then
#    unattended. 10-30+ minutes depending on the machine.
scripts/net-sim/benchmark.sh 100

# 3. Generate figures + stats (needs matplotlib/numpy/scipy)
python3 scripts/net-sim/plot-benchmark.py \
  scripts/net-sim/.cache/logs/benchmark.csv \
  scripts/net-sim/.cache/logs/plots
```

Everything in step 2 and 3 is deterministic given the same inputs *except*
the actual network/timing measurements themselves, which will vary by
machine, load, and podman/kernel version - that's the entire point of
running it as a distribution (N=100) rather than a single number.

## Raw data

The exact CSV behind every number and figure on the
[Benchmark Results](Net-Sim-Benchmark-Results) page:
[`benchmark.csv`](benchmark.csv) (201 lines: header + 100 fuse rows + 100
QUIC rows; columns: `run,protocol,bytes,seconds,mbps,retransmits,sha_match`).
Re-derive any statistic from it independently, or feed it into your own
analysis instead of trusting `plot-benchmark.py`'s. Full-precision output of
that script: [`stats.md`](stats.md).

Vector PDFs of all 7 figures (for direct inclusion in a paper, not just the
PNGs embedded on the wiki) are generated alongside the PNGs by
`plot-benchmark.py` in your own checkout - not re-hosted here since they're
regenerated binaries, not hand-authored content.

## What's *not* reproducible from this alone

- **Single machine, single session.** All 200 runs happened back to back on
  one host in one sitting. No multi-host, multi-kernel-version, or
  multi-day reproduction has been done. See
  [Benchmark Results: Threats to Validity](Net-Sim-Benchmark-Results#threats-to-validity).
- **Run order was sequential, not interleaved or randomized**: all 100 fuse
  runs, then all 100 QUIC runs - not alternating. If anything drifted on
  the host over the ~20-30 minute sweep (thermal, background load), it
  would bias the two protocols' numbers differently rather than equally.
  Also covered in Threats to Validity.
