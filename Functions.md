There are two types of functions in the script:

* Functions to aid generating lists of numbers and letters.
* Functions to generate the mesh group to be added to the model.

# Functions to generate lists

## buildListOfNumbers()

```lua
function kaminari_numbers.buildListOfNumbers( startNumber, endNumber, randomized, appendZeroes, prefix, suffix )
```

Parameter | Type | Mandatory | Default value | Definition | Example
--- | --- | --- | --- | --- | ---
startNumber | integer | Yes | - | The starting number | 5
endNumber|integer|Yes| - |The last number|29
randomized|boolean|Yes| - |true: randomize list - false: ordered list|true (case sensitive)
appendZeroes|integer|Yes| - |number of zeroes to append. "0" for none like "1".|4 will print like "0043"
prefix|string|Opt.|Empty String|Any string to be added before the automatic generated number. If don't want to use, specify ""|"252-" will generate a list of "252-XXX"
suffix|string|Opt.|Empty String|Any string to be added after the automatic generated number. If don't want to use, specify "".|"/23" will generate a list of "XXX/23")

### What it does?
Generate a list of consecutive numbers, where you specify a **starting** number and an **ending** one.

Alternatively you can:
* Randomize the list
* Append a **static** text
* Suffix a **static** text
* Append zeroes to the left in order to equal the length

### When to use it?
When you want to generate a bunch of identifier numbers like licensing plates, and you don't care about if some number on the middle is or not an existing identifier number on real life.

### Example

```lua
local myList = kaminari_numbers.buildListOfNumbers( 1, 5, true, 3, "V-1", "/R" )

--- Example Output:
myList = {
  "V-1002/R",
  "V-1004/R",
  "V-1001/R",
  "V-1005/R",
  "V-1003/R",
}

```

## generateRandomCharacters()

```lua
function kaminari_numbers.generateRandomCharacters( listValidCharacters, numberOfResults, prefix, suffix )
```

Parameter | Type | Mandatory | Default value | Definition | Example
--- | --- | --- | --- | --- | ---
listValidCharacters| list of strings| Yes | - | A list of characters allowed. Each index is a fixed position. | { "ABC", "01234", "01234" }
numberOfResults|integer|Yes| - |The number of results to obtain|10
prefix|string|Opt.|Empty String|Any string to be added before the automatic generated number. If don't want to use, specify ""|"252-" will generate a list of "252-XXX"
suffix|string|Opt.|Empty String|Any string to be added after the automatic generated number. If don't want to use, specify "".|"/23" will generate a list of "XXX/23")

### What it does?
Generate a list of n items, where each position contains a **randomized** character defined by the provided list.

Alternatively you can:
* Append a **static** text
* Suffix a **static** text

### When to use it?
When you want to generate a bunch of identifier numbers like licensing plates but with a pattern you want to follow, and you don't care about if some number are not an existing identifier number on real life.

### Example

```lua
local myDictionary = {
  "AB",
  "-",
  "012",
  "0123456789",
  "0123456789",
  "RUT",
}

local myList = kaminari_numbers.generateRandomCharacters( myDictionary, 5, "DB 9", "" )

--- Example Output:
myList = {
  "DB 9A-035R",
  "DB 9B-292T",
  "DB 9A-109R",
  "DB 9A-010U",
  "DB 9B-077U",
}

```

# Functions to generate the mesh group of numbers

## getChildrenColorNumber()

```lua
function kaminari_numbers.getChildrenColorNumber( 
                                listOfNumbers, color, font, size, 
                                x, y, z, rotx, roty, rotz, xcomp )
```

