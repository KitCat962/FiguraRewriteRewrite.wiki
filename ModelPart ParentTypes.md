ParentTypes are applied to ModelParts to apply specific transformations, or change how the ModelPart behaves.

# Applying ParentTypes via BlockBench
To apply a ParentType through BlockBench, the <img src="./assets/png/bb_group.png" height="15em"> group name must start with the ParentType. Only <img src="./assets/png/bb_group.png" height="15em"> groups can have ParentTypes applied via BlockBench.<br> 
For example, the ParentType `"Head"`:<br>
<img src="./assets/png/bb_group.png" height="15em"> `Head` and <img src="./assets/png/bb_group.png" height="15em"> `HeadPhones` will have the ParentType `"Head"`, but **not** <img src="./assets/png/bb_group.png" height="15em"> `MagicHead`, <img src="./assets/png/bb_group.png" height="15em"> `head`, or <img src="./assets/png/bb_cube.png" height="15em"> `Head`.<br>
When setting the ParentType via group names, ParentTypes are commonly referred to as Keywords or BlockBench Keywords.

# Applying ParentTypes via Script
To apply a ParentType through script, [index the ModelPart](./ModelPart%20Indexing.md) you want to set the ParentType of, then call the `setParentType` method on it, passing in a ParentType as a string as the parameter.<br>
`models.Pet:setParentType("World")`<br>
After an avatar is loaded, there is no difference between <img src="./assets/png/bb_group.png" height="15em"> groups, <img src="./assets/png/bb_cube.png" height="15em"> cubes, or <img src="./assets/png/file_bbmodel.png" height="15em"> bbmodels. Everything is a ModelPart, meaning everything can have a ParentType.

# List of ParentTypes
All ParentTypes have an alternate way of spelling it, an alias, though internally they do the same thing. They will be listed just underneath what Figura considers to be the true ParentType.<br>
Many ParentTypes share similar properties. You can roughly put them into 3 distinct groups: Mimic, Pivot, and Special. These groupings are not recognized by the mod itself and just serve to make explaining similar ParentTypes more convenient.<br>

