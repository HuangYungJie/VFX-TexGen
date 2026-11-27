# 08 Flow Map
Generate a 2D flow map: the flow direction is stored in R (X) and G (Y), with 0.5 meaning no movement. Use it in a material to make water, lava, swirling portals or smoke flow by distorting the UVs over time.

<img width="1920" height="1080" alt="Flow Map" src="Images/FlowMap_Curl.png" />

## Vector sources
| Source | Flow |
|---|---|
| Curl Noise | Swirling, turbulent flow |
| Vortex | Spin around Field Center, with Inflow toward it |
| Radial | Push out from or pull toward Field Center |
| Directional | Uniform flow in one direction |
| Gradient | Follows the slope of any other pattern |
| Texture Input | Follows the shape of your own texture, with Flow Direction (downhill, uphill or around) |

## Step 1
Set Output Type to Flow Map and choose a Vector Source.

## Step 2
Adjust the source settings. The preview shows the flow map colors with arrows on top that show the flow direction and strength.

## Step 3
To guide the flow with a shape, use Gradient and pick a Gradient Pattern. Positive Gradient Strength flows toward higher values, negative toward lower. In the example below, a Shockwave ring drives the flow.

<img width="1920" height="1080" alt="Flow Map Gradient" src="Images/FlowMap_Gradient.png" />

## Flow from your own texture
Use the Texture Input source to make the flow follow a texture you already have: a river mask, a heightmap, a rune or logo.

1. Set Vector Source to Texture Input.
2. In Texture Input Settings, pick the Source Texture and the Source Channel to read (R, G, B, A or Luminance).
3. In Output, choose the Flow Direction:
   * Downhill (bright to dark): like lava running down a heightmap.
   * Uphill (dark to bright): gathering into the bright areas.
   * Around (clockwise / counter-clockwise): along the contours, circling the bright areas, for example along a white river mask.
4. Set Flow Strength, and Flow Turbulence to add swirl on top.

The flow follows the broad shape of the texture: the slope is measured over a short distance relative to Frequency. Texture Input is 2D only, so it is not offered for 3D Vector Fields.

## Step 4
Choose the Flow Format:
* BGRA 8-bit (default): stores 0 to 1, decode with value * 2 - 1.
* RGBA 16-bit float: stores the signed value, use it directly.

## Step 5
Turn on Flip Green (Y) if your material or tool expects the opposite Y direction. Only the green channel is inverted.

## Step 6
Generate the asset, then use it in a flow material:
1. Sample the flow map, take RG, and decode it to -1 to 1.
2. Offset the UVs of your main texture by flow * time, using two phases half a cycle apart (Frac(Time) and Frac(Time + 0.5)).
3. Blend the two samples with a triangle wave, so the reset of each phase is hidden.

## Flow map from a 2D texture
A 2D Texture can export a matching flow map at the same time, with the flow following the texture's own shape. Use it for lava running down a noise heightmap, energy circling a rune, or flow pushing out of a shockwave ring.

1. Set Output Type to 2D Texture and set up the texture as usual.
2. In Output, enable Export Flow Map.
3. Choose the Flow Direction:
   * Downhill (bright to dark): like water running down a heightmap.
   * Uphill (dark to bright): gathering into the bright areas.
   * Around (clockwise / counter-clockwise): along the contours, circling the bright areas.
4. Set Flow Strength, and Flow Turbulence to add swirl on top. Flow Format and Flip Green (Y) work as above.
5. Generate. Both assets are saved in the output folder: the texture (T_Generated) and its flow map (T_Generated_Flow).

The preview shows the exported flow as arrows over the texture. The flow follows what you see: with Invert on, Downhill still runs from the visible bright areas to the dark ones. The slope is measured over a short distance relative to Frequency, so the flow follows the broad shape rather than the finest noise detail.

Texture Input works here too: use your own heightmap or mask as the 2D Texture to get a flow map that follows it.

## Note
* Blue is always 0 and the texture is saved as data (no sRGB, no block compression).
* Tileable sources (Curl Noise, Directional, Gradient on a tileable pattern) wrap seamlessly. Vortex and Radial are centered and clamp.
* Mesh Attract and Mesh Flow are 3D only and are not available for Flow Maps.
