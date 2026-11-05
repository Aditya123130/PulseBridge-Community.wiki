# ESP32 Firmware

The ESP32 firmware provides the embedded side of the **PulseBridge Community** architecture.

It communicates with a Linux/Raspberry Pi host over USB/UART and participates in Protocol 3 request/response processing, validation, synthetic workload processing, and experimental measurements.

## Role of the ESP32

Within PulseBridge, the ESP32 acts as the embedded communication and processing endpoint.

Conceptually:

```text
Linux / Raspberry Pi
        │
        │ Protocol 3 Request
        ▼
      ESP32
        │
        ├── Receive request
        ├── Validate message
        ├── Process experimental workload
        ├── Construct response
        └── Return response
        │
        ▼
Linux / Raspberry Pi
```

The host then validates the returned message and records the relevant experimental information.

## Firmware Responsibilities

Depending on the selected firmware profile, the ESP32 side can participate in:

- Serial communication
- Protocol 3 request parsing
- CRC-16 validation
- Sequence/session handling
- Deterministic synthetic-data processing
- Response construction
- Experimental communication workflows

See [[Protocol 3]] for the communication protocol.

## Firmware Profiles

PulseBridge Community includes multiple ESP32 firmware profiles intended for different experimental or validation purposes.

Contributors should use the profile appropriate to the experiment they are reproducing.

Do not compare results from different profiles as though the firmware configuration were identical.

When publishing results, always identify the exact firmware profile used.

## USB/UART Communication

The ESP32 communicates with the Linux/Raspberry Pi host using serial communication.

A typical physical arrangement is:

```text
┌───────────────┐
│     ESP32     │
└───────┬───────┘
        │
        │ USB / UART
        │
┌───────▼───────────────┐
│ Linux / Raspberry Pi  │
└───────────────────────┘
```

The exact USB/serial behavior can depend on the ESP32 development board and host environment.

Contributors should document their hardware rather than assuming all ESP32 boards expose serial communication identically.

## Baud Rate

UART baud rate directly affects theoretical serialization time.

For example, transmitting the same message at a higher baud rate requires less idealized serialization time than transmitting it at a lower baud rate.

However, measured end-to-end latency can also include:

- Firmware processing
- USB behavior
- Serial buffering
- Operating-system scheduling
- Python host processing
- Protocol validation
- Statistical processing
- Logging

Therefore, baud rate alone does not determine the complete measured latency.

## Building and Flashing

Use the firmware source and build instructions included with the PulseBridge Community repository for the profile you want to test.

Before flashing:

1. Identify the exact ESP32 development board.
2. Verify the firmware/profile being tested.
3. Confirm the required serial configuration.
4. Build the firmware for the appropriate target.
5. Flash it using the toolchain appropriate for that firmware configuration.
6. Record the firmware revision or Git commit used for the experiment.

Do not report a hardware benchmark without identifying the firmware version/profile.

## Verifying the Device

After flashing, connect the ESP32 to the host and verify that the operating system detects the expected serial interface.

On Linux, serial devices may appear under locations such as:

```text
/dev/ttyUSB*
```

or:

```text
/dev/ttyACM*
```

The actual device depends on the board, USB interface, driver, and operating system.

Do not assume a fixed serial-device name.

## Protocol Validation

Receiving data from the ESP32 is not sufficient by itself to establish a successful Protocol 3 experiment.

The host should verify the expected protocol properties, including applicable:

- Message framing
- CRC integrity
- Request/response relationship
- Sequence information
- Session information

Protocol failures should be recorded rather than silently interpreted as valid measurements.

## Deterministic Experimental Workloads

PulseBridge uses deterministic synthetic workloads to support reproducible experiments without requiring a live financial market-data source.

This design makes it easier for contributors to compare implementations and reproduce experiments.

Synthetic data is used for **engineering experimentation** and should not be interpreted as evidence of trading performance.

## Performance Experiments

For meaningful ESP32 performance testing, record the experimental configuration.

At minimum, consider documenting:

- Exact ESP32 board
- Firmware profile
- Firmware revision/commit
- Host hardware
- Host operating system
- UART baud rate
- Protocol profile
- Number of observations
- Logging configuration
- Errors/timeouts
- Latency definition

See [[Benchmarking Methodology]].

## Hardware Validation

Software compilation or automated testing does not establish that a firmware profile has been independently validated on physical hardware.

Physical validation requires an actual device and documented experimental results.

Independent hardware testing is particularly valuable to the Community Edition.

If you test PulseBridge on real hardware, consider contributing:

- Board model
- Host model
- Connection method
- Operating system
- Firmware/profile
- Configuration
- Test results
- Relevant logs
- Hardware photo or demonstration where appropriate

See [[Hardware Validation]].

## Contributing Firmware Improvements

Useful firmware contributions may include:

- Protocol robustness improvements
- Additional validation tests
- Error-handling improvements
- Documentation improvements
- Reproducible hardware results
- Compatibility testing
- Clearly justified performance improvements

Performance-related pull requests should include evidence showing how the change was measured.

## Research Scope

PulseBridge firmware is intended for **open-source education, experimentation, protocol research, and performance measurement**.

It is not presented as:

- Exchange-certified infrastructure
- Production trading infrastructure
- A profitability system
- A guarantee of deterministic real-world HFT performance

The objective is to provide a transparent platform on which embedded-to-host communication experiments can be performed and reproduced.

## Related Pages

- [[Architecture]]
- [[Protocol 3]]
- [[Raspberry Pi and Linux Setup]]
- [[Benchmarking Methodology]]
- [[Hardware Validation]]
- [[Testing and Reproducibility]]
- [[Getting Started]]
- [[Home]]

---

**The ESP32 provides the embedded endpoint of the PulseBridge experimental communication path.**