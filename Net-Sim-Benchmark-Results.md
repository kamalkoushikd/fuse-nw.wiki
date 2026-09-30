# Benchmark results: fuse vs QUIC/HTTP3

See [Architecture](Net-Sim-Architecture) for how the harness is built,
[Design Decisions](Net-Sim-Design-Decisions) for why it's built that way, and
[Reproducibility](Net-Sim-Reproducibility) for exact versions/commands/raw data.
This page is the numbers, what they actually mean, and where they might
mislead you.

## Setup

- **fuse**: `fuse_quickstart_send`/`recv` (this repo's own protocol), raw
  UDP, 6 lanes (6 concurrent `std::thread`s, one per lane), per-lane AIMD
  congestion control, **AES-256-GCM encrypted** - see "Encryption" below.
- **QUIC**: `curl --http3-only` against a `caddy` HTTP/3 file server (`tls
  internal`, self-signed, TLS 1.3 mandatory per the QUIC spec). Stock
  Fedora packages, no custom tuning.
- Payload: `SIZE_MB=2048` (2 GiB) each run.
- Same host, same `fusenet` bridge, one pod-create/destroy cycle per run,
  **100 independent runs per protocol, sequentially** (all fuse, then all
  QUIC - see Threats to Validity) via `scripts/net-sim/benchmark.sh 100`.

This is **not a fair fight by design**, and that's the point of running it
this way: fuse is a protocol built and tuned for exactly this transport;
QUIC here is a general-purpose HTTP file server with zero tuning. The
comparison is "custom protocol vs. off-the-shelf standard," not "QUIC vs.
UDP" in the abstract.

## Results (N=100 runs each)

| protocol | mean MB/s | stdev | 95% CI of mean | min | max | median | p95 | coeff. of variation |
|---|---|---|---|---|---|---|---|---|
| fuse | 2533.3 | 82.9 | [2517.1, 2549.6] | 2366.9 | 2721.7 | 2533.1 | 2672.7 | 3.3% |
| QUIC/HTTP3 | 760.6 | 15.4 | [757.6, 763.6] | 702.6 | 794.4 | 760.6 | 784.0 | 2.0% |

**100/100 sha256-verified correct transfers for both protocols** - zero
data-integrity failures across 200 total runs.

**Statistical significance** (fuse vs QUIC throughput distributions,
computed by `plot-benchmark.py` via `scipy.stats`):

- Welch's t-test (unequal variance): t=210.20, df=105.8, **p=1.6e-140**
- Mann-Whitney U (distribution-free, no normality assumption): U=10000.0,
  **p=2.6e-34** - U=10000=n₁×n₂ means **every single fuse run exceeded
  every single QUIC run**; the two distributions don't overlap at all
  (confirmed visually in the box plot and CDF below).
- Cohen's d (effect size, pooled sd): **29.7** - for reference, d=0.8 is
  conventionally "large"; this is nowhere near an ambiguous effect.

fuse's mean throughput was **3.33x** QUIC's. fuse's retransmit count
averaged 8018/run (range 4213-12009) and showed **no meaningful correlation
with its own per-run throughput** (Pearson r = -0.07) - in this range, the
congestion control appears to absorb retransmission cost without it showing
up as a per-run speed penalty on this host-local link.

![Box plot: fuse vs QUIC throughput distribution](plots/fig1_boxplot.png)
![Histograms: throughput distribution per protocol](plots/fig2_histogram.png)
![Empirical CDF of per-run throughput](plots/fig3_cdf.png)
![Throughput per run in run order](plots/fig4_timeseries.png)
![fuse retransmit count distribution](plots/fig5_retransmits_hist.png)
![fuse retransmits vs throughput, r=-0.07](plots/fig6_retx_vs_throughput.png)
![Mean throughput bar chart with stdev error bars](plots/fig7_summary_bar.png)

Vector PDFs of every figure and the full `stats.md` are generated alongside
the PNGs - see [Reproducibility](Net-Sim-Reproducibility).

## What's actually being measured

A few precise definitions, because "throughput" and "retransmits" can mean
different things depending on where you look:

**Both numbers are goodput, not wire bytes.** fuse's reported byte count
(`acked_bytes` in `src/proto/transfer.cpp`) only increments when a block is
*ACK-confirmed* by the receiver - a block retransmitted 3 times before
being acked still counts once, not four times. curl's `size_download`
similarly reflects the reassembled response body, not raw QUIC frames
including retransmitted ones. Neither number is inflated by retransmission.

**"Retransmits" (fuse only) counts resend attempts, not lost packets
directly** - `src/proto/transfer.cpp`'s `retransmits` counter increments
per retransmitted block send, which is a reasonable proxy for loss but not
identical to it (a retransmit can itself be lost and retried again, each
attempt counted). QUIC's loss recovery is invisible to curl - it only sees
the final reassembled stream, so no equivalent QUIC-side retransmit count
exists to compare against.

**Congestion control**: fuse's is fully documented in
`include/fuse/proto/congestion.hpp` and was read from source for this
writeup - per-lane (not per-session, a deliberate difference from QUIC)
AIMD: any loss (NACK) observed in an RTT-length window halves the window
(floor 2); a run of 3 clean windows grows it by +2 (capped at the
SETUP-negotiated max). RTT is a smoothed (EWMA, 1/8) estimate from ACK
timestamp echoes. QUIC/quic-go's congestion control was **not**
independently audited - treated as a black box, per
[Reproducibility](Net-Sim-Reproducibility). This is a real asymmetry in how
thoroughly each side was characterized, not just in tuning.

**Timing**: fuse's `stats.seconds` (`wait_for_lanes` in `transfer.cpp`)
starts once the lane threads are already running and stops when they
finish - it does not include the PSK→session-key derivation (HKDF, done
once, synchronously, before lane threads spawn) but does cover everything
from first packet to last ACK. curl's `time_total` covers its *entire*
request lifecycle including the QUIC/TLS 1.3 handshake. This means QUIC's
number carries connection-setup cost that fuse's doesn't structurally have
(fuse derives its session key from a salt piggybacked on the first data
packets - no separate crypto round-trip before data flows; QUIC's TLS 1.3
handshake requires one). On this host-local bridge, RTT is sub-millisecond,
so this asymmetry contributes negligibly to the ~1.8 s absolute gap between
the two mean transfer times - but it's a real, disclosed difference in what
each number technically includes, not just an implementation-speed gap.

## Encryption

fuse's number above is **not** a plaintext benchmark. Traced end to end,
not just the "encrypted" log label:

- `session_crypto.cpp` has two build variants: without the wolfSSL backend
  linked, every crypto entry point (`derive_session_key`,
  `LaneCipher::init/seal/open`) is a hard stub returning `false`, and
  `quickstart_send` refuses to transfer at all rather than silently sending
  in the clear. The benchmark's 100/100 successful transfers are only
  possible on the real backend.
- `fuse_quickstart_send`/`recv` link `libwolfssl.so` at runtime (confirmed
  via `ldd`) - independent proof the crypto backend is compiled in.
- The real path: a per-session key is derived via TLS 1.3 HKDF-Extract/
  Expand from the PSK + a fresh random salt, then **every block on every
  lane** is individually sealed with **AES-256-GCM** (32-byte key, 16-byte
  tag), with a nonce built from `(lane, sequence)` so key/nonce reuse is
  structurally impossible.

So this is AES-256-GCM-encrypted fuse throughput against QUIC's own
mandatory TLS 1.3 encryption - apples to apples on that axis. (The
pre-shared key itself is a fixed demo value hardcoded in `entrypoint.sh` -
fine for this closed benchmark loop, not a key-management scheme to draw
conclusions from.)

## Threats to Validity

- **Host-local bridge, not a real network.** No WAN latency, loss, or
  jitter - this measures protocol/implementation overhead in near-ideal
  conditions, not real-world behavior. fuse's retransmit rate (loss
  happening even with no real network loss source) reflects self-induced
  congestion from pushing the link hard, not external loss.
