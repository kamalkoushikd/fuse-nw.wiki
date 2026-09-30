# fuse-nw wiki

**Fuse** is a general-purpose datagram transport protocol built directly on
UDP - not TCP, not QUIC - for workloads that mix loss-tolerant and
loss-intolerant streams over one session. This is its documentation.

## The protocol

- **[Architecture](Architecture)** - the staged layer design, wire format,
  the two public APIs (bulk transfer vs. socket-style SDK), key subsystems.
- **[Design Decisions](Design-Decisions)** - why each stage exists, the
  wire format's full version-by-version history (v1→v7), the performance
  iterations the benchmark suite drove (including two real bugs testing
  found and fixed), and the 12 open tradeoffs still awaiting a decision.
- **[Benchmarks](Benchmarks)** - Fuse vs. a reference QUIC implementation
  (quinn/rustls): throughput, latency under load, behavior under emulated
  real-network conditions, and the caveats that are load-bearing, not
  footnotes.

These three pages organize and cite the project's own existing design
documents (`BUILD.md`, `docs/ROADMAP.md`, `bench/RESULTS.md`,
`Fuse Open Design Decisions.pdf`, `bugs_to_be_fixed.md`, `include/fuse/proto/wire.hpp`)
rather than presenting new analysis - see "AI assistance" below for exactly
which parts are which.

## Using it

- **[docs/USAGE.md](https://github.com/kamalkoushikd/fuse-nw/blob/main/docs/USAGE.md)**
  - the bulk transfer API (`fuse/transfer.hpp`): install, send your first
  buffer, resume, encryption, choosing lane count.
- **[docs/SDK.md](https://github.com/kamalkoushikd/fuse-nw/blob/main/docs/SDK.md)**
  - the socket-style API (`fuse/sdk.h`): C and Python, listen/accept/
  connect/send/recv.

## A separate testing harness

- **[Net-Sim Architecture](Net-Sim-Architecture)**,
  **[Net-Sim Design Decisions](Net-Sim-Design-Decisions)**,
  **[Net-Sim Benchmark Results](Net-Sim-Benchmark-Results)**,
  **[Net-Sim Reproducibility](Net-Sim-Reproducibility)** - a container-
  bridge harness (`scripts/net-sim/`) built in a separate session to run
  Fuse over a real podman bridge network and compare it against QUIC/HTTP3
  via `curl`+`caddy`. This is a smaller, independent comparison from the
  protocol's own `bench/` suite above - different host, different
  reference QUIC implementation (Caddy/quic-go, not quinn). Don't mix the
  two sets of numbers.

## AI assistance

**The protocol pages above** (Architecture, Design Decisions, Benchmarks)
were written by organizing and citing documents the repo owner had already
written before this wiki existed: `BUILD.md` (the staged implementation
plan), `docs/ROADMAP.md`, `bench/RESULTS.md`, `Fuse Open Design Decisions.pdf`,
and `bugs_to_be_fixed.md`, cross-checked against the actual source
(`include/fuse/proto/wire.hpp`'s version history, `congestion.hpp`,
`session_crypto.cpp`, `sdk.h`/`sdk.cpp`) for accuracy. The design work,
the measurements, and the writing of those source documents are the repo
owner's; Claude Code's contribution here is organizing that material into
a browsable wiki and verifying specific claims (e.g. the crypto build
variants, the handshake round-trip count) against the code directly.

**The Net-Sim pages** are a different case: that harness, its debugging,
and its benchmark/plotting tooling were built interactively with
[Claude Code](https://claude.com/claude-code) in this session - the
SELinux exec-permission fix, the `inet_pton`-not-DNS peer-resolution bug,
the Caddy SNI/TLS handshake failure, and the `chown`-after-teardown
ordering bug documented there were found and fixed in that session, not
pre-existing knowledge applied from outside it. The repo owner directed
the requirements and design tradeoffs, and personally ran every privileged
command - the assistant's execution environment can't invoke `pkexec`, so
every actual benchmark run behind those numbers was executed by hand.
