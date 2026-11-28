<img width="1920" height="1080" alt="Cover" src="Images/Cover.jpg" />

# VFX-TexGen
An editor-only C++ tool that generates VFX textures directly inside Unreal Engine. Pick an Output Type and a Pattern, adjust it with a live 2D/3D preview, and save it as a ready-to-use Texture or Volume Texture asset. It covers tileable noise, VFX sprites, volumetric cloud noise, flow maps, normal maps and Niagara vector fields.

Note: This is an editor-only tool. The generated textures are standard engine assets, so they don't need the plugin at runtime and add no cost to your shipped game.

## Fab link
[VFX TexGen](https://www.fab.com/portal/listings/2e162015-d74b-407f-9fe8-46743b10fbeb/)

## Youtube Demo/Tutorial
//[Demo](link) | [Tutorial 01 Setup](link) | [Tutorial 02 Noise & Tiling](link) | [Tutorial 03 VFX Sprites](link) | [Tutorial 04 Volume Texture](link) | [Tutorial 05 Channel Packed Clouds](link) | [Tutorial 06 Vector Field for Niagara](link) | [Tutorial 07 Mesh to Volume](link) | [Tutorial 08 Flow Map](link) | [Tutorial 09 Normal Map](link) |

## Documentation
| Page | What it covers |
|---|---|
| [01 Setup](01%20Setup.md) | Enable the plugin, open the panel, generate and save your first texture |
| [02 Noise & Tiling](02%20Noise%20%26%20Tiling.md) | Perlin, Value, Worley and Voronoi, fractals, seamless tiling, Domain Warp, Adjustments and Color |
| [03 VFX Sprites](03%20VFX%20Sprites.md) | Flare, Smoke Puff, Lightning, Shockwave and Vortex for particle sprites |
| [04 Volume Texture](04%20Volume%20Texture.md) | 3D noise, clouds and water as Volume Textures, and the 3D preview |
| [05 Channel Packed Clouds](05%20Channel%20Packed%20Clouds.md) | Four layers in one texture: generated patterns or your own textures, with Cloud Shape, Cloud Detail and Weather Map presets |
| [06 Vector Field for Niagara](06%20Vector%20Field%20for%20Niagara.md) | 3D flow vectors for Niagara forces and velocity |
| [07 Mesh to Volume](07%20Mesh%20to%20Volume.md) | Turn a Static Mesh into a density or signed distance volume |
| [08 Flow Map](08%20Flow%20Map.md) | 2D flow maps for water, lava, portals and UV distortion, from your own texture, or exported with a 2D texture |
| [09 Normal Map](09%20Normal%20Map.md) | Normal maps from any pattern or your own texture, including smoke flipbooks, or exported with a 2D texture |

## Requirements
* Unreal Engine 5.8
* Editor only: the generated assets are standard textures and work on every platform
