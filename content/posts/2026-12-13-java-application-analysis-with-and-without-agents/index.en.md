---
title: "Java Application Analysis in Practice: What to Measure, How to Investigate, and Where Agents Fit"
date: 2026-12-13T12:20:00-03:00
draft: false
tags: ["Java", "Performance", "JVM", "Profiling", "JFR", "MCP", "Agents", "Observability"]
author: "Matheus Oliveira"
slug: "java-application-analysis-with-and-without-agents"
summary: "The number tells you how much, the artifact tells you why, and the artifact's format determines whether a human or an agent can diagnose without guessing. A practical guide to multi-aspect Java application analysis with real JFR, async-profiler, NMT, JMH, Eclipse MAT, and MCP evidence."
description: "Practical guide to Java application performance analysis and diagnostics: open-model load, real TTFR and RSS, startup and runtime flamegraphs, Quarkus JFR, Native Memory Tracking, pidstat, JMH, agent-assisted analysis via Jafar MCP and jvm-heap-dump-mcp, plus production tools."
cover:
  image: "cover.png"
  vector: true
  alt: "Vector illustration of a JVM flamegraph connected to two analysis workflows: CLI and GUI (asprof, JMC, MAT, pidstat, JMH) and agents via CLI and MCP (jcmd, jfr, Jafar MCP, MAT MCP)"
  relative: true
---

Asking a teammate (or a coding agent) to "optimize this endpoint" by reading source code alone almost always turns into guesswork. Code can look spotless and still burn half your CPU in a repeated calculation, allocate megabytes per second in short-lived arrays, serialize requests behind a single `synchronized` monitor, leak native memory outside the heap, or stall on an unindexed SQL query outside the JVM.

In application analysis, **the number tells you how much, the artifact tells you why, and the artifact's format determines whether a human or an agent can investigate without guessing**.

To test every layer in practice, I built a checkout and billing Java microservice ([`checkout-profiling-service`](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox)) with five isolated, reproducible bottlenecks across its endpoints. Every number, event count, and output shown below comes from running that application on Java 25.

## The map of application analysis dimensions

Performance and diagnostics never fit into a single tool. Each question calls for a different source of evidence, both in the traditional workflow (a human using CLI tools or a GUI) and in an agent-assisted workflow:

| Dimension | Without agent (human / CLI / GUI) | With agent (CLIs / structured text / MCP) |
|---|---|---|
| **Load, throughput, and latency** | Hyperfoil, `wrk2` (open model), k6, Gatling, JMeter | Markdown/JSON summaries emitted by the load harness |
| **CPU, allocation, locks, and startup** | `async-profiler` (HTML flamegraphs, including `-agentpath` `event=wall` at startup), JFR + JMC, JProfiler, `speedscope` | Jafar MCP (`jfr_diagnose`, `jfr_use`, `jfr_tsa`, `jfr_compare`) + plain-text `jfr` exports |
| **Memory (Heap, Off-Heap, and RSS)** | Eclipse MAT, `jcmd` (`GC.heap_dump`, NMT), `ps`/`pmap`/`docker top`, GC logs | `jvm-heap-dump-mcp` (`get_leak_suspects`, `get_dominator_tree`), `nmt.txt` |
| **OS, threads, and concurrency** | `pidstat -t -u -w`, `perf`, thread dumps (`jcmd Thread.print`), JFR `VirtualThreadPinned` | `pidstat.txt`, thread-state analysis (`jfr_tsa`), text thread dumps |
| **Microbenchmark** | JMH (with `-prof gc`, `-prof jfr`, `-prof async`) | Reading JMH scorecards and inspecting generated `.jfr` files via Jafar |
| **Production and containers** | Cryostat (JFR in pods), continuous profiling (Pyroscope, Parca) | Collecting `.jfr`/`.pprof` files for Jafar analysis (reads JFR, HPROF, pprof, and OTLP) |
| **Outside the JVM (network, queues, DB)** | OpenTelemetry, Prometheus + Grafana, `EXPLAIN ANALYZE`, `pg_stat_statements` | Observability and database MCPs (Prometheus/Grafana/Postgres), OTLP traces in Jafar |

## First, measure without lying to yourself (the "how much")

Before opening a profiler, you have to trust your measurement. Flawed measurements send both you and your agent chasing the wrong bottleneck.

### Open vs. closed load models (coordinated omission)

