# Fuse protocol architecture

Fuse is a general-purpose datagram transport protocol built directly on
UDP - not "a UDP-based file transfer tool," a protocol of its own, in the
same design space as TCP or QUIC but with different tradeoffs. It targets
workloads that mix **loss-tolerant** streams (telemetry-like, latency-
sensitive) and **loss-intolerant** streams (bulk transfer, correctness-
sensitive) over a single session, letting each stream pick its own
reliability/ordering policy rather than the protocol assuming one workload.
Source: `docs/ROADMAP.md`, `BUILD.md`.

## Layer stack

Built in stages, each with its own acceptance criteria (`BUILD.md`) - see
[Design Decisions](Design-Decisions) for why each stage exists and what
motivated it:

```mermaid
flowchart TD
    S0["Stage 0 — frame format\n(TCP scaffold, superseded by Stage 1's\ndatagram header for the real data plane)"]
    S1["Stage 1 — datagram block layer\nsender registry · receiver bitmask (O(1) loss detection)\naux channel: Heartbeat / ACK / NACK · retransmission"]
    S2["Stage 2 — SETUP handshake\nDATA → HASH-REPLY → FINACK, independent retry state machines"]
    S3["Stage 3 — worker threads\nstatic stream→worker routing, lock-free SPSC aux→worker signalling"]
    S4["Stage 4 — per-stream flags\nLOSSLESS · ORDERED · COALESCE"]
    S5["Stage 5 — per-stream AIMD congestion control\nRTT from ACK timestamp echo"]
    S6["Stage 6 — optional topology-aware worker pinning\n(measured: hurts on this host - opt-in, not a default)"]
    S7["Stage 7 — optional forced encryption\nDTLS 1.2/1.3, wolfSSL, PSK cipher suites"]
    S8["Stage 8 — benchmark harness\nhead-to-head vs reference QUIC (quinn)"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    S5 -.optional.-> S6
    S5 -.optional.-> S7
    S1 & S2 & S3 & S4 & S5 --> S8
```

