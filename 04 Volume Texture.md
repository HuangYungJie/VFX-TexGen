# 04 Volume Texture
Generate seamless 3D noise as a Volume Texture for volumetric clouds, fog, heterogeneous volumes and Niagara. The 3D preview shows the result as a real volume before you create the asset.

<img width="1920" height="1080" alt="Volume Clouds" src="Images/Volume_Clouds.png" />

## Step 1
Set Output Type to 3D Volume Texture and pick a Pattern. Noise, Clouds, Water, Voronoi, Shockwave (a shell in 3D) and the simple patterns all work in 3D.

## Step 2
Set Volume Width, Height and Depth in Output (default 128 x 128 x 128). Memory grows quickly with size: 256 x 256 x 256 is 16x the data of 128 x 128 x 128.

## Step 3
Use the preview controls above the viewport:
* 3D: ray-marched view of the whole volume. Drag to rotate, wheel to zoom.
* Slice: look at one Z slice at a time.
* Density: how opaque the 3D view is.

The density in the 3D view comes from the alpha channel. With G8, which has no alpha, density is the brightness. If Value in Alpha is off, the volume looks solid.

3D Preview Resolution (in Output > Preview) sets the preview quality; the asset always uses the full Volume size.

<img width="1920" height="1080" alt="Voronoi" src="Images/Volume_Voronoi.png" />

## Step 4
For clouds, choose a Cloud Style:
* Cumulus: billowy Perlin-Worley shapes.
* Wispy: warped fBm.
* Cirrus: stretched streaks (Cloud Stretch).

Cloud Coverage sets how much of the volume is filled, Cloud Softness the edge falloff, and Cloud Detail the small billows eroding the shapes.

## Step 5
For water, the Z axis is time. Waves and Rain Ripples loop seamlessly through the depth, so you can animate a material by scrolling W from 0 to 1.

<img width="1920" height="1080" alt="Caustics" src="Images/Volume_Caustics.png" />

## Step 6
Generate the asset, then sample it in a material with a Texture Sample node using 3D (UVW) coordinates.

## Note
* G8 is the smallest format for a single density channel. Use RGBA16F for the highest precision.
* Tileable volumes wrap on all three axes.
