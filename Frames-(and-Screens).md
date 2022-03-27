Frames are like screens or screens are frames. Frames can be sub objects of screens, while screens cannot be sub objects of frames OR screens. This is the only difference between screens and frames. Everything else is the same.

Here are all possible functions you can use with screens and frames:

# screen.new
this function creates a new screen
````lua
local firstScreen = screen.new("myFirstScreen")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object
# frame:addFrame
The same as screen, but it will have a parent frame
````lua
frame:addFrame("myFirstFrame")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object
Example:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame")
````
# frame:setTitle
Changes the title from a frame or screen
````lua
frame:setTitle("My first Frame!")
````
**args:** string text<br>
**returns:** the frame object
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

# frame:setTitleAlign
Sets the title alignment
````lua
local aScreen = screen.new("myFirstScreen"):setTitle("My first Frame!"):setTitleAlign("right")
````
**args:** string text - possible values: "left", "center", "right"<br>
**returns:** the frame object



# frame:setPosition
Changes the position relative to its parent frame
````lua
local aScreen = screen.new("myFirstScreen"):setPosition(2,3)
````
**args:** int x, int y<br>
**returns:** the frame object



# frame:setBackground
Changes the background color from the frame
````lua
local aScreen = screen.new("myFirstScreen"):setBackground(colors.lightGray)
````
**args:** int color<br>
**returns:** the frame object

# frame:setForeground
Changes the text color from the frame
````lua
local aScreen = screen.new("myFirstScreen"):setForeground(colors.black)
````
**args:** int color<br>
**returns:** the frame object

# frame:setSize
Changes the frame size
````lua
local aScreen = screen.new("myFirstScreen"):setSize(15,5)
````
**args:** int width, int length<br>
**returns:** the frame object

# frame:showBar
shows/hides the bar on top where you will see the title if its active
````lua
local aScreen = screen.new("myFirstScreen"):showBar()
````
**args:** bool isVisible (no args = true)<br>
**returns:** the frame object<br>

# frame:isModifierActive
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

# frame:show
shows the frame on the screen
````lua
local aScreen = screen.new("myFirstScreen"):show()
````
**args:** -
**returns:** the frame object
# frame:hide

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

# frame:remove
removes the frame and its children objects completly
````lua
local aScreen = screen.new("myFirstScreen"):remove()
````
**args:** -<br>
**returns:** -<br>

# frame:getObject 
returns a created object (arg = id)
````lua
local aScreen = screen.new("myFirstScreen")
aScreen:addButton("myFirstButton")
local aButton = aScreen:getObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil

# frame:removeObject 
removes the object with the id
````lua
local aScreen = screen.new("myFirstScreen")
aScreen:addButton("myFirstButton")
aScreen:removeObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil

# frame:setFocusedElement 
changes the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
aScreen:setFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children
**returns:** the frame object
# frame:removeFocusedElement 
removes the focus of the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
aScreen:removeFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children
**returns:** the frame object
# frame:getFocusedElement
gets the currently focused element
````lua
local aScreen = screen.new("myFirstScreen")
local aButton = aScreen:addButton("myFirstButton")
local focusedObject = aScreen:getFocusedElement()
````
**args:** -<br>
**returns:** object<br>

# frame:setMoveable(bool) 
sets if the frame should be moveable or not (to move the frame you need to drag it on the top bar)

````lua
local aScreen = screen.new("myFirstScreen"):setMoveable(true)
````
**args:** bool<br>
**returns:** object<br>
# frame:addObject
    WIP
# frame:drawObject
    WIP
# frame:mouseEvent
    WIP
# frame:keyEvent
    WIP
# frame:getFocusEvent
    WIP
# frame:changeZIndexOfObj 
    WIP
