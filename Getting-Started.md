# Getting Started

This guide provides a basic path for setting up and exploring **PulseBridge Community**.

PulseBridge is an open-source research toolkit for ESP32-to-Linux/Raspberry Pi USB/UART communication, protocol validation, synthetic market-data processing, and latency experimentation.

## 1. Prerequisites

For the host-side software, you will need:

- Linux or Raspberry Pi OS
- Python 3
- Git
- Python virtual environment support
- Access to the PulseBridge Community repository

For physical communication experiments, you will additionally need:

- A compatible ESP32 development board
- A Linux computer or Raspberry Pi
- A suitable USB cable
- Access to the corresponding serial device

Physical hardware is not required for every software-only test.

## Quick install from a release

To try the software without cloning, install a wheel from the [latest release](https://github.com/Aditya123130/PulseBridge-Community/releases/latest). On Linux x86-64 (use the `aarch64` wheel on 64-bit ARM, or the pure `py3-none-any` wheel elsewhere):

```bash
python -m pip install https://github.com/Aditya123130/PulseBridge-Community/releases/download/v8.4.0-community/pulsebridge_community-8.4.0-py3-none-manylinux_2_28_x86_64.whl
pulsebridge --version
pulsebridge capture engines
pulsebridge simulate --seconds 30 --quiet --log off
```

This runs the software simulator and needs no ESP32. PulseBridge is not published on PyPI. Full options: [installation guide](https://github.com/Aditya123130/PulseBridge-Community/blob/main/INSTALLATION.md). To work from source, continue below.

## 2. Clone the Repository

Clone PulseBridge Community:

```bash
git clone https://github.com/Aditya123130/PulseBridge-Community.git
cd PulseBridge-Community
```

## 3. Create a Python Virtual Environment

Create an isolated Python environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

## 4. Install Dependencies

Use the dependency/install instructions provided by the repository.

If a requirements file is present for the component you are testing, install it using:

```bash
pip install -r requirements.txt
```

Always check the repository README and component documentation for the currently supported setup.

## 5. Run the Automated Tests

Before attempting hardware experiments, verify the software environment.

A standard Python test discovery command is:

```bash
python -m unittest discover -s tests -v
```

Successful software tests demonstrate that the tested software paths behave as expected in that environment.

They do **not** by themselves prove physical ESP32/Raspberry Pi communication or real-hardware latency performance.

## 6. Understand the Architecture

Before running a hardware experiment, review:

- [[Architecture]]
- [[Protocol 3]]
- [[ESP32 Firmware]]
- [[Raspberry Pi and Linux Setup]]

The basic architecture is:

```text
ESP32
   │
   │ USB / UART
   ▼
Linux / Raspberry Pi
   │
   ├── Protocol validation
   ├── Statistical processing
   ├── Latency instrumentation
   └── Experiment logging
```

## 7. Connect the Hardware

For a physical experiment:

1. Flash the appropriate PulseBridge firmware to the ESP32.
2. Connect the ESP32 to the Linux/Raspberry Pi host using USB.
3. Confirm that the operating system detects the serial device.
4. Identify the correct serial device.
5. Configure the host software for the selected serial interface and firmware profile.
6. Run the appropriate communication or experiment command documented by the repository.

Do not assume a particular serial-device name across systems.

## 8. Verify Communication

A valid experiment should confirm more than simply receiving bytes.

PulseBridge communication may involve validation of:

- Message framing
- CRC-16 integrity
- Request/response relationship
- Sequence information
- Session information
- Expected message structure

See [[Protocol 3]] for details.

## 9. Running Performance Experiments

Do not treat a single successful communication run as a reliable performance benchmark.

For meaningful latency experiments, record relevant configuration information such as:

- ESP32 board
- Host hardware
- Operating system
- Python version
- Firmware profile
- UART baud rate
- Encoding/profile
- Logging configuration
- Number of observations
- Background system conditions

Run repeated experiments rather than relying on a single measurement.

See [[Benchmarking Methodology]].

## 10. Reproducing Results

When reporting benchmark results, provide enough information for another contributor to reproduce the experiment.

Useful statistics can include:

- Number of observations
- Mean latency
- Median latency
- p95 latency
- p99 latency
- Minimum and maximum
- Errors or invalid responses

Raw logs are particularly useful when available.

## 11. Current Validation Scope

The Community Edition provides software, protocol, testing, and reproducibility infrastructure.

Independent physical hardware validation is encouraged.

If you successfully run PulseBridge on an ESP32 with Raspberry Pi/Linux, consider contributing your configuration and results through the project's GitHub Issues.

See [[Hardware Validation]].

## 12. Getting Involved

Good starting contributions include:

- Testing installation on Raspberry Pi OS/Linux
- Running the automated tests on another environment
- Testing physical ESP32 communication
- Reproducing latency experiments
- Reviewing Protocol 3
- Improving documentation
- Reporting bugs
- Adding useful tests

See [[Contributing]] for contributor guidance.

## Important Research Disclaimer

PulseBridge Community is intended for **education and research**.

Synthetic market-data experiments are not evidence of trading profitability.

The project is not presented as an exchange-grade HFT system or live trading platform.

---

**Next:** [[Protocol 3]] | [[ESP32 Firmware]] | [[Raspberry Pi and Linux Setup]] | [[Home]]