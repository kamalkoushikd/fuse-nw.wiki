# Fuse protocol benchmarks

This is the repo's own extensive benchmark suite (`bench/`), against a
**reference QUIC implementation (quinn 0.11.11 / rustls 0.23, Rust,
release+LTO)** on a 16-core host. It is a different, larger effort than the
[net-sim harness](Net-Sim-Benchmark-Results)'s own fuse-vs-caddy/curl
comparison (20-core host, different reference QUIC stack) - don't merge
the two sets of numbers. Full source: `bench/RESULTS.md`.

**Test host:** 16 cores, Linux 7.0.14-201.fc44.x86_64, loopback MTU 65536,
AES-NI + PCLMULQDQ available, 14 GiB RAM. Every file-transfer run is
SHA-256 verified against the source - a fast transfer that corrupts the
file is not counted as a result.

## 1-2. File transfer throughput vs QUIC

1 GiB file, median of 3 (unencrypted) / best of 2 (encrypted) runs, both
protocols sharding across the same lane count.

| lanes | Fuse (unencrypted) | QUIC (TLS 1.3) | advantage | Fuse + AES-256-GCM | QUIC + TLS 1.3 | advantage |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1327.7 MB/s | 678.6 MB/s | 1.96x | 1093.3 MB/s | 710.1 MB/s | 1.54x |
| 4 | 3980.8 MB/s | 1847.4 MB/s | 2.15x | 3559.7 MB/s | 1946.6 MB/s | 1.83x |
| 8 | 4225.6 MB/s | 3238.4 MB/s | 1.30x | 4509.2 MB/s | 3494.5 MB/s | 1.29x |

Encryption costs Fuse **~18%** (1327.7 → 1093.3 at one lane) versus
44-56% for the alternative DTLS-session path - see
[Design Decisions](Design-Decisions) for why both paths exist and trade
differently. **Caveat that matters as much as the numbers**: this is a
pre-shared-key mode with **no forward secrecy**, where QUIC's TLS 1.3
handshake provides it - QUIC is buying a real security property with part
of its throughput, not just losing a speed contest.

## 3. Latency under load - the design premise, tested

Every throughput number above measures bulk transfer on an idle link, which
exercises none of what per-stream congestion control ([Design
Decisions](Design-Decisions)) is actually *for*. This measures what a
saturating bulk transfer does to a concurrent small-message stream. 5 s
runs, 4 bulk lanes, 64-byte probes, microseconds:

| configuration | p50 | p90 | p99 | p99.9 | max |
|---|---:|---:|---:|---:|---:|
| Fuse — idle | 14.1 | 23.6 | 39.6 | 101.9 | 146 |
| **Fuse — under 6.3 GB/s bulk** | **15.8** | **24.9** | **38.2** | **131.5** | 1061 |
| QUIC — idle (single connection) | 55.3 | 95.4 | 153.6 | 451.7 | 739 |
| **QUIC — under bulk, same connection** | **326.9** | **1829.7** | **12584.8** | **21455.6** | 22970 |
| QUIC — under bulk, separate connections | 42.5 | 62.2 | 82.4 | 99.1 | 191 |

Fuse shows **no measurable latency inflation under load** (p99 39.6 → 38.2
µs) with zero probe loss. QUIC multiplexing both workloads on one
connection inflates p99 **82x** - the shared-congestion-controller coupling
that per-stream congestion control exists to avoid. The honest
qualification: QUIC recovers most of that with a *second* connection (p99
82.4 µs) - so Fuse's real, narrower claim is delivering that isolation
*within one session*, where QUIC needs an extra connection, handshake, and
congestion controller for the same property. Fuse remains ~2.2x better at
p99 than separate-connection QUIC.

## 4. Goodput efficiency

97.48% of wire bytes are application payload at 1200-byte blocks - matches
the 31-byte wire-v2 header exactly (1200/1231). The AEAD tag adds a further
16 bytes/block under encryption (~96.2% effective).

## 4a. Behavior under real network conditions

Loopback is not a network. These runs go through `bench/fuse_netem`, a
userspace UDP impairment relay (unprivileged, no `tc netem`/root needed)
applying identical impairments to both protocols: `client → fuse_netem →
server`. 32 MiB, 4 lanes, every run SHA-256-verified byte-identical.

