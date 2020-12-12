There are multiple ways to generate the numbers:
* Defining them manually
* Sequence from starting number to ending number
* Random secuence from a pattern

Before continue, we should have the model start like:

## Simple static number
To add a number, simply call the following function:

```lua
kaminari_numbers.getChildrenColorNumber( {"V 100-1035","V 100-1023"} , "white", "Helvetica", 10.0, 2.20, -1.00, 2.05, 180, 0, 0 ),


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



