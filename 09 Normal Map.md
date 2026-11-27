# 09 Normal Map
Generate a tangent-space normal map from the slope of a height: any generated pattern, or your own texture. Use it to light smoke and cloud flipbooks, or to make normal maps for rocks, cracks, tiles and water.

## Height sources
| Height Source | Result |
|---|---|
| Texture Input | Normals for your own texture, such as a smoke flipbook (use its alpha) or a grayscale heightmap |
| Perlin, Worley, Value | Rock, ground and water surfaces |
| Voronoi | Cracks, cells and stone tiles |
| Water (Waves, Ripples) | Wave and ripple normals, for refraction and distortion |
| Smoke Puff, Shockwave, Vortex | Sprites with a lit, three-dimensional look |

## Step 1
Set Output Type to Normal Map. The Pattern picker becomes HEIGHT SOURCE: bright is high, dark is low. Its thumbnails show the normal map each source gives.

## Step 2
Pick the Height Source and adjust it like any other pattern. Adjustments apply to the height, so Invert turns bumps into dents.

## Step 3
For a flipbook, set Flipbook Columns and Flipbook Rows to the number of frames across and down (for example 8 x 8). Each frame is blurred and measured on its own, so no frame's normals bleed into its neighbors. Leave both at 1 for a single image.

## Step 4
Shape the normals in Output:
* Normal Strength: how strongly the slope bends the normals.
* Normal Blur: softens the height first, in output pixels. Raise it (about 2 to 4) to remove noisy detail from smoke and cloud edges.
* Puffiness: rounds each blob into a dome, facing the viewer in the middle and turning outward at the edges. Use it for smoke and clouds (about 0.5 to 1); leave it at 0 for surfaces like rock or water.

## Step 5
Use the Normal / Lit buttons above the preview. Normal shows the normal map's colors; Lit shows the normals lit by a light from the top left, so you can judge the relief.

## Step 6
Choose the output options:
* Flip Green (Y): off is the DirectX / Unreal convention (green points down the texture). Turn it on for tools that expect OpenGL normal maps.
* Height in Alpha: also stores the height (for example smoke density) in alpha.

## Step 7
Generate the asset.
* Without Height in Alpha, it is saved as a standard normal map (Normalmap compression, not sRGB). Sample it with the Normal sampler type.
* With Height in Alpha, it is saved uncompressed so the alpha survives. Sample it as Linear Color and decode RGB with value * 2 - 1.

## Normal map from a 2D texture
A 2D Texture can also export its normal map at the same time, using the texture itself (with its adjustments) as the height.

1. Set Output Type to 2D Texture and set up the texture as usual.
2. In Output, enable Export Normal Map. The normal settings above (Strength, Blur, Puffiness, Flipbook, Flip Green, Height in Alpha) appear.
3. Use the Texture / Normal / Lit buttons above the preview to switch between the texture, its normal map, and the lit normals.
4. Generate. The texture (T_Generated) and its normal map (T_Generated_Normal) are saved in the output folder.

Export Flow Map and Export Normal Map can be on together: one click then saves T_Generated, T_Generated_Flow and T_Generated_Normal.

Use the Normal Map output type instead when you only need the normals, for example for a smoke flipbook you already have.

## Smoke flipbook example
1. Output Type: Normal Map. Height Source: Texture Input.
2. Source Texture: your smoke flipbook. Source Channel: A (density works better than color, which has lighting baked in).
3. Width and Height: the flipbook's size. Flipbook Columns and Rows: its grid.
4. Normal Blur 2 to 4, Puffiness 0.5 to 1, then adjust Normal Strength while looking at the Lit view.
5. Generate, and use the normal map in your smoke material next to the color flipbook (same SubUV frame).

## Note
* The normals are estimated from a 2D image. They work well for lighting sprites, but they are not as accurate as normals rendered from a real volume in a simulation tool.
* A single tileable height (Columns and Rows at 1) gives a seamless normal map. Flipbooks clamp at each frame's border.
