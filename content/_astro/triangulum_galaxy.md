---
layout: astro_target
thumbnail: /assets/images/astro/thumbs/triangulum_galaxy.jpg
title:  "M33: Triangulum Galaxy"
date:   2026-12-14 21:27:00 +0100
location: "Las Inviernas, Guadalajara, Spain"
bortle: 4
equipment:
    Camera: "NIKON D5300 (unmodified)"
    Lens: "AF-S DX Zoom-NIKKOR 55-200mm f/4-5.6G ED"
    Mount: "Fixed tripod, no tracking (recentred by hand)"
    Capture: "KStars / Ekos"
acquisition:
  - date: 2026-12-14
    frames: 1494
    exposure: 1.6
    iso: 1600
    aperture: "f/5.6"
    focal_length: 200
    note: "Kept from 2011 frames: dew and frost on the lens all night"
processing:
    software: [Siril, GraXpert, Python]
    steps:
      - "Graded every frame (stars, HFR, background) and plate-solved each one to locate M33; dropped light leaks, fully fogged frames and frames with M33 near the edge"
      - "Stacked each recentring run separately with **Bayer drizzle** on an M33-centred reference, then registered and combined the 16 run stacks"
      - "Background extraction, colour calibration on field stars (corrected for the lens' chromatic aberration) and the D5300 colour matrix"
      - "**GraXpert** AI denoise for fine detail; heavy colour noise reduction; stars separated from the galaxy"
      - "Stretch, large-scale local contrast and reduced stars; cropped and rotated with the major axis horizontal"
astrobin:
  - https://app.astrobin.com/i/qyqeh9
---

![Triangulum Galaxy](/assets/images/astro/triangulum_galaxy.jpg)

Shot on the night of the Geminids peak, from a fixed tripod with no tracking, recentring the target by hand every ~10 minutes. Dew and then frost covered the lens all night, but the sky itself was perfect: M33 was faintly visible even in single 1.6 s frames.

The pink knot to the lower left of the core is **NGC 604**, one of the largest star-forming regions in the Local Group. North is to the upper left.
