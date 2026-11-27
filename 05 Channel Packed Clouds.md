# 05 Channel Packed Clouds
Store four grayscale layers in the R, G, B and A channels of one texture. This is the standard layout for volumetric cloud noise, and it saves texture samples in any material that needs several masks. Each layer can be a generated pattern or one channel of your own texture.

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

## Pack your own textures
Each channel can read one of your own textures instead of a generated pattern, for example to pack roughness, metallic and ambient occlusion maps into one texture.

1. Set Packed Dimension to 2D, and set Width and Height to your textures' size.
2. Click R under Channel and set its Pattern to Texture Input.
3. Pick the texture in Source Texture, and choose which of its channels to read in Source Channel (R, G, B, A or Luminance).
4. Repeat for G, B and A. You can mix textures and generated patterns, and use a different texture for each channel.
5. Generate the asset.

* Values are copied as stored, with no sRGB conversion: a 50% gray mask packs as 0.5.
* Textures of a different size are resampled (bilinear) to Width and Height.
* Adjustments still apply, so you can invert a channel (roughness to smoothness) or remap its levels while packing.
* Without a texture the layer shows a gray checker placeholder.
* Texture Input is 2D only.

## Note
Packed textures are saved without sRGB and without block compression, so one layer never bleeds into another.
