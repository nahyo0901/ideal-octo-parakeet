# FFmpegKitNext Android Builder

This repository contains a manually triggered GitHub Actions workflow for
building the Android libraries from
[arthenica/ffmpeg-kit-next](https://github.com/arthenica/ffmpeg-kit-next).
The FFmpegKitNext source is checked out when the workflow runs; it is not
stored in this repository.

## Run a build

1. Open the **Actions** tab.
2. Select **Build FFmpegKitNext (Android)**.
3. Choose **Run workflow**, select the source branch or tag, and optionally
   change the build flags.
4. Download the `ffmpeg-kit-next-android` artifact from the completed run.

The default build uses the `main` branch with API level 21, OpenSSL enabled,
and x86 and x86-64 architectures disabled. The workflow runs on Ubuntu and
sets up the required Java and Android SDK/NDK components.

Build logs are also uploaded as the `build-logs` artifact, including when a
build fails. To change the defaults or build setup, edit
`.github/workflows/build-ffmpegkit-next.yml`.
