You want to know how to use my UI Framework for your projects? Easy! Just use the following command in your computercraft computer/turtle/pocket comp.:

`wget https://raw.githubusercontent.com/NoryiE/NyoUI/master/NyoUI.lua NyoUI.lua`

After that, you just have to put this on top of your program:

`local NyoUI = dofile("NyoUI.lua")`

now you are able to access everything from NyoUI.lua.

# Objectlist

* [NyoUI](https://github.com/NoryiE/NyoUI/wiki/NyoUI) -- the beginning part
* [Object](https://github.com/NoryiE/NyoUI/wiki/Object) -- the base class for everything
* [Frame](https://github.com/NoryiE/NyoUI/wiki/Frame) -- Frames are the objects where everything gets drawn on, titanium would call them container
* [Button](https://github.com/NoryiE/NyoUI/wiki/Button) -- for some clicki clicki
* [Label](https://github.com/NoryiE/NyoUI/wiki/Label) -- you also need text to your clickis
* [Dropdown](https://github.com/NoryiE/NyoUI/wiki/Dropdown) -- a dropdown menu where you can change the value to what you added as item
* [Checkbox](https://github.com/NoryiE/NyoUI/wiki/Checkbox) -- to create true or false values
* [Input](https://github.com/NoryiE/NyoUI/wiki/Input) -- for creating some user input (password, text, numbers)
* [Radio](https://github.com/NoryiE/NyoUI/wiki/Radio) -- something like lists but with more positional flexability
* [Textfield](https://github.com/NoryiE/NyoUI/wiki/Textfield) -- bigger inputs (it works like the shell editor)
* [Scrollbar](https://github.com/NoryiE/NyoUI/wiki/Scrollbar) -- special thing. it can be used for creating scrollbars (was intended) but also if you want the user to change a number value(1 - 100 as example) 
* [Program](https://github.com/NoryiE/NyoUI/wiki/Program) -- more special thing, with that you are able to execute programs (shell is also a program so yea you can execute a shell)
* [Animation](https://github.com/NoryiE/NyoUI/wiki/Animation) -- with animations you are able to create cute !simple! animations (example: changing button color while clicking on them)

# Installer
Here is a premade installer you can add into your script if you want:

This is a visual version, it asks the user if he wants to install NyoUI.lua (if not found)<br>
![](https://i.imgur.com/b4Ys7FB.png)
````lua
--NyoUI configurated installer
local filePath = "NyoUI.lua" --here you can change the file path default: NyoUI.lua
if not(fs.exists(filePath))then
    local w,h = term.getSize()
    term.clear()
    local _installerWindow = window.create(term.current(),w/2-7,h/2-3,16,6)
    _installerWindow.setBackgroundColor(colors.blue)
    _installerWindow.write("NyoUI Installer ")
    _installerWindow.setBackgroundColor(colors.lightGray)
    for line=2,6,1 do
        _installerWindow.setCursorPos(1,line)
        if(line==3)then
            _installerWindow.write("No NyoUI found! ")
        elseif(line==4)then
            _installerWindow.write("Install it?     ")
        elseif(line==6)then
            _installerWindow.setBackgroundColor(colors.green)
            _installerWindow.write("yes")
            _installerWindow.setBackgroundColor(colors.lightGray)
            _installerWindow.write(string.rep(" ",11))
            _installerWindow.setBackgroundColor(colors.red)
            _installerWindow.write("no")
        else
            _installerWindow.write(string.rep(" ",16))
        end
    end
    _installerWindow.setVisible(true)
    _installerWindow.redraw()
    while(not(fs.exists(filePath))) do
        local event, p1,p2,p3,p4 = os.pullEvent()
        if(event=="mouse_click")then
            if(p3==math.floor(h/2+2))and(p2>=w/2-7)and(p2<=w/2-5)then
                shell.run("wget https://raw.githubusercontent.com/NoryiE/NyoUI/master/NyoUI.lua "..filePath)
                _installerWindow.setVisible(false)
                term.clear()
            end
            if(p3==h/2+2)and(p2<=w/2+7)and(p2>=w/2+5)then
                _installerWindow.setVisible(false)
                return
            end
        end
    end
    term.setCursorPos(1,1)
    term.clear()
end

local NyoUI = dofile(filePath) -- here you can change the variablename in any variablename you want default: NyoUI
------------------------------
````

Here is a very basic one which just installs NyoUI.lua if don't exist:
````lua
--NyoUI configurated installer
local filePath = "NyoUI.lua" --here you can change the file path default: NyoUI.lua
if not(fs.exists(filePath))then
shell.run("wget https://raw.githubusercontent.com/NoryiE/NyoUI/master/NyoUI.lua "..filePath)
end
local NyoUI = dofile(filePath) -- here you can change the variablename in any variablename you want default: NyoUI

````