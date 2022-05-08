You want to know how to use basalt for your projects? Easy! Just use the following command in your computercraft computer/turtle/pocket comp. shell:

`pastebin run ESs1mg7P`

After this is done, edit your program and add the following line on top of your program:

`local basalt = dofile("basalt.lua")`

now you are able to access everything you need from basalt.

but how do you actually start?
Here is a simple example of how you would create a simple button on the screen:
````lua
--Here you load the basalt framework into your file:
local basalt = dofile("basalt.lua")

--Here you create a non-parent frame. The basalt.update/autoUpdate events will always give their events to a non-parent frame! Which means you always need atleast one active non-parent frame!
--As variable you have to use a unique name - otherwise you wont get a frame object back. :show() immediatly shows the object on the screen
local main = basalt.createFrame("mainFrame")
main:show()

local button = main:addButton("clickableButton")
button:setPosition(4,4)
button:setText("Click me!")
local function buttonClick()
basalt.debug("I got clicked!") 
end
button:onClick(buttonClick)
button:show()

--Here you start the event listener.
basalt.autoUpdate()
````
You dont like the amount of lines you need for that? No problem, this does 1-1 the same thing as above:

````lua
local basalt = dofile("basalt.lua")

local main = basalt.createFrame("mainFrame"):show()
local button = main:addButton("clickableButton"):setPosition(4,4):setText("Click me!"):onClick(function() basalt.debug("I got clicked!") end):show()

basalt.autoUpdate()
````