Load generators running in a **closed model** (such as default `JMeter` or `wrk`) send a new request only after the previous one completes. If the server stalls for 200 ms on a GC pause or lock contention, the client waits and quietly slows down the arrival rate. Recorded latency looks far healthier than what real users experience, a measurement flaw known as **coordinated omission**.

**Open-model** tools like `wrk2` and `Hyperfoil` maintain a constant arrival rate regardless of how slowly the server responds. When the service falls behind, queues build up and appear unmistakably in tail latency percentiles (`p99`) and `unsent` request counts.

A single-line command avoids this trap during quick local checks:

```bash
jbang wrk2@hyperfoil -t2 -c100 -d30s -R 200 --latency http://localhost:8080/api/v1/payments/verify-signature
```

### Isolation, warmup, and repeatability

In comparative load runs, testing everything inside the same warm process skews the numbers. Sound JVM lab practices require:

1. **A fresh JVM per iteration**, preventing JIT optimizations or heap fragmentation from one rate from leaking into the next.
2. **Warmup and cooldown phases** excluded from the measured window, since C2 compilation and initial allocations distort tail latencies.
3. **Fixed heap sizing (`-Xms` equal to `-Xmx`)** so you do not measure heap expansion overhead mid-run.
4. **CPU isolation (`taskset` or cgroups)** between application, load generator, and database, while tracking how much CPU other host processes consumed during the measured window.

### Real TTFR vs. framework startup logs

The startup time printed in framework logs skips JVM bootstrap, class loading, and network initialization before the socket accepts traffic. The honest metric is **TTFR (Time to First Request)**: start the clock before launching the process and stop it only when the readiness endpoint (`/q/health/ready`) returns `200 OK`.

In our local run of the demo application (`make measure TOOL=ttfr`), polling `/q/health/ready` every 50 ms measured a TTFR of **1095 ms**. With a 1-second polling interval, that figure could drift by up to 1000 ms purely from script sampling error.

### Startup profiling with a wall-clock flamegraph (`-agentpath` + `event=wall`)

TTFR tells you how many milliseconds the application took to answer its first request, not where that second went. Attaching `asprof` after boot cannot profile startup because initialization is already over. Instead, launch the JVM with the profiler agent loaded from line zero via `-agentpath`:

```bash
java -agentpath:/path/to/libasyncProfiler.so=start,event=wall,file=artifacts/startup.html -jar target/quarkus-app/quarkus-run.jar
```

Two details matter here:

1. **Use `event=wall`, not just `event=cpu`:** much of startup does not burn CPU continuously; threads wait on class loading, I/O resolution, socket binding, and synchronization between JIT compiler threads (`C2Compiler`) and initialization. Wall-clock profiling captures elapsed time across those waits as well.
2. **Shut down cleanly with `SIGTERM`:** the profiler flushes the flamegraph HTML on JVM exit (which is why `make measure TOOL=startup` `wait`s for the process to terminate after `/q/health/ready` responds).

In our demo run, TTFR with the profiler agent attached was **1162 ms** (versus **1095 ms** without the agent) and produced the flamegraph below, separating JIT compilation, GC, `PosixSemaphore::wait`, and the event loop entering `epoll_wait`:

{{< flamegraph src="/flamegraphs/2026-12-13/startup.html" title="Interactive flamegraph: Startup (wall-clock)" height="540" caption="Hover over bars, click any frame to zoom in, or use the search icon to inspect bootstrap, JIT, and epoll_wait stacks." >}}

### Real RSS, never `docker stats`

In containers, relying on `docker stats` for memory sizing is a classic trap. `docker stats` routinely undercounts resident pages that cgroups actually count toward an `OOMKill`. To measure true Java process RSS, use OS-level tools directly:

```bash
# Locally by PID
ps -o rss= -p <PID>

# Detailed memory mappings
pmap -x <PID>

# Inside a container
docker top <CONTAINER> -o pid,rss,args
```

## Investigating the "why" inside the JVM (without agents)

Once a regression or slowdown is confirmed, each endpoint in `checkout-profiling-service` demonstrates a classic manual diagnostic angle.

### CPU, allocation, and lock contention

To pinpoint **where** CPU cycles or allocations are going, two tools form the core JVM toolkit:

