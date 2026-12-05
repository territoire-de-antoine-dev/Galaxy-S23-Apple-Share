# Contributing to OpenDrop S23

Thanks for helping improve cross-platform local file sharing.

## Getting started

1. Fork the repository and create a focused branch.
2. Install JDK 17, Gradle 8.9 and Android SDK 35.
3. Build with `gradle :app:assembleDebug`.
4. Follow [the physical-device checklist](docs/TESTING.md) if your change affects pairing or transfer.
5. Open a pull request against `main`, describing the change, rationale, test results and any limitations.

## Guidelines

- Keep Kotlin code idiomatic, changes focused and documentation accurate.
- Do not introduce root requirements into the existing LAN transfer path.
- Keep AWDL experimental and disabled until hardware feasibility and interoperability have been demonstrated.
- Preserve explicit approval for incoming files and existing security boundaries.
- Never commit pairing secrets, personal files, private device identifiers or live QR codes.
- Update both README languages when changing user-facing behavior.

## Reporting issues

Use [GitHub Issues](../../issues). Include app version, device model, Android/One UI or Apple OS and browser versions, reproduction steps, expected and actual behavior, and sanitized logs where available. Clearly distinguish simulated, automated and physical tests.

For security issues, avoid publishing exploitable details or private data in a public issue; use GitHub's private vulnerability reporting if available, or contact the maintainer privately.

Contributions are subject to the repository's [MIT License](LICENSE).
