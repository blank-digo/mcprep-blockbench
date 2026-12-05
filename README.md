# MCprep for Blockbench

Minecraft animation prep tools for [Blockbench](https://www.blockbench.net/): skins, mob and player spawners, resource pack swap, PBR materials, animated textures, UV tools, item extrusion, meshswap, sky, clouds, weather and particle effects.

This is a port of the [MCprep](https://github.com/Moo-Ack-Productions/MCprep) Blender add-on (originally by TheDuckCow). World import is not included.

## Installation

1. Open Blockbench and go to **File > Plugins**.
2. Click **Load Plugin from URL** and paste:

   ```
   https://raw.githubusercontent.com/blank-digo/mcprep-blockbench/main/mcprep.js
   ```

3. Confirm. A new **MCprep** menu appears in the menu bar.

Alternatively, download `mcprep.js` and use **Load Plugin from File**.

**Requirements:** Blockbench 4.8.0 or newer. Works in the desktop app and in the web version. A few features are desktop only (marked below).

## Features

### Skins
- **Bundled skins:** Steve, Alex, redshirt, TheDuckCow, thekindkitten and a template skin.
- **Skin from file:** load any PNG skin.
- **Skin from username:** download a skin by Minecraft username.
- Optionally converts the old 64x32 skin layout to 64x64 and sets the UV size.
- Apply as a new texture or replace the selected one.

### Spawner
- **Mob spawner:** Zombie, Husk, Skeleton, Creeper, Pig, Cow, Sheep, Chicken, Spider, Enderman, Villager, Iron Golem, Wolf, Slime, Ghast, Blaze, Squid and the player (Steve/Alex). Can load the mob texture from a resource pack (desktop).
- **Player model:** Steve or Alex (slim arms), with an optional second skin layer.
- **Extrude texture to 3D item:** turns a texture into a 3D item, with adjustable thickness and alpha threshold.
- **Meshswap block spawner:** adds torches, crops, plants, ladders, rails, lanterns, doors and more.

### Textures and materials
- **Swap texture pack:** replaces project textures with the ones from a resource pack, matched by name (folder picker on desktop, PNG picker on web). Can also set up animations and load normal maps.
- **Prep textures/materials:** emissive for lava, glowstone, torches, lanterns and similar blocks, double-sided faces for listed blocks, and animated texture setup.
- **Generate materials:** converts LabPBR `_s`/`_n` maps to MER, normal and height maps (desktop), adds reflections for metals, glass and ice, tints gray foliage, and can merge duplicate textures.
- **Animated textures:** configures tiled textures, reading the `.mcmeta` next to the file (desktop).
- **Export animation frames:** saves each frame of an animated texture as a separate PNG (a ZIP on web).

### UV
- **Scale UV faces:** shrink or grow selected cube faces, useful to avoid texture bleeding.
- **Disable transparent faces:** removes the texture from faces that are mostly transparent.

### Meshswap
- **Mesh swap:** replaces flat or thin blocks (torches, flowers, crops, ladders, rails, lanterns, doors) with proper models.

### Effects
- **Create MC sky (scene):** a Minecraft-style sky with time of day, moon phase, sun, moon, stars and clouds. It is stored in the project and restored when you reopen it. Remove it with **Remove MC sky**.
- **Animate sky (day cycle):** plays a full day in a loop, or links the day cycle to the animation timeline (animation length = 24 h).
- **3D clouds:** cloud layer built from cubes.
- **Weather:** rain, snow, ash and spores, with a looping animation.
- **Particle effects:** smoke column, fire, explosion and poof, animated.
- **Particle planes:** breaks a texture into small flying pieces, like block-break particles.
- **Animated plane:** a plane (or crossed planes) that plays an animated texture.

## Language

The interface follows the Blockbench language: Portuguese if Blockbench is set to Portuguese, English otherwise.

## Known limitations

- World import from the original Blender add-on is not included.
- Some features need the desktop app: resource pack folder access, `.mcmeta` reading, LabPBR conversion and loading mob textures from a pack.
- Downloading skins by username can be blocked by CORS in the web version. Use the desktop app if that happens.
- Sky, cloud and effect tools depend on the Blockbench preview scenes and animation APIs, so behavior can vary between Blockbench versions.

## License

GPL-3.0-or-later, the same license as the original MCprep add-on. See the `LICENSE` file.

## Credits

- [MCprep](https://github.com/Moo-Ack-Productions/MCprep) for Blender, by TheDuckCow and contributors.
- Blockbench port by Digo/Blank.
