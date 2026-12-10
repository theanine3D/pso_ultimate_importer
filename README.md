# PSO Ultimate Importer
<p align="center"><img width="930" height="556" alt="promo" src="https://github.com/user-attachments/assets/4fbb585a-949a-44f1-a02d-1d08fe3fc384" /></p>

Addon for Blender 4.2+ / 5.x that imports 3D model formats used by Phantasy Star Online and its various versions.

This addon is based on the format reverse-engineering work by Benjamin Collins (Kion). Check out his work on [GitLab](https://gitlab.com/dashgl/ikaruga/-/snippets), [YouTube](https://www.youtube.com/@kion_dgl). and [DashGL](https://dashgl.org/).

Need help with this addon? Join the [Realitea Discord](https://discord.gg/43ggeGC8A8) and ask for help.

## Features
Currently, the addon supports the following [formats](https://github.com/theanine3D/pso_ultimate_importer/wiki/Format-Specification):

| Platform      | Actors | Stages | Textures | Containers |
|---------------|-------------|------------------|---------------|----------|
| Dreamcast v2  | `.nj`, `.njm`       | `n.rel`           | `.pvm`        |   `.gsl`, `.bml`, `.rel`        |
| GameCube      | `.gj`, `.njm`       | `n.rel`           | `.gvm`        |   `.gsl`, `.bml`, `.rel`        |
| Blue Burst    | `.xj`, `.njm`       | `n.rel`           | `.xvm`        |   `.gsl`, `.bml`, `.rel`        |

Import settings allow you to customize some quality-of-life features.
- **Blend Vertex Colors** - recreates the original lighting from PSO by blending the vertex colors onto albedo textures, for any mesh that has vertex colors
- **Disable Color Correction** - adjusts the Color Management settings in your scene to sRGB / Standard, so colors match the original colors from PSO
- **Extend Viewport Clip Distance** - increases the clipping distance in your scene just enough so that the model is immediately visible, no matter how large it might be
- **Attempt Sky Import** - tries to automatically import a matching skybox file (if found) from the same folder as the n.rel stage file being imported
- **Import Animations** - automatically imports any .njm animation files for your selected model - .njm must be in the same folder or in the same BML archive being imported

You can also find converter and extraction tools in the 3D viewport's sidebar, under the "PSO" tab. These tools will allow you to extract all of a GSL, AFS, or PRS file's contents, without directly importing them into your Blender scene. There's also a texture batch converter that can convert a whole folder of .XVM, .GVM, or .PVM texture files to PNG.
<p align="center">
<img width="270" height="258" alt="image" src="https://github.com/user-attachments/assets/1ba0c59a-39b3-4d25-8dec-4fa743d9f248" />
</p>


This addon does *not* support exporting to PSO's formats. It is import-only.

## Installation
1. Click the green "Code" button above and press "Download ZIP"
2. Go into Blender's addon preferences (File → Preferences → Addons)
3. Click the <img width="20" height="21" alt="image" src="https://github.com/user-attachments/assets/92cefcff-c9d0-4c29-b1ef-a7efe9d07016" /> button on the top right of the window, and select "Install from Disk..."
4. Browse to the ZIP file you just downloaded, select it, and press Return/Enter.
   
You can find the importers via Blender's "_FIle_" -> "_Import_" menu.

## Tips
- Blue Burst stored many of its 3D assets in a large archive named "data.gsl", which is located in the root "data" directory. You can use the GSL extractor in this addon (see above) to extract all the files from data.gsl, and then you'll find many .bml for enemies, bosses, and NPCs  that you can import directly.
- BML files often contain more than 1 model. When you import a BML, you'll often see multiple models/characters/enemies jumbled together in the middle of your Blender scene. To isolate the one you want, turn off all of the collections in the Outliner, and enable only one collection at a time, so you can see each one clearly. 
- This addon will setup most materials for you automatically. However, any materials with blended transparency, emissive effects, or animations will still require manual setup. My other addon, [Material Batch Tools](https://extensions.blender.org/add-ons/matbatchtools/), helps make this a lot faster - in particular, the material templates feature, set to "Additive + Texture + Color" can fix any selected glowing/emissive meshes with just one click.
- Animations can be found / assigned via the Dope Sheet's Action Editor. Select your armature first in the 3D viewport, then select the action in the Action Editor. If animations don't play, you may need to assign the "Object" in the Slot setting (second dropdown menu at the top of the action editor), which was added in Blender 4.4.
- NPCs are often stored in files that have the text strings "bm_n" or "npc" in their name (ie. bm_n_leo_w_body.bml in GC Episode 3). Props like teleports, doors, and warps are often found in files that have the word "common" in their name (ie. bm_obj_city_common.bml). 
- If you're trying to get models from any of the GameCube PSO games, the [Caelum Modkit](https://github.com/theanine3D/Caelum-Modkit) is now a better option than this addon.
## Previews

<img width="640" height="360" alt="anim test - sharks" src="https://github.com/user-attachments/assets/bed0071a-266b-4e18-a9dd-5a4b69f5c14b" />

Animation support for DCV2 / BB / GC actor models

<img width="589" height="364" alt="promo2" src="https://github.com/user-attachments/assets/765c1ae4-75cd-43b5-815c-dd2554868452" />

Support for importing .NJ, .GJ, and .XJ actor models

<img width="834" height="482" alt="promo3" src="https://github.com/user-attachments/assets/028c9a3e-674c-4142-a0b9-2a725410a091" />

Support for importing GameCube (Ep1&2 and Ep3) .REL scenes and textures.

<img width="575" height="429" alt="promo4" src="https://github.com/user-attachments/assets/57a6daac-cdf0-4da1-88bf-abda3f1443de" />

Support for importing Blue Burst / Episode 4 models and textures, including DXT1 / DXT3 / DXT5 compression types
