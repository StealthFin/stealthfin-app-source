# StealthFin app: open-source portion

StealthFin is a Jellyfin client for Android TV and Apple TV, based on
[Streamyfin](https://github.com/streamyfin/streamyfin), which is licensed under
the Mozilla Public License 2.0 (see `LICENSE.txt`).

This repository holds the source code of the MPL-2.0 portion of the app: the
Streamyfin files together with our modifications. Each distributed build is
tagged here. Other parts of StealthFin are not open source; all rights reserved.

The first source snapshot will follow before the first build is distributed.

## FFmpeg (LGPL-2.1)

The Android app uses libraries of the FFmpeg project under the LGPL v2.1,
built into Media3's FFmpeg audio decoder (`libffmpegJNI.so`). The complete
corresponding source, the build scripts and the configure flags are attached
to the release
[ffmpeg-lgpl-media3-1.11.1](https://github.com/StealthFin/stealthfin-app-source/releases/tag/ffmpeg-lgpl-media3-1.11.1).

## Name and logo

The name "StealthFin" and the StealthFin logo are not covered by the MPL-2.0.
All rights in the name and logo are reserved.
