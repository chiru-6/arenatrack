# ArenaTrack

**Open-field video tracking in the browser.** Load a top-down video of a mouse or rat in an open-field arena and ArenaTrack tracks the animal frame by frame, then reports standard behavioral measures, all without installing anything or uploading the video anywhere.

**Live demo:** https://chiru-6.github.io/arenatrack/

## What it measures

| Measure | How it is computed |
|---|---|
| Total distance (cm) | Sum of steps between consecutive tracked frames, after light smoothing |
| Mean speed (cm/s) | Distance over tracked time |
| Time in center (%) | Share of tracked frames inside a central square (default 50% of arena width) |
| Center entries | Transitions from the periphery into the center zone |
| Immobile time (s) | Frames whose smoothed speed is below a threshold (default 2 cm/s) |
| Frames tracked (%) | Share of frames with a valid animal blob; lost frames are reported, never guessed |

It also draws the path (colored early to late), an occupancy heatmap and a speed-over-time chart, and exports a frame-by-frame CSV (`frame, time_s, x_cm, y_cm, tracked, speed_cm_s, zone`).

## How it works

1. **Background model:** the per-pixel median of 25 frames sampled across the video gives an empty-arena image.
2. **Segmentation:** pixels that differ from the background by more than the threshold (animal darker or lighter than the floor) are marked.
3. **Animal detection:** the largest connected blob inside the user-drawn arena area is the animal, and its centroid is its position.
4. **Calibration:** pixel positions are converted to centimetres from the arena's real size.

Strong, even contrast between animal and floor, such as infrared backlighting, makes background subtraction much more reliable.

## Built-in accuracy check

**Demo mode** simulates a mouse with realistic wall-hugging (thigmotaxis), walking, dashing and pausing, renders it with sensor noise, and tracks it. Because the true path is known, ArenaTrack reports its own tracking error. In the default demo (90 s at 10 fps), the mean position error is about 0.24 cm, 100% of frames are tracked, and measured distance is within about 6% of the true distance.

## Run locally

It is a single `index.html` with no build step and no dependencies. Open it in Chrome, Edge or Firefox. MP4 (H.264) and WebM videos work best.

## Limitations

This is a portfolio project, not validated lab software. It tracks one animal, uses the body centroid (not nose or tail points), and assumes a fixed camera and stable lighting.

---

Built by **Chirandan Raaman Murugan**, MS Computer Science, Texas Tech University · [Portfolio](https://portfolio-delta-black-88.vercel.app/) · [GitHub](https://github.com/chiru-6)