- **Sequential run order, not interleaved.** All 100 fuse runs happened
  first, then all 100 QUIC runs (see `bench-loop.sh`). If the host drifted
  over the ~20-30 minute sweep - thermal throttling, background load, disk
  cache state - it would bias the two protocols differently rather than
  equally, since they didn't share the same time window. The time-series
  figure (fig4) shows no obvious trend within each protocol's own 100 runs,
  which is reassuring but doesn't rule out a between-protocol shift. An
  interleaved or randomized run order would close this gap and hasn't been
  done.
- **Single machine, single session.** No multi-host, multi-kernel-version,
  or multi-day reproduction. See [Reproducibility](Net-Sim-Reproducibility) for the
  exact environment this ran on.
- **QUIC's number is Caddy's general-purpose static file server**, not a
  tuned bulk-transfer QUIC implementation - a fairer from-the-ground-up
  QUIC comparison would need a purpose-built QUIC client/server, which this
  harness doesn't have. Its congestion control also wasn't independently
  audited (see "What's actually being measured").
- **FASP (Aspera) isn't included** - it's proprietary (IBM/Aspera), no
  accessible implementation to run here.
- **2 GiB fixed payload size only.** No sweep across payload sizes or lane
  counts - `LANES=6` and `SIZE_MB=2048` were fixed for this run (see
  [Design Decisions](Net-Sim-Design-Decisions) #11 for why 6 lanes specifically).
  Different sizes/lane counts would likely change the absolute numbers and
  possibly the shape of the retransmit/throughput relationship.
