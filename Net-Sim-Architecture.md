# Architecture

## Topology

Two podman pods, each its **own network namespace**, joined by one real
bridge network. Not a shared-netns pod, not loopback - rx and tx are
genuinely separate hosts on a real veth+bridge link (1500 MTU, real kernel
IP stack). See [Design Decisions](Net-Sim-Design-Decisions) for why this shape, not
the VM-per-side setup it replaced.

```mermaid
flowchart LR
    subgraph rootful["host, rootful podman"]
        subgraph podrx["pod: rx (own netns)"]
            RX["fuse_quickstart_recv\n(or caddy HTTP/3 server)"]
        end
        subgraph podtx["pod: tx (own netns)"]
            TX["fuse_quickstart_send\n(or curl --http3-only)"]
        end
        BR((("fusenet\nbridge")))
        RX --- BR
        TX --- BR
    end
    PAYLOAD[(".cache/payload\nhost bind-mount, read-only")] -.-> RX
    PAYLOAD -.-> TX
    LOGS[(".cache/logs\nhost bind-mount, read-write")] -.-> RX
    LOGS -.-> TX
```

The same shape runs twice in parallel implementations: `scripts/net-sim/`
for fuse itself, `scripts/net-sim/quic/` for the QUIC/HTTP3 comparison.
Same bridge, same pod-per-side pattern, different image and entrypoint.

## Components

| File | Role |
|---|---|
| `Containerfile` | Minimal Fedora image: `glibc`/`libstdc++`/`libgcc`/`coreutils`. fuse's binaries are **not** baked in - bind-mounted instead, so the image doesn't need rebuilding after every `cmake --build`. |
| `stage-bin.sh` | Copies the host-built `fuse_quickstart_send`/`recv` + their non-system shared libs into `.cache/payload/{bin,lib}`, then `chcon`s it `container_file_t` (see Design Decisions #5). Rootless, no root needed. |
| `entrypoint.sh` | The image's `ENTRYPOINT`. Reads `ROLE` (`rx`/`tx`) and execs the right binary directly against the container's real interface - no VM, no PID 1 tricks. Pipes output through `stdbuf -oL -eL | tee` to a host-mounted log file (Design Decisions #9). |
| `rx-pod.yaml` / `tx-pod.yaml` | One-container Kube Pod each. `tx`'s `PEER` is a literal `@RX_IP@` placeholder, templated at play time (Design Decisions #6). |
| `run.sh` | Orchestrates one fuse transfer: bring up `fusenet`, play rx, read back its IP, template + play tx, wait, diff sha256, tear down. One `pkexec` call for the whole thing. |
| `quic/` | Same shape for the QUIC/HTTP3 comparison - `curl`+`caddy` instead of fuse's own binaries (Design Decisions #7, #8). `rx` generates its own payload (HTTP is pull, not push) and never exits on its own, so `quic/run.sh` waits only for the client and tears the server down explicitly. |
| `compare.sh` | Runs `run.sh` then `quic/run.sh`, prints a throughput table from both. |
| `benchmark.sh` + `bench-loop.sh` + `bench-summary.py` | Runs both protocols N times each (default 100), one CSV row per run, one `pkexec` prompt for the *entire* sweep (Design Decisions #12). `bench-summary.py` computes mean/stdev/min/max/median/p95. |
| `plot-benchmark.py` | Turns `benchmark.csv` into 7 figures (box plot, histograms, CDF, time series, retransmit distribution + correlation, summary bar) as PNG+PDF, plus `stats.md` with 95% CIs and Pearson r. |
| `legacy/` | The QEMU/KVM VM-per-side harness this replaced. Kept for reference - see Design Decisions #1. |

## What `run.sh` actually does

1. `stage-bin.sh` - stage + relabel the fuse binaries (rootless).
2. One `pkexec` call, everything below in the same privileged block:
   1. Build the image if missing.
   2. Create the `fusenet` bridge network if missing.
   3. Tear down any leftover `rx`/`tx` pods from a previous run.
   4. Play `rx-pod.yaml`. Poll its log file for "listening on" (no root
      needed to read it - see Design Decisions #9).
   5. Read `rx`'s real IP via `podman inspect ... NetworkSettings.Networks.fusenet.IPAddress`.
   6. `sed` that IP into a rendered copy of `tx-pod.yaml`, play it.
   7. Poll both containers' state until `exited`.
   8. Tear down both pods and the network.
3. Back in the unprivileged shell: grep both log files for the result
   lines, diff the sha256 each side printed, print pass/fail.

`benchmark.sh` is the same shape, looped N times inside one `bench-loop.sh`
invocation instead of once, with per-iteration results appended to a CSV
instead of printed and discarded.

## Why root, in one line

Rootless podman's default networking (`pasta`) fails outright in this
environment for *any* bridge network - confirmed by reproducing it with a
bare `podman run --network <bridge>`, nothing specific to this harness.
Root podman uses real netavark bridge plumbing instead, no pasta involved.
Full detail in [Design Decisions](Net-Sim-Design-Decisions) #3.
