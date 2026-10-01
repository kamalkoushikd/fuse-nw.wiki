# Fuse protocol: design decisions and iterations

See [Architecture](Architecture) for what the protocol looks like now.
This page is how it got there: the staged build plan's rationale, the wire
format's version-by-version history, the performance iterations the
benchmark suite drove, and the open tradeoffs still awaiting a decision.
Primary sources: `BUILD.md`, `docs/ROADMAP.md`, `include/fuse/proto/wire.hpp`,
`bench/RESULTS.md`, `Fuse Open Design Decisions.pdf`, and `git log` - plus,
for the bug-fix status below, direct reads of current source
(`reassembly.hpp`, `registry.hpp`, `transfer.cpp`, `udp_common.cpp`,
`mux_transfer.hpp`) rather than the now-removed `bugs_to_be_fixed.md`
checklist, whose findings are superseded by this verification, not just
deleted outright.

## Why staged, and why this order

`BUILD.md` is written as a staged spec "for an agent to implement against -
each stage has a fixed scope, explicit acceptance criteria, and depends
only on prior stages. Do not skip ahead." The ordering itself is a design
decision: get a correct, lock-free, zero-allocation datagram layer working
first (Stage 1) with nothing above it, *then* add the handshake that
negotiates it (Stage 2), *then* parallelize (Stage 3), *then* let
per-stream policy vary (Stage 4), *then* add congestion control on top of
that per-stream model (Stage 5) - each stage's acceptance criteria assume
the previous ones already hold and are already tested.

## Why UDP + custom framing, not TCP or QUIC

Stated directly in `docs/ROADMAP.md`: Fuse targets workloads that mix
loss-tolerant and loss-intolerant streams *in the same session*, each
picking its own tradeoff. TCP gives one reliability/ordering policy for an
entire connection; QUIC improved on that with per-stream *flow* control but
kept congestion control *connection-wide*. Fuse's core architectural bet is
that congestion control itself should be per-stream - see below.

## Why per-stream (not per-session) congestion control

The single most-repeated design claim across every doc: "a deliberate
divergence from QUIC, where congestion control is connection-wide even
though flow control is per-stream" (`BUILD.md` Stage 5). The claim this
enables: sustained loss on one `LOSSLESS=1` bulk stream doesn't throttle an
unrelated `LOSSLESS=0` telemetry stream sharing the session. This is also
the specific claim [Benchmarks](Benchmarks) §3 tests directly - a
saturating bulk transfer produces no measurable latency inflation on a
concurrent probe stream, where multiplexing the same two workloads onto one
QUIC connection inflates p99 latency 82x. The honest qualification
(ROADMAP.md, RESULTS.md both state it): QUIC recovers most of that with a
*second* connection - so the accurate claim is "isolation within one
session," not "QUIC is broken."

## Why loss detection is a single bitwise op

`missing = expected_mask & ~received_bitmask`, enumerated via
`__builtin_ctzll`. `BUILD.md` §1.4 explicitly rules out alternatives
considered: no hashing, no Hamming codes, no range-checksums - "they can't
detect data that never arrived, only corruption in data already present."
This is a detection mechanism, not an integrity mechanism; integrity is a
separate concern (digest verification on resume, AEAD tags under
encryption).

## Why zero heap allocation on the data path

Enforced, not just aspired to: a test replaces global `operator new` and
asserts zero allocations across a sustained send/receive/ack loop
(`docs/ROADMAP.md`). The registry is a fixed-size circular array
(`std::array<RegistrySlot, window_size>`), indexed by `seq_no % window_size`
- no hash map, no dynamic growth after startup, `memcpy` in and out only.

## Why no locks in the worker hot path

Each `SenderRegistry` has exactly one writer - its owning worker thread.
The aux thread (handling Heartbeat/ACK/NACK for *all* streams) only pushes
onto lock-free SPSC queues feeding the right worker; it never touches a
registry directly. `BUILD.md` §3.2 is explicit that NACK routing to the
correct worker is asserted in tests by thread ID, not just assumed from
architecture.

