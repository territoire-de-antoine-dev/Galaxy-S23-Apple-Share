# Physical-device validation

**Status: successful physical testing reported by the maintainer.**

## Validation record

| Field | Report |
| --- | --- |
| Confirmation date | 2026-12-05 |
| Android hardware | Samsung Galaxy S23 (SM-S911U1) |
| Apple endpoint | Safari; exact hardware and software versions not provided |
| Local file sharing | Maintainer reports that physical testing succeeded |
| Exact APK hash / build | Not supplied |
| Individual test outcomes, logs and screenshots | Not supplied |

Source: maintainer confirmation. This record does not claim independent testing, exhaustive coverage or native AirDrop compatibility. The checklist below is retained for repeatable testing; individual boxes remain unmarked without detailed results.

## Setup

- Galaxy S23 (target: SM-S911U1), Android version and app build/commit recorded.
- iPhone, iPad or Mac with Safari; record model, OS and browser version.
- Same trusted private Wi-Fi; use only non-sensitive sample files.

## Smoke test

- [ ] Install the debug APK and launch the app.
- [ ] Start sharing; scan the QR code and open Safari.
- [ ] Send a sample file from Galaxy to Safari; compare content or SHA-256.
- [ ] Upload a sample file from Safari, approve on Galaxy and verify it in Downloads/OpenDrop S23.
- [ ] Reject a second upload and verify it is not saved.
- [ ] Stop sharing and verify the previous session cannot transfer files.
- [ ] Record results, date, exact APK/commit and any failures.

Capture the Android transfer screen and Safari transfer result after a real test. Redact pairing QR codes, session secrets, local IP addresses, personal filenames and notifications before publishing.

Update both READMEs with additional verified device models and scope as further evidence becomes available. A successful CI build alone is not a physical-device test.
