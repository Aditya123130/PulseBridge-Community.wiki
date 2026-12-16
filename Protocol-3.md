# Protocol 3

Protocol 3 is the binary request/response protocol used by PulseBridge for structured communication between the **Linux/Raspberry Pi host** and the **ESP32**.

It is designed to support deterministic communication, integrity checking, request/response validation, and reproducible latency experiments.

## Protocol Overview

The basic communication flow is:

```text
Linux / Raspberry Pi                         ESP32
        │                                      │
        │──── Protocol 3 Request ─────────────>│
        │                                      │
        │                              Validate request
        │                              Process message
        │                              Generate response
        │                                      │
        │<─── Protocol 3 Response ─────────────│
        │                                      │
 Validate response
 Update statistics
 Record timing
```

Protocol 3 uses **binary framing** rather than human-readable ASCII messages for its primary binary profile.

## Message Sizes

The documented Protocol 3 format uses:

Message | Size
-- | --
Request | 14 bytes
Response | 34 bytes
Combined request + response | 48 bytes

These sizes refer to the documented binary protocol representation.

## Integrity Validation

Protocol 3 uses **CRC-16/CCITT-FALSE** for message-integrity checking.

CRC validation helps detect corrupted messages during communication.

A message that fails CRC validation should not be treated as a valid experimental response.

CRC validation provides error detection; it should not be interpreted as cryptographic authentication or encryption.

## Request Validation

The protocol is designed so the host and ESP32 can validate communication state rather than merely accepting any received bytes.

Validation includes mechanisms associated with:

- Request identity
- Session state
- Sequence state
- Message structure
- CRC integrity

These checks help detect malformed, stale, unexpected, or mismatched communication.

## Sequence Validation

Sequence information allows PulseBridge to verify that messages belong to the expected communication progression.

This can help identify conditions such as:

- Unexpected responses
- Stale responses
- Incorrect message ordering
- Mismatched request/response processing

Sequence validation is especially useful when performing repeated experiments.

## Session Validation

Session information provides additional context for determining whether a response belongs to the expected experimental session.

This helps prevent data from an incorrect or previous communication context from being silently treated as a valid result.

## Binary Communication

Using a binary protocol provides a compact structured representation for communication experiments.

However, binary encoding alone should not be interpreted as proof of lower end-to-end latency.

Performance depends on the complete experimental configuration, including:

- Baud rate
- Message size
- Encoding
- Firmware behavior
- Host processing
- Serial-driver behavior
- Logging
- Operating-system scheduling
- Hardware

Controlled experiments are required to determine the effect of any individual variable.

See [[Benchmarking Methodology]].

## Serialization Considerations

For standard 8N1 UART communication, each transmitted byte typically requires:

- 1 start bit
- 8 data bits
- 1 stop bit

Therefore, one byte occupies 10 transmitted bits.

For the documented 48-byte combined Protocol 3 request and response:

```text
48 bytes × 10 bits = 480 transmitted bits
```

At 460800 baud, the idealized serialization time is approximately:

```text
480 / 460800 ≈ 0.00104 seconds
```

or approximately:

```text
1.04 ms
```

This is a **theoretical serialization calculation**, not a measured end-to-end latency result.

Actual measured latency can also include firmware processing, USB/serial buffering, host scheduling, parsing, validation, analysis, logging, and other overhead.

## Protocol and Latency Measurement

A typical measurement cycle conceptually includes:

```text
Host prepares request
        │
        ▼
Request transmission
        │
        ▼
ESP32 receives/processes request
        │
        ▼
Response transmission
        │
        ▼
Host receives response
        │
        ▼
Protocol validation
        │
        ▼
Analysis / measurement
```

The exact timing boundary used for a reported metric must be documented.

Different latency definitions should not be compared as though they measure the same thing.

## Error Handling

Experiments should record protocol failures rather than silently discarding them.

Useful error categories can include:

- CRC failure
- Invalid message structure
- Unexpected sequence
- Unexpected session
- Request/response mismatch
- Timeout
- Serial communication failure

Recording failures helps distinguish successful low-latency observations from experiments with communication instability.

## Reproducibility

When reporting Protocol 3 results, document at least the relevant environment and communication configuration.

Examples include:

- ESP32 hardware
- Host hardware
- Operating system
- Firmware profile
- UART baud rate
- Protocol/encoding profile
- Number of observations
- Logging configuration
- Error count
- Latency definition

Where possible, provide raw experiment logs.

## Security Scope

Protocol 3 integrity checks are primarily designed for communication validation and experimental correctness.

CRC-16 is **not** a security mechanism for authenticating an untrusted sender.

PulseBridge Community should therefore not be interpreted as providing a cryptographically authenticated communication channel solely because CRC validation is present.

## Research Interpretation

Protocol results should distinguish between:

**Correctness** — whether messages were framed and validated correctly.

**Reliability** — whether communication remained stable across repeated observations.

**Latency** — how long the defined operation took.

**Throughput** — how much data could be processed or transferred over a defined interval.

These are related but distinct measurements.

## Related Wiki Pages

- [[Architecture]]
- [[ESP32 Firmware]]
- [[Raspberry Pi and Linux Setup]]
- [[Benchmarking Methodology]]
- [[Testing and Reproducibility]]
- [[Hardware Validation]]
- [[Home]]

---

**Protocol 3 provides the structured communication layer used for PulseBridge's embedded-to-host experiments.**