## Why SETUP uses a hash reply, not a boolean ack

`BUILD.md` §2.2, explaining the DATA → HASH-REPLY → FINACK handshake: "a
corrupted boolean reply has no way to be caught; a corrupted hash simply
fails to match anything." A flipped bit in "yes I got it" is indistinguishable
from a correct "yes"; a flipped bit in a hash is very unlikely to
coincidentally re-validate.

## Why encryption is off by default, and fails closed when required

Both `docs/ROADMAP.md` and `BUILD.md` state this as a deliberate departure
from QUIC (which mandates encryption): "Encryption is a local configuration
decision, not something negotiated over the wire after the fact... This
avoids a downgrade-attack shape where one side could be tricked into
skipping encryption via a manipulated in-band negotiation message." A peer
that requires encryption on a build without the crypto backend fails
closed (`TransferStatus::Unsupported` / `FUSE_ERR_UNSUPPORTED`) rather than
silently sending plaintext - verified in `session_crypto.cpp`'s two build
variants (see the [net-sim benchmark's encryption verification](Net-Sim-Benchmark-Results#encryption)
for an independent confirmation of this fail-closed behavior from outside
the protocol's own test suite).

## Why PSK, not certificates

`BUILD.md` §7.2: "Given the trust model elsewhere in this plan (known
daemon, known peer, not an anonymous internet client), wolfSSL's PSK
cipher suites are the right fit - avoids the complexity and overhead of a
certificate/PKI setup for a link where both ends are already known to each
other." Certificate-based auth is named as a valid *future* option, not
in scope now. The real cost of this choice: **no forward secrecy** -
stated as a load-bearing caveat in every benchmark doc, not buried.

## Why DTLS wraps the whole link, not each stream

`BUILD.md` §7.1: "TLS assumes a reliable, ordered byte stream underneath
it, which Fuse's block layer does not provide" - hence DTLS, not TLS, and
one DTLS session secures the whole daemon-to-peer link (all streams and the
aux channel ride inside it), not one session per stream. Consequence: when
encryption is forced, SETUP must happen *after* the DTLS handshake
completes, or stream topology would be negotiated in the clear.

## Why the fast (non-DTLS) crypto path exists at all, given DTLS already covers encryption

[Benchmarks](Benchmarks) answers this with a number: DTLS costs 44-56%
throughput because a per-lane DTLS session serializes on its record layer
and gives up GSO batching entirely. The session-key-once, AEAD-per-lane
path (`session_crypto.cpp`) costs only ~18%, because deriving one key per
session and sealing each lane independently keeps crypto parallel *and*
keeps batching intact. Both paths coexist because they trade differently:
DTLS buys forward secrecy at a much higher throughput cost; the fast path
buys throughput and gives up forward secrecy. Neither is strictly better -
see `docs/USAGE.md` §5 for the explicit guidance on which to pick.

## The wire format's actual version history

`include/fuse/proto/wire.hpp` documents every bump and exactly what forced
it - the most literal "iterations" artifact in the repo:

| version | what changed | why |
|---|---|---|
| v2 | explicit byte offset added to the DATA block header | without it, a receiver must infer position as `seq_no * block_size` - "silently breaks the moment block size varies within a stream," which adaptive block sizing does by design |
| v3 | receive window widened from one `uint64` bitmask (64 blocks) to a multi-word bitmask; handshake nonce added to StreamStart/Ack | a stale ACK from a prior session could otherwise be mistaken for confirmation of a new one |
| v4 | server-chosen salt added to HelloAck | the session key used to be derived from the client's salt alone - replaying/retrying a HELLO before its first reply arrived could make two live connections derive the *same* key while both restart their AEAD sequence numbers at 0: an AES-GCM (key, nonce) collision. Mixing in a server-fresh salt per HELLO makes that structurally impossible regardless of client behavior |
| v5 | `window_size` widened from one wire byte to two, raising `kMaxWindow` from 255 to 1024 | the old ceiling was *the* throughput limit on any link with real bandwidth-delay product - the wire field itself couldn't express a larger window |
| v6 | `stream_base_offset` + `file_total_bytes` added to StreamStart | lets a receiver write each block straight to its final file position as it arrives, instead of buffering a whole stream in memory first |
| v7 (current) | resume support: StreamStart carries a `file_id`, receiver answers with `ResumeRanges`, a resumed transfer ends with a whole-file `FileDigest` | enables the interrupted-transfer-resume feature documented in `docs/USAGE.md` |

Note v5 and v4 in particular: v4 was a **security fix** (closing a real
key-reuse hazard), and the PDF's open-decisions item #5 notes the team
deliberately held off bundling unrelated wire changes (a wider in-flight
window, a per-message connection ID) into the same bump right after a
security-motivated format change, specifically to keep that change
reviewable on its own.

## Performance iterations: how the throughput number actually moved

`bench/RESULTS.md` §9 documents this as a literal table, single-lane file
transfer:

| stage | throughput | change |
|---|---:|---|
| original: 1 syscall/datagram, no sharding | 237 MB/s | baseline - **lost to QUIC by 2.5-2.9x** |
| + `MSG_WAITFORONE`, non-blocking drain | 448 MB/s | 1.9x - fixed a batch-fill deadlock |
| + adaptive block size to 16 KiB | 995 MB/s | 2.2x |
| + 1 GiB working set | 1327 MB/s | — |
| + 4 lanes (sharding) | 3981 MB/s | parallelism |

The root cause behind the first jump (§5, "packet-rate ceiling"): at any
block size, throughput was linear in block size but packet rate flatlined
at ~213k/s - the bottleneck was **one `sendto()` syscall per datagram**, not
bandwidth. Switching to UDP GSO on send and `recvmmsg` on receive is,
per the README, specifically "what closed the gap" against QUIC - going
from losing by 2.5-2.9x to winning.

## Two bugs the benchmark/testing process itself found and fixed

These are worth documenting as *how the testing found real bugs*, not just
what the fixes were:

- **Fixed retransmission timeout (5 ms) collapsed throughput on any
  real-RTT path.** Loopback's microsecond RTT never exposed this. The very
  first high-RTT emulated-network run did: `16 MiB @ 50 ms RTT` went from
  **4.8 MB/s (1877 retransmits)** to **39.6 MB/s (0 retransmits)** once the
  RTO became ~2×RTT (the congestion controller's own RTT estimate) instead
  of a fixed constant. An 8x throughput gain from one bug fix, found only
  because the network-emulation testing in [Benchmarks](Benchmarks) §4a
  existed at all. Shipped in `src/proto/transfer.cpp`.
- **wolfSSL's default CMake build silently used software AES.** wolfSSL's
  CMake build has no AES-NI option (autotools-only); the default build
  measured **151 MB/s** for AES-256-GCM. Wiring in `aes_asm.S` +
  `aes_gcm_asm.S` (`-DWOLFSSL_AESNI`) took it to **4852 MB/s** - a **32x**
  swing from a build-configuration fix alone. With software AES, encrypted
  Fuse *lost* to QUIC by 8x; with AES-NI wired in, it wins. This is now
  automated in `FuseWolfSSL.cmake`, which logs which path it selected.

## Bug fixes, verified against current source

An earlier audit pass (`bugs_to_be_fixed.md`, now removed - its findings
are superseded by this section, not just deleted outright) listed 30 items.
Rather than keep republishing that checklist as new fixes landed around it,
this section was re-verified directly against current source - not the
checklist's own text, which does not update itself - so it stays accurate
as the code keeps moving. All seven items the checklist marked **critical**
are confirmed fixed:

1. **Out-of-order-block double-copy**: `reassembly.hpp`'s `Slot` now holds
   no payload at all - "An out-of-order block's payload is written straight
   to the sink the instant it arrives... the slot is only a presence flag."
2. **64-block window ceiling**: `kMaxWindow = 1024` now (was 64), backed by
   a `kMaskWords`-wide bitmask, not a single `uint64` - the v3/v5 wire bumps
   above.
3. **Stale `meta`-vector retransmit bug**: gone - `RegistrySlot` now carries
   an explicit `offset` field instead, with a comment explaining exactly
   why (`block_size` adapts mid-stream, so `seq_no * block_size` would
   misplace a retransmit of an earlier block).
4. **`StreamStart` had no session ID**: it carries a `nonce` now (the v3
   wire bump), "chosen fresh per lane per attempt," echoed back in `Ack`,
   specifically to stop a late reply from a prior attempt being mistaken
   for confirmation of a new one.
5. **RTO clock reset on a failed retransmit send**: fixed, with the
   reasoning now in the code itself - "A refused send (buffer full) must
   not count as progress, or the block is never retransmitted and the
   transfer stalls." `last_progress` only advances on a confirmed send now.
6. **Nonce-exhaustion / sequence-reuse guard in `LaneCipher`**: *not
   confirmed either way* - no explicit guard found, but also not confirmed
   still missing. Lower practical urgency than the other six (`seq_no` is a
   64-bit monotonic counter; realistic exhaustion within one session is
   astronomically unlikely), but worth a direct look if encryption's threat
   model matters to you.
7. **`auth_failures` never set `AuthFailed`**: fixed - a receiver now
   returns `AuthFailed` once failures exceed 50% of a sampled window
   (`auth_failures * 2 > auth_sample`, sampled from 20 blocks on).

Several **high-severity** items are also confirmed fixed: IPv6 is fully
supported now (`PeerAddr` is `sockaddr_storage`-backed, `AF_INET6` parsing/
formatting throughout `udp_common.cpp`) - resolving open-tradeoff #2 below.
`recv_batch` captures every datagram's own source address now, not just the
first. `worst()` picks the most severe status via an explicit severity
ordering, not just the last non-`Ok` one seen. The data-plane transfer path
has a real `StreamClose` message (`kStreamCloseFinished`/`kStreamCloseAborted`)
now, not just the SDK layer.

**Confirmed still open**, not silently dropped: `RegistrySlot` still embeds
a full payload copy rather than a pointer (open-tradeoff #3 below);
`send_file`/`receive_file` still read/write the whole file via one
in-memory `std::vector` (#4); ACK/NACK/close control messages still go out
unencrypted even when data blocks are (#6); `send_lane()` is 536 lines now,
not fewer (#11 - it grew, it wasn't split).

## Open tradeoffs

`Fuse Open Design Decisions.pdf` (Sep 25, 2026) originally listed 12 items
"found while fixing bugs in Fuse" that "aren't simple fixes - each one
involves a trade-off, and needs a decision." Two are now resolved (see
above); the other ten are confirmed still open by direct source check,
condensed here (full wording in the PDF):

| # | Topic | Status |
|---|---|---|
| ~~1~~ | ~~Autoscaling worker pool not wired into the real send/receive path~~ | **Resolved** - `fuse/mux_transfer.hpp` wires `WorkerOrchestrator` into a real transfer path. The original `transfer.hpp` path still uses a fixed lane count by choice, not by gap - see [Architecture](Architecture)'s three-API table |
| ~~2~~ | ~~IPv4-only~~ | **Resolved** - IPv6 supported throughout the socket layer |
| 3 | Sender keeps a full copy of every unsent chunk in its retransmit registry (~4 MB/connection) | **Open** - point at the caller's original buffer instead (saves memory, but requires the app to keep that buffer alive - safe in one code path, risky in another) |
| 4 | `send_file`/`receive_file` load the whole file into memory | **Open** - stream in chunks now vs. keep documenting the memory requirement |
| 5 | In-flight window capped low; no per-message connection ID | The window cap *was* raised (v5, 255→1024) as part of the same security-motivated v4 bump's aftermath; a per-message connection ID is still open |
| 6 | Control messages (ACK/NACK/close) aren't encrypted even when data is | **Open** - confirmed: no `cipher.seal` around `encode_ack`/`encode_nack`. The most dangerous version (connection-freezing) is already fixed; closing the rest means encrypting control traffic too, at a throughput cost |
| 7 | A retried connection attempt can create a duplicate half-finished connection (resource leak, not a security issue - that part's fixed) | **Open**, not independently re-verified - proper retry dedup (fiddly) vs. a cleanup sweep vs. leave it (bounded by realistic retry counts) |
| 8 | Unencrypted mode has no peer identity verification | **Open**, not independently re-verified - this is how unencrypted mode is *supposed* to work, not a bug; needs clearer documentation either way |
| 9 | CPU pinning is measured to hurt (~6%) but nothing warns when it's enabled, because the library has no logging at all | **Open**, not independently re-verified - build a small logging system vs. hand back a value the caller can print itself |
| 10 | NUMA-aware placement compiles and no-ops safely where unsupported, but was never measured on real NUMA hardware | **Open**, not independently re-verified - run it for real and document, vs. mark "built but unverified" |
| 11 | `send_lane()` does handshake + batching + retransmit-on-NACK + retransmit-on-RTO + block-size adaptation in one function | **Open, and grew** - 536 lines now (was ~280) - more functionality landed in it (IPv6, the nonce handshake), consistent with the PDF's own reasoning for waiting: "a lot of tested changes just landed in that exact function" |
| 12 | An automated code-graph tool flagged 195 possibly-disconnected pieces of code | **Open**, not independently re-verified - needs human review to tell genuinely dead code from tool noise |

## The build-out, commit by commit

22 commits total (`git log`), in order:

1. `2cb0a0e` — initial scaffold: core transport primitives + CMake
2. `1a0d6ed`, `f1fe9d2` — early sender/receiver test scripts, simplified to a real bind-address option
3. `b5db24f` — split `UdpSocket` into OS-specific files, added a macOS (Darwin) implementation
4. `5ee8692`, `c207b7b`, `04d49c5`, `5e2d4b0` — macOS implementation cleanup passes
5. `fef1fd7` — graceful exit + progress tracking for bulk transfers
6. `ba57eab` — widened the receive window (the v3 bump above), added IPv6, removed CPU pinning as a default, wired the worker pool into a real transfer path
7. `20e0caa` — bug-fix pass against the audit doc - confirmed to have actually landed, not just claimed, by direct source check: see "Bug fixes, verified against current source" above
8. `d5f0f46` — receive straight to disk through a lock-free write pipeline (the SPSC ring)
9. `db951af` — resume support for interrupted file transfers (the v7 wire bump)
10. `46d7431`, `82a5e01` — PyPI packaging
11. `60d56e5` — the SDK (`fuse/sdk.h`) built out fully
12. `63334e3` — benchmarks published (`bench/RESULTS.md`)
13. `bcf74fc` — new stream orchestrator + throughput-based scaling
14. Everything from `933642c` onward — the [net-sim](Net-Sim-Architecture) container-bridge harness and this wiki, a separate testing/comparison effort layered on top of the protocol, not a protocol change itself

## Explicit non-goals

Repeated verbatim across `BUILD.md` and `docs/ROADMAP.md`, worth stating
plainly rather than letting an absence look like an oversight:

- Mid-session worker/stream rebalancing or autoscaling - static at SETUP
  only, for this version.
- Mid-session block-size or window-size renegotiation.
- Mandatory encryption - a deployment where endpoints aren't mutually
  trusted should set `encryption_required = true`; Fuse doesn't force it
  the way QUIC does.
- Certificate/PKI authentication - PSK by design; certs are a possible
  future option, not in this plan.
- Any hardcoded workload assumption (GPU telemetry, files, or otherwise)
  inside Stages 0-5, which must stay workload-agnostic.
