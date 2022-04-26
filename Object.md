All the functions you can see here are available for all visual objects! It doesn't matter if its a frame or a button or a list (or something else).

Here is a list of useable functions:
## show
shows the object (only if the parent frame is already visible)
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local button = mainFrame:addButton("myFirstButton")
button:show()
````
**args:** -<br>
**returns:** the object<br>

## hide
hides the object 
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local button = mainFrame:addButton("myFirstButton"):setText("Close"):onClick(function() mainFrame:hide() end)
button:show()
````
**args:** -<br>
**returns:** the object<br>

## setPosition
Changes the position relative to its parent frame
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setPosition(2,3)
````
**args:** int x, int y[, "r"], "r" as third parameter means it will add x and y to current position instead of set it<br>
**returns:** the frame object<br>



## setBackground
Changes the object background color
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setBackground(colors.lightGray)
````
**args:** int color<br>
**returns:** the object<br>

## setForeground
Changes the object text color
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setForeground(colors.black)
````
**args:** int color<br>
**returns:** the object<br>

## setSize
Changes the object size
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setSize(15,5)
````
**args:** width, length<br>
**returns:** the object<br>

## setFocus    
sets the object to be the focused object
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setFocus():show()
````
**args:** -<br>
**returns:** the object<br>

## setZIndex
changes the z index (higher z index do have higher draw/event priority) 10 is more important than 5 or 1. You are also able to add multiple objects to the same z index, which means if you create a couple of buttons, you set their z index to 10, everything below 10 is less important, everything above 10 is more important. On the same z index: the last object which gets created is the most important one.
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setZIndex(1):show()
````
**args:** index<br>
**returns:** the object<br>

## setParent
changes the frame parent of that object
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aRandomFrame = basalt.createFrame("aRandomFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):onClick(function() aRandomFrame:setParent(mainFrame) end):show()
````
**args:** frame object<br>
**returns:** the object<br>

## isFocused
returns if the object is currently the focused object of the parent frame

````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):show()
basalt.debug(aButton:isFocused()) -- shows true or false as a debug message
````
**args:** -<br>
**returns:** true or false<br>

## getAnchorPosition
converts the x,y coordinates into the anchor coordinates of that object

````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setSize(15,15):show()
local aButton = mainFrame:addButton("myFirstButton"):setAnchor("right","bottom"):setSize(8,1):setPosition(1,1):show()
basalt.debug(aButton:getAnchorPosition()) -- returns 7,14 (framesize - own size) instead of 1,1
````
**args:** x,y or nothing - if nothing it uses the object x,y<br>
**returns:** converted coordinates<br>

## setAnchor
sets the anchor of that object

````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setAnchor("right"):show()
local aButton = mainFrame:addButton("myFirstButton"):setAnchor("bottom","right"):setSize(8,1):setPosition(1,1):show()
````
**args:** "left", "right", "top", "bottom" - doesn't matter which order<br>
**returns:** the object<br>

## getAbsolutePosition
converts the relative coordinates into absolute coordinates
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):setPosition(3,3):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(8,1):setPosition(4,2):show()
basalt.debug(aButton:getAbsolutePosition()) -- returns 7,5 (frame coords + own coords) instead of 4,2
````
**args:** x,y or nothing - if nothing it uses the object x,y<br>
**returns:** the object<br>

## setTextAlign
sets the align of the object (as example buttons)
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(12,3):setTextAlign("right", "center"):setText("Dont't..."):show()
````
**args:** horizontal,vertical you can use "left", "center", "right"<br>
**returns:** the object<br>

## setValue
sets the value of that object (input, label, checkbox, textfield, scrollbar,...)
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aCheckbox = mainFrame:addCheckbox("myFirstCheckbox"):setValue(true):show()
````
**args:** value (text,checked,number,...)<br>
**returns:** the object<br>

## getValue
returns the currently saved value
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aCheckbox = mainFrame:addCheckbox("myFirstCheckbox"):setValue(true):show()
basalt.debug(aCheckbox:getValue()) -- returns true
````
**args:**-<br>
**returns:** the value<br>

## getHeight/getWidth
returns the height or width of that object
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(5,8):show()
basalt.debug(aButton:getHeight()) -- returns 8
````
**args:**-<br>
**returns:** returns the height or the width<br>

## isVisible
returns if the object is currently visible
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(5,8):show()
basalt.debug(aButton:isVisible()) -- returns true
````
**args:**-<br>
**returns:** returns the visible state of that object<br>

## getName
returns the given name of that object
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
basalt.debug(mainFrame:getName()) -- returns myFirstFrame
````
**args:**-<br>
**returns:** returns the name<br>

# Object Events
These object events are available for all objects, if a object got some unique events, you can see them in their own category

## onClick
creates a mouse_click event
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(10,3):onClick(function(self,event,button,x,y) basalt.debug("Hellooww UwU") end):show()
````
**args:** function<br>
**returns:** the object<br>

## onClickUp
creates a click_up event
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(10,3):onClickUp(function(self,event,button,x,y) basalt.debug("Byeeeee UwU") end):show()
````
**args:** function<br>
**returns:** the object<br>

## onMouseDrag
creates a mouse_drag event
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aButton = mainFrame:addButton("myFirstButton"):setSize(10,3):onClickUp(function(self,event,button,x,y) basalt.debug("Byeeeee UwU") end):show()
````
**args:** function<br>
**returns:** the object<br>

## onChange
creates a change event (fires as soon as the value gets changed)
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aCheckbox = mainFrame:addCheckbox("myFirstCheckbox"):onChange(function(self) basalt.debug("i got changed into "..self:getValue()) end):show()
````
**args:** function<br>
**returns:** the object<br>

## onKey
creates a key(board) - event can be key or char
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):onKey(function(self,event,key) basalt.debug("you clicked "..key) end):show()
````
**args:** function<br>
**returns:** the object<br>

## onLoseFocus
creates a lose focus event
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):onLoseFocus(function(self) basalt.debug("please come back..") end):show()
````
**args:** function<br>
**returns:** the object<br>

## onGetFocus
creates a get focus event
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):onGetFocus(function(self) basalt.debug("thanks!") end):show()
````
**args:** function<br>
**returns:** the object<br>