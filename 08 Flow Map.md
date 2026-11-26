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

## Step 1
Set Output Type to Flow Map and choose a Vector Source.

## Step 2
Adjust the source settings. The preview shows the flow map colors with arrows on top that show the flow direction and strength.

## Step 3
To guide the flow with a shape, use Gradient and pick a Gradient Pattern. Positive Gradient Strength flows toward higher values, negative toward lower. In the example below, a Shockwave ring drives the flow.

<img width="1920" height="1080" alt="Flow Map Gradient" src="Images/FlowMap_Gradient.png" />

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

## Note
* Blue is always 0 and the texture is saved as data (no sRGB, no block compression).
* Tileable sources (Curl Noise, Directional, Gradient on a tileable pattern) wrap seamlessly. Vortex and Radial are centered and clamp.
* Mesh Attract and Mesh Flow are 3D only and are not available for Flow Maps.
