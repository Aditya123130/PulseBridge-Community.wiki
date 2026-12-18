PulseBridge includes a synchronous Python SDK, added in release 8.2.0. It provides:

- typed configuration with input validation;
- context-managed acquisition;
- serial, software-simulator and custom transports;
- bounded sample iteration.

Simulation must be selected explicitly, and simulated results do not represent physical USB latency.

The full guide, with code examples, is kept with the source so it matches the code:

- [SDK guide](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/SDK.md)
- [Command-line guide](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/CLI.md)

## Capture engines (8.4.0)

Capture can use the reference Python engine or the optional C++20 native engine included in the Linux x86-64 and ARM64 wheels. `engine="auto"` (the default) uses the native engine when it is available and compatible, and otherwise falls back to Python with a recorded reason. Both write the same capture format. See [Capture](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/CAPTURE.md).

## Research tools (since 8.3.0)

[Capture](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/CAPTURE.md) · [Replay](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/REPLAY.md) · [Fault campaigns](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/FAULTS.md) · [Diagnostics](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/DIAGNOSTICS.md) · [Evidence export](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/EVIDENCE.md) · [Research Studio](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/STUDIO.md)
