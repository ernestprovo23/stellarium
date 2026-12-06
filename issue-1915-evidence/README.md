# Stellarium issue #1915

The separate, nearly horizontal band appears in Hammer–Aitoff on both Linux Qt 6 AppImages. The Perspective controls use the same observer, time, center and field of view.

| Build | Hammer–Aitoff | Perspective |
| --- | --- | --- |
| 26.3.0 stable | [Screenshot](stable-hammer.png) | [Screenshot](stable-perspective.png) |
| 26.3.320 weekly (58a6295) | [Screenshot](weekly-hammer.png) | [Screenshot](weekly-perspective.png) |

Observer: Saturn, 51°30′30″ N, 0°07′32″ W, elevation 0 m. Freeze time at 2021-09-23 20:33:08 UTC. Center the view at altitude 0°, azimuth 285° measured from north through east, and set the field of view to 98.9°. Disable landscape, fog and atmosphere. The captures are 1024 × 768, taken on Ubuntu 24.04 with Mesa 25.2.8 llvmpipe.

[repro.ssc](repro.ssc) sets up both views, saves two screenshots in the configured screenshot directory and exits Stellarium. Run with `--startup-script` and the script path.

In the weekly build's Hammer–Aitoff frame, the ring draw call submitted 8,192 triangles. Of these, 66 spanned more than the entire viewport width after projection. Two were front-facing and extended roughly 2,435 pixels horizontally each, from x ≈ −707 to +1,729. Their screen-space positions match the separate band. The ring renderer projects each vertex and submits the existing index buffer without splitting triangles at the projection seam.
