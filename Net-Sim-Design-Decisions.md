# Design decisions

Every non-obvious choice in `scripts/net-sim/`, in the order they came up
building it: the problem, what it looks like when it breaks, what was tried
or considered, and why the final choice won. Written from what actually
happened, not reconstructed after the fact.

## 1. Containers instead of VMs

**Problem**: the original harness (now `legacy/`) booted a full Fedora VM
per side under QEMU/KVM - `dnf --installroot` rootfs, a generic dracut
initramfs, a custom `guest-init.sh` as PID 1 - just to get a real kernel
network path instead of loopback (loopback lets fuse adapt into a 16 KiB
block a real link never would).

**Why containers work just as well**: two containers on a bridge network
*already are* two separate network namespaces joined by a veth/bridge pair
- a real kernel IP path, real 1500 MTU, no physical NIC in the loop. That's
exactly what the VMs were emulating with tap devices, minus the kernel
boot, minus the rootfs build, minus the initramfs.

**Tradeoff accepted**: containers share the host kernel - less isolation
than a VM. Irrelevant here; this is a throughput/correctness benchmark
harness, not a security boundary.

## 2. Podman, not Docker

Already installed on this Fedora host. Native `podman kube play` support
for Kubernetes-style Pod YAML, which maps directly onto "config lives in
YAML, not script flags." Rootless-capable in principle (see #3 for why that
didn't hold here). No daemon to run.

## 3. Rootful podman (via `pkexec`), not rootless

**Problem hit**: rootless podman's default networking (`pasta`) fails
outright in this environment, for *any* bridge network:

```
Error: setting up Pasta: pasta failed with exit code 1:
Failed to remount /: Permission denied
```

Confirmed this wasn't specific to the harness by reproducing it with a bare
`podman run --network <bridge-net> ...` - same error, nothing to do with
fuse or QUIC.

**Fix**: root podman doesn't go through pasta at all (real netavark bridge
plumbing, real `CAP_NET_ADMIN`). Batched the whole network/pod lifecycle
into one `pkexec` call per script invocation - same reason the old
`setup-net.sh` needed root for host bridge/tap devices, one graphical
password prompt instead of several.

**If this doesn't hold on your machine** (rootless bridging works fine, or
`pasta` isn't broken there): nothing here requires root in principle - the
`pkexec` wrapper exists purely to route around this one environment's
breakage.

## 4. Two separate pods, not one shared-netns pod

