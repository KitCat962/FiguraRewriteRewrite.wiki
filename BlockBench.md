Proper tutorials for blockbench can be found online. This page just explains Figura specific stuff. This page assumes you are using the Desktop version of BlockBench, not the online app.<br>

# Project Properties
This is the popup that appears when you create a Project. You can also get to this page via File->Project.<br>
<img src="./assets/png/blockbench_project.png" width="400"><br>
Figura only accepts <img src="./assets/png/file_bbmodel.png" height="15em"> bbmodels in the Generic Model format. If your format is not Generic Model, Figura will refuse to load the avatar. To convert a project, File->Convert Project. Deselect `Create Copy`, ensure format is Generic Model, and press Confirm. If the popup does not go away after pressing Confirm, close it manually.<br>
<img src="./assets/png/blockbench_convert_project.png" width="400"><br>

The `File Name` and `Model Identifier` fields are unused by Figura.<br>
`UV Mode` determines how BlockBench handles how UVs are positioned. Figura will handle both `Box UV` and `Per-face UV`. Its up to you which you want. UVs determine where a 2D texture is applied to a 3D model. Each face has it's own UV coordinates which determines where on the 2D texture it will get it's pixels from.<br>

<img src="./assets/png/blockbench_uvmode_box.png" width="200" align="right">

`Box UV` forces each face of a cube to match how vanilla does UVs. If you have ever edited your own vanilla skin before, you will recognize the pattern. While this does simplify the texturing process, it limits what you can do. Also, all textures in the model must have the same size, as what is a pixel is determined by the project's global `Texture Size` instead of the size of the texture itself. Also, meshes cannot be used while using `Box UV`<br>
<div style="clear: both;"></div>
<img src="./assets/png/blockbench_uvmode_perface.png" width="200" align="right">

`Per-face UV` allows full control over each face of the cube/mesh. Each face can be positioned, scaled, and rotated individually from each other. You can even set a different texture for each face, or remove a face to reduce clutter. While the pixel grid is effected by the project's global `Texture Size`, changing the `Texture Size` has zero effect on the UVs themselves, unlike `Box UV` which will have destructive effects when changing the project `Texture Size`.<br>
<div style="clear: both;"></div>

The `Texture Size` field aids with UV calculation. In rendering, UVs are a float from 0-1 representing the percentage of the texture that this point is at. A UV of (0.5,0.5) represents the center of the texture, regardless of the texture's own size. A way of calculating this percentage is to take the pixel coordinate you want and divide it by the texture's size. (32,16)/(64,64)=(0.5,0.25). The `Texture Size` field determines this texture size globally. BlockBench never uses the texture's actual size, which causes issues when you have a model with textures of different sizes. Thankfully, changing it only has an effect om ModelParts that use `Box UV`, so when you need to edit ModelParts using a different sized texture, you can change this with no worries so long as you are using `Per-face UV`.<br>

# ModelParts
## ParentTypes
If the name of a <img src="./assets/png/bb_group.png" height="15em"> group begins with a specific string, Figura will apply special effects to that group. Some examples include `"Head"`, `"RightArm"`, `"World"`. These are called [ParentTypes](ModelPart%20ParentTypes).

