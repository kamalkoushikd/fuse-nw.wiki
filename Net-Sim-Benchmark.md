# net-sim benchmark: fuse vs QUIC/HTTP3

Harness: `scripts/net-sim/`. Two podman pods (separate network namespaces)
joined by a real bridge network (`fusenet`) - a real veth/IP kernel path and
1500 MTU, not loopback. Full design notes: `scripts/net-sim/README.md`.

## Setup

- **fuse**: `fuse_quickstart_send`/`recv` (this repo's own protocol), raw
  UDP, 6 lanes (6 concurrent `std::thread`s, one per lane), custom
  congestion control, **AES-256-GCM encrypted** - PSK-derived session key via
  TLS 1.3 HKDF (wolfSSL), independently verified end to end (see "Encryption"
  below), not just a config flag.
- **QUIC**: `curl --http3-only` against a `caddy` HTTP/3 file server (`tls
  internal`, self-signed, TLS 1.3 mandatory per the QUIC spec). Stock Fedora
  packages, no custom tuning.
- Payload: `SIZE_MB=2048` (2 GiB) each run.
- Same host, same `fusenet` bridge, one pod-create/destroy cycle per run,
  100 independent runs per protocol (`scripts/net-sim/benchmark.sh 100`).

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

Vector PDFs of every figure (for LaTeX/Word) and the full `stats.md`
(95% CIs, coefficients of variation, Pearson r) are generated alongside the
PNGs by `scripts/net-sim/plot-benchmark.py` - rerun it against
`.cache/logs/benchmark.csv` for your own copies.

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
mandatory TLS 1.3 encryption - apples to apples on that axis.

## Caveats

- Host-local bridge, not a real network - no WAN latency, loss, or jitter.
  This measures protocol/implementation overhead, not real-world behavior.
- QUIC's number is Caddy's general-purpose static file server, not a tuned
  bulk-transfer QUIC implementation - a fairer QUIC comparison would need a
  purpose-built QUIC client/server, which this harness doesn't have.
- FASP (Aspera) isn't included - it's proprietary (IBM/Aspera), no
  accessible implementation to run here.
- 100 runs on one machine, one session. Not a substitute for multi-host,
  multi-environment reproduction if this is going into a paper.
