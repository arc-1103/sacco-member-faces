# Savings group check (Android, Kotlin)

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

Keeps a small on-device gallery of members: enrol someone once, then ask who is this for any photo. Confirms a savings-group member before a withdrawal at the monthly meeting.

> Early and small. The flow works end to end in the sample, but expect rough edges.

## Features

- Enrol and identify entirely on the device
- Quality and duplicate checks on enrolment
- Liveness-gated 1:N search
- Delete one or clear everything

## Quick start

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same member |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same member can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `PeopleRepo.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Enrol and identify entirely on the device
- [ ] Edit name and note in place
- [ ] Search and page through the gallery
- [ ] Bulk import from a folder of photos
- [ ] Show the top three candidates, not only the best

## Related

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.

## License

MIT. See `LICENSE`.