1. **`async-profiler` (`asprof`)**: produces interactive HTML flamegraphs with minimal overhead using `-e cpu` (or `-e itimer` inside containers without `perf_events` access), `-e alloc` (allocation pressure), and `-e lock` (time spent waiting on contended monitors).
   - On `/api/v1/payments/verify-signature`, uncached iterative SHA-256 verification shows up immediately as a wide plateau in `cpu.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/cpu.html" title="Interactive flamegraph: CPU (/api/v1/payments/verify-signature)" height="560" caption="Click SignatureVerifier and MessageDigest.digest frames to zoom into the SHA-256 plateau." >}}

   - On `/api/v1/reports/statement`, per-line short-lived `byte[]` and `String` allocations dominate `alloc.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/alloc.html" title="Interactive flamegraph: Allocation (/api/v1/reports/statement)" height="480" caption="Click StatementExportService.exportStatement and String.<init> blocks to inspect allocation sizes." >}}

   - On `/api/v1/inventory/reserve`, a coarse-grained `synchronized` monitor across all SKUs appears in `lock.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/lock.html" title="Interactive flamegraph: Lock contention (/api/v1/inventory/reserve)" height="420" caption="Zoom into the rightmost stack to inspect monitor wait time inside InventoryLedgerService." >}}

2. **Java Flight Recorder (JFR)**: safe for production with low overhead (typically under 1% to 2% depending on the profile). Recording with `jcmd <PID> JFR.start settings=profile` captures all of these in a single `.jfr` file:
   - `jdk.ExecutionSample` and `jdk.ObjectAllocationSample`.
   - `jdk.VirtualThreadPinned`: on `/api/v1/tax/calculate` (which runs on a virtual thread on Java 25 and triggers a blocking static class initializer), the recording captured **2 pinning events** even during a short 10-second window.
   - **Custom domain events**: in `toolbox.jfr` (4.6 MB), `jfr summary` recorded **84,053 events** across 103 event types, including **3,198** `profiling.toolbox.AllocationBurst` events and **3,198** `profiling.toolbox.LockContention` events alongside HTTP and runtime telemetry.

Without a GUI, `jfr summary` and `jfr print --events ...` extract tables as plain text; with a GUI, **JDK Mission Control (JMC)** or **speedscope** (for flamegraphs) let you explore call stacks visually.

### Framework events in JFR (`quarkus-jfr`)

Raw JVM JFR shows which method is burning CPU or allocating objects, but by itself it does not tell you which HTTP route, REST resource, or `traceId` triggered that execution. Adding `quarkus-jfr` (`quarkus.jfr.enabled=true`) emits structured framework events right inside the same `.jfr` file:

- **`quarkus.Rest`:** records HTTP method, URI, `resourceClass`, `resourceMethod`, duration, and `traceId` on the executor thread (**13,428 events** captured in `artifacts/jfr-quarkus.txt`).
- **`quarkus.runtime`, `quarkus.application`, and `quarkus.extension`:** record version, execution mode (`JVM` or native), active profile, and loaded extensions (**6**, **6**, and **48** events in the recording).

This works in both JVM mode and native images (`quarkus.native.monitoring=jfr`), pairs directly with Cryostat's `Quarkus` recording template, and exports cleanly as text for agents via `jfr print --categories Quarkus`:

![Framework events captured by quarkus-jfr inside toolbox.jfr](quarkus-jfr-events.en.svg)

### Memory beyond the heap (Heap Dump, NMT, and GC logs)

Many `OOMKill` incidents happen while the Java heap still has headroom. Complete memory analysis requires three layers:

- **Heap Dump + Eclipse MAT:** captured on demand with `jcmd <PID> GC.heap_dump leak.hprof`. On `POST /api/v1/audit/snapshots`, we retain 8 snapshots of 1 MB inside a static list with no eviction policy. Opening the dump in Eclipse MAT (or running it in batch mode) reveals the exact **Dominator Tree** path to GC roots.
- **Native Memory Tracking (NMT):** enabled with `-XX:NativeMemoryTracking=detail` (adds roughly 5% to 10% overhead, making it great for staging and diagnostics rather than always-on prod). Running `make measure TOOL=memory` produced `nmt.txt` showing **429 MB committed** in total:
  - `Java Heap`: 280 MB
  - `GC`: 59 MB
  - `Code` (JIT / code cache): 17 MB
  - `Shared class space`: 14 MB
  - `Thread` (native stacks): 7 MB
  - `Class` and `Symbol`: 6 MB each
  - `Native Memory Tracking`: 3 MB

![Committed native memory breakdown by area from the NMT report](nmt-breakdown.en.svg)

- **GC logs (`-Xlog:gc*`):** measure actual collector pause time falling inside the load window, separating GC pressure from application slowness.

### Operating system and scheduling

If CPU utilization looks low while latency spikes, contention may sit in OS thread scheduling. Running `pidstat -t -u -w -p <PID> 1 30` breaks down user/kernel CPU per thread alongside **voluntary and involuntary context switches** (`cswch/s` and `nvcswch/s`), exposing threads blocking on I/O or being preempted under heavy concurrency.

### Microbenchmarks to test hypotheses (JMH)

Once a profiler flags a suspect, optimizing blindly can waste effort on something that does not move the needle. **JMH (Java Microbenchmark Harness)** isolates a hypothesis with controlled warmup and protection against dead-code elimination.

In the demo's `SignatureVerifierBenchmark`, we compared calling `MessageDigest.getInstance("SHA-256")` per invocation (`perCallDigest`) against reusing a thread-scoped instance (`reusedDigest`) on Java 25:

| Benchmark | `rounds = 1000` | `rounds = 40000` |
|---|---|---|
| `perCallDigest` | `10,684.5 ops/s` | `420.4 ops/s` |
| `reusedDigest` | `16,772.7 ops/s` | `422.1 ops/s` |

At 1,000 rounds, reusing `MessageDigest` delivered **~57% higher throughput**. At 40,000 rounds, the hashing loop itself dominates and the difference vanishes (`420.4` vs. `422.1 ops/s`). Without JMH, an engineer or agent could easily spend time eliminating `MessageDigest` lookup thinking it fixed a 40,000-round bottleneck.

![JMH comparison between perCallDigest and reusedDigest for 1000 and 40000 rounds](jmh-comparison.en.svg)

## What changes with agents (in practice)

Coding agents cannot click through a JMC GUI or zoom into a 94 KB HTML flamegraph, nor can you paste a 4.6 MB `.jfr` or 31 MB `.hprof` binary into a prompt without blowing up the context window.

For an agent to perform real runtime diagnostics, we change the **evidence delivery contract** across two levels.

### Level 1: direct CLIs and structured text artifacts (no MCP needed)

One key detail people often overlook is that **agents do not need an MCP server for everything**. With terminal access, coding agents are remarkably capable CLI operators: they can run the exact same diagnostic commands an engineer uses, pick plain-text output formats, and filter results before bringing them into the context window.

In practice, an agent can both invoke CLIs directly and read pre-generated files in `artifacts/`:

- **Live JVM and OS inspection:** run `jcmd <PID> Thread.print`, `jcmd <PID> VM.native_memory summary.diff`, `pidstat -t -u -w`, `ps -o rss=`, `curl -s localhost:8080/q/metrics`, or `psql` with `EXPLAIN ANALYZE`, piping output through `grep`, `awk`, `jq`, and `head`.
- **Compact text profiling:** capture collapsed stacks with `asprof -o collapsed` (instead of heavy HTML), extract tables with `jfr summary` and `jfr print --events ...`, or drive `jbang wrk2@hyperfoil` against an isolated endpoint.
- **Scripted text artifacts:** read `jfr-summary.txt`, `jfr-quarkus.txt`, `jfr-custom.txt`, `nmt.txt`, `pidstat.txt`, and Markdown/JSON benchmark summaries.

With targeted CLIs and plain-text outputs alone, an agent can already answer which custom event fired most often, which thread is accumulating `nvcswch/s`, or how native memory splits between `Thread` and `Code`.

### Level 2: specialized MCP servers for binaries and deep correlations

When the investigation requires walking large binary files (`.jfr`, `.hprof`), computing dominator trees, or running USE/TSA correlations and baseline diffs without dozens of shell round-trips, specialized MCP servers **index and compress the analysis before returning it to the model**. In the demo, `.mcp.json` registers two local servers:

```json
{
  "mcpServers": {
    "jafar": { "command": "jbang", "args": ["jafar-mcp@btraceio", "--stdio"] },
    "memory-analyzer": { "command": "npx", "args": ["-y", "jvm-heap-dump-mcp"] }
  }
}
```

Running both MCPs directly on the demo's artifacts produced these real results:

1. **[Jafar MCP](https://github.com/btraceio/jafar) (`toolbox.jfr`, 84,053 events):**
   - Calling `jfr_diagnose` distilled the entire recording into a few kilobytes of structured JSON:
     - **CPU hotspot:** `sun/security/provider/ByteArrayAccess.i2bBig` accounting for **54.2%** of the **1,634** samples.
     - **GC:** **168** collections totaling **169.57 ms** (**1.01 ms** average).
     - **Automatic warning:** **1,002** exceptions thrown in the window (`WARNING: High exception rate`), surfacing an issue that would go unnoticed if you only checked CPU.
   - Beyond initial triage, Jafar exposes `jfr_use` (USE method), `jfr_tsa` (thread states), and `jfr_compare` / `profile_compare`, letting an agent diff a current recording against a baseline and report only statistically significant regressions. It also reads HPROF, `pprof`, and OTLP traces.

![Summary of Jafar MCP automated triage via jfr_diagnose](agent-jafar-diagnose.en.svg)

2. **[Heap Dump MCP (`jvm-heap-dump-mcp`)](https://github.com/Djaler/jvm-heap-dump-mcp) (`leak.hprof`, 31 MB on disk):**
   - `open_heap_dump` opened the session showing **16.77 MB** used heap (**190,113** objects, **7,963** classes, **3,130** GC roots).
   - `get_leak_suspects` (Eclipse MAT's automatic heuristic) returned `"No leak suspects found."`, because 8 MB retained with generous heap headroom did not trip the default OOM suspect threshold.
   - Next, `get_dominator_tree` listed the top 10 retainers and put the root cause on row 1:
     - `#1`: `dev.omatheusmesmo.demo.profiling.audit.AuditCacheService` with **16 B** shallow heap and **8.00 MB** retained heap (**47.7% of all live heap**).

