## Hi, I'm Vanderhell 👋 [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/U4Q721ZX4J)

I build industrial software, embedded firmware tools, and small deterministic engines for systems that have to keep working when conditions are not ideal.

My work focuses on practical **C99**, **C#**, and **C++** tooling for:

- embedded firmware
- industrial software and communication
- diagnostics and reliability
- storage and power-loss recovery
- data acquisition
- constrained edge systems

> Build tools that are small enough to understand, strict enough to trust, and useful outside of demos.

My usual design bias:

- deterministic behavior
- clear contracts and failure modes
- small integration surfaces
- zero or minimal dependencies
- caller-owned state where possible
- bounded memory and execution where practical
- tests before claims

🌐 **Project documentation:** [vanderhell.github.io](https://vanderhell.github.io)

---

## LOX — Liquid Oxygen for Embedded Systems

**LOX** is the technical brand for my embedded and systems projects. The name represents concentrated engineering: compact code, high pressure, predictable behavior, and systems that can be tested instead of guessed.

The LOX family consists of focused libraries rather than one large framework:

- [`loxdb`](https://github.com/Vanderhell/loxdb) — deterministic embedded database for constrained systems and microcontrollers
- [`loxdb_pro_docs`](https://github.com/Vanderhell/loxdb_pro_docs) — public API documentation for the commercial `loxdb_pro` modules
- [`loxdust`](https://github.com/Vanderhell/loxdust) — verified persistent object storage with recovery operations
- [`loxbudget`](https://github.com/Vanderhell/loxbudget) — heap-free admission control based on resource budgets
- [`loxboot`](https://github.com/Vanderhell/loxboot) — zero-heap bootloader core with A/B slots and rollback-oriented flow
- [`loxguard`](https://github.com/Vanderhell/loxguard) — supervised execution boundaries and failure evidence
- [`loxalarm`](https://github.com/Vanderhell/loxalarm) — deterministic alarm-state core
- [`loxseq`](https://github.com/Vanderhell/loxseq) — power-loss-aware step sequencer
- [`loxperm`](https://github.com/Vanderhell/loxperm) — permissive and interlock evaluator
- [`loxsort`](https://github.com/Vanderhell/loxsort) — constraint-aware deterministic sorting
- [`loxc`](https://github.com/Vanderhell/loxc) — trainable codec for domain-specific text payloads

---

## Embedded C99 projects

- [`axiom-one`](https://github.com/Vanderhell/axiom-one) — focused deterministic primitives for common embedded problems
- [`GrayGyre`](https://github.com/Vanderhell/GrayGyre) — allocation-free Gray-code data-placement primitive for spreading adjacent indices across logical cells
- [`skipspace`](https://github.com/Vanderhell/skipspace) — heap-free traversal and subtree skipping for large implicit constrained search spaces
- [`ImplicitNet`](https://github.com/Vanderhell/ImplicitNet) — allocation-free deterministic implicit networks with reversible mappings and routing
- [`Orbitra`](https://github.com/Vanderhell/Orbitra) — deterministic reversible traversal of bounded integer domains
- [`microcodec`](https://github.com/Vanderhell/microcodec) — heap-free C99 compression codecs for embedded sensor and binary data
- [`Runa`](https://github.com/Vanderhell/Runa) — bounded MCU execution runtime for host-defined hardware jobs
- [`Aervault`](https://github.com/Vanderhell/Aervault) — allocation-free persistent records for microcontrollers
- [`SILITRA`](https://github.com/Vanderhell/SILITRA) — ESP32 hardware identity manifests and deterministic fingerprints
- [`micro-toolkit`](https://github.com/Vanderhell/micro-toolkit) — collection of small, composable embedded C99 libraries
- [`micronet`](https://github.com/Vanderhell/micronet) — LAN-first messaging for embedded nodes and desktop diagnostics
- [`uMesh`](https://github.com/Vanderhell/uMesh) — lightweight ESP32 mesh networking over raw 802.11
- [`iotspool`](https://github.com/Vanderhell/iotspool) — persistent store-and-forward MQTT queue

### Micro toolkit

- [`microsh`](https://github.com/Vanderhell/microsh) — debug shell with history and tab completion
- [`microlog`](https://github.com/Vanderhell/microlog) — multi-backend structured logging
- [`microfsm`](https://github.com/Vanderhell/microfsm) — table-driven finite-state machine engine
- [`microres`](https://github.com/Vanderhell/microres) — retry, backoff, circuit breaker, and rate limiter
- [`microconf`](https://github.com/Vanderhell/microconf) — schema-driven configuration with CRC and flash storage
- [`microcbor`](https://github.com/Vanderhell/microcbor) — minimal CBOR encoder and decoder
- [`micoring`](https://github.com/Vanderhell/micoring) — lock-free SPSC ring buffer
- [`microtimer`](https://github.com/Vanderhell/microtimer) — one-shot and periodic software timers
- [`microbus`](https://github.com/Vanderhell/microbus) — topic-based event and publish/subscribe bus

### Safety, monitoring, and recovery

- [`microhealth`](https://github.com/Vanderhell/microhealth) — runtime health monitoring
- [`microwdt`](https://github.com/Vanderhell/microwdt) — per-task software watchdog
- [`microboot`](https://github.com/Vanderhell/microboot) — boot and crash-loop recovery manager
- [`microassert`](https://github.com/Vanderhell/microassert) — unified panic system
- [`microota`](https://github.com/Vanderhell/microota) — OTA update flow with commit and rollback
- [`microflash`](https://github.com/Vanderhell/microflash) — unified flash abstraction
- [`panicdump`](https://github.com/Vanderhell/panicdump) — persistent Cortex-M3/M4 crash dumps
- [`MCU-Malloc-Tracker`](https://github.com/Vanderhell/MCU-Malloc-Tracker) — deterministic heap diagnostics for bare-metal MCUs
- [`nvlog`](https://github.com/Vanderhell/nvlog) — power-loss-safe append log
- [`microtest`](https://github.com/Vanderhell/microtest) — single-header C test framework

### Safer embedded C and cryptography

- [`defer`](https://github.com/Vanderhell/defer) — automatic resource cleanup through `DEFER()`
- [`cguard`](https://github.com/Vanderhell/cguard) — scope guards and result types for C
- [`safemath`](https://github.com/Vanderhell/safemath) — checked arithmetic and buffer sizing
- [`microcrypt`](https://github.com/Vanderhell/microcrypt) — SHA-256, HMAC-SHA256, and AES-128 ECB/CBC/GCM
- [`microdh`](https://github.com/Vanderhell/microdh) — minimal X25519 key exchange

### Deterministic math, signal, and data primitives

- [`SequenceState`](https://github.com/Vanderhell/SequenceState) — fixed-size C11 primitives for reversible traces and composable ordered ranges
- [`EquiShift`](https://github.com/Vanderhell/EquiShift) — deterministic constraint-preserving transfers for embedded systems
- [`BoundedReversiblePermutation`](https://github.com/Vanderhell/BoundedReversiblePermutation) — seeded reversible permutation for bounded integer domains
- [`BoundedReversibleCycle`](https://github.com/Vanderhell/BoundedReversibleCycle) — reversible full-cycle traversal of bounded integer domains
- [`Reverspace`](https://github.com/Vanderhell/Reverspace) — deterministic reversible traversal of implicit state spaces
- [`CubeRank`](https://github.com/Vanderhell/CubeRank) — reversible mapping between centered signed 3D coordinates and integer indices
- [`MobiusTrajectory`](https://github.com/Vanderhell/MobiusTrajectory) — reversible 256-bit linear transform over GF(2)
- [`Cyclaxis`](https://github.com/Vanderhell/Cyclaxis) — exact endpoint arithmetic for paths whose directions are roots of unity
- [`signumera`](https://github.com/Vanderhell/signumera) — embedded filtering, pulse analysis, windowing, and signal measurements
- [`estimora`](https://github.com/Vanderhell/estimora) — bounded sensor statistics including histograms, quantiles, entropy, and medians
- [`certivox`](https://github.com/Vanderhell/certivox) — CRC profiles, streaming CRC, Hamming codes, and SECDED error correction
- [`binavex`](https://github.com/Vanderhell/binavex) — bit masks, permutations, Gray coding, parity, and bitset operations
- [`stabilora`](https://github.com/Vanderhell/stabilora) — bounded signal clamping, debounce, qualification, and timeout primitives
- [`vectrava`](https://github.com/Vanderhell/vectrava) — fixed-point vectors, transforms, quaternions, and spatial calculations
- [`chronovex`](https://github.com/Vanderhell/chronovex) — portable duration, timer, deadline, and remaining-time calculations
- [`angulora`](https://github.com/Vanderhell/angulora) — deterministic fixed-point angle, phase, and motor-angle calculations
- [`claudaris`](https://github.com/Vanderhell/claudaris) — checked arithmetic, saturation, ranges, alignment, and time conversion
- [`quantelis`](https://github.com/Vanderhell/quantelis) — fixed-point scaling, interpolation, smoothing, and numerical transforms
- [`modulenta`](https://github.com/Vanderhell/modulenta) — bounded indexing, representation transforms, selection, and compact state helpers
- [`locadex`](https://github.com/Vanderhell/locadex) — grid, voxel, Morton, and bounded spatial-index calculations
- [`arithexa`](https://github.com/Vanderhell/arithexa) — checked integer arithmetic, rational numbers, modular counters, combinatorial ranking, and bounded numerical calculations
- [`bitvanta`](https://github.com/Vanderhell/bitvanta) — fixed-width bit manipulation, binary coding, sequence transforms, and compact bit-level operations
- [`codivera`](https://github.com/Vanderhell/codivera) — binary encoding, checksums, error correction, protocol framing, and data conversion
- [`combinera`](https://github.com/Vanderhell/combinera) — combinatorial counting, ranking, permutations, deterministic sequence generators, and polygonal-number calculations
- [`geomaris`](https://github.com/Vanderhell/geomaris) — fixed-width geometry, coordinate transforms, bounding shapes, and spatial predicates
- [`gridelis`](https://github.com/Vanderhell/gridelis) — bounded grid and voxel indexing, neighborhood lookup, Hilbert mappings, and hierarchical spatial paths
- [`nomenza`](https://github.com/Vanderhell/nomenza) — decimal digit manipulation, radix conversion, signed integer encodings, and packed-decimal validation
- [`orderia`](https://github.com/Vanderhell/orderia) — deterministic sorting, ranking, selection, searching, and lookup-table operations
- [`phaselis`](https://github.com/Vanderhell/phaselis) — phase representation, angular mappings, phase unwrapping, and periodic calculations
- [`quantiva`](https://github.com/Vanderhell/quantiva) — fixed-point arithmetic, scaling, interpolation, numerical approximations, and estimation
- [`regulenta`](https://github.com/Vanderhell/regulenta) — checked limits, state qualification, hysteresis, debounce, and bounded control operations
- [`rendera`](https://github.com/Vanderhell/rendera) — compact graphics, raster scanning, color conversion, animation easing, and text-layout primitives
- [`sensorium`](https://github.com/Vanderhell/sensorium) — sensor sampling, calibration, fusion, filtering, and measurement conversion
- [`signova`](https://github.com/Vanderhell/signova) — deterministic digital signal processing, FIR/IIR filters, spectral analysis, oscillators, and waveform measurements
- [`statelis`](https://github.com/Vanderhell/statelis) — statistics, probability, histogram processing, classification, clustering, and stateful estimation
- [`storevia`](https://github.com/Vanderhell/storevia) — deterministic storage and transfer bookkeeping, DMA chunking, EEPROM wear-slot selection, and fixed-pool indexing
- [`temporis`](https://github.com/Vanderhell/temporis) — time conversion, modular counters, scheduling arithmetic, calendar utilities, and protocol deadlines

---

## Industrial, data, and desktop projects

### NEXORA — Deterministic learning and intelligent computational systems

A family of independent C11 libraries designed for resource-constrained systems, deterministic learning, contextual memory, pattern recognition, and adaptive data processing.

- [`nexora-memory`](https://github.com/Vanderhell/nexora-memory) — bounded contextual sequence memory, symbol prediction, and deterministic retention
- [`nexora-adapt`](https://github.com/Vanderhell/nexora-adapt) — bounded sequence learning, prefix-based classification, and pattern canonicalization
- [`nexora-assoc`](https://github.com/Vanderhell/nexora-assoc) — sparse binary pattern classification and associative retrieval using Hamming distance
- [`nexora-predict`](https://github.com/Vanderhell/nexora-predict) — integer-based trend estimation, adaptive prediction, and anomaly detection
- [`nexora-rules`](https://github.com/Vanderhell/nexora-rules) — binary relationship learning, implication and exclusion rules, and association monitoring
- [`nexora-graph`](https://github.com/Vanderhell/nexora-graph) — bounded temporal event graphs and sequential association analysis
- [`nexora-compress`](https://github.com/Vanderhell/nexora-compress) — lossless hierarchical tree compression and repeated-subtree deduplication
- [`nexora-organic`](https://github.com/Vanderhell/nexora-organic) — bounded self-organizing binary networks and deterministic local interaction mechanisms

**Integration and development tools — currently private**

- `nexora-sdk` — unified C11 integration layer, memory planning, module composition, and deterministic execution graphs
- `nexora-studio` — visual WPF development environment for configuring, composing, executing, and analyzing NEXORA computational modules

---

### Industrial communication and IoT

- [`IOBusMonitor`](https://github.com/Vanderhell/IOBusMonitor) — desktop tool for Modbus TCP/RTU and Siemens S7 PLCs
- [`RTULogSuite`](https://github.com/Vanderhell/RTULogSuite) — ESP32 and Windows Modbus RTU logging toolchain
- [`Pragotron-Controller`](https://github.com/Vanderhell/Pragotron-Controller) — minute-impulse controller for a Pragotron stepper clock

### Data and file engines

- [`Nexum`](https://github.com/Vanderhell/Nexum) — experimental programmable communication fabric built from bounded deterministic primitives
- [`Compost`](https://github.com/Vanderhell/Compost) — experimental deterministic artificial-life and complex-systems simulator
- [`num8`](https://github.com/Vanderhell/num8) — O(1) membership engine for eight-digit numbers
- [`num8-lup`](https://github.com/Vanderhell/num8-lup) — low-bandwidth update propagation protocol
- [`IronFamily.FileEngine`](https://github.com/Vanderhell/IronFamily.FileEngine) — binary IoT file engines and tooling

### .NET

- [`Basalt.NET`](https://github.com/Vanderhell/Basalt.NET) — durable background jobs, scheduling, and workflows with embedded or SQL Server storage
- [`MultiGpuHelper`](https://github.com/Vanderhell/MultiGpuHelper) — scheduling compute workloads across multiple GPUs
- [`CrudFramework`](https://github.com/Vanderhell/CrudFramework) — lightweight CRUD framework for .NET applications

### Hardware

- [`securebox-hw`](https://github.com/Vanderhell/securebox-hw) — secure hardware password manager concept

---

## Collaboration

I welcome practical feedback from people working with embedded C, microcontrollers, RTOS or bare-metal firmware, industrial devices, and constrained edge systems.

Useful contributions include:

- integration on real hardware
- failure reports with logs and reproducible evidence
- storage and power-loss validation
- portability feedback
- code and API review
- documentation and example improvements
