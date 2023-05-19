The Action Wheel is a gui element provided by Figura that allows for adding highly customizable Actions that can provide additional functionality to your avatar.

The Action Wheel operates on Pages. Only a single Page can be active at a time.<br>
Pages contain Actions. A Page can have an unlimited amount of Actions, but the Action Wheel can only render 8 at a time. While a Page with more than 8 Actions is active, you can use the scroll wheel to move between the groups of 8 Actions within the Page.

# Example Action Wheel
First step is to create the Page that will hold the Actions. This is done via the `newPage` function.
```lua
local mainPage = action_wheel:newPage()
```
This creates a new page, but thats it. If you save and try to open the Action Wheel (Default Keybind B), you will see a message stating that there is no active page. We can use the `setPage` function while providing a reference to a Page object to set the active page.
```lua
action_wheel:setPage(mainPage)
```
Tada. New blank page and Figura isnt screaming at us. Now for some actions.<br>
You can call the `newAction` function on a Page object. This will create a new Action *and* add it to the Page. 

Now, we can either assign that new Action to a variable, *or* we can utilize function chaining. All Action functions return the Action itself. This allows the next function to chain off of the return result of the previous function, which will always be the Action itself.

 I'll provide examples of both.
```lua
-- assignment
local action1 = mainPage:newAction()

-- function chaining (dont worry it gets interesting after this part)
mainPage:newAction()
```
New Action, but it really doesn't look like much. Lets add a title, a display item, and perhaps change the color that appears when the Action is hovered over.
```lua
-- assignment
local action1 = mainPage:newAction()
action1:title("My Action")
action1:item("minecraft:stick")
action1:hoverColor(1,0,1)

-- function chaining
mainPage:newAction()
    :title("My Action")
    :item("minecraft:stick")
    :hoverColor(1,0,1)
```
Pretty, but functionally useless. Lets add a function to the `leftClick` field. When the Action is left clicked, the function stored in the Action's `leftClick` field gets invoked.
```lua
-- assignment
local action1 = mainPage:newAction()
action1:title("My Action")
action1:item("minecraft:stick")
action1:hoverColor(1,0,1)
-- lua syntax sugar for `action1.leftClick = function() print("Hello World!") end`
function action1.leftClick()
    print("Hello World!")
end


-- function chaining
mainPage:newAction()
    :title("My Action")
    :item("minecraft:stick")
    :hoverColor(1,0,1)
    -- the `onLeftClick` function just sets the Action's`leftClick` field
    :onLeftClick(function()
        print("Hello World!")
    end)
```
Now we have an Action that does stuff. You may not notice anything, but there is a glaring issue with the current code.

The issue is that the leftClick code will only execute on your computer. 

As described in [Pings](Pings), Figura is completely clientside. The Action Wheel is a feature added by Figura, meaning it will never be synced between clients via the Minecraft Server. So instead, we must use Pings that utilize Figura's Backend to sync data between clients.

First step is to take the code that would be executed on leftClick, and turn it into a ping function. Then, instead of assigning an anonymous function to `leftClick`, we assign the ping function itself to `leftClick`
```lua
-- assignment
local action1 = mainPage:newAction()
action1:title("My Action")
action1:item("minecraft:stick")
action1:hoverColor(1,0,1)
-- Change the code that would be executed on `leftClick` to a ping.
-- in this case, `action1.leftClick` was replaced by `pings.uniqueName`
function pings.actionClicked()
    print("Hello World!")
end
action1.leftClick=pings.actionClicked


-- function chaining
-- Create ping function that does the same thing the Action would have done.
-- It must be defined above the Action.
function pings.actionClicked2()
    print("Hello World!")
end
mainPage:newAction()
    :title("My Action")
    :item("minecraft:stick")
    :hoverColor(1,0,1)
    -- Pass in the ping function itself into `onLeftClick`
    :onLeftClick(pings.actionClicked2)
```
And there you have it. An Action that correctly executes it's contents across all clients.

