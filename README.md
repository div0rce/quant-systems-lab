<p align="center"><img src="docs/readme/banner.svg" alt="Quant Systems Lab" width="100%"></p>

**A deterministic C++20 exchange simulator: binary TCP order gateway, price-time-priority matching engine, UDP market-data feed, and an append-only log whose replay rebuilds byte-identical state.**

[![CI](https://img.shields.io/github/actions/workflow/status/div0rce/quant-systems-lab/ci.yml?branch=main&label=CI&logo=github)](https://github.com/div0rce/quant-systems-lab/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/tag/div0rce/quant-systems-lab?label=release&sort=semver)](CHANGELOG.md)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus)](CMakeLists.txt)
[![license](https://img.shields.io/github/license/div0rce/quant-systems-lab)](LICENSE)

The hard problem is making a low-latency engine you can also trust. The core is a pure state machine
(integer-tick prices, logical time, no wall-clock reads), so any run can be reproduced from its log,
and an independent OCaml implementation of the same rules checks the C++ engine's answers.

## Highlights

- **90.6 ns per order-book add/modify/cancel** and **16.1 ns per `NewOrder` encode + decode**.
  In-process synthetic microbenchmark, Apple M2 (aarch64), Fedora Asahi Linux, GCC 16, Release.
  No network, disk, or kernel path. Source: [`results/latest.txt`](results/latest.txt).
- **p50 / p99 of 83 / 209 ns per new limit order** on a steady-state deep book (~512 resting
  orders), same machine. Includes ~12 ns of clock-read overhead per op.
  Source: [PERFORMANCE.md](PERFORMANCE.md).
- **35% fewer allocations per order (4.09 to 2.67) and 6.8% fewer cycles per order** from v0.1.0 to
  v0.2.2, found with `perf` and flamegraphs and measured with hardware counters on the same host and
  harness.
- **Cross-language differential testing.** CI replays 64 seeded command streams through the C++
  engine and the OCaml oracle; a shrinker reduces any mismatch to a minimal case.
- **6 CI jobs gate every pull request:** build and tests (272 passing), ASan + UBSan,
  ThreadSanitizer on the concurrency tests, the OCaml verifier, the differential sweep, and a check
  that GCC and Clang builds produce byte-identical fixtures.

[![Matching-engine flamegraph](results/flamegraph.svg)](results/flamegraph.svg)

*Where the cycles go: `make flamegraph` output, about 20k `perf` samples of a warm order flow.
Order-book insertion and matching dominate. Sampling profile for finding hot symbols, not a latency
claim.*

## Quick start

Needs a C++20 compiler (GCC or Clang), CMake `>= 3.24`, and Ninja. The OCaml differential tests also
need OCaml and dune (`brew install ocaml dune`).

```bash
make build     # configure + build (auto-configures on a fresh clone)
make test      # unit / integration / property / concurrency suite
make demo      # end-to-end local demo on loopback
```

`make demo` runs two things on loopback:

1. **Replay and recovery.** Generates a deterministic synthetic command log (seed 42), inspects it
   with `qsl-loginspect`, then rebuilds engine state from it with `qsl-replay`.
2. **TCP round-trip.** Starts `qsl-gateway` on `127.0.0.1:9009`, sends a `NewOrder` and a `Heartbeat`
   with `qsl-client`, and prints the `Ack` / `HeartbeatAck`.

More targets: `make check` (format + build + test), `make asan` / `make tsan`, `make bench` /
`make bench-diff` / `make bench-storage`, `make flamegraph`, `make perf-stat` / `make perf-record`,
`make check-fixtures` / `make determinism`. The `qsl-perfeval` harness behind PERFORMANCE.md is a
build target too.

> The gateway is **unauthenticated** and binds **loopback only**. It is a local simulator for
> demonstration, not a venue. Do not expose it on a public interface.

## Status

Feature-complete as a local simulator at v0.2.2 (4 tagged releases). It is **not** a real exchange,
a trading strategy, or connected to live markets. Every number is a single-machine, in-process
measurement, not production or end-to-end latency. All claims are self-certified; no external review
has happened yet. See [honest limits](#honest-limits).

---

## How it works

<p align="center"><img src="docs/readme/how-it-works.svg" alt="Animated diagram, step by step: 1. Orders arrive as binary or FIX-style frames. 2. The gateway runs risk checks. Bad orders bounce. 3. The C++ engine matches by price, then time. 4. Every event goes into an append-only log. 5. CI sends the same commands to an OCaml engine. 6. Events are diffed. Any difference fails the build." width="720"></p>

Clients send fixed-width binary orders over TCP. A gateway runs deterministic pre-trade risk checks.
A multi-symbol matching engine applies them and emits a strictly increasing event stream that feeds
a market-data publisher and an append-only log. Replaying that log on a fresh engine rebuilds
byte-identical state, so every run is reproducible and debuggable straight from the log.

## The numbers

Measured on a bare-metal Apple M2 (aarch64), Fedora Asahi, GCC 16, Release. The hot path was profiled
with `perf` and flamegraphs; the table compares the **v0.1.0 first release to v0.2.2** on the same
host and harness (baseline storage, deep book). Full evidence and the mechanism behind each change
are in **[PERFORMANCE.md](PERFORMANCE.md)**.

<table>
<tr>
<td width="50%">

| Hot path (deep book) | v0.1.0 | v0.2.2 |
|---|--:|--:|
| **Allocations / order** | 4.09 | **2.67** |
| **Cycles / order** | 310.7 | **289.5** |
| Instructions / order | 1215 | **1157** |
| IPC | 3.91 | **4.00** |
| Branch-miss rate | 2.01% | **1.68%** |
| p50 / p99 latency | 83 / 209 ns | 83 / 209 ns |

`-35%` allocations/order, `-7%` cycles/order, branch-miss rate down 16% relative (0.33 points),
determinism preserved. The latency distribution did not change; the win is allocations and cycles.

</td>
<td width="50%">

| Quality bar | |
|---|---|
| Tests | **272** passing (`make check`) |
| Coverage | unit, integration, property, concurrency, shell |
| Sanitizers | ASan + UBSan (aborting) on the full suite; TSan on the concurrency tests |
| Determinism | fixtures byte-identical across GCC and Clang |
| Oracle | independent **OCaml** replay engine agrees |
| Prices | integer ticks, never floating point |

</td>
</tr>
</table>

Cache-miss counters are reported as **unavailable**, not estimated: the Apple Silicon PMU does not
expose them ([issue #90](https://github.com/div0rce/quant-systems-lab/issues/90)).

## Where the cycles go

The flamegraph at the top is rendered by `make flamegraph` with `perf --call-graph fp` and a
dependency-free Python stackcollapse (no external FlameGraph toolkit). It captures roughly 20k
samples of a warm, bounded order flow, fully symbolized, with zero `[unknown]` frames.

> Software cpu-clock sampling for hot-symbol investigation, not a latency claim. Frame width is
> proportional to on-CPU samples. The before/after call graphs behind the tuning live in
> [docs/performance/](docs/performance/). GitHub renders the SVG statically; download the raw file
> for interactive zoom and search.

## Microbenchmarks

Single-process, in-process, hot-cache, Release. These **exclude** network I/O, disk `fsync`, the
kernel/socket path, and allocator tuning. Useful for regression detection and order-of-magnitude
framing only, never production throughput. One machine; numbers differ by hardware. Full output in
[`results/latest.txt`](results/latest.txt).

| Scenario (synthetic) | ns/op |
|---|--:|
| Order book add / modify / cancel | 90.6 |
| Protocol `NewOrder` encode + decode | 16.1 |
| Gateway session, crossing order with fill | 102.3 |
| Matching-engine flow (apply) | 91.4 |
| Replay from command log | 101.3 |

Reproduce with `make bench`. These micro scenarios hold a near-empty order index, so they do not
exercise the deep-book steady state where the engine wins land (that is what [PERFORMANCE.md](PERFORMANCE.md)
measures). Methodology in [docs/benchmarking.md](docs/benchmarking.md) and
[docs/linux_performance.md](docs/linux_performance.md).

## Architecture

```mermaid
flowchart LR
    client[TCP client] -->|binary frames| gw[Order gateway]
    gw --> risk{Risk checks}
    risk -->|reject| client
    risk -->|accept| eng[Matching engine]
    eng -->|ack / fill| gw
    gw -->|responses| client
    eng -->|engine events| pub[Market-data publisher]
    eng -->|append| log[(Append-only event log)]
    pub -->|UDP feed| sub[Market-data subscriber]
    log -.->|replay re-applies commands, rebuilding identical state| rec[Recovered engine]
```

| Layer | Namespace | What it does |
|---|---|---|
| Core domain | `qsl::core` | Integer-tick prices, IDs, logical time, enums, invariants |
| Binary protocol | `qsl::protocol` | Fixed-width big-endian frames, explicit byte (de)serialization |
| Order book | `qsl::engine` | Price-time priority, partial fills, cancel and modify |
| Matching engine | `qsl::engine` | Multi-symbol routing, deterministic sequencing, snapshots |
| Risk and gateway | `qsl::gateway` | Pre-trade checks, in-process and TCP order entry |
| Market data | `qsl::feed` | Trade and top-of-book messages, UDP publisher, gap detection |
| Event log and replay | `qsl::replay` | Append-only log, deterministic replay and recovery |

Full design in [docs/architecture.md](docs/architecture.md). The tested guarantees are enumerated in
[docs/invariants.md](docs/invariants.md).

## What is actually interesting here

- **Determinism as a feature, not an accident.** The engine never reads wall-clock time and never
  uses floating point for price. Replaying the log on a cold engine yields byte-identical snapshots,
  checked in CI across two compilers.
- **An independent OCaml oracle.** A second engine, written functionally in OCaml (`ocaml/`),
  replays the same command streams and must compute the same snapshot. A seeded C++ property
  generator and a delta-debugging shrinker hunt for any disagreement and minimize it. This is
  cross-language differential testing, not a unit test.
- **Profiled, then optimized, then measured.** The hot path was found with `perf` and flamegraphs,
  tuned (`try_emplace`, hash load-factor), and the win was documented with hardware counters in
  [PERFORMANCE.md](PERFORMANCE.md), including a correction where the counters disproved the original
  hypothesis.
- **Hardened on purpose.** The acceptors survive `EINTR`, transient accept errors, and fd
  exhaustion; the UBSan gate aborts on the first violation (it used to silently recover); malformed
  frames, log records, and CLI args are rejected, not crashed on.

## Cross-language differential testing (OCaml)

The C++ engine is the system under test; an **independent OCaml engine** replays the same command
streams and must compute the same final snapshot. In one breath: a seeded C++ property generator
produces command streams spanning the full command space (valid/invalid, duplicate/reused ids,
unknown symbols, IOC/market, cancel/modify, multi-symbol); the C++ engine exports a fixture; OCaml
replays the **commands only**; a differential test asserts its snapshot equals the C++ snapshot (best
bid/ask, level aggregates, order counts, last seq, trade count); and a shrinker reduces any
disagreement to a minimal counterexample. Fifty committed fixtures are golden-regenerated and
hash-manifest checked so they cannot drift, and a CI sweep replays seeds 1 to 64 on the fly.

This is cross-language differential plus property testing. It is **not** formal verification or a
correctness proof. Architecture and the exact "what this proves and does not prove" in
[docs/differential_testing.md](docs/differential_testing.md) and
[docs/property_testing.md](docs/property_testing.md). Build and run with `cd ocaml && dune runtest`.

## Honest limits

- **Synthetic and local.** No real market data, no venue connectivity, no order types beyond
  limit/market with GTC/IOC.
- **Microbenchmarks, not end-to-end latency.** See the caveats above the benchmark table.
- **Networking is scoped.** Loopback-only, unauthenticated TCP order entry plus a UDP feed. Both
  paths are hardened (connection cap, `EINTR` retry, accept-error and fd-exhaustion survival, per-tick
  accept fairness, UDP send-error counting) but this is robustness, not DoS protection or a capacity
  claim. Details in [docs/socket_gateway.md](docs/socket_gateway.md) and
  [docs/socket_hardening.md](docs/socket_hardening.md).
- **Perf evidence is partial.** Real Apple M2 PMU counters for cycles, instructions, branches, and
  branch-misses; cache counters are unsupported by this PMU
  ([#90](https://github.com/div0rce/quant-systems-lab/issues/90)). NUMA evidence is single-node.
- **Not production-hardened.** Persistence is a single append-only log with explicit durability
  modes and SIGKILL-validated torn-tail recovery ([docs/persistence.md](docs/persistence.md)), but no
  power-loss validation, no clustering, no exchange-grade clearing.

## Layout

```text
include/qsl/   public headers          src/          implementation
apps/          9 CLI tools             tests/        unit + invariant + fuzz tests
ocaml/         independent replay      docs/         design docs, ADRs, PERFORMANCE assets
               verifier + oracle       results/      benchmark + perf artifacts
scripts/       demo, bench, fixture, determinism, and perf/flamegraph helpers
```

## Review status

Every claim is currently **self-certified** (no external review has happened yet). Technical
criticism is invited, see [docs/review_request.md](docs/review_request.md) with the auditable outcome record in
[docs/review_feedback.md](docs/review_feedback.md). The build plan is in
[MILESTONES.md](MILESTONES.md); incremental decisions in [PROGRESS.md](PROGRESS.md).

Licensed under the [MIT License](LICENSE). See [CONTRIBUTING.md](CONTRIBUTING.md) for the
branch-per-milestone workflow, [SECURITY.md](SECURITY.md) for the loopback-only network caveats, and
[CHANGELOG.md](CHANGELOG.md) for history.

---

Built by Moustafa Nasr · [github.com/div0rce](https://github.com/div0rce) · [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
