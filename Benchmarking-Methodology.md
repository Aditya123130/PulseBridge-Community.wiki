# Benchmarking Methodology

PulseBridge Community is designed for reproducible experiments involving ESP32-to-Linux/Raspberry Pi communication, protocol processing, and latency measurement.

This page defines principles for producing meaningful and reproducible benchmark results.

## 1. Define What Is Being Measured

Before reporting a latency value, define the measurement boundary.

A measurement might include:

```text
Host request preparation
        ↓
Request transmission
        ↓
ESP32 processing
        ↓
Response transmission
        ↓
Host reception
        ↓
Protocol validation
        ↓
Statistical processing / classification
```

A reported latency value is meaningful only when readers know which parts of this path are included.

Different measurement boundaries should not be compared as though they represent the same metric.

## 2. Serialization Time Is Not End-to-End Latency

For standard 8N1 UART communication, each byte normally requires 10 transmitted bits:

```text
1 start bit + 8 data bits + 1 stop bit
```

The documented Protocol 3 binary exchange consists of:

```text
14-byte request + 34-byte response = 48 bytes
```

Therefore:

```text
48 × 10 = 480 transmitted bits
```

At 460800 baud:

```text
480 / 460800 ≈ 0.00104 seconds
```

or approximately:

```text
1.04 ms
```

This is an **idealized theoretical serialization calculation**.

It is not a measured PulseBridge end-to-end latency result.

Real measurements can additionally contain firmware processing, USB/serial buffering, host scheduling, parsing, validation, analysis, logging, and other overhead.

## 3. Control Experimental Variables

Performance experiments should control variables whenever possible.

Relevant variables include:

- UART baud rate
- Encoding/profile
- Firmware profile
- ESP32 hardware
- Host hardware
- Operating system
- Python version
- Logging configuration
- Background system activity
- Power state
- Thermal state
- Number of observations

Changing multiple variables simultaneously makes causal interpretation difficult.

## 4. Avoid Confounded Comparisons

Suppose configuration A uses:

```text
Binary encoding
460800 baud
```

while configuration B uses:

```text
ASCII encoding
115200 baud
```

If configuration A is faster, the experiment alone cannot establish whether the difference was caused by:

- Encoding
- Baud rate
- Their interaction
- Another uncontrolled variable

Both encoding and baud rate changed.

Therefore, such results can be reported as observations of the two complete configurations, but should not be used to claim that one individual variable caused the difference.

## 5. Prefer Controlled Experiments

A better design changes one variable while holding others constant.

For example:

```text
Experiment A:
Binary + 115200 baud

Experiment B:
Binary + 460800 baud
```

This can help study baud-rate effects while holding encoding constant.

Similarly:

```text
Experiment C:
ASCII + 115200 baud

Experiment D:
Binary + 115200 baud
```

can help study encoding effects while holding baud rate constant.

A factorial design can examine both variables and their interaction.

## 6. Use Repeated Runs

Do not rely on a single run.

Run experiments repeatedly under the same configuration.

Repeated runs help expose:

- Variability
- Scheduling effects
- Outliers
- Thermal effects
- Intermittent communication errors
- Background-system interference

The number of runs and observations should always be reported.

## 7. Report More Than the Mean

Mean latency alone can hide important behavior.

Where appropriate, report:

- Number of observations
- Mean
- Median
- p95
- p99
- Minimum
- Maximum
- Error count
- Timeout count
- Invalid-response count

Tail latency can be particularly important in latency-sensitive systems.

## 8. Record System Health

A benchmark should not automatically be considered valid if the hardware or host was operating in an unhealthy state.

Relevant health information can include:

- Power condition
- Thermal condition
- CPU throttling
- Unexpected system load
- Communication errors

If health requirements cannot be confirmed, clearly mark that limitation.

Do not silently present an unqualified run as a fully validated performance result.

## 9. Record Protocol Failures

Benchmark results should account for communication failures.

Examples include:

