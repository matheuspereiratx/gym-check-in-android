# Gym Membership Face Check-In on Android Kotlin

Let members enter gyms and clubs with a face scan instead of a card or fob.

Use this template to explore gym membership face check-in with the FaceOnLive SDK on Android (Kotlin).

## Use case notes

Member check-in should take about a second. A single capture with an immediate answer works best, and the membership lookup should be cached so the turnstile does not wait on the network.

## Why this starter

- Contactless member check-in at turnstiles
- Membership lookup by face match
- Liveness to prevent sharing of membership photos
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), written in Kotlin
- Includes starter Kotlin source files for the app

## Prerequisites

- Android Studio, current stable release
- An Android phone with a front camera
- The FaceOnLive Android AAR from its release page

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Android releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Android/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
4. Open the project in Android Studio and run it on a test device.

Tip: Keep the AAR in the `libs/` folder so the SDK stays separate from your own code.

## Files

```
gym-check-in-android/
├── README.md
├── .gitignore
├── app/build.gradle.kts
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/app/MainActivity.kt
```

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

This is a starting point, not a finished product. Tune the match and liveness thresholds to your own risk policy.
