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

Always check the repository README