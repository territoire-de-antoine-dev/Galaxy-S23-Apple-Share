# OpenDrop S23

**English** · [Français](README.fr.md)

OpenDrop S23 is an open-source Android prototype for two-way file sharing between a Samsung Galaxy S23 and Apple devices over a local Wi-Fi network. The Apple device uses Safari; no companion iOS app or root access is required.

> **Alpha (0.2.0): Tested on Galaxy S23 (SM-S911U1).** The maintainer reports successful physical-device testing of local file sharing with Safari. The current transport is a browser-based HTTP portal, not native Apple AirDrop or Google Quick Share interoperability. The S23 will not appear in Apple's AirDrop menu.

## Features implemented in source

- Kotlin and Jetpack Compose interface.
- User-initiated local HTTP server running in a foreground service.
- QR-code pairing with a randomly generated session secret.
- Galaxy to Apple: select files on Android and download them in Safari.
- Apple to Galaxy: upload files in Safari, with explicit approval for each incoming file on Android.
- Incoming files saved to `Downloads/OpenDrop S23`; 500 MiB maximum per file.
- Android share-sheet support for files and vCard contacts.
- Read-only hardware diagnostics; no root access requested.
- Experimental AWDL research boundary, intentionally disabled.

## Download and installation

**[Download OpenDrop S23 v0.2.0-alpha (APK)](https://github.com/territoire-de-antoine-dev/Galaxy-S23-Apple-Share/releases/download/v0.2.0-alpha/OpenDrop-S23-v0.2.0-alpha.apk)** · [Release notes and SHA-256 checksum](../../releases/tag/v0.2.0-alpha)

Alternatively, open a successful **Build Android APK** run in [GitHub Actions](../../actions), download the `OpenDrop-S23-debug` artifact, extract the APK and install it. Android may ask you to authorize installation from the application used to open it. Builds are debug-signed, not production releases. Android 10 (API 29) or later is required by the build configuration; compatibility outside the target device is not established.

## Quick start

1. Connect the Galaxy S23 and an iPhone, iPad or Mac to the same trusted private Wi-Fi network without client isolation.
2. Open OpenDrop S23 and tap **Activer le partage** (Start sharing).
3. Scan the displayed QR code with the Apple device and open the link in Safari.
4. To send from the Galaxy, select files on Android; refresh the list in Safari and download a file.
5. To receive on the Galaxy, select a file in Safari and submit it. Keep the Android app visible and approve the incoming transfer.
6. Stop sharing when finished to invalidate the session secret.

If the portal cannot be reached, check client isolation, VPN routing and whether both devices are on the same local network.

## Architecture

```mermaid
flowchart LR
    A["Galaxy S23 / Compose UI"] --> B["Foreground transfer service"]
    B --> C["Local HTTP server"]
    C <-->|"Wi-Fi / HTTP"| D["Safari on Apple device"]
    A --> E["Android share sheet / MediaStore"]
```

See [technical architecture](docs/ARCHITECTURE.md) for the session model, transport and AWDL feasibility gates.

## Security and limitations

**HTTP is unencrypted.** Anyone able to monitor the network may intercept file contents and the pairing secret. Use only a trusted private network and non-sensitive test files. Never expose the server to the Internet or forward its port.

The QR code grants access to offered files while the session is active. Treat it as a credential, do not publish live QR codes, and stop sharing after use. Incoming files require explicit approval. This prototype is not a secure backup or file vault.

Native AWDL/AirDrop is not implemented. The experimental interface is intentionally inactive. KernelSU is not required for LAN transfers and does not guarantee driver compatibility for native AWDL.

## Validation status

| Check | Status |
| --- | --- |
| Galaxy S23 (SM-S911U1) | Tested successfully on physical hardware (maintainer report) |
| Safari on an Apple device | Local file sharing reported working by the maintainer |
| QR pairing and file transfer | Physical workflow reported working; individual test records not supplied |
| Native AirDrop / AWDL | Not implemented |

The maintainer confirmed successful physical testing on December 5, 2026. The exact Apple device model, OS/browser versions, tested APK hash and individual test measurements have not been recorded. This is a maintainer-reported result, not an independent compatibility certification.

See the [validation record and reproducible test checklist](docs/TESTING.md). Real screenshots of the Android and Safari interfaces have not yet been supplied.

## Build from source

Requirements: JDK 17, Gradle 8.9, Android SDK 35, Android Gradle Plugin 8.7.3.

```bash
gradle :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. The [CI workflow](.github/workflows/android.yml) produces a debug APK when compilation succeeds.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow, bug reports and validation requirements. Licensed under the [MIT License](LICENSE).

This independent project is not affiliated with Apple, Samsung or Google.