The *old* VM-in-pod design (`legacy/podman/pod.yaml`) put both VMs in **one**
pod's shared network namespace, with manually created tap devices inside
it - because rootless bridging was broken (see #3) and, at the time,
routing around it meant giving the pod raw `CAP_NET_ADMIN` and building the
bridge by hand *inside* that one shared netns. Two VMs each got their own
tap/virtio-net interface plugged into that internal bridge, so they were
still "two hosts" despite sharing a pod.

That's not what a container-bridge test should look like. The actual ask
was two *containers* with a real bridge *across* them - genuinely separate
network namespaces, not one namespace with manually multiplexed interfaces.
Once rootful podman was already the plan (root sidesteps the pasta problem
directly), there was no more reason to keep the shared-netns workaround:
`rx-pod.yaml` and `tx-pod.yaml` are separate Pod resources, each played
onto the same `fusenet` bridge network, each in its own netns.

## 5. SELinux: `container_file_t` relabel, not `spc_t`

**Problem hit**: executing the bind-mounted fuse binaries failed even after
`podman kube play`'s automatic hostPath relabel:

```
stdbuf: failed to run command 'fuse_quickstart_recv': Permission denied
```

`podman-kube-play(1)` documents that hostPath volumes get an automatic
SELinux shared label (`z`) - but that only covers read/write, not execute.
Fedora's enforcing SELinux blocks `container_t` from *executing* content off
a host bind-mount regardless.

**First instinct, rejected**: the old VM harness solved a similar-looking
problem - SELinux blocking `/dev/kvm`/`/dev/net/tun` passthrough - with
`securityContext.seLinuxOptions: {type: spc_t}` (a "super privileged
container" type, effectively unconfined). Tried the same fix here. Claude
Code's own auto-mode safety classifier flagged the edit as a security-weaken
action and blocked it, which was the right prompt to reconsider: `spc_t`
disables SELinux confinement for the *entire* container. That's proportionate
for genuine raw-device passthrough; it's overkill for "let it exec one
bind-mounted file."

**Actual fix**: `chcon -t container_file_t -R` the host directory once, in
`stage-bin.sh`. `container_file_t` is podman's own documented label for
exactly this case. No root needed to label files you own. No pod security
context changes at all - the pods stay fully confined.

## 6. Literal IP, not DNS, for the sender's peer address

**Problem hit**: with `PEER=rx` (a hostname) and QUIC-style DNS resolution
assumed, `fuse_quickstart_send` failed immediately:

```
send failed: configuration error
```

Traced to `src/proto/transfer.cpp` / `src/proto/udp_common.cpp`:
`UdpSocket::resolve()` calls `inet_pton()` only - no `getaddrinfo()`, no DNS,
anywhere in the path. Confirmed in `examples/quickstart_send.cpp`:
`cfg.host = argv[1]` goes straight through, unresolved. A hostname like
`rx` never works here, even though `aardvark-dns` (podman's embedded
resolver) would happily resolve it for anything else on the network.

**Fix**: `tx-pod.yaml`'s `PEER` is a literal `@RX_IP@` placeholder.
`run.sh` plays `rx` first, reads its real assigned address via
`podman inspect rx-app --format '{{.NetworkSettings.Networks.fusenet.IPAddress}}'`,
and `sed`s that into a rendered copy of `tx-pod.yaml` before playing it.

## 7. Caddy + curl for the QUIC comparison, not a QUIC stack built from source

Fedora's packaged `curl` already links `ngtcp2`/`nghttp3` (`curl -V` shows
`HTTP3` in its feature list) - HTTP/3 client support with nothing extra
installed. `caddy` is a packaged Fedora binary with automatic HTTP/3 and
zero-config TLS (`tls internal`, self-signed). Both stock `dnf`/`microdnf`
packages. Reaching for either over compiling `ngtcp2`/`quiche`/`lsquic`
by hand was the "already-installed dependency solves it" call - a from-source
QUIC stack would have added real build complexity for no benefit over what
Fedora already ships.

## 8. `curl --resolve` + a named Caddyfile site, not a bare `:443` block

**Problem hit**: the very first end-to-end test failed the TLS handshake
outright:

```
* TLS connect error: error:0A000438:SSL routines::tlsv1 alert internal error
```

...with **zero** corresponding log output from caddy - the request never
reached its HTTP layer. Root cause: a bare `:443` site block gives caddy's
automatic HTTPS no hostname to select a certificate for, and a client
connecting straight to an IP literal sends no SNI to match against. The
handshake fails before caddy's logging even engages.

**Fix**: named the site `quic-rx.local:443` in the Caddyfile, then had curl
send that name as both SNI and Host via `--resolve quic-rx.local:443:<real-ip>`
- the standard trick for testing an HTTPS server that has no real DNS entry.
`-k` (skip cert verification) alone doesn't fix this: it only disables the
*client's* validation of the cert it receives, it doesn't make the *server*
pick one to send in the first place.

## 9. Host-mounted, line-buffered, `tee`'d logs, not `podman logs`

**Goal**: watch a transfer live (`tail -f`) without needing root, even
though the pods themselves run rootful.

**Problem hit along the way**: piping the binary's output straight to `tee`
made it appear only at process exit, not live - because a program's stdout
switches from line-buffered to fully-buffered as soon as it's not a tty
(which a pipe isn't). Fixed with `stdbuf -oL -eL` wrapped around the actual
binary invocation, forcing line buffering regardless of what's downstream.

Logs land in a host-mounted `.cache/logs/` directory (world-readable, 644),
so `tail -f .cache/logs/rx.log` works as your own user with no `pkexec`
needed to watch a run in progress - only the pod lifecycle itself needs
root, not observing it.

## 10. `chown` on an `EXIT` trap, not as the last line

**Problem hit, for real, after a full 100-run benchmark completed
successfully**: `.cache/logs/` came back entirely `root:root`-owned,
blocking even reading the CSV output for plotting. The `chown` that was
supposed to hand it back to the invoking user was the literal last line of
the privileged block, *after* `podman kube down`/`podman network rm`. Under
`set -e`, if either of those teardown steps fails for any reason, the whole
block exits right there - `chown` never runs.

**Fix**: moved to `trap 'chown -R "$OWNER_UID:$OWNER_GID" ... 2>/dev/null || true' EXIT`
near the top of each privileged block (`run.sh`, `quic/run.sh`,
`bench-loop.sh`), so it runs unconditionally on any exit path, success or
failure.

## 11. `LANES` is the real "more cores" lever - there's no container CPU cap to raise

Asked at one point to "increase the core count assigned to the docker
machines." There wasn't one to raise: podman containers get the full host
core count by default - unlike the old VM harness, which genuinely capped
each guest to `-smp 4`, there's no VM to size here at all.

Traced the actual parallelism knob instead: `src/proto/transfer.cpp` spawns
exactly one `std::thread` per lane, for both send and receive
(`send_lane`/`recv_lane`). Lane count *is* core usage for this protocol.
`rx-pod.yaml` and `tx-pod.yaml` must agree on `LANES` - rx listens on
`base_port..base_port+LANES-1`, and tx has to send that same count of flows
or the two sides disagree on the port range entirely.

## 12. One `pkexec` prompt for the whole N-run benchmark sweep

Running the harness N times naively - N separate `run.sh` invocations - would
mean N interactive password prompts, impractical for N=100. Restructured
into a privileged worker script, `bench-loop.sh`, that loops internally
(build once, create the network once, then N iterations of
play/wait/record/teardown for each protocol), invoked by exactly one
`pkexec bash bench-loop.sh ...` from the unprivileged `benchmark.sh` entry
point. One password prompt, then fully unattended.

## 13. Generated outputs stay out of git; only the tooling is committed

`benchmark.csv`, the per-run logs, and the generated figures are all
reproducible from the committed scripts - so they live under `.cache/`
(gitignored), same convention the top-level repo already uses. Only
`*.sh`, `*.py`, `*.yaml`, and the `Containerfile`s are tracked. Rerun
`stage-bin.sh`/`benchmark.sh`/`plot-benchmark.py` to regenerate any of it.
