In this local function *generateNumbers* we will generate dinamically the meshes needed for the number and letters of the model, which function is called and stored on a local variable we call *numberPlates* (you can name as your convenience).


The first lines of the mod now become:

```lua
local kaminari_numbers = require "kaminari_numbers"
function data()
	local function generateNumbers()
		return { 
			children = {
				-- Call Kaminari_Numbers functions here:
			}
		}
	end

	local numberPlates = generateNumbers()
	
	return {
		-- REST OF THE MODEL [...]
```

Then, scroll down under the model until you find the first "lod" children, something like:

```lua
  lods = {
		{
			node = {
				children = {
					{
						materials = {
							"vehicle/train/db_v100/db_v100.mtl",
						},
						mesh = "vehicle/train/db_v100/body_lod0.msh",
						name = "body",
						transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, },
					},
					{
						-- MULTIPLE MODEL MESHES [...]
					},
				},
				name = "RootNode",
				transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, },
			},
			static = false,
			visibleFrom = 0,
			visibleTo = 200.0,
		},
```

Just after the **LAST** children node, right before the "name = "RootNode"", add the *numberPlates* local variable reference. It is important to be at the last position in order to avoid messing with the forwardFrontParts, normally used for showing or hidding the train lights depending the direction of movement.

Somehow it will become like this:

```lua
  lods = {
		{
			node = {
				children = {
					{
						materials = { 
							"vehicle/train/db_v100/db_v100.mtl", 
						},
						mesh = "vehicle/train/db_v100/body_lod0.msh",
						name = "body",
						transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, },
					},
					{
						-- MULTIPLE MODEL MESHES [...]
					},
					numberPlates -- HERE WE ADD THE VARIABLE CALL
				},
				name = "RootNode",
				transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, },
			},
			static = false,
			visibleFrom = 0,
			visibleTo = 200.0,
		},
```

**NOTE:** The model may have many LOD defined (level of details), each one with visibleFrom and visibleTo distances. Consider referencing the local variable *numberPlates* only if the distance is close enough to be shown or not.


There are multiple ways to generate the numbers. On each one, we will modify the generateNumbers local function defined at the beggining of the model.

## Simple static number
To add a number, simply call the following function:

```lua
kaminari_numbers.getChildrenColorNumber( {"V 100-1035","V 100-1023"} , "white", "Helvetica", 10.0, 2.20, -1.00, 2.05, 180, 0, 0 ),