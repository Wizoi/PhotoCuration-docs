---
title: Install and get started
---

*DRAFT — written against plugin 0.4; steps change with the installer.*

## Requirements

- Adobe Lightroom Classic, current release (13.0 or later).
- Windows 10 or 11, 64-bit.
- Graphics: an NVIDIA card is fastest. Other DirectX 12 graphics cards (AMD, Intel) are
  supported. Without a supported card it runs on the processor, which is much slower.
- About 6 GB free disk space for the models, downloaded the first time it runs.

## Install

1. Run the PhotoCuration installer. It installs the plugin and its local analysis service.
2. Open Lightroom Classic. The plugin appears under **File > Plug-in Manager** as PhotoCuration.
3. Run **Library > Plug-in Extras > Setup check...**. The first run downloads the models.

## Curate a shoot

1. Import the shoot and select its folder.
2. Choose **Library > Plug-in Extras > Curate this folder...** (also under **File > Plug-in Extras**,
   so it works from Develop).
3. Pick the event type. PhotoCuration analyzes the folder, then sets flags, stars, crops and
   develop settings. **Edit > Undo** takes an apply back.

## Teach it your taste

Change any flag or star you disagree with and edit a few photos, then run
**Teach from my changes...**. It learns per event type.

## Face recognition (optional, off by default)

Turning it on lets PhotoCuration recognise the same person across a shoot, so it can make sure
everyone gets a good photo. See the [privacy policy](privacy.md) before turning it on.
