# 06 Vector Field for Niagara
Generate 3D flow vectors as a Volume Texture: X, Y and Z in RGB. Sample it in a Niagara GPU simulation to drive particle forces or velocity.

<img width="1920" height="1080" alt="Vector Field" src="Images/VectorField_MeshAttract.png" />

## Vector sources
| Source | Flow | Use |
|---|---|---|
| Curl Noise | Divergence-free swirling flow | Smoke, magic dust, ambient motion |
| Vortex | Spin around an axis, with Inflow and Lift | Tornadoes, swirls, drains |
| Radial | Push out from or pull toward a center | Explosions, black holes, gathering energy |
| Directional | Uniform wind | Drifting smoke, snow, rising sparks |
| Gradient | Slope of any pattern | Flow toward dense clouds, along Voronoi cracks |
| Mesh Attract | Toward the surface of a Static Mesh | Particles gathering into a shape |
| Mesh Flow | Along the surface of a Static Mesh | Energy crawling over an object |

## Step 1
Set Output Type to Vector Field and choose a Vector Source.

## Step 2
Adjust the source settings. Vortex and Radial use Field Center (texture space, 0 to 1). Vector Turbulence adds curl noise on top of the clean shape; 0 keeps it clean.

## Step 3
Use the view buttons above the preview:
* Arrows: a grid of 3D arrows showing direction and strength.
* Streamlines: flow lines traced through the field, which show the swirls.
* Both: arrows and streamlines together.

Arrow color shows direction and length shows strength. The bright end of a streamline points downstream.

## Step 4
Choose the Vector Format and Vector Encoding:

| Format | Encoding (Auto) | In Niagara |
|---|---|---|
| RGBA 16-bit float (HDR) | Signed, -1 to 1 | Use the value directly |
| BGRA 8-bit | 0 to 1 (vector * 0.5 + 0.5) | Decode with value * 2 - 1 |

RGBA16F is recommended for vector fields. Normalize Vectors makes every vector unit length (direction only). Value in Alpha writes the vector length into alpha.

## Step 5
Generate the asset.

## Step 6
In Niagara, add a Volume Texture data interface to a GPU emitter, assign the generated texture, and sample it at the particle position (converted to the field's 0 to 1 space). Add the result to the particle's force or velocity, scaled to taste.

## Note
* For Mesh Attract and Mesh Flow, see [07 Mesh to Volume](07%20Mesh%20to%20Volume.md) for the mesh settings.
* Tileable vector fields wrap on all three axes, so they can fill a large area by repeating.
