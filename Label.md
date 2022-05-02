With labels you are able to add simple text to the screen.<br><br>

Here are all possible functions available for labels: <br>
Remember label also inherits from [object](https://github.com/NoryiE/Basalt/wiki/Object)

## setText
sets the text of your label, it automatically adjusts the width to the text len. If you by any chance dont want the width to be able to change, use :setValue() instead
````lua
local mainFrame = basalt.createFrame("myFirstFrame"):show()
local aLabel = mainFrame:addLabel("myFirstLabel"):setText("I am a label!"):show()
````
**parameters:** string text<br>
**returns:** self<br>
