Frames are like screens or screens are frames. Frames can be sub objects of screens, while screens cannot be sub objects of frames OR screens. This is the only difference between screens and frames. Everything else is the same.

Here are all possible functions you can use with screens and frames:

# screen.new
this function creates a new screen
````lua
local firstScreen = screen.new("myFirstScreen")
````
par: string identifaction id. if you create 2 frames with the same id, the second one will return nil
returns a frame object
# frame:addFrame
The same as screen, but this will have parent frames (like screens)
````lua
frame:addFrame("myFirstFrame")
````
par: string identifaction id. if you create 2 frames with the same id, the second one will return nil
returns a frame object
Example:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame")
````
# frame:setTitle
Changes the title from a frame or screen
````lua
frame:setTitle("My first Frame!)
````
par: string text
returns the frame object
Example:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame")
aFrame:setTitle("My first Frame!)
````
or:
````lua
local aScreen = screen.new("myFirstScreen")
local aFrame = aScreen:addFrame("myFirstFrame"):setTitle("My first Frame!)
````
--WIP FROM HERE
# frame:setTitleAlign(string) -- sets the title alignment ("left","right","center")
# frame:setPosition(int, int) -- changes the position relative to its parent frame
# frame:setBackground(int) -- changes the background color
# frame:setForeground(int) -- changes the text color
# frame:setSize(int, int) -- changes the size (width, height)
# frame:showBar([bool]) -- shows/hides the bar on top where you will see the title if its active (no args = true)
# frame:isModifierActive(int or string) -- returns true if user is currently holding a key (following strings are possible: "shift","ctrl","alt"), int can be everything computercraft supports
# frame:show() -- shows the frame on the screen
# frame:hide() -- hides the frame
# frame:remove() -- removes the frame completly
# frame:getObject(string) - gets an created object (arg = id)
# frame:removeObject(string) - removes the object with the id
# frame:addObject(object) -- you can add a object manually, normaly you shouldn't use this function, it gets called internally
# frame:drawObject() -- this draws the frame, you dont need that function, it gets called internally
# frame:mouseEvent(string,int,int,int) -- internal mouse event, better don't use it, i created mouse hooks for you
# frame:keyEvent(string,int) -- internal keyevent, better don't use it, i created key hooks for you
# frame:changeZIndexOfObj(object, int) -- changes the z index of an object
# frame:setFocusedElement(object) -- changes the currently focused element
# frame:removeFocusedElement(object) -- removes the focus of the currently focused element
# frame:getFocusedElement() -- gets the currently focused element
# frame:getFocusEvent() -- event which gets fired when the frame gets the focus -- its more for internal usage
# frame:setMoveable(bool) -- sets if the frame should be moveable or not (to move the frame you need to drag it on the top bar