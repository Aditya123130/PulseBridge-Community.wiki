# PulseBridge Architecture

PulseBridge Community uses a simple embedded-to-host architecture for reproducible USB/UART communication and latency experiments.

## System Overview

```text
┌──────────────────────────┐
│          ESP32           │
│                          │
│  Firmware Profiles       │
│  Protocol 3 Processing   │
│  CRC-16 Validation       │
│  Synthetic Data Logic    │
└────────────┬─────────────┘
             │
             │ USB / UART
             │
             ▼
┌──────────────────────────┐
│   Linux / Raspberry Pi   │
│                          │
│  Python Host Software    │
│  Protocol Validation     │
│  Rolling Statistics      │
│  Latency Instrumentation │
│  Logging / Testing       │
└──────────────────────────┘
```

The ESP32 and host exchange structured messages using the PulseBridge binary protocol.

## ESP32 Layer

The ESP32 acts as the embedded side of the experimental platform.

Its responsibilities include:

- USB/UART communication
- Protocol 3 request/response handling
- CRC-16 integrity checking
- Sequence and session handling
- Deterministic synthetic market-data processing
- Firmware-level experiment logic

Multiple firmware profiles are included so different communication and experimental configurations can be evaluated.

## Communication Layer

PulseBridge uses serial communication between the ESP32 and the Linux host.

The Community Edition focuses on **USB/UART communication** rather than network-based market-data transport.

Protocol messages are structured so that the host can validate message integrity and detect invalid or unexpected communication.

Important mechanisms include:

- Binary message framing
- CRC-16 validation
- Request/response processing
- Sequence validation
- Session validation

See [[Protocol 3]] for protocol details.

## Linux / Raspberry Pi Host

The host-side implementation is written primarily in Python.

The host is responsible for:

- Communicating with the ESP32
- Constructing and parsing protocol messages
- Validating received responses
- Performing rolling statistical analysis
- Recording communication timing
- Running experiments
- Supporting reproducibility and automated testing

The software can run on a Linux system, including a Raspberry Pi when the required environment and serial interface are available.

See [[Raspberry Pi and Linux Setup]].

## Data Flow

A simplified experimental cycle is:

```text
Host
  │
  │ Request
  ▼
ESP32
  │
  │ Process request
  │ Validate protocol state
  │ Generate/process experimental data
  │ Construct response
  ▼
Host
  │
  │ Validate response
  │ Update statistics
  │ Record timing
  ▼
Experiment Result
```

This request/response structure makes it possible to study communication behavior and collect latency measurements under controlled experimental conditions.

## Latency Instrumentation

PulseBridge includes instrumentation for measuring communication and processing behavior.

Latency results must always be interpreted together with the experimental configuration.

Relevant variables can include:

- UART baud rate
- Message encoding
- Firmware profile
- Host configuration
- Operating system
- Logging configuration
- Hardware platform
- Background system activity

Changing multiple variables simultaneously can make causal comparisons invalid.

See [[Benchmarking Methodology]] for the recommended experimental methodology.

## Deterministic Research Design

The Community Edition emphasizes deterministic synthetic workloads so experiments can be repeated without depending on a live market-data source.

This helps contributors reproduce protocol and performance experiments under controlled conditions.

Synthetic market data should not be interpreted as evidence of real trading performance.

## Validation Boundaries

The architecture supports software testing and reproducible experiments, but several different concepts should remain separate:

**Software validation** verifies that implementation and tests behave as expected.

**Protocol validation** checks framing, CRC, sequence, session, and related communication behavior.

**Physical hardware validation** requires experiments on actual ESP32 and Linux/Raspberry Pi hardware.

**Performance validation** requires controlled methodology and documented experimental conditions.

Results from one category should not automatically be treated as evidence for another.

See [[Hardware Validation]] and [[Testing and Reproducibility]].

## Design Philosophy

PulseBridge Community is designed around four principles:

1. **Reproducibility** — experiments should be repeatable.
2. **Validation** — communication should be checked rather than assumed correct.
3. **Measurement** — performance claims should be supported by documented measurements.
4. **Transparency** — experimental limitations and unvalidated areas should be clearly identified.

## Capture engines (V8.4)

V8.4.0 adds an optional C++20 capture engine beside the reference Python engine. Shared code builds the immutable sample values and the capture format; each engine only buffers and writes. `engine="auto"` selects the native engine when its private interface (version 2) loads and is compatible, and otherwise uses Python and records why (`unsupported_platform`, `not_installed`, `load_failed` or `incompatible`). Files from both engines, and from V8.3, are interchangeable. The current module map and diagram are in [ARCHITECTURE.md](https://github.com/Aditya123130/PulseBridge-Community/blob/main/ARCHITECTURE.md).

---

Next: [[Getting Started]] | [[Protocol 3]] | [[Benchmarking Methodology]] | [[Home]]
