
# 01 Setup
VFX TexGen is a panel inside the Unreal Editor. You pick what kind of texture you want, adjust the pattern with a live preview, and save it as a normal Texture or Volume Texture asset in your project.


<img width="1331" height="673" alt="Screenshot 2026-12-02 100626" src="https://github.com/user-attachments/assets/5b4140a1-3a80-4835-9982-cfe98bdcd8af" />

## Step 1
Enable the plugin in Edit > Plugins: search for VFX TexGen, tick it and restart the editor.

## Step 2
Open the panel from the main menu: Tools > VFX TexGen. You can dock the tab anywhere, like any other editor tab.
<img width="626" height="851" alt="Screenshot 2026-12-02 102128" src="https://github.com/user-attachments/assets/577e2ab9-07a0-410b-aa63-9211c3c4012a" />

## Step 3
In Setup, choose the Output Type, then the Pattern (or Vector Source).

| Output Type | Result |
|---|---|
| 2D Texture | Grayscale or colored pattern as a Texture2D |
| 3D Volume Texture | The same patterns as a Volume Texture |
| Channel Packed | A different pattern in each of R, G, B and A, in 2D or 3D |
| Vector Field | 3D flow vectors in RGB, for Niagara |
| Flow Map | 2D flow directions in RG, for flow materials |
| Normal Map | Normals from the slope of a pattern or your own texture, with flipbook support |

## Step 4
Adjust the settings. The preview on the right updates as you edit.
* Generator: Seed, Frequency, Tileable and Offset, then the settings of the chosen pattern.
* Domain Warp, Edge Mask and Adjustments: shared by every pattern.
* Output: resolution, format, sRGB, asset name and output folder.

Every pattern setting has a tooltip; hover over its name to see what it does.

## Step 5
Set Asset Name and Output Folder in the Output section (default: T_Generated in /Game/Generated), then click Generate Texture Asset.

The texture is generated at full resolution and selected in the Content Browser. If an asset with that name exists, a new name is picked unless Overwrite Existing is on.

## Step 6
Save the new asset (Ctrl+S in the Content Browser, or File > Save All). Like any newly created asset, it is not written to disk until you save it.

## Panel buttons
| Button | What it does |
|---|---|
| Reset to Defaults | Restore every setting to its default (asks first, cannot be undone) |
| Random Seed | Pick a new seed for a new variation |
| Refresh Preview | Rebuild the preview (useful when Auto Preview is off) |
| Generate Texture Asset | Generate at full resolution and create or update the asset |

## Preview controls
* 2D: mouse wheel to zoom, drag to pan, double-click to reset. Tile 2x2 shows the texture repeated to check for seams.
* 3D: drag to rotate, wheel to zoom, middle-click to reset. Switch between Slice and 3D, and use Density to make the volume more or less opaque.
* The status bar under the preview shows the preview and output resolution and how long the preview took.

## Note
The asset settings are chosen for you: compression, sRGB and tiling (wrap for tileable results, clamp for centered sprites and meshes). Vector fields, flow maps and packed textures are stored as data (no sRGB, no block compression), so the values you see are the values you get.
