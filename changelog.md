# SONIC THE HEDGEHOG 2013 - PHOBOS CUT CHANGELOG

# Version 2.1

## Menu
- The highlight color of the menu has been adjusted to better fit the menu's color scheme
- The tile color of the menu background has been adjusted to better fit the menu's color scheme
- Touch input is no longer immediately set on frame 1 when Save Select and Time Attack are returned to from the Pause Menu
- Fixed a crash that would occur by entering delete mode and trying to select a save without any save data in Save Select
- Options Menu Category switching is now bound to the L and R buttons
- Fixed option descriptions not existing in the Special Stage
- Player 1's shield (if playing without P2) or Player 2 (if playing with P2) no longer get erased by the Pause Options Menu

## Miles "Tails" Prower
- Fixed Tails having incorrectly filled in pixels between multiple animations... again
- Tails can now ascend during flight by holding up
- Fixed Tails being able to surpass stage boundaries using Flight Descent
- Tails can no longer use Flight Cancel if the Flight Recovery option is set to off

## Knuckles the Echidna
- The orange of Knuckles' shoes are now properly indexed and appear correctly underwater... again
- Knuckles now transitions back to his Stopped animation from Waiting correctly
- Revised Knuckles' continue icons

## General
- X is now a bound jump button for Players
- Player 2 can no longer trigger Debug Mode for Player 1
- Bubble Bouncing behavior now matches Origins 3K
- Rings can no longer by collected by multiple players at once
- The camera can no longer be forced above stage bounds by repeatedly spindash jumping

## Stage Specific
- Touch controls now fully function on the Title Screen
- Level Select is once again accessible from the Title Screen
- Fixed "Blast Processing" achievement being gained by passing the starting Time Attack Gate of Green Hill Zone Act 1
- The Marble Zone Ride Blocks now oscillate up and down while floating across lava
- The game no longer throws a script error in Labyrinth zone on Standalone gamemode
- Seesaws can no longer teleport upwards when gaining "Bombs Away" in Star Light Zone Act 3
- The screen can no longer scroll upward at the end of Scrap Brain Zone Act 3
- The "AMY ROSE IN SONIC THE HEDGEHOG" text now appears properly
- When playing the Ending as Knuckles or Amy with Tails as a partner, the text now shows player 1's name
- In the Ending, the camera positioning now accurately reflects the emerald count of the player
- The Eggman seen in the ending now accurately reflects the emerald count of the player
- Pressing start on the Special Stage Results no longer freezes the game on Origins gametype


# Version 2.0

## Menu
- Entirely revamped menu visuals
- Time Attack can now be played as any character
- Added Mods menu
- Replaced Menu music
- Fixed the purple emerald's colors being inaccurate to the ingame ones
- Fixed player character breaking when loading into a Special Stage as Knuckles & Tails
- Fixed Special Stage times being improperly set when there are none to pull from
- Redid the palette of all greyscale Achievement icons
- Added a timer to the "Blast Processing" icon to make its goal clearer
- Entirely replaced the "Flawless Pursuit" icon to make its goal clearer
- Added a bomb to the "Bombs Away" icon to make its goal clearer
- Fixed Sonic's eyes in the "Chaos Connoisseur" icon being inconsistent with the Sonic 1/CD artstyle
- Fixed the pink and green emeralds' colors being incorrect in the Chaos Connoisseur icon
- Added functionality for exiting the Pause Menu with the B button
- The Pause Menu now continues playing Tails' flight sound effects when the game is resumed
- Added a popup that triggers when the player gets an achievement
- Fixed Super/Restart button display positioning
- Smoothened out the Super/Restart button display

## (Toggles)
- Added option for Tails' Flight Recovery, which includes the previously-mandated flight cancel (Toggle!)
- Added toggle for buttons in the UI (Toggle!)
- Ported Mania's camera smoothing behavior (Toggle!)
- Removed Coin Mode option

### (Origins exclusive Menu changes)
- Fixed certain save information not resetting properly when exiting to the menu

## Sonic the Hedgehog
- Fixed Super Sonic's animation file not loading if the player is in Debug Mode as the super transformation triggers
- Fixed certain frames in Sonic's Dropdash animation using the incorrect hitbox
- Revamped the Dropdash animation for consistency with Origins 3K and Mania
- Made general minor fixes to Super Sonic's sprites
- Fixed Super Sonic displaying the peelout animation if he does the peelout before walking
- The peelout charges faster if the player is super, like in Sonic Mania
- Restored the Genesis title's Sonic continue icons
- Sonic's goggles now display correctly while he's jumping and in the peelout

