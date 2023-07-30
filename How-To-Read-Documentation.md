**This article is a WIP.**

As of writing this article, the GitHub wiki is not complete, but there are other sources of documentation for Figura out there. The most updated one is called figs and it's made and managed by GitHub user applejuiceyy. [Here's a link](https://applejuiceyy.github.io/figs/).

In-game, Figura has a custom command to find documentation. `/figura docs`

# The Basics
## Globals
In layman's terms, the globals are where all the stuff is. Player information? In the player API which is accessed via the `player` global. Want to change a modelPart? `models`. World information? `world`. If you're looking for a non-math function you go straight to the globals.
## Enums
Enums are not functions, but they're lists of information a function may return, or needs to be given. For example, the `ParentTypes` enums contains all the parent types you could set a modelPart to (and they're all the Blockbench keywords). On the other hand, the `EntityPoses` enums contains all the entity poses (including non-player poses) that an entity can achieve, as returned by `getPose()`

# Reading Figs

This page will be providing a tutorial on how to find and use all of Figura's functions using figs.

We will be viewing figs in the 'experienced person' mode. By default figs is in new person mode, to change this you can select the Preferences button in the upper right of the webpage.

Upon opening figs you will be primarily presented the option to select your version, this is the version of figura you are using. If you select the wrong one you may be missing functions or you may be seeing functions you can't actually use. If you skip selecting a version figs will be showing you the functions in the latest version of Figura.

Regardless of if you select a version or not you will see a list of words on the left of the screen. The ones are the top are globals, and then you can scroll down that sidebar to see misc types and misc enums.

Figs has a search function, which will find any word in the name or description of a function, so if you don't know what global a function is in, you can use the search function to keyword search for it. (Ex, if you want to change the camera, search for camera and scroll)

Let's say we want to make a custom elytra that turns off/on depending on if we're wearing an elytra. We're a player, so all of our information is going to be in the player API. On the left sidebar scroll down until you find `player` underneath the globals section. Aside from scrolling through the entire player API list you could search for the word 'item' (as we are looking for item information) until you find `getItem()`

## How To Read What's Being Given
There's going to be some information there, and all of it is necessary. You can click on `PlayerPAI.getItem` to open the full page for the function (though this doesn't provide more information)

`PlayerAPI.getItem` This is telling us that the function `getItem` is in the PlayerAPI
stuff in the player API is accessed via the `player` global so right away this tells us how to use the function: `player:getItem()` But it doesn't tell us how to get all the information we want out of it yet.

Look down until you see `overload 1:` this next bit of information is the second piece of the puzzle

`PlayerAPI:getItem(index: Integer): ItemStack` is giving us **four** very important pieces of information, the first two we've already gone over

The third piece of information is what's inside the `()`, in this case it's `index: Integer` what an index is isn't very important, but `Integer` is. If you're not familiar with code, an integer is a whole number. So it's telling us that `player:getItem()` wants us to put a number into the parenthesis of getItem()

Looking back up at the description of the item, figs tells us `slots are indexed with 1 as the main hand, 2 as the off hand, and 3,4,5,6 as the 4 armor slots from the boots to the helmet`. In short, what integer (number) we give getItem will dictate what slot it will search. Figs says 6 is the helmet and it goes down to the boots, and we want the chestplate slot so 5 is the integer we must give it.

At this point we have this: `player:getItem(5)` and we're going to test that it's working with a bit of code
```lua
function events.tick()
    log(player:getItem(5))
end
```
And... huzzah! Our game chat is being spammed by the log, and that log is telling us what's in our chestplate slot.

The game is telling us, at the end of the message, that this is an ItemStack. If you look back at figs' overload: `PlayerAPI:getItem(index: Integer): ItemStack` you'll notice that 'ItemStack' is after the parenthesis. That's because the information after the : is what the function is going to return. Essentially, what it's going to give back to us after it's done.

So now we can get information from the chesplate slot, but we're not doing anything with that information yet, we must dive into information given to us via the ItemStack.

In figs, click on `ItemStack` and it will bring you to another page that has even more functions on it.

We want to know if this ItemStack is from an elytra. The best way to do this is via the item's id. If you've ever used the /give command, you give yourself an item via the item ID, and it looks like `minecraft:stick` or something similar. An item's id can also be viewed by turning advanced tooltips on using F3+H.

If you've searched the ItemStack page for id you will easily find the `getID()` function.

Its overload looks like this: `ItemStack:getID(): String`

Like before, getID() is in ItemStack, meaning it wants an ItemStack, but we don't have an ItemStack API like the player API, we can't do itemstack:getID() because itemstack is meaningless (it's not in the list of globals). Worry not- if you noticed, `player:getItem(5)` is returning (giving us) an ItemStack... and getID() *wants* an ItemStack... that means that we can glue them together... like this: `player:getItem(5):getID()` which in our testing log looks like this:

```lua
function events.tick()
    log(player:getItem(5):getID())
end
```
You might be wondering about putting something in getID's parentehsis, so let's turn our attention back to the overload figs gives us. In `ItemStack:getID(): String` the parenthesis are empty here. That means that we put nothing in there, and anything given will be ignored.

Notably, it's returning a String, this is quite literally a string of characters. Putting something in quotes makes it a string. So `true` is a boolean, but `"true"` is a string In our case this string of characters is the id of the item in our chestplate slot. At this point we can compare the string of our item with the string of the elytra id.
```lua
function events.tick()
    log(player:getItem(5):getID() == "minecraft:elytra")
end
```

Now the thing being spammed into our chat is a boolean that's true when we're wearing an elytra, and false any other time. You can do with this what you wish, put it in an if statement, or store it in a variable, whatever.

So, after all this, our elytra detection is `player:getItem(5):getID() == "minecraft:elytra"` it's using the player api to getItem the player, and then getID the player's item, and then compare that it's id to that of the elytra to find out if we're wearing an elytra or not.

For clarification: The log is another function that we put the final result into. If you copied the log that will break things


# Using The In-Game Docs
WIP