Frames are like screens or screens are frames. Frames can be sub objects of screens, while screens cannot be sub objects of frames OR screens. This is the only difference between screens and frames. Everything else is the same.

Here are all possible functions you can use with screens and frames:

# screen.new
this function creates a new screen
````lua
local firstScreen = screen.new("myFirstScreen")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object

For what do i need screens? First, its your entry point for everything you want to create, second if you need multiple 'sub'-windows you create multiple screens
# addFrame
The same as screen, but it will have a parent frame
````lua
frame:addFrame("myFirstFrame")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object<br>
Example:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame")
````
# setTitle
Changes the title from a frame or screen
````lua
frame:setTitle("My first Frame!")
````
**args:** string text<br>
**returns:** the frame object<br>
Example:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame")
aFrame:setTitle("My first Frame!")
````
or:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame"):setTitle("My first Frame!")
````

# setTitleAlign
Sets the title alignment
````lua
local aScreen = screen.new("myFirstScreen"):setTitle("My first Frame!"):setTitleAlign("right")
````
**args:** string text - possible values: "left", "center", "right"<br>
**returns:** the frame object<br>



# setPosition
Changes the position relative to its parent frame
````lua
local aScreen = screen.new("myFirstScreen"):setPosition(2,3)
````
**args:** int x, int y<br>
**returns:** the frame object<br>



# setBackground
Changes the background color from the frame
````lua
local aScreen = screen.new("myFirstScreen"):setBackground(colors.lightGray)
````
**args:** int color<br>
**returns:** the frame object<br>

# setForeground
Changes the text color from the frame
````lua
local aScreen = screen.new("myFirstScreen"):setForeground(colors.black)
````
**args:** int color<br>
**returns:** the frame object<br>

# setSize
Changes the frame size
````lua
local aScreen = screen.new("myFirstScreen"):setSize(15,5)
````
**args:** int width, int length<br>
**returns:** the frame object<br>

# showBar
shows/hides the bar on top where you will see the title if its active
````lua
local aScreen = screen.new("myFirstScreen"):showBar()
````
**args:** bool isVisible (no args = true)<br>
**returns:** the frame object<br>

# isModifierActive
returns true if user is currently holding a key
````lua
local aScreen = screen.new("myFirstScreen"):isModifierActive("shift")
````
**args:** int or string - int can be any os.queueEvent("key") key, or instead of int you can use the following strings: "shift", "ctrl", "alt"<br>
**returns:** true or false if the user is holding the key down<br>

**Example:**
````lua
local aScreen = screen.new("myFirstScreen"):setSize(20,8):show()
local aLabel = aScreen:addLabel("myFirstLabel"):setText("shift inactive")
aScreen:addButton("myFirstButton"):setText("Click"):onClick(function()
if(aScreen:isModifierActive("shift")then
    aLabel:setText("shift is active yay")
else
    aLabel:setText("shift is not active ohno")
end)
````

# show
shows the frame on the screen
````lua
local aScreen = screen.new("myFirstScreen"):show()
````
**args:** -<br>
**returns:** the frame object<br>

# hide
hides the frame
````lua
local aScreen = screen.new("myFirstScreen"):hide()
````
**args:** -<br>
**returns:** the frame object<br>
**Example:**
````lua
local aScreen = screen.new("myFirstScreen"):setSize(20,8):show()
aScreen:addButton("myFirstButton"):setText("Exit"):onClick(function()
    aScreen:hide()
end)
````

# remove
removes the frame and its children objects completly
````lua
local aScreen = screen.new("myFirstScreen"):remove()
````
**args:** -<br>
**returns:** -<br>

# getObject 
returns a created object (arg = id)
````lua
local aScreen = screen.new("myFirstScreen")
aScreen:addButton("myFirstButton")
local aButton = aScreen:getObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil<br>

# removeObject 
removes the object with the id
````lua
local aScreen = screen.new("myFirstScreen")
aScreen:addButton("myFirstButton")
aScreen:removeObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil<br>

# setFocusedElement 
changes the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
aScreen:setFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children<br>
**returns:** the frame object<br>
# removeFocusedElement 
removes the focus of the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
aScreen:removeFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children<br>
**returns:** the frame object<br>

# getFocusedElement
gets the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
local focusedObject = aScreen:getFocusedElement()
````
**args:** -<br>
**returns:** object<br>

# setMoveable(bool) 
sets if the frame should be moveable or not (to move the frame you need to drag it on the top bar)

````lua
local aScreen = screen.new("myFirstScreen"):setMoveable(true)
````
**args:** bool<br>
**returns:** object<br>