## Miles "Tails" Prower
- Fixed Tails having incorrectly filled in pixels between multiple animations
- Restored Tails' Genesis speed requirement for the max speed animation
- Changed Tails' flailing tail animation to match his pushing animation
- Fixed Tails' drowning sprite having its head on backwards
- Tails' jumpball-adjacent sprites no longer have Sonic's tan on them
- Restored Genesis 3K's P2 respawning sound effect behavior
- P2 will no longer cancel their flight if P1 has just jumped off of them
- Generally revised some of Tails' Ending sprites
- Fixed Tails' tails being missing and not animating in his P2 Ending Pose
- Tails' goggles now display correctly while he's looking up and down
- Swapped out the tail animation of Tails' Flailing animation 

## Knuckles the Echidna
- Ported Knuckles' 3K Origins glide initiate behavior
- Knuckles now no longer has an arbitrary tan patch in his running animation
- Gave Knuckles his second Glide animation frame from Origins 3K
- Knuckles' eyes in his Idle animation are now consistent with his Stopped animation
- Fixed Knuckles' crescent being tan in his Ending sprites
- Fixed Knuckles' black being green or blue in his Ending sprites
- The glide drop recovery animation now plays out like Origins 3K
- Knuckles' arms in his Fan Rotate animation are no longer tan for one frame
- The orange of Knuckles' shoes are now properly indexed and appear correctly underwater
- Replaced Knuckles' signpost with its Knuckles in Sonic 2 variant
- Fixed Knuckles' shoes in his hanging animation to be consistent with KiS2
- Fixed Knuckles missing an arm in his hanging animation
- Knuckles' goggles now display correctly while he's skidding, gliding, and sliding on water

## Amy Rose (Origins Plus)
- Fixed Amy's palette making use of the incorrect color scheme
- Fixed Amy's black color being green or blue
- Skidding no longer persists through Amy's Hammer Dash
- The backdrop of Amy's signpost is now blue, for parity with the other games
- Amy's Sign Post's backdrop is now gray when smeared, for parity with Tails & Knuckles
- Amy's instant-turn behavior now only functions on the ground, like Origins 3K
- Fixed Amy using Tails' flight projectile deflection behavior while Hammer Jumping and Hammer Dashing
- Amy now deflects projectiles while in the Hammer Jump
- Amy now deflects projectiles while in the Hammer Dash, provided the projectile is ahead of her

## General
- Restored Genesis spindash SFX pitching
- Removed stray pixels in Dropdash dust
- Fixed player 2's spindash being more powerful if player 1 is super
- Removed v1.0's air spindash cancel functionality in favor of 3K's behavior
- Player super palettes no longer affect other objects
- Fixed super cancel malfunctioning if the player had over 50 rings
- Allowed Player 1 to use aerial abilities if holding up and Tails Assist is not about to occur
- The player's moveset in Time Attack now loads the default moveset options
- The palette rotation of the Time Attack Gate has been slowed down
- The Time Attack Gates have been resprited
- The Blast Processing achievement can now be gained in Time Attack
- Fixed v1.0 softlock in two of the three ending paths of Spring Yard Zone Act 2 in Time Attack
- The HUD now displays a max life count of 99
- The HUD's coloring is no longer affected by the water, like Origins 3K
- Act Results score tally skip can now be done in the Special Stage
- Act Results score tally can now be skipped by tapping the screen
- Fully changed Debug Mode HUD functionality to match Sonic Mania
- Slightly changed Debug Mode controls to function more like Origins 3K
- Touch controls now function in Debug Mode on the Origins gametype
- The Coin sound effect is now consistent with Sonic Origins 3K
- Fixed the Lightning Shield incorrectly layering over the player
- Lightning Shields now attract Lose Rings
- Lose Ring' bounce behavior now matches Sonic Mania and Origins 3K
- Restored the original Springs' hitbox behavior

