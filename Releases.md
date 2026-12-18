Each release has its own notes, download files and limits on the GitHub release page. **Use the latest release unless you need to reproduce an older result.**

| Version | Date | What it added | Download |
|---|---|---|---|
| **8.4.0** (latest) | 18 December 2026 | Optional C++20 capture engine with automatic Python fallback, native Linux x86-64 and ARM64 wheels, build provenance attestation, redesigned dashboard and Studio | [V8.4.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.4.0-community) |
| 8.3.0 | 3 December 2026 | Observability, capture and replay, seeded fault campaigns, diagnostics, experiment comparison, evidence export and the local Research Studio | [V8.3.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.3.0-community) |
| 8.2.0 | 3 December 2026 | Public Python SDK and recorder reliability improvements | [V8.2.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.2.0-community) |
| 8.1.0 | 28 November 2026 | Installable package, `pulsebridge` command line, bounded dashboard and recording | [V8.1.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.1.0-community) |
| 8.0.0 | 5 November 2026 | First public Community Edition | [V8.0.0](https://github.com/Aditya123130/PulseBridge-Community/releases/tag/v8.0.0-community) |

Protocol 3 wire behaviour is preserved across 8.1 to 8.4. Each version's qualification level is described in the [release history](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/RELEASES.md); evidence for one version is not reused for another.

## What a release does not show

Releases 8.1.0 to 8.4.0 were qualified with software tests. For 8.4.0, see the [V8.4 qualification status](https://github.com/Aditya123130/PulseBridge-Community/blob/main/docs/V84_STATUS.md); controlled performance acceptance, Clang sanitizers and physical ARM64 hardware are not claimed. They do not include a new physical Raspberry Pi and ESP32 qualification or a new latency measurement. The recorded physical run is from 5 November 2026; see [[Hardware Validation]].

No package is published to PyPI.
