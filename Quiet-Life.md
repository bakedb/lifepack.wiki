# Quiet Life
In Quiet Life, each player is given four lives. If your life count reaches zero, you are out of the series. The gimmick is that there are no death messages, so you never know if someone has died until you can communicate through proxy chat. Once someone has lost their last life, [a sound will play](https://minecraft.wiki/w/File:Allay_death1.ogg) and lightning will strike.

# Rules
>Note that these rules are not enforced by the data pack and should be enforced by the moderators.
1. No enchanted weapons, shields, or armor. Enchanted tools are fine, though. Axes can only have non-combat-related enchantments on them (for example, efficiency is fine, but knockback is not).
2. No helmets. This is a socially oriented game, and helmets make your head less visible.
3. Dark green and light green lives cannot kill anyone (self defense is an exception). Yellow lives can kill dark green, and reds can kill anyone. Any illegal kills can be reversed with ```/scoreboard players add <player> lives 1```

# Setup
1. With the data pack activated, run the command ```/function quiet_life:init```.
2. Put a command block down, set it to a repeating command block, set it to not require redstone, and input the command ```function quiet_life:tick```(the / is not required in command blocks). 
3. To set a world border, use ```/worldborder set <SizeInBlocks>```.
4. The colors of people's names that reflect their life count may not work right away. If you have already completed steps 1 and 2 and people's names are still white, run ```/function quiet_life:reload_colors```.
5. Force load the chunk that the command block is in. Go directly above the block and type the command ```/forceload ~ ~```.