## Stage Specific
- Added SEGA and Sonic Team logo skipping functionality
- Fixed the JP Sonic Team Credits lacking a backdrop on the edges of ultrawide screens
- Fixed Motobug Exhaust deleting itself too early
- Fixed Buzz Bomber wings being fully opaque when spawned in Debug Mode
- Fixed Buzz Bomber fire's sprite indexes being incorrectly positioned in Green Hill Zone
- Flying Newtrons now have a slightly wider floor detection range, preventing it from clipping through Green Hill Zone geometry
- Fixed the Checkered Ball playing the jump sound effect when destroying breakable walls
- Fixed the Checkered Ball not interacting with vertical plane switches properly
- Caterkiller segments now fall off the stage instead of disappearing when it is broken
- The Water surface now stretches across the entire screen on ultrawide screens
- Fixed Sonic's Dropdash and Amy's Hammer Jump persisting through gaining Air Bubbles
- Fixed the Fire and Lightning Shields vanishing if the player went underwater with invincibility or while super
- Orbinaut orbs now fall off the stage instead of disappearing when it is broken
- Fixed issue with Transporters that caused Rings to teleport if P2 vertically wrapped while using them
- Player 1 no longer turns into a ring when exiting Scrap Brain Zone Act 3; Ergo, player 2 can no longer collect player 1
- Fixed Player 2 appearing over Player 1 when posing during the Ending
- Fixed the purple emerald's colors not adhering to the proper color scheme
- Fixed the camera starting at the incorrect position in the Continue screen on ultra widescreen
- Fixed the Sonic & Tails player option being unselectable in the Level Select on standalone versions
- Fixed the CD Spindash option being unselectable in the Level Select
- Fixed incorrect highlighting in the options in the Level Select
- Fixed Sonic and Knuckles dying in Scrap Brain Zone during the Credits

## Mission Mode (Sonic Origins)
- Fixed issue introduced in v1.1 that caused gravity to break in Mission Mode



# Version 1.2

## Menu
- Added a restart button to the Time Attack
- Fixed the positioning of the Super Transform button being incorrect

## General
- Fixed Player speeds using regular speed shoes speeds if super
- Fixed Dropdash Dust having incorrect frame timings
- Fixed the white flash on the Time Attack incorrectly functioning
- Added quick restart functionality to the Special Stages in Time Attack
- Player 1 can no longer use aerial abilities if Tails Assist is about to occur

### (Origins exclusive General changes)
- Fixed Player 2 being unable to enter a flying state 

### (Origins exclusive Stage Specific changes)
- Fixed Touch Controls being disabled in Special Stage gameplay



# Version 1.1 

## Menu
- Modified the shading of yellow text
- Added gradients to menus with flat-color backgrounds
- Rearranged the information on the Save Select
- Removed the "NEXT" button on Final Zone in Time Attack
- Separated the Window Scale and Fullscreen options
- Added a 5x Window Scale option
- Fixed the loop point of the menu music being inaccurate to the 3D menus
- Fixed extra, broken achievements appearing in v5U

## (Gameplay based menu changes)
- Fixed the stage not freezing if the player died or drowned shortly after unpausing the game
- Fixed Player 2 persisting between saves, along with the main character and the Time Attack
- Fixed values like lives and score persisting into Time Attack
- Fixed the player being sent to the incorrect zone menu if they quit from the special stage in Time Attack

## Sonic the Hedgehog
- Removed Sonic's insta-shield being able to deflect things the elemental shields couldn't
- Fixed Sonic's Dropdash being released when he lands on Marble Zone Break Blocks
- Fixed Sonic being unable to Dropdash with goggles

## Knuckles the Echidna
- Fixed Knuckles' crescent being tan in his menu portrait
- Fixed Knuckles' crescent being tan in his second Water Slide frame

### (Origins exclusive Knuckles changes)
- Fixed the second part of Knuckles' idle animation breaking

## General
- Fixed Time Attack Gates having no palette rotation
- Added super cancel functionality
- Remapped the super transform/cancel button to Y
- Added an indicator for when the player can transform
- Added functionality for Tails and Knuckles' abilities deflecting projectiles like in S3K
- Fixed being able to go super in seven emerald saves with emerald count as six
- Fixed the extended camera disappearing when the player entered debug mode as Tails
- Fixed Knuckles & Tails not functioning on saves 2, 3, and 4
- Fixed Player 2 being able to affect the extended camera in situations where they shouldn't
- Fixed the engine pause menu appearing if the player paused in Debug Mode 
- Fixed the Invincibility appearing above the high stage layer for a single frame
- Life Monitors now switch to Ring Monitors in Time Attack like in Sonic Mania
- Fixed the score not resetting to 0 after a Time Attack quick restart

