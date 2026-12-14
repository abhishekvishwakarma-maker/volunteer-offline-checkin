# volunteer-offline-checkin

Works with no signal at the volunteer tent and syncs decision results to your server whenever a connection appears.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Use a physical device; liveness needs a real camera. Identify a photo with airplane mode on, then turn it off and watch the queue drain.

## Questions

### Why is the threshold lower?

The stakes are lower. A false accept costs a wrong tick on a roster, not a security incident.

### What if the same row is posted twice?

It can happen. Every row has a stable id, so de-duplicate on the server.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Only the sync step talks to a server.

### Is this production ready?

Early and small. The flow works end to end in the sample, but expect rough edges.

## Files

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Outbox.kt`
- `Policy.kt`
- `SyncWorker.kt`
- `Ui.kt`

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
