# Hardware Validation

This page tracks physical-hardware validation of **PulseBridge Community**.

PulseBridge includes software tests, protocol validation, firmware, host tooling, and benchmarking infrastructure. However, software validation and physical-hardware validation are different forms of evidence.

Independent testing on real ESP32 and Linux/Raspberry Pi hardware is strongly encouraged.

## Validation Goals

Hardware validation should determine whether PulseBridge can be reproduced on real hardware under a clearly documented configuration.

Important areas include:

- ESP32 firmware operation
- USB/UART communication
- Protocol 3 request/response exchange
- CRC-16 validation
- Sequence/session validation
- Communication stability
- Error behavior
- Latency instrumentation
- Raspberry Pi/Linux compatibility

## Reference Architecture

```text
┌──────────────────┐
│      ESP32       │
│                  │
│ PulseBridge FW   │
│ Protocol 3       │
└────────┬─────────┘
         │
         │ USB / UART
         │
┌────────▼─────────┐
│ Raspberry Pi /   │
│ Linux Host       │
│                  │
│ Python Host      │
│ Validation       │
│ Measurement      │
└──────────────────┘
```

## What Counts as Hardware Validation?

A useful hardware-validation report should demonstrate that an actual ESP32 communicates with an actual Linux/Raspberry Pi host using the documented PulseBridge software.

Ideally, evidence should include:

- Exact ESP32 board
- Host hardware
- Physical connection method
- Operating system
- Python version
- Firmware/profile
- Git commit tested
- UART configuration
- Test procedure
- Protocol results
- Error information
- Relevant logs

Photos or short demonstrations are useful supplementary evidence.

## Recommended Evidence

A strong validation submission can include:

### Hardware Photo

A clear photograph showing:

- ESP32 board
- USB connection
- Raspberry Pi or Linux host where practical
- Powered/running hardware

### Terminal Evidence

A terminal screenshot or log showing PulseBridge communication or test output.

### Configuration

Document the exact configuration used.

Example:

```text
ESP32 board:
Host:
Operating system:
Kernel:
Python:
PulseBridge commit:
Firmware profile:
Serial device:
Baud rate:
Protocol:
Connection:
```

### Results

Document relevant results such as:

```text
Communication established:
Valid requests:
Valid responses:
CRC failures:
Sequence/session failures:
Timeouts:
Other errors:
Observations:
```

For latency experiments, include the measurement definition and statistical results.

## Validation Levels

To avoid overstating evidence, PulseBridge hardware results can be described using several levels.

### Level 1 — Build Validation

The firmware/software successfully builds for the intended environment.

This does not prove physical communication.

### Level 2 — Device Validation

The firmware successfully runs on physical ESP32 hardware.

### Level 3 — Communication Validation

The ESP32 successfully communicates with a Linux/Raspberry Pi host.

### Level 4 — Protocol Validation

Protocol 3 request/response behavior, CRC, sequence/session checks, and related validation operate correctly on physical hardware.

### Level 5 — Benchmark Validation

Controlled physical-hardware latency experiments are successfully completed with documented methodology and system-health information.

Independent reproduction provides stronger evidence than a single developer-run experiment.

## Recorded Developer-Run Validation (2026-11-05)

A developer-run physical test connected an ESP32 to a Raspberry Pi/Linux host over USB-UART (8N1 at 115200 baud). The 60.60-second session processed 1,765 messages and recorded zero CRC, framing, timeout, stale-reply, duplicate-sequence, I/O, sequence-gap, or ESP32-reset errors.

The Raspberry Pi reported throttled=0x50005. This run is evidence of physical communication and Protocol 3 operation for the tested setup. It is **not an independent reproduction** and is **not a power-qualified latency benchmark**; treat its archived latency figures as observations from this session, not a performance guarantee or a causal comparison.