### (Origins exclusive General changes)
- Fixed Touch Controls being disabled in gameplay

## Stage Specific
- Fixed the Break Blocks being able to be broken from any side while the player was in their jump animation
- Fixed the Peelout, Dropdash, and Hammer Jump animations being reset to the walking animation when the player hit a bumper



# Release Version - 1.0

## Menu
- Added a new Main Menu, with extra features like an Achievements menu, Knuckles & Tails as a player option, and extra toggles

## (Toggles)
- Added the Super Peelout (Toggle!)
- Added the Extended Camera (Toggle!)
- Added the CD Spindash (Toggle!)
- Replaced Sonic's Dropdash with its Mania variant, allowing it to be enabled in Standalone as well (Toggle!)

## Sonic the Hedgehog
- Added projectile deflecting functionality for the Insta-Shield
- Extended the period that the Insta-Shield lasts from 7 to 14 frames, as it is in S3K
- Added extra animations for Super Sonic, as well as tweaking already existing Super Sonic sprites
- Restored the original Sonic 1 skidding animation for Sonic instead of his Sonic CD variant

## Miles "Tails" Prower
- Added a flight cancel for Tails
- Added extra frames for Tails' look up and down animations
- Added tails to Tails' flailing animation
- Gave Tails a drowning animation

## Knuckles the Echidna
- Gave Knuckles the ability to jump and spindash in his glide drop and slide states
- Gave Knuckles proper underwater super palettes
- Gave Knuckles his second Water Slide animation frame from Origins 3K
- Knuckles' crescent is now white instead of tan
- Fixed Knuckles' black color being green or blue
- Removed tan shading on Knuckles' fur
- Super Knuckles' glide accelerates faster

## Amy Rose (Origins Plus)
- Fixed Amy's super palette being shifted over
- Fixed Amy's Hammer Jump animation being offset
- Fixed Amy's Hammer Dash being cancelled if she hit a slope
- Fixed Super Amy's Hammer Dash causing a screen shake when it should not
- Amy's Hammer Dash speed is now dependent on different variables (like speed shoes, super, etc)

## General
- Added Time Attack Gates
- Added the Sonic Mania Time Attack quick restart functionality
- Added the Sonic Mania Time Attack Act Results functionality
- Removed Lamp Posts in Time Attack, like in Sonic Mania
- Added Act Results score tally skipping functionality
- ~~Made the player switch to their jumping animation if the spindash gets cancelled via air state, like Sonic Mania~~
- Player 2 cannot use up Air Bubbles
- Fixed Player 2 using super physics when touching the surface of water if Player 1 is super
- Fixed Player 2 not displaying their max speed animation if Player 1 has none
- Standardized the font on the KTE HUD text
- Ported the Debug Mode Level Select pause behavior from Sonic 2 2013
- Reworked the Debug Mode controls to function more like Sonic Mania
- Reworked the Debug Mode position displayer to look like Sonic Origins 3K
- Restored the original Spikes hitbox behavior
- Restored the original Broken Monitor content sprites
- Removed the roll jump lock
- Gave Coins a unique sound effect
- The animals inside of the Animal Prisons are now viewable before they're freed

### (Origins exclusive General changes) 
- Fixed Tails' gravity disabling when it shouldn't
- Fixed objects disappearing when players got crushed
- Fixed the player being unable to pause in debug mode
- Standardized the Sonic Origins COINS HUD text spacing
- The spacing of the coins count is now more compact
- Added Amy's life icon & Coins display to the Mobile HUD

## Stage Specific
- Restored the original Title Screen scrolling behavior
- Restored the prototype Marble Zone UFO Sprites
- The Marble Zone Push Blocks now oscillate up and down while floating across lava
- Allowed super forms to destroy Bombs
- Allowed the Insta-Shield to destroy Bombs
- Added Act Results to Scrap Brain Zone Act 3
- Added music to the level select
- Added Knuckles & Tails as a player option
- Replaced the Level Select player number with character initials

### (Origins exclusive Stage Specific changes) 
- Fixed Tails' tails not disappearing when the player enters Debug Mode in special stages
- Fixed the player being able to farm Coins in the Special Stages