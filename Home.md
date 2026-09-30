# fuse-nw wiki

Documentation for `scripts/net-sim/` - the container-bridge harness that
tests a real fuse transfer over a real kernel network path, and compares it
against QUIC/HTTP3.

- **[Architecture](Architecture)** - topology, components, how a run
  actually executes step by step.
- **[Design Decisions](Design-Decisions)** - every non-obvious choice in
  this harness, the problem it solved, and what was tried first.
- **[Benchmark Results](Benchmark-Results)** - the fuse vs QUIC/HTTP3
  numbers: N=100 runs each, statistical significance, figures, precise
  definitions of what's measured, encryption verification, threats to
  validity.
- **[Reproducibility](Reproducibility)** - exact environment/versions,
  exact commands, raw data (`benchmark.csv`), what isn't reproducible from
  this alone.

Source: `scripts/net-sim/README.md` in the repo is the always-current
reference; these pages are the narrative/rationale version of the same
material.

## AI assistance

This harness (the container-bridge rearchitecture, the QUIC comparison, the
benchmark/plotting tooling) and these wiki pages were built interactively
with [Claude Code](https://claude.com/claude-code). The debugging documented
on [Design Decisions](Design-Decisions) - the SELinux exec-permission fix,
the `inet_pton`-not-DNS peer-resolution bug, the Caddy SNI/TLS handshake
failure, the `chown`-after-teardown ordering bug - was found and fixed in
that session, not pre-existing knowledge applied from outside it. The repo
owner directed the requirements and design tradeoffs, and personally ran
every privileged command: the assistant's execution environment can't
invoke `pkexec`, so every actual benchmark run behind the numbers on
[Benchmark Results](Benchmark-Results) was executed by hand, not by the
assistant.
