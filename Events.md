Events are special functions that run at specific times or from specific triggers.

# Init

If code is run outside of any event or function that is the `init` phase, and it runs first before any other event. Calling the player API will error here, use entity_init instead.

# Entity Init

The entity_init event runs when the avatar's entity (for now, the player and only the player) first starts existing.

It runs once and has no arguments. Calling the player API is safe here, making it a player-oriented init method.
```lua
function events.entity_init()
    log("the player entity has loaded!")
end
```

# Tick

The tick event runs every in-game tick if the avatar's entity (the player) exists. There are 20 ticks in a second. This is the most commonly used event.

Tick has no arguments and calling the player API is safe here.

```lua
function events.tick()
    log("A tick has passed")
end
```

# World Tick

The world_tick event runs every in game tick. There are 20 ticks in a second.

World_tick has no arguments and calling the player API without a `player:isLoaded()` check will error here.
```lua
function events.world_tick()
    log("A tick has passed")
end
```

# Render

The render event runs once a frame before the avatar is rendered, after the avatar's entity exists. Calling the player is safe here.

Render has three parameters, all parameters are optional.

The first is delta, which is a number from 0 to 1 indicating the time between ticks (so at the start of a tick it always resets to 0). Delta is most often used to smooth values Minecraft updates once a tick.

The second parameter is the context of the current render mode. IE: If you're in first person you're viewing the FIRST_PERSON context, but if you have the paperdoll on you also have the PAPERDOLL context.

The third is the source matrix used to render the avatar. Because of a Minecraft bug this matrix will be NaN when moving very fast like when elytra flying.

```lua
function events.render(delta,context,matrix)
    log("A frame has passed!")
end
```

# Post Render
The render event runs once a frame after the avatar is rendered, after the avatar's entity exists. Calling the player is safe here.

It has the same parameters as render

```lua
function events.post_render(delta,position,matrix)
    log("A frame has passed!")
end
```

# World Render
The world_render event is run every frame before the world is rendered. Calling the player without a `player:isLoaded()` check will error here.

Its only parameter is delta

```lua
function events.world_render(delta)
    log("A frame has passed!")
end
```

# Post World Render
The world_render event is run every frame after the world is rendered. Calling the player without a `player:isLoaded()` check will error here.

Its only parameter is delta

```lua
function events.world_render(delta)
    log("A frame has passed!")
end
```

# Chat Send Message

# Chat Receive Message

# Skull Render

# Mouse Scroll

# Mouse Move

# Mouse Press

# Key Press

# Char Typed

# Use Item
The USE_ITEM event is run every time the entity uses an item

The item, action and amount of particles this item would produce is given as argument

If returned true, the event cancels its vanilla function

Calling the player without a `player:isLoaded()` check will error here.

Note: This event is several ticks slower than its alternative function in the player API: `player:isUsingItem()`

```lua
function events.use_item(item,action,particles)
   log("You are using an item!")
end
```

# Arrow Render
The ARROW_RENDER event is run for every arrow entity shot by the Avatar owner

It takes two arguments, the tick delta, and the arrow entity- which contains all of the arrow's information like its position, or its type.

Returning "true" stops this arrow from rendering, including the Arrow parent parts

Calling the player without a `player:isLoaded()` check will error here.

```lua
function events.arrow_render(delta,arrow)
    log("An arrow is being rendered!")
end
```

# Item Render
Called on every one of your items that is being rendered

It takes six arguments, the item, the rendering mode, the position, rotation and scale that it would be applied, and if its being rendered from the left hand

Returning a ModelPart parented to Item, stops the rendering of this item and will render the returned part instead.

Calling the player without a `player:isLoaded()` check will error here.

See the [custom items page](https://github.com/KitCat962/FiguraRewriteRewrite/wiki/Custom-Items) for a more in-depth explanation.

```lua
function events.item_render(item,mode,pos,rot,scale,left)
    log("an item is being rendered!")
end
```

# On Play Sound

The on_play_sound event runs every time you hear a sound.

Take as arguments, the sound ID, its world position, volume, pitch, if the sound should loop, the sound category, and the sound file path.

The file path will always be nil when hearing custom sounds played by Figura avatars.

Calling the player without a `player:isLoaded()` check will error here.

```lua
function events.on_play_sound(id,pos,vol,pitch,loop,category,path)
    log("I hear something")
end
```

# Resource Reload
Called every time that the client resources are reloaded, allowing you to re-create or update resource texture references.

Calling the player without a `player:isLoaded()` check will error here.

```lua
function events.resource_reload()
    log("resources reloaded")
end
```

# Safely Calling Player