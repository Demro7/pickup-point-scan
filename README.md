# Courier handoff (camera gate)

Watches the live camera at the pickup point and reports one decision per courier per cooldown window.

## Decisions

**Everything runs on the device.** A courier confirms who they are when collecting a high-value parcel from a pickup point. A phone at the pickup point should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** A CameraX `ImageAnalysis` analyzer throttles frames, converts each with `CameraFrameUtils.fromImageProxy`, and runs `FaceGallery.identify` on the engine worker with liveness on. A per-person cooldown stops one person triggering a stream of decisions.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.82 for matching and 0.55 for liveness are where I started.

**Outdoor light and moving vehicles are the norm. Use a longer cooldown so one slow capture does not count as three attempts.**

## Setup

1. Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
4. Deploy to a phone, not an emulator.
5. Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Credit and related

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

Part of a bigger KYC flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