Stages 0-5 are workload-agnostic by design rule (`BUILD.md`'s explicit
non-goals: "any hardcoded assumption about workload type ... inside
Stages 0-5" is disallowed). Only Stage 6 (topology hints), Stage 7
(encryption), and the calling application are allowed to be deployment- or
domain-specific.

## Wire format

Every datagram starts with a fixed 2-byte outer header (`version`,
`msg_type`) - a receiver rejects any version it doesn't understand before
interpreting a further byte, and all multi-byte fields are big-endian
(`include/fuse/proto/wire.hpp`). The format has moved through 7 versions
since the Stage 1 baseline, each bump driven by a specific correctness or
throughput problem - full history on [Design Decisions](Design-Decisions).

**Block header** (the data-plane unit): `stream_id: uint16`,
`seq_no: uint64` (monotonic per stream), `flags: uint8` (bit0
retransmission, bit1 last-block), `payload_len: uint16`, plus (since v2) an
explicit byte offset. Target payload ~1200 bytes to stay under typical path
MTU; the sender adaptively grows this toward a ceiling when the link proves
it can carry more (`kMaxPayloadSize`), never assumed.

**SETUP payload** (negotiated once, before any data-plane traffic):
protocol version, worker count, stream count, and per-stream config
(`stream_id`, an explicit `worker_id` - "avoid cross-side formula-mismatch
assumptions" per `BUILD.md` - `stream_flags`, `block_size`,
`window_size`). A three-way DATA → HASH-REPLY → FINACK handshake protects
this negotiation itself, since nothing else exists yet to protect it at
that point in the session.

## Three public APIs

| | `fuse/transfer.hpp` | `fuse/sdk.h` | `fuse/mux_transfer.hpp` |
|---|---|---|---|
| Shape | one call moves a whole buffer/file | TCP-socket-style: listen/accept/connect/send/recv | one call, multiplexed streams over one socket |
| Unit | sharded across `lanes` - fixed thread count, one thread + one socket per lane | one message per `send`/`recv` (`SOCK_SEQPACKET`-like) | `num_streams` logical streams serviced by a dynamically-scaled worker pool, one shared socket |
| Thread count | = `lanes`, fixed for the call | one background thread per connection | adapts at runtime via `WorkerOrchestrator` (target/scale-in utilization bands, min/max bounds) |
| Setup cost | ~0 - session salt piggybacked on first data packets, no round trip | ≥1 RTT - HELLO/HelloAck handshake (`sdk.cpp:fuse_connect`) | same block-layer handshake as `transfer.hpp` |
| Use case | move one big buffer or file, fast, thread count = lane count is fine | request/response-style message exchange | more logical streams than you want OS threads |
| Current limits | - | 1 MB retransmit buffers/connection, so thousands not hundreds-of-thousands of concurrent connections | **not yet supported**, unlike `transfer.hpp`: encryption, NAT-migration re-anchoring, adaptive block-size growth, GSO batching (`mux_transfer.hpp`'s own header comment) |
| Docs | `docs/USAGE.md` | `docs/SDK.md` | **none yet** - not mentioned in either doc as of this writing |

All three sit on the same underlying block layer, registry, and (where
supported) session crypto - different framings of the same transport, not
different transports. `mux_transfer` is the newest of the three (see
[Design Decisions](Design-Decisions)) and is where `WorkerOrchestrator`
actually gets used in production code, not just its own unit tests - the
original `transfer.hpp` path still uses a fixed lane count. The SDK is the
C ABI the Python bindings attach to; C++ callers may prefer
`fuse/transfer.hpp` or `fuse/mux_transfer.hpp` directly.

## Key subsystems

| Header/source | What it does |
|---|---|
| `fuse/proto/wire.hpp` | Wire format constants, versioned (see above) |
| `fuse/proto/block.hpp` / `block.cpp` | Block header encode/decode |
| `fuse/proto/registry.hpp` / `registry.cpp` | Sender-side retransmit registry - fixed-size circular array, `seq_no % window_size` indexed, single writer per registry, no locks |
| `fuse/proto/receiver.hpp` / `receiver.cpp` | Receive window + O(1) loss detection: `missing = expected_mask & ~received_bitmask`, set bits enumerated via `__builtin_ctzll` |
| `fuse/proto/reassembly.hpp` / `reassembly.cpp` | Out-of-order block handling for `ORDERED=1` streams |
| `fuse/proto/congestion.hpp` | Per-stream AIMD congestion control (verified from source for the [net-sim benchmark](Net-Sim-Benchmark-Results) too) |
| `fuse/proto/session_crypto.hpp` / `session_crypto.cpp` | AES-256-GCM via wolfSSL, session key via HKDF from a PSK + salt |
| `fuse/proto/dtls.hpp` / `dtls.cpp` | Optional DTLS 1.2/1.3 path (Stage 7) - ECDHE-PSK, forward secrecy, at the cost of GSO batching |
| `fuse/proto/setup.hpp` / `setup.cpp` | SETUP handshake (Stage 2) |
| `fuse/proto/orchestrator.hpp` / `orchestrator.cpp` | `WorkerOrchestrator`: dynamic worker-pool scaling, shaped like a Kubernetes HPA (target/scale-in utilization bands, min/max bounds, a stabilization window, graceful drain). Explicitly the replacement for Stage 6's static CPU pinning, which measurement showed hurt, not helped. Wired into production code via `mux_transfer.hpp` (above) |
| `fuse/proto/send_queue.hpp`, `spsc_ring.hpp` | Lock-free sender queue / single-producer-single-consumer ring (the "lock-free write pipeline" for receive-straight-to-disk) |
| `fuse/proto/digest.hpp` / `digest.cpp`, `hash.hpp` | Whole-file digest for resume verification |
| `fuse/proto/udp.hpp`, `udp_common.cpp`, `udp_linux.cpp`, `udp_darwin.cpp` | OS-specific socket layer - UDP GSO batching on send, `recvmmsg` on receive (Linux); a macOS implementation was split out later (see git history in [Design Decisions](Design-Decisions)). `PeerAddr` supports both IPv4 and IPv6 (`sockaddr_storage`-backed) |

## What's deliberately *not* here

Per `BUILD.md`'s explicit non-goals: no mid-session worker/stream
rebalancing or block-size/window renegotiation (static at SETUP only for
this version), no mandatory encryption (opt-in via
`encryption_required`, unlike QUIC), no certificate/PKI authentication
(PSK by design - certs are a possible future option, not in scope), and no
hardcoded workload assumptions inside Stages 0-5.

See [Design Decisions](Design-Decisions) for why each of these choices was
made, [Benchmarks](Benchmarks) for what's actually been measured, and the
in-repo `docs/USAGE.md` / `docs/SDK.md` for API reference and usage
examples.
