# OpenDrop S23 v0.2.0-alpha

Initial public alpha candidate for browser-based local file sharing between a Galaxy S23 and Apple devices.

## Included in source

- Kotlin / Jetpack Compose transfer UI and Android share-sheet integration.
- QR-code session pairing and a local HTTP transfer portal for Safari.
- Two-way file transfer with explicit approval of incoming files.
- 500 MiB per-file upload limit and storage in Downloads/OpenDrop S23.
- Read-only hardware diagnostics; no root required.

## Important limitations

- Debug-signed APK; not a production release.
- Physical Galaxy S23 and Safari end-to-end testing is pending.
- No native AirDrop / AWDL or Quick Share interoperability.
- HTTP is unencrypted: trusted private Wi-Fi and non-sensitive test files only.

See the README and physical-device validation checklist. 
