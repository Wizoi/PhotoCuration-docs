---
title: Install and get started
---

*DRAFT — written for version 0.5.*

## Requirements

- Adobe Lightroom Classic, current release (13.0 or later).
- Windows 10 or 11 (64-bit), or a Mac with Apple silicon (M1 or later).
- Graphics: an NVIDIA card is fastest. Other DirectX 12 graphics cards (AMD, Intel) are
  supported. Without a supported card it runs on the processor, which is much slower.
- About 6 GB free disk space for the models, downloaded the first time it runs.

## Install

1. Get PhotoCuration from the Adobe Exchange ([exchange.adobe.com](https://exchange.adobe.com), search
   "PhotoCuration"). The Creative Cloud desktop app installs it into Lightroom Classic for you.
2. Restart Lightroom Classic. The plugin appears under **File > Plug-in Manager** as PhotoCuration.
3. Choose **Library > Plug-in Extras > Setup check...** and press **Set up PhotoCuration**. It
   downloads Python, the AI libraries and the models (3-5 GB, once; 10-30 minutes) into
   `%LOCALAPPDATA%\PhotoCuration`. You can keep working in Lightroom while it runs.
4. PhotoCuration is free. There is no account, sign-in or license code.

## Curate a shoot

1. Import the shoot and select its folder.
2. Choose **Library > Plug-in Extras > Curate this folder...** (also under **File > Plug-in Extras**,
   so it works from Develop).
3. Pick the event type. PhotoCuration analyzes the folder, then sets flags, stars, crops and
   develop settings. **Edit > Undo** takes an apply back.

See [how it curates each event type](how-it-curates.md) for the rules in plain words.

## Teach it your taste

Change any flag or star you disagree with and edit a few photos, then run
**Teach from my changes...**. It learns per event type.

## Face recognition (on by default, can be turned off)

Turning it on lets PhotoCuration recognise the same person across a shoot, so it can make sure
everyone gets a good photo. It runs only on your computer. Turn it off in **File > Plug-in Manager > PhotoCuration >
Face recognition...**. See the [privacy policy](privacy.md).
