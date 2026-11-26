# 05 Channel Packed Clouds
Store four grayscale layers in the R, G, B and A channels of one texture. This is the standard layout for volumetric cloud noise, and it saves texture samples in any material that needs several masks.

<img width="1920" height="1080" alt="Channel Packed 2D" src="Images/Packed_2D.png" />

## Step 1
Set Output Type to Channel Packed, then set Packed Dimension to 2D or 3D.

## Step 2
Click a preset to fill all four channels at once:

| Preset | Size | Channels |
|---|---|---|
| Cloud Shape | 3D 128³ | R: Perlin-Worley, G / B / A: Worley billows at 1x / 2x / 4x frequency |
| Cloud Detail | 3D 32³ | R / G / B: Worley billows at 1x / 2x / 4x frequency |
| Weather Map | 2D 512² | R: coverage, G: precipitation, B: cloud type |

## Step 3
Click R, G, B or A under Channel to edit that layer. Each channel has its own Pattern and full settings (seed, frequency, adjustments). Untick the Enabled box to leave a channel empty.

## Step 4
Use the buttons above the preview to view all layers as RGB, or one layer on its own (R, G, B or A).

In the 3D view with RGB selected, all layers show as color and the density is the strongest layer.

<img width="1920" height="1080" alt="Channel Packed 3D" src="Images/Packed_3D.png" />

## Step 5
Choose the format: BGRA 8-bit or RGBA 16-bit float. G8 is not available because it has only one channel.

## Step 6
Generate the asset. In your material, use the R, G, B and A outputs of one Texture Sample as four separate masks.

## Note
Packed textures are saved without sRGB and without block compression, so one layer never bleeds into another.
