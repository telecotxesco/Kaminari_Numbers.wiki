### Retrocompatibility and avoiding model update breaking previous saved games
If you are planning to upgrade an already existing model, keep in mind that **KAMINARI NUMBERS** is an external script mod. There is a chance the player did't subsribed previously to **KAMINARI NUMBERS**, or if he/she is subscribed it's very probable the save game doesn't have the **KAMINARI NUMBERS** mod active (or it is loaded after the rest of the mods).

In this situation, if you upgrade your model then you will cause all the saved games of all users to crash, and we want to avoid it.

The first thing to do is to initialize the script. This can be easily done by adding this line on top of the MDL file

```lua
local kaminari_numbers = require "kaminari_numbers"
```

After that, you will have something like:

```lua
local kaminari_numbers = require "kaminari_numbers"
function data()
	return {
		boundingInfo = {
			bbMax = { 10.068499565125, 1.4601999521255, 5.6757001876831, },
			bbMin = { -10.068499565125, -1.4601999521255, 0.18279999494553, },
		},
		
		-- Rest of the model data [...]
	
	}
end
```

**NOTE:** Before continuing, try loading the model on the ModelEditor before proceding, in order to get sure the *KAMINARI NUMBERS* are loaded properly.

Between the `function data()` line and the `return {` line you need to add the following lines:

```lua
  local function generateNumbers()
		return { 
			children = {
				-- Call Kaminari_Numbers functions here:
			}
		}
	end

	local numberPlates = generateNumbers()
```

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