| condition | Fuse MB/s | QUIC MB/s | integrity |
|---|---:|---:|:--:|
| baseline (clean relay) | 2096 | 502 | both ok |
| loss 0.5% | 912 | 417 | both ok |
| loss 2% | 358 | 201 | both ok |
| loss 5% | 27-226 (variable) | 83 | both ok |
| delay 10 ms (20 ms RTT) | 130 | 142 | both ok |
| delay 25 ms (50 ms RTT) | 53 | 55 | both ok |
| delay 50 ms (100 ms RTT) | 27 | 30 | both ok |
| jitter 10 ms ± 5 ms | 50 | 0.6 | both ok |
| reorder 10% @ 10 ms | 41 | 1.0 | both ok |
| duplication 3% @ 5 ms | 249 | 218 | both ok |
| WAN: 25 ms RTT + 1% loss | 52 | 2.8 | both ok |
| lossy WAN: 50 ms RTT + 2% loss | 17 | 0.9 | both ok |

**The most important column is integrity, not throughput: every transfer
arrived byte-identical under every condition, for both protocols.**

What the throughput numbers do and don't say (`bench/RESULTS.md`'s own
reading, preserved rather than re-interpreted):

- **Fuse tolerates reordering/jitter far better** (40-50 vs ~1 MB/s) -
  architectural: the receiver's bitmask means out-of-order arrival costs
  nothing, while QUIC (quinn) infers loss from packet-number gaps and
  enters recovery under reordering. The *direction* is a genuine design
  difference; the *magnitude* is inflated by the emulator's more-aggressive-
  than-typical per-packet independent jitter.
- **Under heavy loss (5%), Fuse is faster on average but wildly variable
  (27-226) while QUIC is steady (~83) - this is the clearest place Fuse
  loses.** Static sharding means one lane hitting an unlucky loss pattern
  becomes a straggler, and the transfer only finishes when the slowest lane
  does. [Design Decisions](Design-Decisions)' open-tradeoffs list covers
  the fix in progress (the orchestrator, not yet wired to re-shard around a
  straggler).
- **The relay penalizes QUIC's own baseline** (502 vs Fuse's 2096 at zero
  induced impairment) - QUIC's congestion control reacts to queuing the
  relay itself adds; Fuse blasts through it. The fair reading of the
  impaired rows is each protocol *relative to its own baseline*, not the
  absolute gap - sections 1-2 are the like-for-like comparison.
- **High-RTT rows are window/BDP-limited for both, roughly tied.**
  Throughput ≈ in-flight-window-bytes / RTT, and Fuse's window is the
  ceiling there (see `bugs_to_be_fixed.md` #2), not the emulated link.

## 4a-fix. A bug this testing found and fixed

The first high-RTT run exposed a real bug: the retransmission timeout was a
**fixed 5 ms** - fine on loopback, catastrophic on any real path, since it
fires long before an ACK a full RTT away can return.

| 16 MiB @ 50 ms RTT | throughput | retransmits |
|---|---:|---:|
| fixed 5 ms RTO (before) | 4.8 MB/s | 1877 |
| RTT-adaptive RTO (after) | 39.6 MB/s | 0 |

Fix: RTO ≈ 2×RTT using the congestion controller's own RTT estimate (from
the ACK timestamp echo), plus RTT-scaling the receiver's reorder/re-NACK
interval too. **8x throughput, retransmissions eliminated.** After the fix,
high-RTT throughput degrades smoothly as ~1/RTT - the correct
window-limited behavior - instead of collapsing. Full story in
[Design Decisions](Design-Decisions).

## 4b. Why throughput doesn't scale linearly with lanes

512 MiB, 16-core host, both endpoints on the same machine:

| lanes | MB/s | cores used | scaling |
|---:|---:|---:|---:|
| 1 | 1413.9 | 4.2 | 1.00x |
| 2 | 2357.0 | 7.4 | 1.67x |
| 4 | 3985.4 | 13.1 | 2.82x |
| **6** | **4255.2** | **16.0** | **3.01x (peak)** |
| 8 | 3889.3 | 16.3 | 2.75x |
| 12 | 3263.3 | 16.5 | 2.31x |
| 16 | 3033.5 | 16.7 | 2.15x |

