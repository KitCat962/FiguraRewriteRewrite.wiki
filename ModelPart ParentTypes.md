ParentTypes are applied to ModelParts to apply specific transformations, or change how the ModelPart behaves.

# Applying ParentTypes via BlockBench
To apply a ParentType through BlockBench, the <img src="./assets/png/bb_group.png" height="15em"> groups name must start with the ParentType. Only <img src="./assets/png/bb_group.png" height="15em"> groups can have ParentTypes applied via BlockBench.<br> 
For example, the ParentType `"Head"`:<br>
<img src="./assets/png/bb_group.png" height="15em"> `Head` and <img src="./assets/png/bb_group.png" height="15em"> `HeadPhones` will have the ParentType `"Head"`, but **not** <img src="./assets/png/bb_group.png" height="15em"> `MagicHead`, <img src="./assets/png/bb_group.png" height="15em"> `head`, or <img src="./assets/png/bb_cube.png" height="15em"> `Head`.<br>
When setting the ParentType via group names, ParentTypes are commonly refered to as Keywords or BlockBench Keywords.

# Applying ParentTypes via Script
To apply a ParentType through script, [index the ModelPart](./ModelPart%20Indexing.md) you want to set the ParentType of, then call the `setParentType` method on it, passing in a ParentType as a string as the parameter.<br>
`models.Pet:setParentType("World")`<br>
After an avatar is loaded, there is no difference between <img src="./assets/png/bb_group.png" height="15em"> groups, <img src="./assets/png/bb_cube.png" height="15em"> cubes, or <img src="./assets/png/file_bbmodel.png" height="15em"> bbmodels. Everything is a ModelPart, meaning everything can have a ParentType.

# List of ParentTypes
All ParentTypes have an alternate way of spelling it, an alias, though internally they do the same thing.
## None
#### NONE
The default ParentType.<br>
Using this ParentType as a Keyword has no purpose, as <img src="./assets/png/bb_group.png" height="15em"> groups with no Keyword will have this ParentType, but it can still be used in scripts.
## Head
#### HEAD
This ParentType will cause the ModelPart to move and rotate with the vanilla Head.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## Body
#### BODY
This ParentType will cause the ModelPart to move and rotate with the vanilla Body.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## RightArm
#### RIGHT_ARM
This ParentType will cause the ModelPart to move and rotate with the vanilla RightArm.<br>
The ModelPart will appear in First Person while either nothing is held, or the vanilla held item is hidden.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## LeftArm
#### LEFT_ARM
This ParentType will cause the ModelPart to move and rotate with the vanilla LeftArm.<br>
The ModelPart will appear in First Person while either nothing is held, or the vanilla held item is hidden.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## RightLeg
#### RIGHT_LEG
This ParentType will cause the ModelPart to move and rotate with the vanilla RightLeg.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## LeftLeg
#### LEFT_LEG
This ParentType will cause the ModelPart to move and rotate with the vanilla LeftLeg.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## RightElytra
Aliases:
#### RIGHT_ELYTRA
#### RightElytron
#### RIGHT_ELYTRON
This ParentType will cause the ModelPart to move and rotate with the vanilla RightElytra.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
ModelParts with this ParentType are only visible while an Elytra is equipped.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## LeftElytra
#### LEFT_ELYTRA
#### LeftElytron
#### LEFT_ELYTRON
This ParentType will cause the ModelPart to move and rotate with the vanilla RightElytra.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
ModelParts with this ParentType are only visible while an Elytra is equipped.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## Cape
#### CAPE
This ParentType will cause the ModelPart to move and rotate with the vanilla Cape, even if you don't own a cape.<br>
These transforms are added ontop of the current transforms of the ModelPart.<br>
Animations with the Override property enabled will prevent this ParentType from moving and rotating, if there is a keyframe on this ModelPart.
## World
#### WORLD
This ParentType will cause the ModelPart to be parented to the Minecraft World itself rather than your Player.<br>
Position (0,0,0) will be at the world's origin. 1 block is 16 ModelPart units, so multiply the world coordinates by 16 before setting the position of a World ParentType ModelPart.<br>
Rotation (0,0,0) will be facing South instead of what BlockBench defines as North.<br>
ModelParts with this ParentType will be visible while in First Person.