![Comparison between get_leak_suspects and get_dominator_tree in Heap Dump MCP](agent-mat-dominator.en.svg)

That contrast highlights an important operational lesson: **an agent equipped with the right tools does not stop at the first negative answer**. When automatic leak detection stayed silent, inspecting the dominator tree immediately pinpointed the exact retaining class.

### Where agents excel and where humans stay in charge

- **What to delegate to the agent:** first-pass triage of `.jfr` and `.hprof` files, baseline-vs-PR diffing (`jfr_compare`), cross-referencing multiple artifacts (`nmt.txt` + `pidstat.txt` + `jfr_diagnose` + source code), and drafting testable hypotheses.
- **What stays with the human:** designing unbiased experiments (open-model load, CPU isolation, warmup windows), verifying whether a proposed fix holds up under realistic load, and deciding architectural trade-offs (such as replacing a global `synchronized` lock with per-key locking, partitioning, or a lock-free structure).

## What else can be used in production

Real diagnostics rarely stop on a developer laptop. Production environments add strict constraints: you do not want to restart a pod to attach a profiler, nor pay steep continuous overhead:

- **Continuous JFR and Kubernetes:** running `asprof` ad-hoc inside a locked-down pod is not always possible. **Cryostat** manages JFR recordings in containers via an operator or sidecar, pairing with the `Quarkus` template (including native images via `quarkus.native.monitoring=jfr`) so you can download `.jfr` recordings into the exact same JMC or Jafar workflow. For continuous telemetry without writing files to disk, **JFR Event Streaming (JEP 349)** lets consumers read events from the live JVM in real time.
- **24/7 continuous profiling:** tools like **Grafana Pyroscope**, **Parca**, **Elastic Universal Profiling**, **Datadog Continuous Profiler**, **AWS CodeGuru Profiler**, and **Google Cloud Profiler** keep historical CPU and allocation profiles at minimal overhead (typically under 1% to 2%), letting you compare yesterday's flamegraph with an incident window. The ecosystem is also converging around **OpenTelemetry Profiles (OTLP)**.
- **eBPF profiling (zero JVM instrumentation):** when you cannot even add JVM flags or Java agents, Linux kernel eBPF collectors (**Parca Agent**, **Grafana Beyla / Pyroscope eBPF**, **Pixie**, alongside **`perf`** and **`bpftrace`**) capture kernel and user-space stacks from outside the process.
- **Live diagnostics without restarts:** **Arthas** (with commands like `trace`, `watch`, `stack`, `thread -n`, and `profiler`) lets you inspect method arguments, return values, and bottlenecks on a running JVM without restarting it, complementing built-in JDK utilities (`jcmd`, `jstat`, `jstack`).
- **OOM and GC safety nets in production:** no container should ship without automatic heap capture on OOM (`-XX:+HeapDumpOnOutOfMemoryError`, `-XX:HeapDumpPath=/dumps/heap.hprof` pointing to a persistent volume, and `-XX:+ExitOnOutOfMemoryError` so the orchestrator recycles the pod quickly), paired with rotating GC logs (`-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20M`) for analysis in **GCEasy** or **GCViewer**.
- **Lab orchestration and continuous regression tracking:** when benchmarks move from a laptop to dedicated hardware, **qDup** orchestrates reproducible remote runs while **Horreum** stores historical result series and flags regressions automatically on every commit.
- **Distributed observability, APM, and databases:** no JVM profiler will fix a missing SQL index or a stalled downstream HTTP call. **OpenTelemetry** (distributed traces in **Grafana Tempo** or **Jaeger**, metrics, and logs), **Micrometer + Prometheus / VictoriaMetrics / Mimir + Grafana** (the demo already exposes `/q/metrics` and `/q/health/ready`, and **exemplars** link p99 chart spikes straight to a `traceId`), full APMs (**Dynatrace**, **New Relic**, **Instana**), and database analysis (**`EXPLAIN ANALYZE`**, `pg_stat_statements`) complete the picture. On the agent side, Prometheus, Grafana, and PostgreSQL MCPs let an agent correlate an endpoint latency spike with a slow SQL query in the same investigation.
- **Flamegraph visualization and comparison:** beyond `async-profiler`'s native HTML output, viewers like **[`speedscope`](https://github.com/jlfwong/speedscope)** and **differential flamegraphs** help compare before and after a change in a single chart.