While this will correctly sync the timing of the execution of the ping function with all clients, it needs a slight modification if you want to send arguments with the ping.
```lua
-- assignment
local action1 = mainPage:newAction()
action1:title("My Action")
action1:item("minecraft:stick")
action1:hoverColor(1,0,1)
function pings.actionClicked(a)
    print("Hello World!", a)
end
function action1.leftClick() 
    pings.actionClicked(math.random())
end


-- function chaining
function pings.actionClicked2(a)
    print("Hello World!", a)
end
mainPage:newAction()
    :title("My Action")
    :item("minecraft:stick")
    :hoverColor(1,0,1)
    :onLeftClick(function()
        pings.actionClicked2(math.random())
    end)
```
What we are doing is wrapping the call to the ping function inside another function.

The code below is a common mistake beginners can fall into.<br>
While the code might seem correct to those less code literate, it translates to "call the ping function, then assign the return result to the `leftClick` field".<br>
A ping will never have a return value, meaning `leftClick` is being assigned the value `nil`, meaning nothing.
```lua
-- examples of incorrect code
-- assignment
action1.leftClick = pings.actionClicked(math.random())

-- function chaining
mainPage:newAction()
    :onLeftClick(pings.actionClicked2(math.random()))
-- again to those not paying attention:
--   This is incorect code. Do not use. Do not copy paste.
```

Here is the full copy paste for an example Action Wheel
```lua
local mainPage = action_wheel:newPage()
action_wheel:setPage(mainPage)

-- assignment
local action1 = mainPage:newAction()
action1:title("My Action")
action1:item("minecraft:stick")
action1:hoverColor(1,0,1)
function pings.actionClicked()
    print("Hello World!")
end
action1.leftClick=pings.actionClicked


-- function chaining
function pings.actionClicked2()
    print("Hello World!")
end
mainPage:newAction()
    :title("My Action")
    :item("minecraft:stick")
    :hoverColor(1,0,1)
    :onLeftClick(pings.actionClicked2)
```
# Action Events
Technically they are "callbacks" and not "events" as you can only assign a single function, but eh.
## LeftClick
Figura passes in the Action itself into the first paremeter of the function stored in `leftClick`.The function that assigns this field is `onLeftClick`
```lua
function action.leftClick(self) end
```
## RightClick
Figura passes in the Action itself into the first paremeter of the function stored in `rightClick`. The function that assigns this field is `onRightClick`
```lua
function action.rightClick(self) end
```
## Toggle
When the Action is assigned a function to the `toggle` field, it becomes a Toggle Action. Figura passes the Toggle Action's internal `state` variable as the first parameter, and the Action itself as the second. The function that assigns to the `toggle` field is `onToggle`.
```lua
function action.toggle(state, self) end
```
The Toggle Action has more functions that determine how it looks when it is toggled on. These functions start with `toggle`.
```lua
function pings.setVisible(state)
    models:setVisible(state)
end
page:newAction()
    :title("disabled")
    :toggleTitle("enabled")
    :item("red_wool")
    :toggleItem("green_wool")
    :onToggle(pings.setVisible)
```
## UnToggle
Unlike Toggle which gets executed when the Action is toggled on or off, UnToggle only gets executed when the Action is toggled off. Figura passes the Toggle Action's internal `state` variable as the first parameter (which is always false due to the nature of UnToggle), and the Action itself as the second. The function that assigns to the `untoggle` field is `onUntoggle`.
```lua
function action.untoggle(state, self) end
```
## Scroll
This will execute when the mouse wheel scrolls while hovering over the Action. The first parameter is the direction the mouse scrolled (1 for scroll up, -1 for scroll down. Can be more than 1 for non-standard mouse wheels). The second paremeter is the Action itself
```lua
function action.scroll(dir, self) end
```
# Advanced Action Wheel
## Multi Page Setup
Creating a network of Pages can be overwhelming. Lets try to rectify that.

This method for creating a Page Network divides the Pages into seperate, isolated files. These files return an Action that can be added to a different page. This Action will set the cuurrent page to the page in the file, but it first stores a reference to the Page it came from. That way when you want to go back to the previous page, its as simple as setting the current page to the stored Page.

