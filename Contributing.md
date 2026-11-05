# Contributing to PulseBridge Community

Thank you for your interest in contributing to **PulseBridge Community**.

PulseBridge is an open-source research project focused on ESP32-to-Linux/Raspberry Pi USB/UART communication, binary protocol validation, deterministic synthetic market-data processing, latency instrumentation, and reproducible experimentation.

Contributions of code, testing, documentation, hardware results, benchmark reproduction, and technical review are welcome.

## Ways to Contribute

You do not need to make a large code change to contribute.

Useful contributions include:

- Testing installation on Raspberry Pi OS or Linux
- Running PulseBridge on physical ESP32 hardware
- Reproducing Protocol 3 communication
- Reproducing latency experiments
- Reporting compatibility problems
- Reporting bugs
- Adding automated tests
- Testing malformed protocol inputs
- Reviewing documentation
- Improving setup instructions
- Reviewing benchmark methodology
- Submitting reproducible hardware results

Independent testing is especially valuable.

## Good First Contribution

If you are new to PulseBridge, a good starting point is to test the project on your own Linux or Raspberry Pi environment.

Record:

```text id="gcn43q"
Operating system:
Hardware:
Python version:
PulseBridge commit:
Installation result:
Tests run:
Tests passed:
Tests failed:
Problems encountered:
```

Even a successful installation report is useful because it provides independent reproducibility evidence.

## Hardware Contributors

Contributors with an ESP32 and Linux/Raspberry Pi host can help validate the physical communication path.

Useful information includes:

```text id="twikuv"
ESP32 board:
Host:
Connection:
Operating system:
Python version:
Firmware/profile:
PulseBridge commit:
Serial device:
Baud rate:
Protocol/profile:
```

Please include errors and failed attempts as well as successful results.

See [[Hardware Validation]].

## Benchmark Contributors

If you reproduce a latency benchmark, document the methodology carefully.

Please include:

- Hardware
- Operating system
- Python version
- Firmware/profile
- Git commit
- Baud rate
- Protocol/encoding profile
- Measurement boundary
- Number of runs
- Observations per run
- Mean latency
- Median latency
- p95/p99 where available
- Error counts
- Relevant system-health information

Raw logs are encouraged where practical.

See [[Benchmarking Methodology]].

## Protocol Contributions

Protocol-related contributions can include:

- Parser robustness
- CRC validation
- Sequence/session validation
- Timeout handling
- Malformed-input handling
- Error reporting
- Protocol tests
- Documentation improvements

Protocol changes should clearly explain compatibility implications.

See [[Protocol 3]].

## Reporting Bugs

Before opening a new issue:

1. Check whether a similar issue already exists.
2. Identify the PulseBridge commit being tested.
3. Record your environment.
4. Reproduce the problem if possible.
5. Preserve the relevant error output.

A useful bug report includes:

```text id="u6ngab"
### Environment
OS:
Hardware:
Python:
PulseBridge commit:
Firmware/profile:

### Problem
Expected behavior:

Observed behavior:

### Reproduction Steps
1.
2.
3.

### Error Output
Paste relevant output here.

### Additional Information
Logs/screenshots:
```

Never include passwords, API keys, private credentials, or other secrets in issues or logs.

## Pull Requests

When submitting a pull request:

1. Keep the change focused.
2. Explain what problem it solves.
3. Describe how it was tested.
4. Add or update tests where appropriate.
5. Update documentation if behavior changes.
6. Avoid unrelated formatting or refactoring.
7. Preserve compatibility unless the change intentionally modifies it.

Performance-related changes should include reproducible evidence where possible.

## Testing Changes

Before submitting code, run the relevant tests.

For Python tests, a typical command is:

```bash id="fjj76l"
python -m unittest discover -s tests -v
```

Use the repository's current documented test procedure when it differs.

Include the test environment and result in the pull request.

## Commit Identification

For reproducibility, obtain the tested commit with:

```bash id="74y3m2"
git rev-parse HEAD
```

Include it when reporting experiments or hardware results.

## Research Integrity

PulseBridge values accurate reporting over impressive-looking numbers.

Please:

- Report failures as well as successes
- Distinguish measured results from theoretical calculations
- Identify experimental limitations
- Avoid unsupported causal claims
- Avoid presenting synthetic-data results as trading profitability
- Document changed variables
- Preserve raw evidence where practical

A result that challenges an existing observation is a useful contribution.

## Performance Claims

Avoid statements such as:

> PulseBridge always achieves X ms latency.

Prefer:

> Under the documented configuration, this experiment measured X ms mean latency across N observations.

Similarly, if multiple experimental variables change simultaneously, do not attribute the entire difference to one variable without appropriate experimental evidence.

## AI-Assisted Contributions

AI-assisted development is permitted, but contributors remain responsible for the code and documentation they submit.

AI-generated or AI-assisted changes should still be:

- Reviewed by the contributor
- Tested appropriately
- Understandable
- Relevant to the issue being solved
- Consistent with the project's licensing and contribution requirements

Do not submit large unreviewed generated changes.

## Security

If you discover a potentially serious security issue, avoid publishing sensitive exploitation details unnecessarily in a public issue.

Follow the repository's security-reporting guidance where available.

Never commit:

- API keys
- Passwords
- Private keys
- Access tokens
- Personal credentials

## Scope

PulseBridge Community is focused on open-source embedded communication and reproducible systems research.

Contributions should remain consistent with the project's research and educational scope.

The Community Edition is not presented as:

- Exchange-grade trading infrastructure
- A live brokerage execution system
- A profitability system
- A guarantee of HFT performance

## Contributor Recognition

Useful technical contributions are valuable whether they involve:

- Code
- Testing
- Documentation
- Hardware validation
- Benchmark reproduction
- Bug reports
- Research review

Contributors should receive credit through normal GitHub contribution history and project acknowledgements where appropriate.

## Before Contributing

Recommended reading:

- [[Getting Started]]
- [[Architecture]]
- [[Protocol 3]]
- [[ESP32 Firmware]]
- [[Raspberry Pi and Linux Setup]]
- [[Testing and Reproducibility]]
- [[Hardware Validation]]
- [[Benchmarking Methodology]]

## Questions

If you are unsure whether an idea fits PulseBridge, open a GitHub issue and describe:

- What you want to change
- Why it would help
- How you propose to test it

Technical discussion and constructive criticism are welcome.

---

**The goal is not simply to make PulseBridge larger — it is to make it more reproducible, testable, understandable, and useful for research.**

[[Home]]