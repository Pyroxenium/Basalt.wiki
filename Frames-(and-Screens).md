Here are all possible functions you can use with frames:

# CreateFrame
this function creates a new frame
````lua
local mainFrame = CreateFrame("myFirstFrame")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object<br>

# addFrame
The same as CreateFrame, but it will have a parent frame
````lua
frame:addFrame("myFirstFrame")
````
**args:** string identifaction id. if you create 2 frames with the same id, the second one will return nil<br>
**returns:** a new frame object<br>
Example:
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aFrame = mainFrame:addFrame("myFirstSubFrame")
````
# setTitle
Changes the title from a frame
````lua
frame:setTitle("My first Frame!")
````
**args:** string text<br>
**returns:** the frame object<br>
Example:
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aFrame = MainFrame:addFrame("myFirstSubFrame")
aFrame:setTitle("My first Frame!")
````
or:
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aFrame = mainFrame:addFrame("myFirstSubFrame"):setTitle("My first Frame!")
````

# setTitleAlign
Sets the title alignment
````lua
local mainFrame = CreateFrame("myFirstFrame"):setTitle("My first Frame!"):setTitleAlign("right")
````
**args:** string text - possible values: "left", "center", "right"<br>
**returns:** the frame object<br>



# setPosition
Changes the position relative to its parent frame
````lua
local mainFrame = CreateFrame("myFirstFrame"):setPosition(2,3)
````
**args:** int x, int y<br>
**returns:** the frame object<br>



# setBackground
Changes the background color from the frame
````lua
local mainFrame = CreateFrame("myFirstFrame"):setBackground(colors.lightGray)
````
**args:** int color<br>
**returns:** the frame object<br>

# setForeground
Changes the text color from the frame
````lua
local mainFrame = CreateFrame("myFirstFrame"):setForeground(colors.black)
````
**args:** int color<br>
**returns:** the frame object<br>

# setSize
Changes the frame size
````lua
local mainFrame = CreateFrame("myFirstFrame"):setSize(15,5)
````
**args:** int width, int length<br>
**returns:** the frame object<br>

# showBar
shows/hides the bar on top where you will see the title if its active
````lua
local mainFrame = CreateFrame("myFirstFrame"):showBar()
````
**args:** bool isVisible (no args = true)<br>
**returns:** the frame object<br>

# isModifierActive
returns true if user is currently holding a key
````lua
local mainFrame = CreateFrame("myFirstFrame"):isModifierActive("shift")
````
**args:** int or string - int can be any os.queueEvent("key") key, or instead of int you can use the following strings: "shift", "ctrl", "alt"<br>
**returns:** true or false if the user is holding the key down<br>

**Example:**
````lua
local mainFrame = CreateFrame("myFirstFrame"):setSize(20,8):show()
local aLabel = mainFrame:addLabel("myFirstLabel"):setText("shift inactive")
mainFrame:addButton("myFirstButton"):setText("Click"):onClick(function()
if(mainFrame:isModifierActive("shift")then
    aLabel:setText("shift is active yay")
else
    aLabel:setText("shift is not active ohno")
end)
````

# show
shows the frame on the screen
````lua
local mainFrame = CreateFrame("myFirstFrame"):show()
````
**args:** -<br>
**returns:** the frame object<br>

# hide
hides the frame
````lua
local mainFrame = CreateFrame("myFirstFrame"):hide()
````
**args:** -<br>
**returns:** the frame object<br>
**Example:**
````lua
local mainFrame = CreateFrame("myFirstFrame"):setSize(20,8):show()
mainFrame:addButton("myFirstButton"):setText("Exit"):onClick(function()
    mainFrame:hide()
end)
````

# remove
removes the frame and its children objects completly
````lua
local mainFrame = CreateFrame("myFirstFrame"):remove()
````
**args:** -<br>
**returns:** -<br>

# getObject 
returns a created object (arg = id)
````lua
local mainFrame = CreateFrame("myFirstFrame")
mainFrame:addButton("myFirstButton")
local aButton = mainFrame:getObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil<br>

# removeObject 
removes the object with the id
````lua
local mainFrame = CreateFrame("myFirstFrame")
mainFrame:addButton("myFirstButton")
mainFrame:removeObject("myFirstButton")
````
**args:** the id of the created object (has to be a child from the frame<br>
**returns:** object or nil<br>

# setFocusedElement 
changes the currently focused element
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aButton = mainFrame:addButton("myFirstButton")
mainFrame:setFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children<br>
**returns:** the frame object<br>
# removeFocusedElement 
removes the focus of the currently focused element
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aButton = mainFrame:addButton("myFirstButton")
mainFrame:removeFocusedElement(aButton)
````
**args:** the object you want to set as focus, has to be a children<br>
**returns:** the frame object<br>

# getFocusedElement
gets the currently focused element
````lua
local mainFrame = CreateFrame("myFirstFrame")
local aButton = mainFrame:addButton("myFirstButton")
local focusedObject = mainFrame:getFocusedElement()
````
**args:** -<br>
**returns:** object<br>

# setMoveable(bool) 
sets if the frame should be moveable or not (to move the frame you need to drag it on the top bar)

````lua
local mainFrame = CreateFrame("myFirstFrame"):setMoveable(true)
````
**args:** bool<br>
**returns:** object<br>