## Reproduce it locally

All source code for the sample service, load, profiling, NMT, TTFR, `pidstat`, JMH scripts, and MCP configuration lives on `main` in [`quarkus/profiling-toolbox`](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox).

With Java 25, JBang, and Node.js installed:

```bash
make test
make setup
make measure TOOL=startup
make run
DURATION=10 make profile TOOL=all
make stop
```

Once complete, the artifacts sit under `artifacts/`, ready to inspect in your browser/JMC/MAT or explore through an MCP-enabled agent.

## Resources

### Used in the demo and this article

**MCP servers configured in `.mcp.json`:**

- [Jafar MCP](https://github.com/btraceio/jafar) (run via `jbang jafar-mcp@btraceio --stdio` against `toolbox.jfr` with `jfr_diagnose`, `jfr_use`, `jfr_tsa`, `jfr_compare`, plus HPROF/pprof/OTLP support)
- [jvm-heap-dump-mcp](https://github.com/Djaler/jvm-heap-dump-mcp) (registered as `memory-analyzer` via `npx -y jvm-heap-dump-mcp`, run against `leak.hprof` with `open_heap_dump`, `get_leak_suspects`, and `get_dominator_tree`)

**Tools executed locally:**

- [async-profiler](https://github.com/async-profiler/async-profiler) (`asprof` for `cpu.html`, `alloc.html`, and `lock.html`, plus `-agentpath` with `event=wall` for `startup.html`)
- [Hyperfoil](https://hyperfoil.io) (`jbang wrk2@hyperfoil` for open-model load generation and the shared `make bench` harness)
- [Quarkus JFR](https://quarkus.io/guides/jfr) (`quarkus-jfr` extension + JDK `jcmd` and `jfr` tools for `quarkus.Rest`, `VirtualThreadPinned`, and `profiling.toolbox.*` events)
- [Eclipse MAT](https://eclipse.dev/mat) (engine behind `memory-analyzer` MCP and batch reporting on `leak.hprof`)
- [OpenJDK JMH](https://github.com/openjdk/jmh) (`SignatureVerifierBenchmark` comparing `perCallDigest` and `reusedDigest`)
- [JBang](https://jbang.dev) (zero-install runner for `wrk2@hyperfoil` and `jafar-mcp@btraceio`)

**Configured in the demo (require a cluster or external infrastructure):**

- [Cryostat](https://cryostat.io) (documented in `docs/cryostat.md` for JFR collection in Kubernetes pods)
- [qDup](https://github.com/Hyperfoil/qDup) and [Horreum](https://github.com/Hyperfoil/Horreum) (`lab/qdup.yaml` and `scripts/horreum.sh` ready for remote lab orchestration and continuous regression tracking)

**Demo source code:**

- [`omatheusmesmo/demos` (`quarkus/profiling-toolbox`)](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox)

### Other production and visualization tools

- [Grafana Pyroscope](https://grafana.com/oss/pyroscope/) and [Parca](https://www.parca.dev) (continuous profiling in production and via eBPF)
- [Arthas](https://arthas.aliyun.com/en/) (live JVM diagnostics without restarting the process)
- [OpenTelemetry](https://opentelemetry.io) (distributed traces, metrics, logs, and exemplars)
- [speedscope](https://github.com/jlfwong/speedscope) (interactive flamegraph viewer)