- CRC failures
- Timeouts
- Invalid framing
- Sequence mismatches
- Session mismatches
- Unexpected responses
- Serial errors

A system that produces low latency while frequently producing invalid messages should not be described as equivalent to a reliable system.

## 10. Keep Raw Evidence

Where practical, preserve:

- Raw timing observations
- Experiment logs
- Configuration files
- Firmware revision
- Host software revision
- Test output
- Error logs

Raw evidence makes independent verification much easier.

## 11. Identify the Software Revision

Every benchmark should identify the code being tested.

Prefer recording the Git commit:

```text
git rev-parse HEAD
```

This allows another contributor to reproduce the exact software revision.

## 12. Document the Environment

A useful benchmark report should identify:

```text
ESP32 board:
Firmware profile:
Firmware commit:
Host hardware:
Operating system:
Kernel:
Python version:
Serial device:
Baud rate:
Protocol profile:
Logging configuration:
Number of runs:
Observations per run:
Measurement boundary:
```

Additional information can be included where relevant.

## 13. Distinguish Different Types of Evidence

PulseBridge documentation distinguishes between:

### Software Validation

Automated tests and static checks establish properties of the software under the tested environment.

### Protocol Validation

Checks framing, CRC, request/response relationships, sequence/session behavior, and related protocol properties.

### Hardware Validation

Requires actual ESP32 and host hardware.

### Performance Validation

Requires controlled experiments with clearly defined timing boundaries and documented conditions.

Passing one category does not automatically establish the others.

## 14. Archived Preliminary Results

Earlier PulseBridge experiments observed approximately:
Configuration | Mean | p99
-- | -- | --
Binary fast profile | 2.170 ms | 3.180 ms
ASCII compatibility profile | 8.960 ms | 9.767 ms

These results should be treated as **preliminary archived observations**, not qualified causal performance claims.

The configurations differed in more than one variable, including encoding and baud rate.

In addition, power/thermal health qualification was not confirmed for those archived runs.

Therefore, the results should not be used to claim that binary encoding alone produced the observed difference.

They primarily motivate better-controlled follow-up experiments.

## 15. Recommended Follow-Up Design

A stronger follow-up experiment can use a two-factor design:

```text
                 115200 baud       460800 baud

ASCII                A                  B

Binary               C                  D
```

This allows investigation of:

- Encoding effect
- Baud-rate effect
- Interaction between encoding and baud rate

All other important conditions should remain as consistent as practical.

## 16. Independent Reproduction

Independent contributors are encouraged to reproduce PulseBridge benchmarks.

When submitting results, provide:

- Hardware configuration
- Software revision
- Firmware profile
- Operating system
- Python version
- UART configuration
- Measurement methodology
- Number of runs
- Number of observations
- Latency statistics
- Error counts
- Raw logs where possible

Results that disagree with previous observations are also valuable.

Reproducibility is more important than obtaining a particular number.

## 17. Appropriate Claims

Good:

> Under the documented configuration, the measured mean request-to-classification latency was X ms across N observations.

Avoid:

> PulseBridge always has X ms latency.

Good:

> Configuration A produced lower latency than configuration B in this experiment.

Avoid:

> Binary encoding caused the entire latency reduction.

unless the experimental design actually isolates that variable.

## 18. Research Scope

PulseBridge benchmarks are intended for embedded communication and systems research.

They should not be interpreted as:

- Exchange-certified HFT benchmarks
- Guaranteed production latency
- Evidence of trading profitability
- Proof of real-market execution performance

The goal is transparent and reproducible experimentation.

## Related Pages

- [[Architecture]]
- [[Protocol 3]]
- [[ESP32 Firmware]]
- [[Raspberry Pi and Linux Setup]]
- [[Hardware Validation]]
- [[Testing and Reproducibility]]
- [[Research Notes and Limitations]]
- [[Home]]

---

**A benchmark is useful when another person can understand what was measured, reproduce the conditions, and independently evaluate the result.**
