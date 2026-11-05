# Testing and Reproducibility

Testing and reproducibility are core goals of **PulseBridge Community**.

The project aims to make embedded-to-host communication experiments understandable, repeatable, and independently testable rather than relying only on one developer's environment.

## Testing Philosophy

PulseBridge separates several kinds of validation:

- Software testing
- Protocol testing
- Firmware/build validation
- Physical hardware validation
- Performance benchmarking

Passing one category does not automatically prove the others.

For example, a passing Python test suite does not prove that physical ESP32-to-Raspberry Pi communication works on every hardware configuration.

## Automated Tests

Before performing hardware experiments, contributors should run the available automated tests.

A typical Python test-discovery command is:

```bash id="lxz1o2"
python -m unittest discover -s tests -v
```

Use the repository's current documented command if it differs for the component being tested.

Record the final result, including:

```text id="67x5j8"
Python version:
Operating system:
PulseBridge commit:
Tests run:
Passed:
Failed:
Errors:
Skipped:
```

## Identify the Exact Revision

Always record the Git revision being tested.

```bash id="d96ml5"
git rev-parse HEAD
```

This produces the commit identifier for the checked-out source.

Reproducibility is much stronger when another contributor can test exactly the same revision.

## Environment Information

When reporting results, include relevant environment information.

Useful host information includes:

```bash id="r69x2k"
python --version
uname -a
```

For Raspberry Pi/Linux experiments, also document the hardware model and operating-system version.

For physical experiments, identify the exact ESP32 board and firmware profile.

## Reproducibility Checklist

A strong experiment report should answer:

1. What source revision was tested?
2. What hardware was used?
3. What operating system was used?
4. What Python version was used?
5. What firmware/profile was used?
6. What serial configuration was used?
7. What exactly was measured?
8. How many runs were performed?
9. How many observations were collected?
10. Were errors or invalid messages observed?
11. Was system health checked?
12. Can another person access enough information to reproduce the experiment?

## Protocol Testing

Protocol testing should verify applicable properties such as:

- Message framing
- Request/response structure
- CRC-16 behavior
- Sequence validation
- Session validation
- Malformed-message handling
- Timeout behavior
- Unexpected-response handling

See [[Protocol 3]].

## Negative Tests

Tests should not only confirm that valid input succeeds.

Useful negative tests can check behavior for:

- Invalid CRC
- Truncated messages
- Invalid message lengths
- Unexpected sequences
- Incorrect sessions
- Timeouts
- Malformed data
- Unexpected protocol state

A robust protocol should fail predictably when invalid input is provided.

## Deterministic Inputs

PulseBridge uses deterministic synthetic workloads where appropriate.

Deterministic inputs help ensure that differences between runs are less likely to come from uncontrolled external market-data changes.

Where randomness is used, reproducible experiments should use and report a deterministic seed when possible.

## Physical Hardware Testing

Physical hardware validation requires actual devices.

A software-only environment should not be described as physical ESP32/Raspberry Pi validation.

Hardware reports should identify:

```text id="vl3gnr"
ESP32 board:
Host:
Connection:
Operating system:
Python version:
Firmware/profile:
PulseBridge commit:
Serial device:
Baud rate:
```

See [[Hardware Validation]].

## Performance Reproducibility

Latency results require additional information.

A benchmark report should document:

- Timing boundary
- Number of runs
- Observations per run
- Mean latency
- Median latency
- p95/p99 where available
- Minimum/maximum where useful
- Error counts
- Logging configuration
- Relevant system-health information

See [[Benchmarking Methodology]].

## Preserve Raw Results

Where practical, retain raw experimental evidence rather than only reporting summary statistics.

Useful evidence includes:

- Raw timing observations
- Test output
- Serial logs
- Error logs
- Configuration information
- Benchmark summaries
- Hardware photos for physical validation

Raw results make independent review easier.

## Historical Test Evidence

The PulseBridge V8 development/release materials include historical automated-test evidence from the project's validated development environment.

Such historical evidence should be identified as historical rather than represented as a fresh test run on a different machine.

A new contributor should run the available tests in their own environment and report their own results.

## Independent Reproduction

Independent reproduction is especially valuable.

A contributor does not need to reproduce exactly the same performance number for the result to be useful.

Different results may reveal:

- Hardware differences
- Operating-system effects
- USB behavior
- Driver differences
- Scheduling effects
- Configuration differences
- Previously unknown bugs

Reproduction should be treated as an investigation rather than an attempt to force agreement with an existing result.

## Reporting Failed Reproductions

Failed reproductions are welcome.

If an experiment fails, report:

```text id="w4m45y"
What was attempted:
Expected behavior:
Observed behavior:
Hardware:
OS:
Python:
Firmware/profile:
Commit:
Serial configuration:
Error output:
Relevant logs:
```

Do not hide negative results.

They can be some of the most useful contributions to an open-source research project.

## Avoid Overclaiming

Use precise language.

Prefer:

> “190 automated tests were recorded as passing in the documented Python 3.12.14 release environment.”

over:

> “PulseBridge is completely validated.”

Prefer:

> “The benchmark was reproduced on this hardware configuration.”

over:

> “PulseBridge has guaranteed latency.”

Evidence should support the exact claim being made.

## Reproducibility and Contributions

Contributors can help by:

- Testing installation on another Linux environment
- Running tests on Raspberry Pi OS
- Testing another compatible ESP32 configuration
- Adding protocol edge-case tests
- Reproducing latency experiments
- Improving documentation
- Submitting raw benchmark results
- Reporting failures

See [[Contributing]].

## Reproducibility Template

When submitting an experiment, the following template can be used:

```text id="b4oh71"
### Source
Commit:

### Hardware
ESP32:
Host:
Connection:

### Environment
OS:
Kernel:
Python:

### PulseBridge Configuration
Firmware/profile:
Protocol/profile:
Serial device:
Baud rate:

### Test Procedure
Runs:
Observations:
Measurement boundary:

### Results
Tests passed:
Tests failed:
Valid responses:
Errors:
Mean:
Median:
p95:
p99:

### System Health
Power checked:
Thermal state checked:
Throttling:

### Evidence
Logs:
Screenshots/photos:
Additional notes:
```

Use `N/A` or `Not measured` for unavailable information rather than estimating or inventing values.

## Research Scope

Reproducibility helps establish confidence in engineering observations.

It does not convert an educational/research platform into certified production trading infrastructure.

PulseBridge Community makes no guarantee of:

- Trading profitability
- Exchange-grade performance
- Universal hardware compatibility
- Fixed latency across systems

Results apply to the conditions under which they were measured.

## Related Pages

- [[Getting Started]]
- [[Architecture]]
- [[Protocol 3]]
- [[Hardware Validation]]
- [[Benchmarking Methodology]]
- [[Contributing]]
- [[Research Notes and Limitations]]
- [[Home]]

---

**A PulseBridge result becomes more valuable when another person can independently reproduce, challenge, and improve it.**