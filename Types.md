Type refers to the type of information being used. You do not need to declare a type in Lua, but in this API you will see them indicated. This is only so you know what kind of information is required in a given variable/parameter. This API utilizes the following types:

# Lua Types

These types are all part of every Lua implementation. A Lua Type is the `string` returned by using `type()` on a var:
| Lua Type | Description | Example |
| --- | --- | --- |
| `nil` | No value | `nil` |
| `number` | A number | `5` |
| `bool` | true or false value | `true` |
| `string` | A series of characters | `"Hello."` |
| `table` | A container with keys and values | `{a = "Apple", b = "Banana"}` |
| `function` | See [#Function](#Function) for more info | `function myFunc() end` |
| `userdata` | See [#Userdata](#Userdata) for more info |  |

> For more information on a Lua Type, you can refer to the relevant Lua documentation.

# Custom Types

Technically the Custom Types that the API lists are all either `table` or `userdata` type vars with extra Class-like functionality:

| Custom Type | Description | Example |
| --- | --- | --- |
| `Vector` | See [#Vector](#Vector) for more info | `Vector(0,1,2)` |
| `Color` | See [#Color](#Color) for more info | `Color(1,0.5,0,1)` |
| `Object` | An in-game physical [Object](Object). Sometimes Global | `Global` / `self` |
| `Player` | An in-game Player. See [#Player](#Player) for more info | `Player["White"]` |
| `variable` / `var` | A combination of other types, see function breakdown for more details |  |

> For more information on a Custom Type, you can read below or refer to dedicated parts of the API.

# Special Standards

Some types can be used in specific ways. For Color and Vector, they are tables that are used often in Tabletop Simulator. They represent Colors and Vectors, and their contents must be formatted a certain way to be utilized correctly.

For Functions, they are used when a delay is required within a running script that have specific requirements.

## Color

[Color](Color) is a specific Class (`table`) that is used to define RGBA (Red, Green, Blue, and Alpha) values for controlling colors in TTS.

You can use the Color class to manipulate colors.

### Keys

The table will contain the keys r, g, b, a and/or 1, 2, 3, 4. The letter and numeric keys are duplicates of each other, and each represents a color or transparency (alpha):

| Color | Letter Key | Number Key |
| --- | --- | --- |
| red | r | 1 |
| green | g | 2 |
| blue | b | 3 |
| alpha | a | 4 |

As an example, an Object with a White color tint would return this table:

```Lua
{
  [1] = 1,
  [2] = 1,
  [3] = 1,
  [4] = 1,
  ["r"] = 1,
  ["g"] = 1,
  ["b"] = 1,
  ["a"] = 1
}
```

### Mixed Keys

Only one type of key, number or letter, is required. If both a are present in a Table, the numeric key is ignored and only the letter key is used.

```Lua
--Valid table for Red
{r=1, g=0, b=0}
--Valid Color for Blue
Color(0, 0, 1)
--This table would be Red
{r=1, g=0, b=0, 0, 0, 1}
 ```

### Value

Values are between 0 and 1 for each key. If you are using RGB color that is in 0-255, you can use simple math to convert to the proper value.

```Lua
-- Example
-- Define a color that is r=50, b=83, g=199
local newColor = Color(50/255, 83/255, 199/255)
```

### Color Strings

You are also able to use a `string` in place of a Color table in most places in the API. Using a Player Color String will automatically fill in that value. It works with any of the 12 color names, as they are written on the Player Color page.

```Lua
-- Example
-- Print the word "Test" to all players in a Green colour
printToAll("Test", "Green")
```

## Vector

A [Vector](Vector) is a specific Class (`table`) with x, y, and z keys that is used to define a position, rotation or direction.

You can use the Vector class to manipulate vectors.

```Lua
-- Example
local target = Vector(1, 0, 0) + Vector(0, 2, 0):normalized()
```

### Keys

The table will contain the keys x, y, z. The letter and numeric keys are equivalent.
| Letter Key | Number Key |
| --- | --- |
| x | 1 |
| y | 2 |
| z | 3 |

As an example, An Object at coordinate X=5, Y=2, Z=-1 would return this Vector:

```Lua
{
  ["x"] = 5,
  ["y"] = 2,
  ["z"] = -1,
}
```

### Mixed Keys

For instances of the Vector class, only letter keys are present. Trying to read or modify a number key will instead read or modify the relevant letter key.

```Lua
-- Example
local myVector = Vector(0,2,3)
myVector[1] = -5
log(myVector)

-- Output:
"x": -5,
"y": 2,
"z": 3
```

Vector-like tables do not have this feature, and as such their behaviour is not guaranteed. Try to stick to using the Vector class where possible.

### Value Range

A Vector's values can be any number, but the recommended range of values depend on the type of Vector you are using
| Type | Description | Typical Values |
| --- | --- | ---|
| Position | A point in space. | `number` within the bounds of the World |
| Rotation | Angle, in degrees. | `number` -180 to 180 |
| Direction | Vector direction. | `number` -1 to 1 |

### Position Vectors

X is right/left, Y is up/down, Z is forward/back. A positional Vector can be either World or Local. Most of Tabletop Simulator's functions use World positional Vectors.
| Type | Description |
| --- | --- |
| World | The center of the World is {x=0, y=0, z=0}. That is usually near the Tabletop's center.
| Local | The center of the Object's model is {x=0, y=0, z=0}. The center of an Object is determined by the model's creator.

**Tip**
> It is recommended to keep all your game objects at, or higher than, y=1. There are many behaviours that are adversely affected below this height.

#### Conversion Between World/Local

[positionToWorld(...)](Object#positionToWorld(...)) and [positionToLocal(...)](Object#positionToLocal(...)) can be used to convert between the two types.

### Rotation Vectors

X is pitch (nodding your head), Y is yaw (shaking your head), Z is roll (tilting your head side-to-side).

### Direction Vectors

X is right/left, Y is up/down, Z is forward/back.

## Function

A function is a section of code that can be run when called. In Lua, you are able to pass (use as a parameter) functions. Some elements in Tabletop Simulator can be passed functions to perform some action with, such as triggering the function after a delay.

### Usage

To pass a function, first you must create the function. There are multiple ways to do this:

```Lua
--Create it on-the-fly
function() print("Like This") end

--Create it with a variable name
anyFuncName = function() print("Like This") end

--Create it with a variable name that can also be passed parameters
function anyFuncName(printString)
    print(printString)
end
```

**Warning**
> You need to pass a function, not a result of a function. So this will not work:

```Lua
-- This will error
Wait.frames(print("Ding"), 80)
```

Instead, make the print the result of a function running:

```Lua
-- Prints "Ding" after 80 frames
Wait.frames(function() print("Ding") end, 80)
```

```Lua
-- Example
-- Here Wait.frames(...) is used 3 times. It waits a set number of frames and then activates a given function:

function onLoad()
  --Built-in functions with parameters can be called directly
  --This is done by wrapping the function within `function()` and `end`
  Wait.frames(function() print("One") end, 60)

  --You can also call custom functions you have made yourself
  --Pass them any parameters you wish
  Wait.frames(function() sayTwo("Two") end, 120)

  --If you aren't passing any parameters to the function, you can shorten it
  Wait.frames(sayThree, 180)
end

--Has its parameter passed to it
function sayTwo(s) print(s) end

--Does not have any parameters passed to it
function sayThree() print("Three") end
```