## `Blank` Texture
ModelParts that use the BlockBench inbuilt `Blank` texture will not be loaded by Figura at all. If you want a Model to not have a texture and assign the texture via script, use the [`ignoredTextures` metadata customization](Avatar%20Metadata#). The `Transparent` texture that can only be applied to individual faces in Per-face UV behave the same way. Figura will not load those faces.

## Meshes
<img src="./assets/png/bb_mesh.png" height="15em"> Meshes are allowed. Nothing special with Figura. This is just here for those that need to be explicitly told Meshes work.

# Textures

## Local/External Textures
In BlockBench, textures have 2 distinct states: Local and External.<br>
To determine the state your texture is in, Right Click a texture->Properties. An External texture will have a file path, while a Local one will not.<br>There is one key factor for a texture to be External, and that is for the file itself to be inside the avatar's folder. If the filepath does not lead to a file inside the avatar's folder, Figura will load it as a Local file.<br>
<img src="./assets/png/blockbench_texture_local.png" width="300"><img src="./assets/png/blockbench_texture_external.png" width="300"><br>

Whether a texture is Local or External will determine how Figura will load it which is important when [getting a Texture in script](null).<br>

The `Render Mode` field determines how the texture will be rendered. In BlockBench, this changes nothing visually.<br>
**Figura ignores `Render Mode`.** The Primary Texture will always be `"TRANSLUCENT"` by default, and the [Secondary Texture](null) will always be `"EMISSIVE"` by default.<br>

The `Render Sides` field determines if the cube should be rendered when looking at the back of a face.<br>
**Figura ignores `Render Sides`.** To apply the same effect, use the `"TRANSLUCENT_CULL"` [RenderType](null) in a script.<br>

## Texture Suffix
In BlockBench, each cube (face) can only point to a single texture, which means that Figura needs to get creative when it wants to link multiple textures together for stuff like emissive textures.<br>
When Figura loads a texture, it looks for another texture with the same name but with a specific suffix. Then for all ModelParts in BlockBench that use the texture, Figura will link the suffixed texture to that ModelPart as well.

List of suffixes used by Figura:
* `_e`: This texture will be used as the Secondary Texture, also known as the [Emissive Texture](Emissive%20Textures), of the ModelPart. The Secondary RenderType of a ModelPart is by default `"EMISSIVE"`, but can be changed in script.
* `_n`: This texture will be used as the [Normal Texture](https://en.wikipedia.org/wiki/Normal_mapping). **Do not confuse this with the Primary Texture**. "Normal" means something very specific in modeling. This suffix is used with Iris Shaders, and does nothing with vanilla rendering. ***This suffix currently does not function***.
* `_s`: This texture will be used as the [Specular Texture](https://en.wikipedia.org/wiki/Specularity). This suffix is used with Iris Shaders, and does nothing with vanilla rendering. ***This suffix currently does not function***.

An example is the <img src="./assets/png/bb_group.png" height="15em"> `Head`, <img src="./assets/png/file_texture.png" height="15em"> `skin`, and <img src="./assets/png/file_texture.png" height="15em"> `skin_e`. When the <img src="./assets/png/bb_group.png" height="15em"> `Head` uses the texture <img src="./assets/png/file_texture.png" height="15em"> `skin`, when the Avatar is loaded, <img src="./assets/png/file_texture.png" height="15em"> `skin_e` is used as the Secondary Texture, ie the Emissive Texture.<br>
<img src="./assets/png/blockbench_settexture.png" width="300"><br>

For a texture to have the same name, they must both be either [Local or External](#localexternal-textures), and should they be external, they must be in the same folder. Otherwise, [they will not have the same name internally](null).<br>
For textures with file extensions, the suffix goes before the extension. <img src="./assets/png/file_texture.png" height="15em"> `skin_e.png`<br>

# Animations

## Animation Properties
This popup appears when you create an animation. To get back to this popup, Right Click an Animation->Properties.<br>

<img src="./assets/png/blockbench_animation_properties.png" width="500"><br>

`Name` is the animation's name. It is very important that you change this to something shorter. The entire textbox is the animation's name, so unless you want to refer to this animation in lua with `animations.player["animation.model.new"]`, change the name. An animation named `"new"` is indexed via `animations.player.new`. Much nicer, right?

`Loop Mode` controls what happens when the animation stops. There are 3 valid loop modes: Play Once, Hold On Last Frame, and Loop.<br>
Play Once stops the animation once the animation ends.<br>
Hold On Last Frame keeps the animation values from the end of the animation. The animation is still technically playing.<br>
Loop sets the animation's time to 0, or to the animation's end if the animation is playing backwards.

`Override` determines if Mimic-type [ParentTypes](ModelPart%20ParentTypes) will apply their transformations while this animation is playing. It only effects ModelParts that have a keyframe in this animation. Default `false`

`Snapping` determines the snapping distance for keyframes. Holding ctrl while moving a keyframe ignores this. **Figura does not care about this value**.

`Anim Time Update`. I have no clue what this does in blockbench, but figura uses this value for determining the start offset. In other words, when you call `play` this is the time that figura will start the animation at. This allows you to put keyframes behind the start of the animation which can help with Cubic Interpolation keyframes. Default is `0`.

`Blend Weight` is a multiplier for every single keyframe in the animation. Not very useful as a property, but it can be changed in script to raise or reduce the intensity of animations. Default is `1`.

`Start Delay` is the time it takes after calling `play` for the animation to actually start. Default is `0`.

`Loop Delay` is a property that only shows up with the Loop `Loop Mode`. It adds a delay between the animation ending, then starting again. Default is `0`.

## Keyframe Expressions
While blockbench supports Molang, **Figura does not**.<br>
To remedy this, Figura allows writing lua expressions into keyframe fields.<br>
--TODO fill in once fran makes a decision.

## Instruction Keyframes
Instruction Keyframes run lua code when the Animation reaches that keyframe. This can be used to play sounds, spawn particles, literally anything. Remember that Lua code is what goes in this spot, not Molang.<br>
You can access Instruction Keyframes via the Magic Wand icon. An Effects timeline should appear along with the other ModelPart timelines.

## Other Animation Features That Figura Does Not Care About
Below are features provided by BlockBench Animations that figura does not use when loading the bbmodel.<br>

**Variable Placeholders**<br>
<img src="./assets/png/blockbench_animation_variableplaceholders.png" width="200"><br>
This is completely ignored by Figura.<br>

**Inverse Kinematics**<br>
Don't bother. Not a thing in Figura.

**Global Rotation**<br>
There is a toggle for Global Rotation next to the Rotation timeline for ModelParts. Figura does not obey this, so keep it disabled.<br>

**Sound Keyframes**<br>
Figura does not read these. Use [Instruction Keyframes](#instruction-keyframes).<br>

**Particle Keyframes**<br>
Figura does not read these. Use [Instruction Keyframes](#instruction-keyframes).<br>
