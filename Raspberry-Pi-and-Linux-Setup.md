# Raspberry Pi and Linux Setup

This page describes the host-side environment for running **PulseBridge Community** on Raspberry Pi OS or another compatible Linux system.

The Linux/Raspberry Pi host communicates with the ESP32 through USB/UART and performs protocol validation, statistical processing, latency instrumentation, testing, and experiment logging.

## Host Architecture

```text
┌───────────────┐
│     ESP32     │
└───────┬───────┘
        │
        │ USB / UART
        ▼
┌────────────────────────┐
│ Linux / Raspberry Pi   │
│                        │
│ Python Host Software   │
│ Protocol Validation    │
│ Rolling Statistics     │
│ Latency Measurement    │
│ Testing / Logging      │
└────────────────────────┘
```

## 1. System Requirements

A typical host environment requires:

- Raspberry Pi OS or another compatible Linux distribution
- Python 3
- Git
- Python virtual environment support
- USB connectivity
- Permission to access the serial device

Physical ESP32 hardware is only required for hardware communication experiments.

## 2. Clone PulseBridge Community

```bash
git clone https://github.com/Aditya123130/PulseBridge-Community.git
cd PulseBridge-Community
```

## 3. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Then upgrade pip:

```bash
python -m pip install --upgrade pip
```

## 4. Install Dependencies

Follow the dependency instructions supplied with the repository.

Where the relevant component uses a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

Use the repository documentation as the authoritative source for component-specific dependencies.

## 5. Connect the ESP32

Connect the ESP32 to the Linux/Raspberry Pi host using the appropriate USB cable.

Then inspect available serial devices.

Common Linux serial-device names can include:

```text
/dev/ttyUSB0
/dev/ttyACM0
```

These are examples only.

The actual device name depends on the ESP32 board, USB interface, Linux driver, and other connected serial devices.

## 6. Check Serial Devices

One simple method is to inspect devices before and after connecting the ESP32:

```bash
ls /dev/ttyUSB*
```

and:

```bash
ls /dev/ttyACM*
```

You can also inspect recent kernel messages:

```bash
dmesg | tail
```

Identify the device created for your ESP32 rather than assuming a fixed path.

## 7. Serial Permissions

If the serial device exists but cannot be opened because of permissions, inspect its ownership:

```bash
ls -l /dev/ttyUSB0
```

or use the actual serial-device path detected on your system.

On many Linux distributions, serial access is associated with a group such as `dialout`.

For example:

```bash
sudo usermod -aG dialout $USER
```

A logout/login or reboot may be required before a newly added group membership becomes active.

Do not change device permissions broadly unless you understand the security implications.

## 8. Verify Python

Check the Python version:

```bash
python --version
```

or:

```bash
python3 --version
```

When reporting reproducibility results, include the exact Python version used.

## 9. Run Software Tests First

Before performing physical-hardware experiments, verify that the host-side software environment works.

For example:

```bash
python -m unittest discover -s tests -v
```

Use the repository's current test instructions if they differ.

Passing software tests verifies the tested software behavior in that environment. It does not by itself verify physical ESP32 communication.

## 10. Configure the Serial Connection

The host and ESP32 must use compatible communication settings.

Relevant parameters can include:

- Serial device
- Baud rate
- Protocol profile
- Firmware profile
- Timeout behavior

Use the configuration associated with the experiment you intend to reproduce.

A mismatch between host and firmware configuration can cause communication failures or invalid results.

## 11. Verify Protocol Communication

After establishing serial communication, verify the expected Protocol 3 behavior.

A successful experiment should validate applicable:

- Binary framing
- CRC-16
- Request/response relationship
- Sequence information
- Session information
- Expected message structure

See [[Protocol 3]].

## 12. Raspberry Pi Considerations

When using a Raspberry Pi for latency experiments, document the environment carefully.

Useful information includes:

- Raspberry Pi model
- Raspberry Pi OS version
- Kernel version
- Python version
- Power configuration
- Thermal state
- ESP32 model
- USB connection
- Firmware profile
- UART baud rate
- Logging configuration

System load, throttling, USB behavior, and operating-system scheduling can affect measured latency.

## 13. Check System Information

Useful Linux commands include:

```bash
uname -a
```

For Raspberry Pi systems, depending on the installed environment, hardware information may also be available through:

```bash
cat /proc/cpuinfo
```

Thermal information may be available through Raspberry Pi-specific utilities or Linux thermal interfaces.

Record relevant information with benchmark results.

## 14. Avoid Uncontrolled Comparisons

If two experiments differ in several variables at once, the results cannot reliably establish which individual variable caused a latency difference.

For example, changing both:

- Encoding/profile

and

- Baud rate

between two runs creates a confounded comparison.

For controlled experiments, change one independent variable at a time or use a documented factorial design.

See [[Benchmarking Methodology]].

## 15. Record Failures

Do not report only successful observations.

Record relevant:

- Timeouts
- CRC failures
- Invalid responses
- Sequence/session failures
- Serial errors
- Dropped observations
- System-health problems

Failure information is part of a reproducible experiment.

## 16. Sharing Results

If you successfully reproduce PulseBridge on Raspberry Pi/Linux, consider contributing:

- Host model
- Operating system
- Python version
- ESP32 board
- Firmware profile
- Serial configuration
- Number of observations
- Latency statistics
- Error counts
- Relevant logs

Independent results are particularly useful for the Community Edition.

See [[Hardware Validation]] and [[Contributing]].

## Research Scope

PulseBridge Community is an educational and research platform.

Successful Raspberry Pi operation should not be interpreted as evidence that the system is exchange-grade HFT infrastructure or capable of profitable live trading.

Performance claims should always identify the hardware, software, measurement boundary, and experimental conditions.

## Related Pages

- [[Getting Started]]
- [[Architecture]]
- [[Protocol 3]]
- [[ESP32 Firmware]]
- [[Benchmarking Methodology]]
- [[Hardware Validation]]
- [[Testing and Reproducibility]]
- [[Contributing]]
- [[Home]]

---

**The Raspberry Pi/Linux host provides the validation, analysis, measurement, and experiment-management side of PulseBridge Community.**