See the [hardware validation report](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/HARDWARE_VALIDATION.md) and [archived run evidence](https://github.com/Aditya123130/PulseBridge-Community/tree/main/docs/hardware-validation/2026-11-05). Independent reproduction remains a community goal; see [issue #1](https://github.com/Aditya123130/PulseBridge-Community/issues/1).

## Current Community Goal

A major Community Edition goal is to obtain independent validation from contributors using their own hardware.

Useful contributions include:

- ESP32 + Raspberry Pi testing
- ESP32 + other Linux-host testing
- Raspberry Pi OS installation testing
- Protocol 3 validation
- Latency benchmark reproduction
- Compatibility reports
- Failure reports

Negative results are valuable too.

If PulseBridge fails on a particular configuration, documenting the failure can help improve portability and reliability.

## Benchmark Requirements

A successful connection alone should not automatically be described as a validated performance benchmark.

Performance experiments should additionally document:

- Measurement boundary
- Number of runs
- Number of observations
- Mean/median latency
- Tail latency such as p95/p99 where available
- Error counts
- Power/thermal health where relevant
- Background system conditions
- Firmware/software revision

See [[Benchmarking Methodology]].

## Health Qualification

System health can affect performance results.

Where possible, physical benchmark reports should record whether:

- Power was stable
- Thermal throttling occurred
- CPU throttling occurred
- Unexpected system load was present
- Communication errors occurred

If these conditions were not checked, state that clearly.

An unverified health condition should not silently become a qualified performance claim.

## Independent Reproduction

Independent contributors can strengthen PulseBridge by reproducing experiments on different hardware.

A useful contribution does not need to produce the same latency number.

Differences may reveal:

- Hardware effects
- OS effects
- Driver behavior
- USB differences
- Firmware differences
- Scheduling variability
- Configuration problems

The objective is reproducibility and understanding, not obtaining a predetermined result.

## Suggested Contributor Report

When submitting hardware results, consider using this format:

```text
### Hardware
ESP32:
Host:
Connection:

### Software
OS:
Kernel:
Python:
PulseBridge commit:
Firmware/profile:

### Serial Configuration
Device:
Baud rate:
Protocol/profile:

### Test
Runs:
Observations per run:
Measurement boundary:

### Results
Valid responses:
CRC failures:
Timeouts:
Other errors:
Mean latency:
Median latency:
p95:
p99:

### System Health
Power checked:
Thermal state checked:
Throttling observed:

### Evidence
Logs:
Photos:
Additional notes:
```

Use `N/A` or `Not measured` instead of inventing unavailable values.

## Hardware Evidence in the Repository

As physical validation is completed, evidence can be stored in an appropriate repository documentation location, for example:

```text
docs/
└── hardware/
    ├── photos/
    ├── results/
    └── README.md
```

The exact repository organization may evolve as contributions are added.

## Important Distinction

The following statements mean different things:

> “The software tests pass.”

> “The firmware builds.”

> “The firmware runs on an ESP32.”

> “ESP32-to-Raspberry Pi Protocol 3 communication works.”

> “The latency benchmark was reproduced under controlled conditions.”

Each statement requires progressively different evidence.

PulseBridge documentation should preserve these distinctions.

## Contributing Results

Hardware-validation results can be contributed through the project's GitHub Issues or pull requests.

When submitting results:

- Be precise
- Include failures
- Identify the tested revision
- Avoid unsupported performance claims
- Provide reproducibility information
- Attach raw evidence where practical

See [[Contributing]].

## Research Scope

Hardware validation demonstrates engineering behavior under the tested configuration.

It does not establish:

- Exchange-grade HFT suitability
- Live-market execution performance
- Trading profitability
- Guaranteed latency on other systems

Results should always be interpreted within their documented experimental conditions.

## Related Pages

- [[Architecture]]
- [[Getting Started]]
- [[Protocol 3]]
- [[ESP32 Firmware]]
- [[Raspberry Pi and Linux Setup]]
- [[Benchmarking Methodology]]
- [[Testing and Reproducibility]]
- [[Contributing]]
- [[Home]]

---

**Hardware validation turns software assumptions into reproducible physical evidence.**