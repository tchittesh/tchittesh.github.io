---
layout: post
title: "Understanding Birdcalls: Acoustic Camera Calibration"
date: 2026-12-08 00:00:00-0000
description: Calibrating the acoustic camera and testing it out on a pasture of sheep
tags: decoding-animal-communication
categories: projects
related_posts: false
---

_This is the second update for the [understanding birdcalls](/projects/understanding_birdcalls) project. The [first update](/blog/2026/understanding-birdcalls-data-collection-prototype/) covers the hardware._

Since last time, I've calibrated the acoustic camera and recorded my first field collect.

Here's the result below. On its own, the recording is just a pasture full of sheep and the occasional bleat. With the magic of the acoustic camera, you can see where each bleat comes from, revealing an exchange of calls as two lambs run back to (presumably) their mama.

<div style="margin:1.5rem 0;border-radius:10px;overflow:hidden;background:#0e1114;padding:14px;">
  <iframe
    id="sheep-player"
    src="/sheep_bleats/?embed"
    title="Localizing sheep bleats with a microphone array"
    style="width:100%;height:665px;border:0;display:block;"
    scrolling="no"
    loading="lazy"
    allow="autoplay; fullscreen"
  ></iframe>
</div>
<div class="caption mt-0">
  Each colour is one voice, labelled by hand from the spectrogram (A and B). The shaded region is where the array thinks the sound came from, with its half-power outline and a dot at the peak.
  The brackets mark what the zoomed-in panels show; they follow each voice. <a href="/sheep_bleats/">Open the player full-size.</a>
</div>

<script>
  window.addEventListener("message", (event) => {
    if (event.data && event.data.type === "demo-player-height") {
      document.getElementById("sheep-player").style.height = event.data.height + "px";
    }
    if (event.data && event.data.type === "static-viewer-height") {
      document.getElementById("sheep-viewer").style.height = event.data.height + "px";
    }
  });
</script>

## Acoustic Camera Calibration

#### Camera intrinsics

Small upgrade here.
Instead of using a checkerboard displayed on my laptop screen, I've switched to a printed AprilTag board and a guided capture script ([`calibrate_april_tag.py`](https://github.com/tchittesh/nature-sense/blob/5e8ce8cdd19797b2a0b08cbcfbe292efe6f25a00/calibrate_april_tag.py)) that walks through 18 stages to ensure that the selected frames cover all combinations of distance from board to camera, angle of the board with respect to the camera, and position of the board in the image plane.
The resulting fit reprojects with **0.65 px RMS error** over 270 frames.

#### Camera to microphone array extrinsics

