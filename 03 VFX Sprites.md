# 03 VFX Sprites
Ready-made particle sprite shapes. Every sprite is centered and fades to zero before the texture border, so it never shows a square edge on a particle.

<img width="1920" height="1080" alt="Flare" src="Images/Sprite_Flare.png" />

## Sprite patterns
| Pattern | Use | Main settings |
|---|---|---|
| Flare (VFX) | Star glints, muzzle flashes, impacts | Flare Core Size, Flare Rays, Ray Length, Ray Base / Tip Width, Ray Falloff, Ray Randomness |
| Smoke Puff (VFX) | Smoke, dust and steam sprites | Smoke Radius, Smoke Erosion, Smoke Billow, Smoke Softness |
| Lightning (VFX) | Bolts and electric arcs | Lightning Start / End, Jaggedness, Detail, Branches, Thickness, Glow |
| Shockwave (VFX) | Expanding rings and blast fronts | Shock Radius, Shock Thickness, Shock Distortion, Shock Inner Fade |
| Vortex (VFX) | Portals, whirlpools and magic swirls | Vortex Arms, Twist, Radius, Arm Sharpness, Core Size, Distortion |

## Step 1
Set Output Type to 2D Texture and pick a sprite Pattern (the ones marked VFX).

## Step 2
Adjust the shape settings. Seed changes the random details (ray lengths, smoke noise, bolt path) while keeping the overall shape. Use Random Seed to quickly browse variations.

<img width="1920" height="1080" alt="Smoke Puff" src="Images/Sprite_Smoke.png" />

## Step 3
For smoke, Frequency and Octaves set the noise detail. Raise Smoke Erosion and Smoke Billow for torn, wispy edges, or add Domain Warp for curling wisps.

<img width="1920" height="1080" alt="Wispy Smoke" src="Images/Sprite_SmokeWispy.png" />

## Step 4
For lightning, set Lightning Start and End (texture space, 0 to 1). Points are kept 0.1 away from the border. Detail is the number of subdivisions, and Branches adds side forks.

<img width="1920" height="1080" alt="Lightning" src="Images/Sprite_Lightning.png" />

## Step 5
For shockwaves, Shock Radius sets the ring size (0.5 touches the border) and Shock Distortion adds a wobble; Frequency sets the wobble detail.

<img width="1920" height="1080" alt="Shockwave" src="Images/Sprite_Shockwave.png" />

## Step 6
For vortexes, Vortex Arms sets the number of spiral arms and Vortex Twist how many turns each arm makes from the rim to the center (negative values spin the other way). Arm Sharpness goes from soft, wide arms to thin lines, Core Size adds a glow in the eye, and Distortion bends the arms with noise (Frequency, Octaves and Gain set the noise detail). Seed rotates the spiral.

## Step 7
Generate the texture. Sprites are saved with clamped addressing, so they don't bleed in from the opposite edge.

## Note
* Lightning does not tile; it always stays inside the border.
* Flare, Lightning and Vortex are 2D only. Smoke Puff and Shockwave also work as 3D Volume Textures (a puff and a shell).
* Keep Value in Alpha on to use the shape as the particle's opacity, or choose G8 for a single-channel mask.
* Two Color or Color Curve in Output > Color gives the sprite a baked color ramp, such as a hot core with orange edges.
