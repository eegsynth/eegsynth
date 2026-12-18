# Exile City

This directory contains the EEGsynth patch for *Exile City*, a performance by Per Huttner and Robert Oostenveld on 23 November 2026, between Gwangju (South Korea) and Nijmegen (the Netherlands).

## Technical details

The patch uses the `videoprocessing` module to extract visual features (color, grey, difference, edge, optical flow) from a live camera or video file. The features are scaled and post-processed, then sent as OSC control signals to TouchDesigner and Ableton Live. An `inputcontrol` GUI is used to adjust the video crop and image settings (brightness/contrast) in real time.

## Schematic representation of the patch

![flowchart](patch.png)

![screenshot](screenshot.png)
