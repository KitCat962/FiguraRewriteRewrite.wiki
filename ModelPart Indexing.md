This page describes the process to access any ModelPart from the global ModelPart `models`

# Getting a ModelPart
A property of all ModelParts is that you can get a child ModelPart of a parent ModelPart by [indexing](Tables#generic-indexing) the parent with the child's name.<br>
`models` itself is a ModelPart. All bbmodel files in the avatar act as child ModelParts to `models`.<br>
Everything in the root of a Blockbench project is a child of the bbmodel ModelPart.<br>
After that, parenting follows the parent structure as defined in the  Blockbench OUTLINER.<br>
For example the cube <img src="./assets/png/bb_cube.png" height="15em"> `RightArm`,<br>
\-<img src="./assets/png/file_bbmodel.png" height="15em"> `model.bbmodel`<br>
\-- <img src="./assets/png/bb_group.png" height="15em"> `Head`<br>
\--- <img src="./assets/png/bb_cube.png" height="15em"> `Head`<br>
\--- <img src="./assets/png/bb_cube.png" height="15em"> `Head Layer`<br>
\-- <img src="./assets/png/bb_group.png" height="15em"> `RightArm`<br>
\--- <img src="./assets/png/bb_cube.png" height="15em"> `RightArm`<br>
\--- <img src="./assets/png/bb_cube.png" height="15em"> `RightArm Layer`<br>
Would be accessed via `models.model.RightArm.RightArm`

# Storing a ModelPart
As there is nothing special about indexing straight from `models` all the time (its just another ModelPart), if a specific ModelPart is used multiple times in a script we can store it in a variable for ease of access.
```lua
--sets a World parented part to match the player's position and body rotation
local worldPart=models.model.World
function events.RENDER(delta,context)
  worldPart:setPos(player:getPos(delta))
  worldPart:setRot(0, -player:getBodyYaw() + 180, 0)
end
```

# BBmodels in subfolders
bbmodel files in subfolders are a special case. For them, the folder itself acts as another ModelPart.<br>
\- <img src="./assets/png/file_folder.png" height="15em"> `subfolderA`<br>
\-- <img src="./assets/png/file_bbmodel.png" height="15em"> `Pet.bbmodel`<br>
\-- <img src="./assets/png/file_bbmodel.png" height="15em"> `bow.bbmodel`<br>
\- <img src="./assets/png/file_folder.png" height="15em"> `subfolderB`<br>
\-- <img src="./assets/png/file_bbmodel.png" height="15em"> `model.bbmodel`<br>
\-- <img src="./assets/png/file_bbmodel.png" height="15em"> `bow.bbmodel`<br>
The bbmodel <img src="./assets/png/file_bbmodel.png" height="15em"> `Pet.bbmodel` would be accessed by `models.subfolderA.Pet`.<br>
As shown by the example, it is possible to have bbmodel files with the same name. This is not recommended, and there is zero benefit to doing so.