This allows Pages to be modular and easily reorganized if needed. More importantly, it can help make multiple pages less overwhelming.

```lua
--ActionWheel.lua
-- This file controls the root Page. All Pages are 'children' of this Page.
local mainpage=action_wheel:newPage()
-- `setAction` is used to add an Action that already exists to this Page
-- You need to specify the slot the Action wil go into, but `-1` can be used to put it in the next available slot.
mainpage:setAction(-1,require("Page1"))
mainpage:setAction(-1,require("Page2"))
action_wheel:setPage(mainpage)
```
```lua
--Page1.lua
-- Create the Page
local page=action_wheel:newPage()
-- Define the Actions within the Page (These are dummy example Actions)
page:newAction():title():color():onLeftClick()
page:newAction():title():color():onLeftClick()
page:newAction():title():color():onLeftClick()

-- This variable stores the Page to go back to when done with this Page
local prevPage
-- This Action just sets the stored page as active
page:newAction()
  :title('GoBack')
  :item("minecraft:barrier")
  :onLeftClick(function() 
    action_wheel:setPage(prevPage) 
  end)

-- `Page:newAction` automatically adds the Action to the Page.
-- This is unwanted, so `action_wheel:newAction()` is used so just make an Action.
-- This is the Action that will be returned by `require` and will be used to navigate to this file's Page
return action_wheel:newAction()
  :title("Page1")
  :onLeftClick(function()
    --store the current active page so that we can set it back as active later
    prevPage=action_wheel:getCurrentPage()
    --set this file's page as active
    action_wheel:setPage(page)
  end)
```
```lua
--Page2.lua
-- Page2 is just to show that the entire process can be repeated verbatum, so long as the variables are `local`.
local page=action_wheel:newPage()
page:newAction():title():color():onLeftClick()
page:newAction():title():color():onLeftClick()
page:newAction():title():color():onLeftClick()

local prevPage
page:newAction()
  :title('GoBack')
  :item("minecraft:barrier")
  :onLeftClick(function() 
    action_wheel:setPage(prevPage) 
  end)

return action_wheel:newAction()
  :title("Page2")
  :onLeftClick(function()
    prevPage=action_wheel:getCurrentPage()
    action_wheel:setPage(page)
  end)
```
## Setting Default State of Toggle Action
This primarily utilizes calling a ping function without the network code, which is explained [here](Pings#ping-on-init)

This example will correctly set the default visibility of a theoretical jetpack model
```lua
-- This variable's initial value will control the default state of the togglable thing.
local jetpackEnabled=true
local jetpackModel=models.model.Body.Jetpack -- reference a ModelPart for convinience

local function setJetpack(bool)
    jetpackEnabled=bool -- this will be a ping function, so we still need to set the client's variable for when it is used in the toggle.
    jetpackModel:setVisible(bool)
end
pings.setJetpack=setJetpack -- we now have a normal function and a ping function that calls the normal function after network stuff

-- This event controls the particle effect of the jetpack
function events.tick()
    -- once every 4 ticks while the jetpack is visible
    if jetpackEnabled and world.getTime()%4==0 then
        -- spawn particles relative to the model itself in the world
        local partMatrix=jetpackModel:partToWorldMatrix()
        particles:newParticle("minecraft:flame",partMatrix:apply(3,-6,0))
        particles:newParticle("minecraft:flame",partMatrix:apply(-3,-6,0))
    end
end

-- Page boilerplate
local mainpage = action_wheel:newAction()
action_wheel:setPage(mainpage)

-- calling a ping in the script initialization is a bad idea, hence why the reference to the normal function is needed
setJetpack(jetpackEnabled) 
mainpage:newAction()
    :title('Enable Jetpack')
    :toggleTitle('Disable Jetpack')
    :onToggle(pings.setJetpack) -- use the ping for the action toggle, as that is still needs to be pinged
    :toggled(jetpackEnabled) -- the `toggled` function sets the internal `state` of the Toggle Action. It *does not* call `toggle` or `untoggle`.
```