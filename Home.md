# PulseBridge Community

Welcome to the **PulseBridge Community Wiki**.

PulseBridge Community is an open-source research toolkit for experimenting with communication between an **ESP32 and a Linux/Raspberry Pi host over USB/UART**. It focuses on reproducible protocol experiments, validation, synthetic market-data processing, and latency instrumentation.

## Project Goals

PulseBridge is designed to provide a reproducible environment for studying:

- ESP32-to-Linux/Raspberry Pi USB/UART communication
- Binary protocol design and validation
- CRC-16 integrity checking
- Sequence and session validation
- Deterministic synthetic market-data processing
- Rolling statistical analysis
- Communication and latency instrumentation
- Embedded-to-host performance experiments

The project is intended for **education, experimentation, benchmarking, and open-source research**.

It is not presented as an exchange-grade HFT platform, live trading system, or trading-profitability claim.

**Latest release: [8.4.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.4.0-community)** (18 December 2026): optional C++20 capture engine and redesigned dashboard and Studio. Software-qualified on hosted CI; physical ESP32/Raspberry Pi qualification of V8.4 is deferred. · [[Releases]] · [[Python SDK]] · [Documentation index](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/README.md)

## Community Edition

The Community Edition provides the focused open-source portion of PulseBridge, including:

- ESP32 firmware profiles
- Linux/Python host-side tooling
- Protocol 3 implementation
- CRC and message validation
- Synthetic market-data generation
- Statistical processing
- Latency instrumentation
- Automated tests
- Reproducibility documentation
- Contributor-oriented testing workflows

Some broader experimental functionality developed outside the Community Edition, including hosted AI functionality, is not presented here as a validated feature.

## Wiki Documentation

This Wiki covers:

### [[Architecture]]

Understand the ESP32 → USB/UART → Linux/Raspberry Pi architecture and the responsibilities of each component.

### [[Getting Started]]

Install PulseBridge Community and run your first local experiment.

### [[Protocol 3]]

Learn about binary request/response framing, CRC-16 checking, sequence validation, and session validation.

### [[ESP32 Firmware]]

Understand the available ESP32 firmware profiles and firmware configuration.

### [[Raspberry Pi and Linux Setup]]

Configure the Linux/Raspberry Pi host environment and serial communication.

### [[Benchmarking Methodology]]

Understand how PulseBridge latency experiments should be performed, reported, and interpreted.

### [[Hardware Validation]]

Track physical ESP32 and Raspberry Pi/Linux testing and independently reproduced results.

### [[Testing and Reproducibility]]

Run the automated tests and reproduce documented experiments.

### [[Contributing]]

Learn how to test PulseBridge, report results, submit issues, and contribute improvements.

### [[Research Notes and Limitations]]

Review experimental assumptions, limitations, validation status, and appropriate interpretation of results.

### [[Roadmap]]

See the planned direction of the Community Edition.

## Current Validation Scope

PulseBridge Community includes automated software and protocol testing, but software validation should not be confused with independent physical-hardware validation.

Independent contributors are especially welcome to help with:

- ESP32 + Raspberry Pi/Linux hardware testing
- Raspberry Pi OS/Linux installation testing
- Protocol 3 benchmark reproduction
- Protocol and documentation review
- Additional test coverage

Results should include enough information about hardware, operating system, software configuration, UART configuration, and methodology to make experiments reproducible.

## Open-Source Development

PulseBridge Community is actively maintained as an open-source research project.

Contributions, independent benchmark results, bug reports, documentation improvements, and reproducibility testing are welcome.

The project is licensed under the **Apache License 2.0**.

---

**PulseBridge Community — reproducible embedded-to-host communication research.**
