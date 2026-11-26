# 02 Noise & Tiling
Classic procedural noise for masks, distortion, erosion and dissolve effects. With Tileable on, every noise wraps seamlessly, so it can scroll and repeat without a visible seam.

<img width="1920" height="1080" alt="Perlin" src="Images/Panel_Perlin.png" />

## Noise patterns
| Pattern | Look | Main settings |
|---|---|---|
| Perlin Noise | Smooth gradient noise | Fractal, Octaves, Lacunarity, Gain |
| Value Noise | Blocky interpolated random values | Fractal, Octaves, Lacunarity, Gain |
| Worley / Cellular Noise | Cells from distances to random points | Worley Mode (F1, F2, F2 - F1, Cell ID), Jitter, Fractal |
| Voronoi | Cells with exact, even-width borders | Voronoi Mode, Jitter, Border Width, Edge Softness |

Other simple patterns are also available: Checker, Gradient, Stripes and Dots / Spheres.

## Step 1
Set Output Type to 2D Texture and pick a noise Pattern.

## Step 2
Set Frequency: the number of noise cells across the texture. Higher values give smaller detail.

## Step 3
Choose a Fractal to layer several octaves:
* fBm: soft natural detail.
* Ridged: sharp bright ridges, good for energy veins and cracks.
* Turbulence / Billow: puffy, folded shapes.

Octaves is the number of layers, Lacunarity the frequency step between layers, and Gain how strong each finer layer is.

<img width="1920" height="1080" alt="Value Noise" src="Images/Noise_Value.png" />

## Step 4
Keep Tileable on, and enable Tile 2x2 above the preview to check that the edges match.

With Tileable on, Frequency and Lacunarity are rounded to whole numbers so the pattern can wrap. Offset moves the pattern without breaking the tiling.

## Step 5
Shape the result with the shared groups:
* Domain Warp: Warp Strength bends the pattern with low-frequency noise, for smoky or liquid shapes.
* Edge Mask: fades to zero before the border (Circle or Square), so a sprite shows no square edge.
* Adjustments: Levels Min / Max, Gamma, Contrast, Brightness and Invert.

## Step 6
In Output > Color, choose the Color Mode:
* Grayscale: the value as gray.
* Two Color: blend between Color A and Color B.
* Color Curve: map the value through a Curve Linear Color asset.

Value in Alpha also writes the value into the alpha channel.

## Formats
| Format | Use |
|---|---|
| BGRA 8-bit (color) | Default; color and alpha |
| G8 (grayscale 8-bit) | Smallest; one channel masks |
| RGBA 16-bit float (HDR) | Highest precision, no banding |

<img width="1920" height="1080" alt="Worley" src="Images/Noise_Worley.png" />
