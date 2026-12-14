<p align="center"><img src="icon.png" width="160" alt="CineZ SplatMaker icon"></p>

# CineZ SplatMaker

A Mac app that turns a folder of photos into **3D Gaussian splats** (`.ply`) for viewing in **CineZ** on Apple Vision Pro (or any splat viewer).

It works through the whole folder on its own, one photo after the other. Afterwards you only look at the photos it marked *Check* or *Failed*. Your photos are only read, never changed.

### ⬇︎ [Download CineZ SplatMaker 0.1 (DMG)](https://github.com/stereo3d/cinez-splatmaker-releases/releases/latest/download/CineZ-SplatMaker-0.1.dmg)

All versions: [Releases](https://github.com/stereo3d/cinez-splatmaker-releases/releases)

## Features

- Full-resolution splats made with Apple's **SHARP** model (about 1.18 million splats per photo)
- Focal length taken from the photo's EXIF data, or estimated with **Depth Pro** and cross-checked with **GeoCalib** when EXIF is missing (Instagram, WhatsApp…)
- Batch processing with stop and resume; finished splats are kept
- For each photo: `name.ply` (upright for the player), a `name.jpg` thumbnail next to it, and a small `name.json` record
- Photos that look odd (estimates disagree, unusual focal length, tilted) are marked *Check*; re-run them with your own focal length

## Requirements

- Mac with Apple silicon, macOS 15 or later
- 16 GB memory minimum (24 GB or more is fastest)
- About 5 GB of disk space for the models, plus space for the splats
- Python environment (created by the app: conda or uv), `exiftool` (`brew install exiftool`) and `splat-transform` (`npm install -g @playcanvas/splat-transform`)

## Install

1. Download the DMG from [Releases](https://github.com/stereo3d/cinez-splatmaker-releases/releases/latest) and open it.
2. Drag **CineZ SplatMaker** onto **Applications**.
3. Open it from Applications. The app is not notarized, so macOS blocks the first launch: open **System Settings › Privacy & Security**, scroll down to the message about CineZ SplatMaker and click **Open Anyway**. You only do this once.
   (Alternatively, in Terminal: `xattr -dr com.apple.quarantine "/Applications/CineZ SplatMaker.app"`)
4. In **Setup**, click **Set up environment…**, then **Download…** next to the SHARP model (2.8 GB) and the Depth Pro model (1.9 GB).

## Models and licenses

The AI models are **not included**. Each user downloads them directly from their publishers, under their own licenses:

- **SHARP** (Apple): [github.com/apple/ml-sharp](https://github.com/apple/ml-sharp), model license: [LICENSE_MODEL](https://github.com/apple/ml-sharp/blob/main/LICENSE_MODEL) (research use only)
- **Depth Pro** (Apple): [github.com/apple/ml-depth-pro](https://github.com/apple/ml-depth-pro), [license](https://github.com/apple/ml-depth-pro/blob/main/LICENSE)
- **GeoCalib** (ETH Zurich CVG): [github.com/cvg/GeoCalib](https://github.com/cvg/GeoCalib), Apache 2.0

Please read these licenses before using the splats you make.

## About

CineZ SplatMaker is the companion tool for **CineZ**, a stereo video, photo and 3D splat player for Apple Vision Pro.

- [spatialmedia.dev](https://spatialmedia.dev)

This repository only hosts release binaries; the source code is not public.

© 2026 A. Hamacher
