# Project SPECIMEN

Where do I start? Project SPECIMEN became an idea of a game where I thought: what if Doom 1 and 2 became modern, but with a twist? Keep the old aesthetic and look, but add modern features.

## The Story

You ain't a Space Marine. You ain't a Hero. **You are the Monster.**

You wake up in a lab, you lift your head, and the first thing that greets you are Bio-Tubes filled with green liquid and your own kind. Equipped with a Pistol and a Knife, you go on a rampage, killing every Human in sight on your way to escape.

But you soon realize that you are not the only one. There are more Monsters, and they are not friendly. Brainwashed into obedience, they fight their own kind... **YOU!**

What makes it worse? A narrator that sounds distinctively familiar, mocking you, the player, and the game itself... and maybe the Developer... rings a bell?

## The Gameplay

A 2.5D FPS with modern features like swinging doors, Lua modding, vertical elevations (climbing), and more.

## The Code

Apart from a few libraries, the code is written entirely by me. We use `glad`, `glfw3`, `glm`, `stb`, `lua`, `sol2`, and `miniaudio`, and beyond that... around 4,000 lines of original engine code. 
I still have more on the todo list for features, so the codebase will keep growing.

## The Assets

I am not a pixel artist and didn't want to use premade assets, so an AI assistant generated the assets for me. Some are good, some are... well, you can see for yourself.

## The Sounds

I mainly used online sound generators and AI TTS. Again, I am not an Artist, I am a Programmer.

## The System

The game uses a custom **`LAP` Archive**, which stands for **L**evel **A**ssets **P**ackage. 

It is a simple uncompressed archive that bundles all the necessary assets for a level into one file. In this repository, you'll find `pack_assets.py` which easily packs your assets into a `.lap` file.

Every `.lap` archive needs to have a `mods/init.lua` inside it. This script contains the "base mechanics" and hooks of the game.

### Example Lua Configuration:
```lua
function onGameStart(game)
    game.load_music("mods/sounds/bg.mp3")
    game.volume = 1.0 -- set volume to 100%
    game.background = "mods/textures/bg.png" -- used in menus and death screens IF NOT OVERRIDDEN by onLevelEnter
    
    -- Map custom wall textures to tile IDs
    game.map_texture(50, "assets/wall_brick.png")
    game.map_texture(51, "assets/wall_metal.png")
    game.map_texture(52, "assets/wall_tech.png")
    
    -- Use the same textures for secret doors, but map them specifically as push-walls
    game.map_secret_door(53, "assets/wall_metal.png")
    game.map_secret_door(54, "assets/wall_tech.png")
    game.map_secret_door(55, "assets/wall_brick.png")
end
```

### Alpha Release
 
 You can find the Alpha Release [here](https://github.com/KM198912/Project-SPECIMEN/releases/tag/alpha-release).
 Keep in mind, once the Game leaves Alpha, you will only be able to find the game on Steam.
 Apart from the SDK (Level Editor, and Asset Packager) the game IS and WILL stay Closed source.
 Price isnt sure yet, i might even make it free, who knows.

### Known Bugs
 
 - All Ammos display as the same item (crates, low priority to be fixed)
 - Two doors next to each other both trigger on spacekey press.
 - No Armor indicator, Armor exists, has values, and a sprite, but does nothing at the moment.

### License:

    Apart from The Libraries used, which retain their own licenses, the code is Closed Source, so no open Source license Applies!
    For Open Source Libraries used, you can check the vcpkg.json file for a list of all libraries used.
    I am **not** gonna list each individual library used in this section, as the dependencies might grow, and i want to keep this section clean.

*Note: Soon I will create a Wiki with documentation and endpoints for the Lua API you can use.*