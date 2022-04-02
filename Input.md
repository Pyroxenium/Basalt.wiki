Inputs are objects, where the user can write something and you can read the it.<br>
Here is a example of how to create a standard input:

````lua
local mainFrame = CreateFrame("myFirstFrame"):show()
local aInput = mainFrame:addInput("myFirstInput"):show()
````

This will create a default input with the size 5 width and 1 height on position 1 1 (relative to its parent frame), the default background is colors.lightBlue, the default text color is colors.black and the default zIndex is 5.

Here are all possible functions available for inputs. Remember input inherit from [object](https://github.com/NoryiE/NyoUI/wiki/Object):

## setInputType
changes the input type
````lua
local mainFrame = CreateFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setInputType("password"):show()
````
**args:** "text", "password", "number" are the possible input types - default is text<br>
**returns:** the object<br>
