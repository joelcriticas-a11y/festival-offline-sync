# festival-offline-sync — offline queue and sync for guests

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

Works with no signal at the wristband tent and syncs decision results to your server whenever a connection appears. Links a wristband to the face of the person it was issued to, so lost or swapped bands are caught.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- Works fully offline
- SQLite outbox of results
- WorkManager retry with exponential backoff
- Rows deleted only after a 2xx

## Quick start

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Use a physical device; liveness needs a real camera. Identify a photo with airplane mode on, then turn it off and watch the queue drain.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.78 | similarity needed to count as the same guest |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 6 | seconds before the same guest can trigger again |
| `Policy.MAX_FAILS` | 4 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Outbox.kt`
- `Policy.kt`
- `SyncWorker.kt`
- `Ui.kt`

## Roadmap

- [x] Works fully offline
- [ ] Signed payloads
- [ ] Per-row retry counter and dead-letter state
- [ ] Sync status screen
- [ ] Batch posting

## Related

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.

## License

MIT. See `LICENSE`.
