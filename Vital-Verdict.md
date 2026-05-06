# Vital Verdict
In Vital Verdict, everyone starts off with 5 lives. There is no natural regeneration, so you can only heal with suspicious stew, golden apples, etc. Every 10 minutes (12000 game ticks), the player with the lowest health is killed.

# Rules
>Note that these rules are not enforced by the data pack and should be enforced by the moderators.
1. No enchanted weapons, shields, or armor. Enchanted tools are fine, though. Axes can only have non-combat-related enchantments on them (for example, efficiency is fine, but knockback is not).
2. No helmets. This is a socially oriented game, and helmets make your head less visible.
3. Dark green and light green lives cannot kill anyone (self defense is an exception). Yellow lives can kill dark green, and reds can kill anyone. Any illegal kills can be reversed with ```/scoreboard players add <player> lives 1```

# Setup

1. With the data pack activated, run the command ```/function vv:init```. Note that once you run the command, everyone will be killed 10 seconds later to reset their health.
2. Put a command block down, set it to a repeating command block, set it to not require redstone, and input the command function ```vv:tick``` (the / is not required in command blocks). As soon as it starts running, the 10 minute timer will begin. You can use ```/function vv:peek_timer``` to show the timer in ticks in the sidebar for 5 seconds. The judgement activates at 12000 ticks.
3. To set a world border, use ```/worldborder set <SizeInBlocks>```.
4. The colors of people's names that reflect their life count may not work right away. If you have already completed steps 1 and 2 and people's names are still white, run ```/function vv:reload_colors```.
5. Force load the chunk that the command block is in. Go right above it and type the command ```/forceload ~ ~```.

# Function Documentation
## init
To be run once everyone is ready to start the game. Initializes scoreboards, teams, and gamerules.
## tick
To be run every game tick. Detects deaths and controls timer.
## on_death
Called by tick. Handles life subtraction and health regeneration after death. It also refreshes teams for name colors.
## final_death
Called by on_death if the player's life count is <=0. It puts the player in spectator and sends a message to all players.
## time_up
Called by tick once the timer scoreboard reaches 12000. It calls on punish and finds the player with the lowest health. If there is a tie, it picks one at random.
## punish
Called on by time_up. It handles killing the player selected by time_up.
## peek_timer
Shows the timer in the sidebar for 5 seconds.
## hide_timer
Scheduled by peek_timer. Hides the timer from the sidebar.
## fast_forward_timer
Brings the timer to 10700 ticks, or 8 minutes and 55 seconds. This gives a 5 second gap between command activation and the 1 minute warning.
## fix_hearts
Called on by init. Kills every player and refunds a life. the init function is kind of broken and gives each player 60 hearts instead of 30, so this is a solution.