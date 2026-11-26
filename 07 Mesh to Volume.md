# 07 Mesh to Volume
Turn any Static Mesh into a Volume Texture: a density volume or a signed distance field. Use it for volumetric shapes, smoke in the form of an object, or as a source for mesh-driven vector fields.

<img width="1920" height="1080" alt="Mesh to Volume" src="Images/Mesh_Volume.png" />

## Step 1
Set Output Type to 3D Volume Texture and Pattern to Mesh Shape (3D).

## Step 2
Assign a Static Mesh in Mesh. The mesh is centered and scaled uniformly to fit the volume.

## Step 3
Choose the Mesh Mode:
* Density (inside = 1): solid inside, empty outside. Mesh Softness sets the soft edge.
* Signed Distance (0.5 = surface): distance to the surface, with 0.5 on the surface. Mesh Distance Range sets the distance that maps to 0 and 1.

## Step 4
Set Mesh Padding to keep empty space around the mesh, so it doesn't touch the volume border.

Click Match Volume Size To Mesh to set Volume Width, Height and Depth to the mesh's proportions. This keeps the current longest side, so a tall mesh doesn't waste space.

## Step 5
Raise Mesh Noise to erode the surface with fBm noise (Frequency, Octaves and Gain) for cloud- or smoke-like shapes.

## Step 6
Generate the asset.

## Mesh vector fields
The same mesh settings drive two vector sources (Output Type: Vector Field):
* Mesh Attract: points toward the surface from inside and outside, easing to zero on it, so particles gather into the mesh's shape. Mesh Vector Range sets how far out the pull reaches.
* Mesh Flow: flows along the surface in Mesh Flow Direction. Mesh Flow Stick keeps particles on the surface.

## Note
Mesh Shape is a 3D pattern: it is available for 3D Volume Texture and 3D Channel Packed output. Mesh Attract and Mesh Flow are not available for Flow Maps.