To project sound localized via the microphone array into the image, I need to estimate the transform between the array and the camera. To do this, I take inspiration from existing works[^1][^2] and tape two speakers onto the AprilTag camera calibration board.
The device is deliberately simple: one [Raspberry Pi Pico W](https://www.raspberrypi.com/products/raspberry-pi-pico/) microcontroller, two [MAX98357A](https://www.analog.com/en/products/max98357a.html) I2S amplifiers, two [Dayton Audio CE32A-8](https://www.daytonaudio.com/product/1137/ce32a-8-1-1-4-mini-speaker-driver-8-ohm) speakers, and a power bank.
See the visualization below for more details.

<div style="margin:1.5rem 0;border-radius:10px;overflow:hidden;">
  <iframe
    src="/calibration_board_3d/"
    title="3D model of the acoustic calibration board"
    style="width:100%;height:540px;border:0;display:block;"
    loading="lazy"
  ></iframe>
</div>
<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/nature_sense/acoustic_camera_calibration_board2.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/nature_sense/acoustic_camera_calibration_board.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

To calibrate the extrinsics, I play chirps on alternating speakers, move the board around to ensure coverage, and record the sequence with the acoustic camera.
See [`pico/main.py`](https://github.com/tchittesh/nature-sense/blob/5e8ce8cdd19797b2a0b08cbcfbe292efe6f25a00/pico/main.py) for the firmware.
With the board chirping, [`calibrate_extrinsic.py`](https://github.com/tchittesh/nature-sense/blob/5e8ce8cdd19797b2a0b08cbcfbe292efe6f25a00/calibrate_extrinsic.py):

1. finds each chirp with a matched filter,
2. measures the time difference of arrival between microphone pairs with GCC-PHAT,
3. gets the board's pose in the camera frame from the AprilTags,
4. and solves jointly for the 6-DoF transform and both speakers' positions on the board, so the speaker positions never have to be measured.

The optimization problem is the following:

$$
\hat{T},\, \hat{\mathbf{s}}_0,\, \hat{\mathbf{s}}_1 = \underset{T,\, \mathbf{s}_0,\, \mathbf{s}_1}{\arg\min} \sum_{k} \sum_{i < j} \rho\!\left( \frac{\lVert \mathbf{p}_k - \mathbf{m}_i \rVert - \lVert \mathbf{p}_k - \mathbf{m}_j \rVert}{c} - \tau_{ij}^{(k)} \right),
\qquad \mathbf{p}_k = T \, B_k \, \mathbf{s}_{\ell_k}
$$

where

- $T$ is the camera-to-array transform I'm solving for (6-DoF),
- $\mathbf{s}_0, \mathbf{s}_1$ are the two speakers' positions in the board frame (3 unknowns each),
- $B_k$ is the board's pose in the camera frame for chirp $k$, from the AprilTags,
- $\ell_k$ is the speaker that played chirp $k$, so $\mathbf{p}_k$ is that speaker's position in the array frame,
- $\mathbf{m}_i$ are the known microphone positions on the UMA-16, summed over all 120 pairs,
- $\tau_{ij}^{(k)}$ is the TDOA measured with GCC-PHAT, and $c = 343$ m/s is the speed of sound,
- $\rho$ is a Huber loss (20 µs scale), so the occasional bad TDOA can't drag the fit.

It's 12 unknowns against 43 chirps × 120 pairs, solved with SciPy's [`least_squares`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html) (its default trust-region reflective method) from four starting roll angles (the planar array can't tell a mounting rotated by 180° from its mirror image, so a single start can settle in the wrong minimum).

**Design choices.**

- **Chirps, not tones.** A pure tone looks the same every period, so cross-correlating two microphones gives a peak every period. A chirp has a unique shape in time, so its correlation collapses to a single peak.
- **No measuring.** Li et al.[^1] place their speakers at known positions on the board. Here the speakers' positions are unknowns in the optimization, so they can be taped on roughly.

Here are the extrinsics calibration results below. The beamformed peak lands a median of **0.5°** from the fitted speaker position.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-0">
    {% include figure.liquid loading="lazy" path="assets/img/nature_sense/extrinsic_chirp_grid.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A grid of 21 video frames of the calibration board in different poses, each with a glow of beamformed sound on one of its edge speakers" %}
  </div>
</div>
<div class="caption">
  21 of the calibration chirps. The glow is the beamformed sound, projected through both calibrations; the coloured ring marks where the final fit places the speaker that played, and the yellow dot marks the beamformed peak. Each label is the angle between the two.
</div>

As a side note, for beamforming, I've switched from plain delay-and-sum to **SRP-PHAT**.
It normalizes away the magnitude of each frequency bin, so every microphone pair and every frequency gets an equal vote.
Loud low-frequency wind can't dominate, and the spurious lobes that appear at individual frequencies average out.
This leads to tighter localizations in practice.

## First field collect

The first field test captured a pasture full of sheep, of which I've uploaded a four-minute snippet below.
**Try it: click and drag a box over a sound on the spectrogram to beamform it and visualize where it comes from!**
Bleats tend to show up in the spectrogram as bright vertical streaks.

<div style="margin:1.5rem 0;">
  <iframe
    id="sheep-viewer"
    src="/sheep_viewer/?embed"
    title="Interactive viewer for the April sheep recording"
    style="width:100%;height:717px;border:0;display:block;"
    scrolling="no"
    loading="lazy"
  ></iframe>
</div>
<div class="caption mt-0">
  Scroll on the spectrogram to zoom in time (shift+scroll for frequency), which makes individual bleats easier to box. <a href="/sheep_viewer/">Open the viewer full-size.</a>
</div>

## Next Steps

- point it at the bird feeder!
- detect calls automatically using NatureLM-audio 2.0[^3]
- fix the audio–video sync in `record.py`

The latest code is at [github.com/tchittesh/nature-sense](https://github.com/tchittesh/nature-sense). The exact version used for the visuals in this post is archived under the tag [`blog-post-20261212`](https://github.com/tchittesh/nature-sense/tree/blog-post-20261212).

## References

[^1]: Li et al., [Improved Extrinsic Calibration of Acoustic Cameras via Batch Optimization](https://arxiv.org/abs/2502.06196), arXiv 2025.
[^2]: Legg and Bradley, [A Combined Microphone and Camera Calibration Technique With Application to Acoustic Imaging](https://doi.org/10.1109/TIP.2013.2268974), IEEE Transactions on Image Processing 2013.
[^3]: Earth Species Project, [Introducing NatureLM-audio 2.0: Retrained for Large-Scale Animal Communication Research](https://earthspecies.org/2026/11/30/introducing-naturelm-audio-2-0-retrained-for-large-scale-animal-communication-research/), November 2026.
