This page describes the process to access any ModelPart from the global ModelPart `models`

A property of all ModelParts is that you can get a child ModelPart of a parent ModelPart by indexing the parent with the child's name.<br>
`models` itself is a ModelPart. All bbmodel files in the avatar act as child ModelParts to `models`. Everything in the root of a Blockbench project are a child of the bbmodel ModelPart. After that, parenting follows the parent structure as defined in the  Blockbench OUTLINER.<br>
For example,<br>
<img src="./assets/png/cube-blue.png"> reeee<br>
o2