The knee is exactly where cores used reaches the machine's 16. A lane costs
~2.7 cores, not 2 (kernel UDP/GSO/copy work isn't free); loopback doubles
the bill since both endpoints share the same cores; and past saturation
throughput actively *declines* (involuntary context switches: 306 → 3336
from 6 to 16 lanes). **Causal check**: restricting both processes to 8
cores via `taskset` moved the peak from 6 lanes to 4, as predicted - 2503.2
/ **3711.4 (peak, 4 lanes)** / 3481.6 / 3294.4 MB/s at 2/4/6/8 lanes.
Memory bandwidth (~22.5 GB/s ceiling, multi-threaded `memcpy`) is a
secondary factor, not the wall - a bandwidth ceiling would produce a flat
plateau; the measured curve *declines*, the signature of scheduling
contention.

## 5. Packet-rate ceiling - why batching mattered

8 MiB transfer, varying only block size, **before** batched I/O: throughput
scaled linearly with block size (61.5 → 123.8 → 242.9 MB/s at 300/600/1200
bytes) while implied packets/sec stayed flat at ~213k/s. The bottleneck was
**one `sendto()` syscall per datagram**, not bandwidth. UDP GSO on send +
`recvmmsg` on receive is what turned a 2.5-2.9x loss against QUIC into a
win - see [Design Decisions](Design-Decisions)' performance-iteration
table for the full before/after.

## 6. AES-GCM primitive throughput

wolfSSL's CMake build has no AES-NI option by default (autotools-only) -
151 MB/s software AES vs **4852 MB/s** with `aes_asm.S`/`aes_gcm_asm.S`
wired in. **32x**, purely a build-configuration fix; with software AES,
encrypted Fuse lost to QUIC by 8x. Now automated in `FuseWolfSSL.cmake`.

## 7. Loss recovery and adaptive block size

Deliberate send-side loss injection, 64 MiB, 4 lanes:

| injected loss | retransmits | final block size | file |
|---:|---:|---:|---|
| 0% | 0 | 16384 (grew to ceiling) | intact |
| 3% | 66 | 16384 (stayed large) | intact |
| 10% | 224 | **1200 (backed off to MTU-safe floor)** | intact |

Both directions of adaptive sizing are exercised - grows on a clean link,
retreats under sustained loss - and the file arrives byte-identical either
way.

## 8. Threading and topology

8 MiB bulk + 20k 64-byte telemetry messages, 4 lanes, consistent over 4
runs:

| configuration | throughput | p50 latency | CPU |
|---|---:|---:|---:|
| (a) single-threaded | ~52 MB/s | 7.1 µs | 0.14 s |
| (b) multi-worker, unpinned | **~136 MB/s** | 7.4 µs | 0.15 s |
| (c) multi-worker, pinned | ~128 MB/s | 8.4 µs | 0.17 s |

**CPU pinning consistently hurt** (c is ~6% slower than b, higher CPU,
worse p50) - not claimed as a win anywhere, opt-in and off by default. See
[Design Decisions](Design-Decisions)' open-tradeoffs #9 for the follow-on
(no runtime warning exists when a user enables it anyway, since the library
has no logging facility at all).

## 10. Correctness

| suite | tests |
|---|---:|
| `fuse_proto_tests` + `fuse_tests`, crypto build | 111 passing |
| same, no-crypto build | 97 passing |

Includes RFC 9000/9001 vector checks, a zero-heap-allocation guard on the
data path (global `operator new` interposition), AEAD tamper/nonce/AAD
tests, and DTLS PSK handshake tests with ciphertext verified on the wire.

## Caveats - read before quoting any of the above

Preserved from `bench/RESULTS.md`, verbatim in substance:

1. **Most numbers are loopback** - no propagation delay, ~microsecond RTT.
   Sections 1-4, 5-9 measure per-packet implementation overhead, not
   real-network behavior (that's §4a, via emulator - an actual two-host,
   real-NIC test still hasn't been done).
2. **The 16 KiB block size is a loopback artefact.** Loopback MTU is 65536;
   on a 1500-MTU path, adaptive sizing would stay near 1200, and section
   7's 10%-loss row (backing off to 1200) is the honest preview of what a
   real path would look like most of the time.
3. **No forward secrecy** in the fast-path encryption mode - not a
   like-for-like security posture against QUIC's TLS 1.3.
4. **The 82x latency figure is against single-connection QUIC specifically**
   - idiomatic, but not the only option; separate-connection QUIC closes
   most of the gap.
5. QUIC's probe stream was under-sampled (tokio's sleep granularity capped
   near 500-650 Hz against a 2000 Hz target) - individual probe latencies
   remain valid, but the distribution is coarser than Fuse's.
6. **Runtime asymmetry**: QUIC runs on tokio's async runtime, Fuse uses
   dedicated threads - some of the ~40 µs idle-latency gap is scheduling,
   not protocol.
7. Sender and receiver share a host (shared `CLOCK_MONOTONIC` makes
   one-way latency meaningful, but they also compete for the same cores).

## Reproducing

```sh
cmake --preset default && cmake --build --preset default

# throughput, Fuse vs QUIC (needs: cd bench/quic && cargo build --release)
BENCH_WORKDIR=/var/tmp ./bench/run_file_benchmark.sh 3 1024 1 4 8

# network-conditions matrix (loss/delay/jitter/reorder/dup), Fuse vs QUIC
BENCH_WORKDIR=/var/tmp ./bench/run_network_matrix.sh 32 4
```

Full reproduction commands for every section (encrypted runs, latency
under load, loss-injection, one impaired transfer by hand): `bench/RESULTS.md`.