Parameter | Type | Mandatory | Default value | Definition | Example
--- | --- | --- | --- | --- | ---
listOfNumbers| list of strings| Yes | - | A list of the numbers to be displayed. | { "A001", "A002", "A003" }
color| string |Yes| - |The name of the color. Please refer to the [color table list](https://github.com/telecotxesco/Kaminari_Numbers/wiki/Available-colors)|"white" 
font| string |Yes| - |The name of the font. Please refer to the [font table](https://github.com/telecotxesco/Kaminari_Numbers/wiki/Available-fonts)|"Helvetica" 
x,y,z| float |Yes| - | the coordinates X,Y,Z to be placed the **first** character of the number| 2.20, -1.0, 2.05
rotx,roty,rotz| float |Yes| - | the rotation on axis X,Y,Z in degrees to be applied to the whole number| 180.0, 0.0, 0.0
xcomp| float |No|1.0| defines the compression or expansion rate of the whole label. Numbers greater than 1.0 will enlarge horizontally the numbers, and lower, will compress them. | 0.85

### What it does?
Generates a Children node ready to be placed on a model file under a LOD subtree, with all the identifier numbers on the list.

Alternatively you can:
* Change the color of the whole text
* Change the font of the whole text
* Rotate the label to fit over the surface

### When to use it?
When you want to place the identifier numbers over your model.

### Example

```lua
local myList       = kaminari_numbers.buildListOfNumbers( 1, 5, false, 3, "V-1", "/R" )
local numberPlates = kaminari_numbers.getChildrenColorNumber( listOfNumbers, "white", "Helvetica", 10.0, 2.20, -1.0, 2.05, 180.0, 0.0, 0.0 )

-- numberPlates object is ready to be placed inside the model's LOD subtree and will cycle through:
--  "V-1001/R"
--  "V-1002/R"
--  "V-1003/R"
--  "V-1004/R"
--  "V-1005/R"
-- and the letters will be Helvetica font, white, size of 10, and placed 
-- on x,y,z=(2.20,-1.0,2.05) and rotated 180 over X axis
```

## getChildrenRGBNumber()

```lua
function kaminari_numbers.getChildrenRGBNumber( 
                                listOfNumbers, r, g, b, font, size,
                                x, y, z, rotx, roty, rotz, xcomp )
```

Parameter | Type | Mandatory | Default value | Definition | Example
--- | --- | --- | --- | --- | ---
listOfNumbers| list of strings| Yes | - | A list of the numbers to be displayed. | { "A001", "A002", "A003" }
rgb| string |Yes| - |The RGB component of the color, from 0 to 255| 20, 200, 200 for turquoise
font| string |Yes| - |The name of the font. Please refer to the font table|"Helvetica" 
x,y,z| float |Yes| - | the coordinates X,Y,Z to be placed the **first** character of the number| 2.20, -1.0, 2.05
rotx,roty,rotz| float |Yes| - | the rotation on axis X,Y,Z in degrees to be applied to the whole number| 180.0, 0.0, 0.0
xcomp| float |No|1.0| defines the compression or expansion rate of the whole label. Numbers greater than 1.0 will enlarge horizontally the numbers, and lower, will compress them. | 0.85

### What it does?
Generates a Children node ready to be placed on a model file under a LOD subtree, with all the identifier numbers on the list.

Alternatively you can:
* Change the color of the whole text by defining the RGB component
* Change the font of the whole text
* Rotate the label to fit over the surface

### When to use it?
When you want to place the identifier numbers over your model.

### Example

```lua
local myList       = kaminari_numbers.buildListOfNumbers( 1, 5, false, 3, "V-1", "/R" )
local numberPlates = kaminari_numbers.getChildrenColorNumber( myList, "white", "Helvetica", 10.0, 2.20, -1.0, 2.05, 180.0, 0.0, 0.0 )

-- numberPlates object is ready to be placed inside the model's LOD subtree and will cycle through:
--  "V-1001/R"
--  "V-1002/R"
--  "V-1003/R"
--  "V-1004/R"
--  "V-1005/R"
-- and the letters will be Helvetica font, color RGB=(20,200,200) turquoise, size of 10, and placed 
-- on x,y,z=(2.20,-1.0,2.05) and rotated 180 over X axis
```

