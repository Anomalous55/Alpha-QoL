# Alpha-QoL

![Minecraft Version](https://img.shields.io/badge/Minecraft-Alpha_1.1.2__01-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Platform](https://img.shields.io/badge/Platform-Java-orange)

[Alpha-QoL](https://modrinth.com/mod/alpha-qol) is a lightweight vanilla optimization and quality-of-life mod for **Minecraft Alpha 1.1.2_01**. It focuses strictly on minor tweaks, backend modernization, and critical bug fixes while preserving the Vanilla Experience.

## Disclaimer

This project is not affiliated with Mojang or Microsoft.

It is intended for entertainment and educational purposes only. This repository does not intend to illegally distribute or encourage the illegal distribution of any proprietary Minecraft source code.

If any content is found to violate copyright or distribution policies, it will be removed immediately upon request by an authorized representative.

No copyright infringement is intended.

## About

Minecraft Alpha 1.1.2_01 is an incomplete version. The limitations and constraints on content make this an interesting and nostalgic version to play, but some bugs, glitches, and inconsistencies make this version downright unfair at some points. 

While there are existing mods that address these issues, many introduce additional mechanics or major gameplay changes that go beyond the scope of a minimal fix.

This project aims to provide **minimal improvement**, focused strictly on small quality-of-life fixes meant to reduce tedium without adding any new gameplay features, implementing any of the various unused assets, or meaningfully compromising the vanilla experience, leaving room for player ingenuity to overcome the difficulty. Any gameplay tweaks (with the exception of backend optimization and several bug fixes) are also strictly **optional**! You can use a menu to toggle the gameplay tweaks added by this mod.

## Features

As of the most recent version:

### Additions

- Added XYZ and F Coordinates, World Seed, and a Day Counter to F3 Menu.
- Added the ability to set a world's name and seed upon creation.
- Added an FPS Limiter slider to the options menu to set max framerate more accurately (Replaces the 'Limit FPS' option).
- Added (most of) the Inventory Shift-Clicking/Numkey/Pick Block tweaks you are familiar with in modern versions.
- Added a secret method you may be familiar with from Beta to prevent farmland from being trampled.
- Added F1 HUD Visibility Toggle.
- Added Screenshots with F2.
- Added a front-facing third person camera angle.
- Added a new video settings submenu to hold the new graphical options.
- Added an FOV Slider.
- Added a GUI Scale Button.
- Added a V-Sync button.
- Added a Fullscreen Toggle.
- Added an Entity Shadows Toggle.
- Added a "Quit Game" Button to the main menu.
- Added the ability to toggle the appearance of falling snow to a more unobtrusive texture.
- Added the ability to toggle the "Minecraft Alpha 1.1.2_01" Version Overlay.
- Added the ability to individually toggle Leaves and Clouds between Fast and Fancy graphics, and turn clouds off if you so choose.
- Added Item Tooltips.
- Added F3+H Advanced Item Tooltips Toggle.
- Added F3+G Chunk Border Viewing Toggle.
- Added F3+B Entity Hitbox/Viewpath Viewing Toggle.
- Added the ability to edit signs.
- Added a Statistics menu, accessible from the pause menu, and a keybind ('P' by default).
- Added a separate Kills tab displaying total mob kills and individual mob counts.
- Added singleplayer commands:
  - `/help` — Displays available commands and their usage.
  - `/seed` — Displays the world seed. [Click to copy!]
  - `/time` — Displays the world's raw time.
  - `/coords` — Displays your current coordinates. [Click to copy!]
  - `/save` — Saves the world.
- Added command history and Tab completion to singleplayer chat.
- Added mouse-wheel scrolling through older chat messages.
- Added several tweaks menus to toggle all of the various gameplay changes added by this mod.

### Tweaks

- The game will now use your Minecraft Skin, including those of you with Slim Skins, and your Cape. Outer skin layers can be toggled.
- The world height limit has been raised to 256, with the option to generate 128 tall worlds as well..
- A completely revamped controls menu with far more customization.
- A completely revamped World menu, allowing you to have more than 5 worlds, rename them, and reorder them from the menu.
- Normal and Snowy world types are selectable upon world creation.
- You can now save multiplayer servers, with options to add, edit, delete, and directly connect.
- You can now use text chat in Singleplayer Worlds.
- Pressing `/` now opens chat with `/` already entered.
- You can now swap items of the same kind in the inventory.
- You can no longer accidentally eat food while your health is full.
- Cacti will no longer destroy dropped Cactus items.
- Doubled the durability of all tools and armor.
- Stack sizes of Wooden Doors, Iron Doors, and Signs have been increased to 16.
- Crafting recipe yields of Signs, Ladders, and Fences have been increased.
- Pickaxes, axes, and spades now correctly break their intended blocks.
- Buffed recipe returns for Signs, Fences, and Ladders.
- Clay is now 10% more common, if the option is selected from the world creation menu..
- Saddled Pigs will now drop their saddle when killed.
- Chickens now have a larger, more accurate hitbox.
- Double slabs now drop both slabs when broken.
- Double slabs can be made with a solid block above them.
- Double slabs now eject items when that are stuck inside them.
- Fences can be placed on top of other fences, and without a solid block beneath them.
- Pressure Plates can be placed on top of fences without requiring a glitch.
- Pressure Plates, Bookshelves, and Stairs now properly drop themselves when broken.
- Snow will accumulate on leaves regardless of graphical setting.
- Made the UI a little bit snappier (by fixing a bug where player inputs were skipped).
- Music frequency can now be adjusted to your liking.
- Furnaces will now drop their contents when broken.
- Furnaces will not consume the bucket when lava is used as fuel.
- Furnaces now have input validation.
- The little spinning mob has been returned to spawners.
- TNT Explosions now drop a more accurate amount of blocks.
- Removed the deprecated 'Tutorial World' Button from the Main Menu.
- Throttled Chunk Updates when new chunks are not being rendered to prevent the main thread from overloading.
- Replaced the lookup table used to calculate certain values with a smaller, more optimized version.
- Replaced the Random function in certain algorithms with a faster version.
- Generated Chunks are checked for caves in a more optimized circular pattern, rather than a square one.

### Bug Fixes

- Fixed the Leaf Decay Bug.
- Fixed a bug where Ore Generation is biased towards the positive coordinates [Optional].
- Fixed caves being cut off along Chunk Borders [Optional].
- Fixed the placement orientation of stairs, furnaces, chests, and double chests.
- Fixed Mob Spawn Behavior, no longer biased towards the southeast of a chunk.
- Fixed Slime Chunk generation.
- Fixed a bug where multiple item shadows would render while Fancy Graphics are enabled.
- Fixed inventory item icon draw layers.
- Fixed interactions passing through doors and torches when viewed up close.
- Fixed a crash caused by invalid chunk-sorting comparisons, which could occur when switching third-person camera modes.
- Fixed a bug where the crosshair appears uneven or distorted at certain resolutions.
- Fixed a bug where sneaking and reloading the world would cause you to fall through blocks.
- Fixed a bug where mob brightness changes incorrectly while bobbing at the surface of water by sampling light at eye level.
- Fixed a bug where pressing a movement key and the Inventory key at the same time would cause you to move until the game is paused.
- Fixed a bug where levers disappear when broken by water flowing from above.
- Fixed a bug where liquids would be placed when interacting with a block.
- Fixed a bug where instantly breakable blocks would be broken upon returning to game from pause menu.
- Fixed a bug where your footsteps all play at once after sneaking.
- Fixed a bug where mob shadows would render in a grid after disabling the 3D Anaglyph Setting.
- Fixed a bug where mobs can spawn on leaves with fast graphics enabled.
- Fixed the ingame score displaying the color literal. (No changes to how score is awarded (It isn't))
- Fixed the hitbox of stairs.
- Fixed a problem with unlit chunks.
- Prevented an exception by removing the asset downloading routine from game startup.
- Prevented recursive lighting-queue processing and preserved queued updates if processing is interrupted by an error.
- Fixed a session.lock bug on OS's with aggressive CPU Schedulers.
- Fixed a crash when placing a Sign on a Cactus.
- Fixed torch placement when snow and a ledge are present.
- Fixed a rare bug where world NBT Data resets upon rejoining a world.
- Fixed a rare bug that caused infinite chunk generation recursion when creating a new world.
- Removed Herobrine.

## Installation

Download the latest release on ***[Modrinth](https://modrinth.com/mod/alpha-qol)***. 

Or alternatively on ***[this repository](https://github.com/Anomalous55/Alpha-QoL/releases)***.

### Method 1 (MultiMC/Prism)

- Create an instance of Alpha 1.1.2_01 in MultiMC/Prism.
- Select your instance.
- Click Edit > Version > Minecraft > Add to Minecraft.jar
- Select the zip file.

### Method 2 (Self Patch)

- Open your version.jar file using an archive editor. 
- Delete 'META-INF' then add the mod files from the zip file into it, overwriting existing files when prompted.

Launch the game and enjoy!
