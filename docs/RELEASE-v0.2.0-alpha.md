# OpenDrop S23 v0.2.0-alpha

Initial public alpha for browser-based local file sharing between a Galaxy S23 and Apple devices.

## Included in source

- Kotlin / Jetpack Compose transfer UI and Android share-sheet integration.
- QR-code session pairing and a local HTTP transfer portal for Safari.
- Two-way file transfer with explicit approval of incoming files.
- 500 MiB per-file upload limit and storage in Downloads/OpenDrop S23.
- Read-only hardware diagnostics; no root required.

## Physical-device validation

Tested on Galaxy S23 (SM-S911U1): the maintainer confirmed successful physical testing of local file sharing with Safari on December 5, 2026. Exact Apple hardware, software versions, APK hash and individual results were not supplied. See the [validation record](https://github.com/territoire-de-antoine-dev/Galaxy-S23-Apple-Share/blob/main/docs/TESTING.md).

## Important limitations

- Debug-signed APK; not a production release.
- No native AirDrop / AWDL or Quick Share interoperability.
- HTTP is unencrypted: trusted private Wi-Fi and non-sensitive test files only.

See the README and physical-device validation checklist. 
