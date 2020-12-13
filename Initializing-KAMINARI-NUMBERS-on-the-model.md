## 💯 Retrocompatibility and avoiding model update breaking previous saved games
If you are planning to upgrade an already existing model, keep in mind that **KAMINARI NUMBERS** is an external script mod. There is a chance the player did't subsribed previously to **KAMINARI NUMBERS**, or if he/she is subscribed it's very probable the save game doesn't have the **KAMINARI NUMBERS** mod active.

In this situation, if you are planning to upgrade your model with **KAMINARI NUMBERS** then you will cause all the saved games of all users to crash, and **we want to avoid it** ❗. The way to do is not loading the **KAMINARI NUMBERS** mod directly, **but checking previously it is available programatically**. This can be easily done by following the next steps.

## ☝️ IMPORTANT: Using this way also makes not necessary **KAMINARI NUMBERS** to be loaded before the rest of the mods in order to work properly.

The first thing to do is to open the MDL file and on top of it add the following code:

```lua
local kaminari_numbers 

-- Function to check if a module available
function isModuleAvailable(name)
    if package.loaded[name] then return true end 
    for _, searcher in ipairs(package.searchers or package.loaders) do
        local loader = searcher(name)
	if type(loader) == 'function' then
	    package.preload[name] = loader
	    return true
	end
    end
    return false
end
```

This defines a function called `isModuleAvailable(name)` that will help us to check if **KAMINARI NUMBERS** is available and thus we can proceed with the load without halting an error.

### Adapting data() function
After that, we can edit the function `data()`, which usualy looks like:

```lua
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

Between the `function data()` line and the `return {` line you need to add the following lines. In this example we will consider adding one number on the left side of the model, and another on the right side:

```lua
    local platesLeft  = {} -- Here we will place the identification numbers who will be shown on left side
    local platesRight = {} -- Here we will place the identification numbers who will be shown on right side

    -- If "kaminari_numbers" module is available, then we proceed loading the module. This way we prevent breaking any previous save game.
    if isModuleAvailable( "kaminari_numbers" ) then
        -- LOAD THE MOUDLE
        kaminari_numbers = require "kaminari_numbers"
        
        -- HERE WE WILL GENERATE THE NUMBERS

    else
        print("Warning: kaminari_numbers is not available/found. Please subscribe it on Steam Workshop, activate and make sure it is loaded before all the rest of mods.")
    end
```

Here we first check the existence of the **KAMINARI NUMBERS** module, and if it is true, then we proceed with the `require = "kaminari_numbers"` sencence. Otherwise we print a warnin message, and proceed with the model (but no error is halted).

**NOTE:** Before continuing, try loading the model on the ModelEditor before proceding, in order to get sure the *KAMINARI NUMBERS* are loaded properly. You can look at the command line windows that is open when loading the model on *ModelEditor* to see if there is any error.

### Defining the mesh on LOD nodes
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
            platesLeft, -- HERE WE ADD THE LEFT ID. NUMBERS
            platesRight, -- HERE WE ADD THE RIGHT ID. NUMBERS
        },
        name = "RootNode",
        transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, },
    },
    static = false,
    visibleFrom = 0,
    visibleTo = 200.0,
},
```

#### 💡 **NOTE:** The model may have many LOD defined (level of details), each one with visibleFrom and visibleTo distances. Consider referencing the local variable *numberPlates* only if the distance is close enough to be shown or not.
---
### Next section 👉 [[Generating the numbers|Generating-the-numbers]]