**Mimic**: Mimic ParentTypes copy transformations (position, rotation, scale) from elsewhere, typically a Vanilla Part, and apply it to the ModelPart. This allows for a script-free way of making a ModelPart behave like a Vanilla Part. These transformations are added on top of any transformations set via script or transformations set via a BlockBench Animation. To prevent this ParentTypes transformations from being applied while a BlockBench Animation is playing, enable the [[Animation's Override property|./BlockBench.md#animation-properties]].

**Pivot**: Pivot ParentTypes move the location of specific Vanilla Parts to the pivot point of the ModelPart. If multiple of the same Pivot ParentType are in a bbmodel, multiple of them are rendered. These ParentTypes will only render their Vanilla Part if the part in the `vanilla_model` global is visible.

**Special**: Special ParentTypes are ParentTypes that provide specific rendering functionality that is either difficult or impossible to recreate with script alone. 
## None
* #### NONE
The default ParentType.<br>
Using this ParentType as a Keyword has no purpose, as <img src="./assets/png/bb_group.png" height="15em"> groups with no Keyword will have this ParentType, but it can still be used in scripts.
## Head
**Mimic**<br>
* #### HEAD
Mimics the transformation offsets of the Vanilla `HEAD`<br>
If there is no ModelParts with the [Skull](#skull) ParentType, ModelParts with this ParentType will replace the Vanilla Skull.
## Body
**Mimic**<br>
* #### BODY
Mimics the transformation offsets of the Vanilla `BODY`
## RightArm
**Mimic**<br>
* #### RIGHT_ARM
Mimics the transformation offsets of the Vanilla `RIGHT_ARM`<br>
This ParentType will appear in First Person under the same conditions as the Vanilla RightArm. If the vanilla `RIGHT_HELD_ITEM` is hidden, this ParentType will be visible, allowing for custom held items.<br>
## LeftArm
**Mimic**<br>
* #### LEFT_ARM
Mimics the transformation offsets of the Vanilla `LEFT_ARM`<br>
This ParentType will appear in First Person under the same conditions as the Vanilla LeftArm. If the vanilla `LEFT_HELD_ITEM` is hidden, this ParentType will be visible, allowing for custom held items.<br>ModelPart.
## RightLeg
**Mimic**<br>
* #### RIGHT_LEG
Mimics the transformation offsets of the Vanilla `RIGHT_LEG`
## LeftLeg
**Mimic**<br>
* #### LEFT_LEG
Mimics the transformation offsets of the Vanilla `LEFT_LEG`
## RightElytra
**Mimic**<br>
* #### RIGHT_ELYTRA
* #### RightElytron
* #### RIGHT_ELYTRON
Mimics the transformation offsets of the Vanilla `RIGHT_ELYTRA`<br>
ModelParts with this ParentType are only visible while an Elytra is equipped.<br>
## LeftElytra
**Mimic**<br>
* #### LEFT_ELYTRA
* #### LeftElytron
* #### LEFT_ELYTRON
Mimics the transformation offsets of the Vanilla `LEFT_ELYTRA`<br>
ModelParts with this ParentType are only visible while an Elytra is equipped.<br>
## Cape
**Mimic**<br>
* #### CAPE
Mimics the transformation offsets of the Vanilla `CAPE`<br>
This ParentType works even if you don't own a vanilla Cape.
## World
**Special**<br>
* #### WORLD
This ParentType will cause the ModelPart to be parented to the Minecraft World itself rather than your Player.<br>
Position (0,0,0) will be at the world's origin. 1 block is 16 ModelPart units, so multiply the world coordinates by 16 before setting the position of a World ParentType ModelPart.<br>
Rotation (0,0,0) will be facing South instead of what BlockBench defines as North.<br>
ModelParts with this ParentType will be visible while in First Person.
## Hud
**Special**<br>
* #### HUD
* #### HeadsUpDisplay
* #### Gui
* #### GUI
* #### GraphicalUserInterface
* #### JraficalUserInterface
This ParentType causes the ModelPart to render on the Hud instead of on your player. This only affects the owner's Hud, or players that spectate the owner of the avatar.<br>
(0,0,0) is the top left of the screen. 1 ModelPart unit is 1 Minecraft Gui unit. -X moves the ModelPart Right on the screen, and -Y moves the ModelPart Down on the screen. The Z axis determines which ModelParts render on top of others, with -Z moving the ModelPart closer. You can even have ModelParts render on top of the vanilla GUI. 
## Camera
**Special**
* #### CAMERA
* #### Billboard
* #### BILLBOARD
This ParentType causes the ModelPart to *always* face the camera. It behaves like the vanilla nameplate or particles.
## Skull
**Special**
* #### SKULL
* #### ☠️
This ParentType causes the ModelPart to replace the Vanilla Skull. 
## Portrait
**Special**
* #### PORTRAIT
This ParentType is supposed to change the icon that appears in the TAB list, but it currently does not function.
## Arrow
**Special**
* #### ARROW
This ParentType replaces the model of arrows fired by you. The pivot point of the ModelPart that has this ParentType does not matter.<br>
(0,0,0) in BlockBench is the point on the vanilla arrow's shaft that is just before the arrow head.
## RightItemPivot
**Pivot**
* #### RIGHT_ITEM_PIVOT
This ParentType renders the right held item at the ModelPart's pivot point.
## LeftItemPivot
**Pivot**
* #### LEFT_ITEM_PIVOT
This ParentType renders the left held item at the ModelPart's pivot point.
## RightSpyglassPivot
**Pivot**
* #### RIGHT_SPYGLASS_PIVOT
This ParentType renders a spyglass at this ModelPart's pivot point when you are using a spyglass in the RightHand.
## LeftSpyglassPivot
**Pivot**
* #### LEFT_SPYGLASS_PIVOT
This ParentType renders a spyglass at this ModelPart's pivot point when you are using a spyglass in the LeftHand.
## HelmetItemPivot
**Pivot**
* #### HELMET_ITEM_PIVOT
This ParentType renders the item that is currently in the Helmet slot. This is for stull like pumpkins, banners, bones. It **will not** render the Vanilla Helmet in a different location.
## RightParrotPivot
**Pivot**
* #### RIGHT_PARROT_PIVOT
This ParentType renders the entity riding on your right shoulder at the ModelPart's pivot point. I say entity, but that entity will always be a parrot.
## LeftParrotPivot
**Pivot**
* #### LEFT_PARROT_PIVOT
This ParentType renders the entity riding on your left shoulder at the ModelPart's pivot point. I say entity, but that entity will always be a parrot.