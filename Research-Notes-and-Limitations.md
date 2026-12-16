# Research Notes and Limitations

PulseBridge Community is an **open-source research and educational platform** for studying ESP32-to-Linux/Raspberry Pi communication, binary protocols, validation, synthetic market-data processing, and latency measurement.

This page documents important boundaries and limitations so that experimental results are interpreted appropriately.

## Research Purpose

PulseBridge is intended to help explore:

- Embedded-to-host USB/UART communication
- Binary protocol design
- CRC-based integrity checking
- Sequence/session validation
- Deterministic synthetic workloads
- Rolling statistical processing
- Latency instrumentation
- Benchmark methodology
- Reproducible systems experiments

The project prioritizes transparent experimentation over production claims.

## Not an Exchange-Grade HFT System

PulseBridge should not be described as exchange-grade high-frequency trading infrastructure.

Real production HFT systems can involve technologies and requirements far beyond the scope of this project, including specialized networking, exchange connectivity, hardware acceleration, colocated infrastructure, deterministic execution systems, sophisticated risk controls, and production operational requirements.

PulseBridge instead provides a research environment for exploring selected embedded and latency-related concepts.

## No Trading-Profitability Claim

PulseBridge does not claim that its synthetic signals, statistical processing, or experiments produce profitable trading strategies.

Synthetic market data is primarily used to provide deterministic and reproducible experimental workloads.

Results obtained from synthetic data should not be interpreted as evidence of real-market profitability.

## Synthetic Data

Synthetic workloads offer several research advantages:

- Repeatability
- Controlled inputs
- Independence from external data providers
- Easier debugging
- Deterministic testing

However, synthetic data cannot reproduce every property of real financial markets.

Real markets can include:

- Variable liquidity
- Order-book dynamics
- Slippage
- Fees
- Network delays
- Market-impact effects
- Exchange-specific behavior
- Unpredictable events

These factors are outside the validated scope of the Community Edition.

## Latency Interpretation

Latency numbers are meaningful only when their measurement boundary and experimental conditions are documented.

Measured latency can depend on:

- ESP32 hardware
- Host hardware
- Firmware
- UART baud rate
- Encoding/profile
- USB behavior
- Operating system
- Scheduling
- Python runtime
- Logging
- Background load
- Power state
- Thermal state

A result from one configuration should not automatically be generalized to another.

See [[Benchmarking Methodology]].

## Theoretical vs Measured Latency

Theoretical serialization calculations are useful for understanding communication limits, but they are not measured end-to-end results.

For example, the documented 48-byte Protocol 3 request/response exchange represents 480 transmitted bits under standard 8N1 assumptions.

At 460800 baud, this corresponds to an idealized serialization time of approximately 1.04 ms.

This does **not** mean PulseBridge has guaranteed 1.04 ms end-to-end latency.

Real measurements include additional system overhead.

## Archived Benchmark Results

Earlier PulseBridge experiments recorded preliminary observations including approximately:

Profile | Mean | p99
-- | -- | --
Binary fast | 2.170 ms | 3.180 ms
ASCII compatibility | 8.960 ms | 9.767 ms

These should be treated as preliminary archived observations.

They are not qualified evidence that binary encoding alone caused the difference because encoding and baud rate differed between the configurations.

Power/thermal health qualification was also not confirmed for those archived runs.

The results therefore motivate better-controlled experiments rather than establishing a final performance claim.

## Hardware Validation

Software testing is not equivalent to physical hardware validation.

Statements such as:

> The software tests pass.

and:

> PulseBridge has been independently reproduced on physical ESP32 and Raspberry Pi hardware.

require different evidence.

Independent physical validation is an important Community Edition objective.

See [[Hardware Validation]].

## Platform Variability

PulseBridge behavior may vary across:

- ESP32 variants
- Raspberry Pi models
- Linux distributions
- Kernels
- USB controllers
- Serial drivers
- Python versions
- Firmware/toolchain versions

A successful result on one configuration does not guarantee identical behavior on another.

Compatibility reports are welcome.

## Test Evidence

Automated tests provide evidence about the software paths they exercise.

They do not establish that every possible runtime condition, hardware configuration, malformed input, or failure mode has been tested.

Historical test results should be identified as historical evidence rather than represented as newly reproduced results.

See [[Testing and Reproducibility]].

## CRC Limitations

Protocol 3 uses CRC-16/CCITT-FALSE for integrity checking.

CRC helps detect accidental corruption.

CRC is **not cryptographic authentication, encryption, or authorization**.

It should not be treated as a security boundary against a malicious sender.

## Security Scope

PulseBridge is a research project and should not be assumed to have undergone the level of security review required for critical production infrastructure.

Potential areas for continued security work include:

- Malformed-input handling
- Parser robustness
- Dependency review
- Boundary validation
- Resource-exhaustion behavior
- Serial-input handling
- Error-path testing

Security reports should follow the repository's security-reporting guidance.

## AI Functionality

The public Community Edition deliberately focuses on the embedded communication, protocol, testing, and research-tooling portions of PulseBridge.

Broader experimental functionality developed outside the Community Edition, including hosted AI functionality, should not be interpreted as a validated Community Edition feature unless explicitly added and documented in the future.

## Live Trading

PulseBridge Community should not be treated as a live brokerage execution system.

The Community Edition does not make claims of validated live-broker execution, exchange connectivity, or production trading readiness.

## Independent Reproduction

Independent results may differ from developer-produced results.

That is expected and useful.

Differences can reveal:

- Hardware sensitivity
- OS behavior
- USB/serial differences
- Scheduling effects
- Configuration errors
- Software bugs
- Experimental-design limitations

Contributors are encouraged to report both confirming and conflicting results.

## Responsible Performance Claims

Prefer precise statements such as:

> Under configuration X, using measurement boundary Y, N observations produced a mean latency of Z.

Avoid unsupported statements such as:

> PulseBridge guarantees Z latency.

Research claims should remain proportional to the available evidence.

## Evolving Research Project

PulseBridge Community is expected to evolve.

Documentation, protocol behavior, benchmarks, compatibility information, and validation status may change as:

- Contributors test additional hardware
- Bugs are discovered
- Experiments are reproduced
- Protocol tests improve
- Benchmark methodology improves
- New evidence becomes available

For this reason, results should identify the tested Git commit whenever possible.

## Core Principle

PulseBridge follows a simple research principle:

> **Measure what can be measured, document what was tested, and clearly identify what remains unverified.**

This makes negative results, failed reproductions, and identified limitations valuable contributions rather than problems to hide.

## Related Pages

- [[Architecture]]
- [[Protocol 3]]
- [[Benchmarking Methodology]]
- [[Hardware Validation]]
- [[Testing and Reproducibility]]
- [[Contributing]]
- [[Roadmap]]
- [[Home]]

---

**PulseBridge Community is a platform for reproducible experimentation—not a claim of production trading performance.**
