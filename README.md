# SPD Style Octapad — Android starter project

This package is a **starter build**, not yet the complete feature-equivalent Octapad app requested.
It includes a landscape Android app shell with 8 touch pads, 3 sample slots per pad, WAV import, simultaneous one-shot playback, and per-layer volume/pitch storage.

## Build an APK using GitHub Actions (no Android Studio on your phone)
1. On GitHub, create a new repository. Choose a name such as `spd-style-octapad` and set it Private if you prefer.
2. Upload the contents of this ZIP into the repository (upload the files/folders inside the ZIP, not the ZIP as a single file).
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. Select **Build Android APK** and tap **Run workflow**. A push to `main` also starts a build.
5. When the run completes, open it and download the artifact named `spd-style-octapad-debug-apk`. Inside is `app-debug.apk`.
6. Download the APK to the Android phone and install it. Android may ask you to allow installs from that browser/file manager.

## Current implementation status — important
This is not yet the requested finished professional instrument. The current build does **not** yet implement all of the following: complete SPD-20 PRO-style menu system, unlimited kit manager, true per-bank/per-layer FX routing, full delay/reverb/chorus/MFX rack, kit crossfade/preloading and seamless bank/kit switching, detailed trigger/velocity curves, pad linking/mute groups, full sample editing, or performance QA on Vivo V19.

Do not use this starter APK for a live performance. It is a development build for verifying the build pipeline and basic touch/sample playback first.
