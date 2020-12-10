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
startNumber | integer |Yes | - | The starting number | 5
endNumber|integer|Yes||The last number|29
randomized|boolean|Opt.||true: randomize list - false: ordered list|True
appendZeroes|integer|Opt.||number of zeroes to append. "0" for none like "1".|4 will print like "0043"
prefix|string|Opt.||Any string to be added before the automatic generated number. If don't want to use, specify ""|"252-" will generate a list of "252-XXX"
suffix|string|Opt.||Any string to be added after the automatic generated number. If don't want to use, specify "".|"/23" will generate a list of "XXX/23")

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
local myList = kaminari_numbers.buildListOfNumbers( 1, 5, True, 3, "V-1", "/R" )

--- Example Output:
myList = {
  "V-1002/R",
  "V-1004/R",
  "V-1001/R",
  "V-1005/R",
  "V-1003/R",
}

```

