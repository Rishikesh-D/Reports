# Camera: PSC feasibility testing report (IoB)

---

**Branch:** https://github.com/RISHI27-dot/linux/commits/psc/ed/

**Helper Scripts:** https://github.com/RISHI27-dot/PSC/tree/ed_feasibility

---

## Table of Contents

1. [Task list item 1: Modify ov2312 driver to send exposure, gain and IR flash in ED lines](#1-task-list-item-1-modify-ov2312-driver-to-send-exposure-gain-and-ir-flash-in-ed-lines)
2. [Task list item 2: Recreate the stream mixing issue](#2-task-list-item-2-recreate-the-stream-mixing-issue)
3. [Task list item 3: Check if the data in the embedded line is useful to detect if the frame is RGB-dominant or IR-dominant](#3-task-list-item-3-check-if-the-data-in-the-embedded-line-is-useful-to-detect-if-the-frame-is-rgb-dominant-or-ir-dominant)

---

## 1 Task list item 1: Modify ov2312 driver to send exposure, gain and IR flash in ED lines

**Goal:** Configure ov2312 camera sensor to send register values in ED lines and retrieve them

1. Configure the ov2312 driver to send out register value pairs in the ED lines
2. Retrieve the values from the images captures in .bin format using helper scripts
3. Compare with the values with what was programmed

**Conclusion:** The register value pair sent in ED lines can be retrieved

---

## 2 Task list item 2: Recreate the stream mixing issue

**Goal:** Recreate stream mixing where some RGB frames end up in IR channel and vice versa

1. Capture around 50 RAW images in .bin format (for both RGB and IR)
2. While the capture is running, set random values of exposure at random intervals using v4l2-ctl
3. Convert the .bin images to .bmp images to visually see if the video data is RGB or IR

**Conclusion:** We can see some RGB frames end up in IR video node and vice versa

---

## 3 Task list item 3: Check if the data in the embedded line is useful to detect if the frame is RGB-dominant or IR-dominant

**Goal:** From the register value pair in ED lines try to filter out RGB and IR frames

1. Capture around 50 RAW images in .bin format (for both RGB and IR)
2. While the capture is running, set random values of exposure at random intervals using v4l2-ctl, this will cause stream mixing
3. Convert the .bin images to .bmp images to visually see if the data is of RGB or IR
4. For the frames that end up in wrong video node, check the ED lines if any register value report the right data

**Conclusion:**

1. The programmed Exp and Gain values don't align with the visual appearance of the frames routed to incorrect video nodes
2. The current exposure value (read via the "EXPO COARSE CUR" register through ED) does match the visual appearance.
3. We can use the "EXPO COARSE CUR" register value to differentiate between RGB and IR frames: frames with higher exposure values correspond to RGB, and frames with lower exposure values correspond to IR

