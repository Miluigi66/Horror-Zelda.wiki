Welcome to the Horror-Zelda wiki!

<sub>Yes, we followed the Report questions "to a T" (as see in the main headers)</sub>

Project split in a sense of Milo: I/O, memory, and game stuff, Leonardo: VGA and graphics

## A high-level description of the problem
The goal of this project was to recreate elements of the original The Legend of Zelda for the Nintendo Entertainment System using an FPGA and Verilog HDL.

Instead of emulating the original NES hardware or running the original game's software, our design implements gameplay systems directly in digital logic. These systems include player movement, collision detection, graphical rendering, enemy behavior, and game-state management.

Due to the scope of the course, the project focuses on a smaller dungeon-based game rather than recreating the entire original game. We designed the game around the visual style and mechanics of the first Zelda dungeon, including multiple connected rooms, enemies, and sword-based combat.

The project also demonstrates several digital-system-design concepts covered in ECE 287, including finite state machines, sequential logic, combinational logic, memory organization, and arithmetic operations.


## Relevant background information to understand the problem and to get more information on the problem

Recreating similar gameplay on an FPGA presents several challenges. Unlike a traditional program running on a processor, the FPGA requires hardware logic to manage movement, display graphics, store game information, and respond to inputs.

Our current design targets the DE1-SoC FPGA platform with a Cyclone V device, according to the repository configuration. The system uses Verilog HDL, a 50 MHz input clock, and VGA output.

The VGA driver is configured for 640 × 480 video output. The game uses a 2× scaling approach to display NES-style graphics on the larger VGA screen.

The system also uses Memory Initialization Files (.mif) to store graphical information such as sprites, backgrounds, and room layouts.

## A description of your design in a form that people who aren’t familiar with the work can understand how the design was achieved. Imagine one of your classmates was to use your project and extend it. What would they need to know about how you built your project?

### Main System
There is multiple parts of the main system that all comes together to make this work (see below more more details) (oh and no particular order)
 1. Of course the main thing you can see -- The VGA
 2. The 60Hz clock (the 1s and 30Hz seed it)
 3. The random number generator (has a pre chosen seed)
    - a large x or chain
 4. The mem files
    - allows the use of .mif files by assigning lists of lists of register using ram_init_file
    - How the sprites are stored / refrenced
    - we need memory
 5. Animation 
    - Uses 60Hz and switches between both walk spites outs depending if the player hold down a button (default is no walk)
 6. The "meat and potatoes" (Player collision, movement, sword attack, invincibility frames, HP, exits, and cheats)
    - See Player Movement and Collision Detection (below)
 7. Exit location spawning
    - Just checks to see what room it is and allows the VGA to output if it it
 8. The monster AI modules
 9. Room Geometry (used for collision) 
 10. A huge if else statement for what should be displayed if ___ happens or not

### Timing and Game Updates
The system is run based on a 60hz clock for all player inputs and a 30hz clock for all monsters. The 30Hz clock is tied directly into the 60Hz one this allow pausing the game (not the back ground processes, EX. graphics) so that all incoming threats/player can't do anything. 

All player, monster, and animations are based on said 60/30Hz clock.

### ["Meat and potatoes"](https://www.paleorunningmomma.com/garlic-butter-steak-bites-and-potatoes-whole30/)
To describe this nicely we can start at what it does in the first state of the FSM (the largest part)
(Oh yes, before this (still on the 60Hz/1s clock) ticks/changes if the player should have invincibility and does the death screen)
 - Checks if the player HP is 0 if so restart at beginning of lvl
 - Spawns the sword (allows it to show based on updated cords) based on player movement keys and stops player moving
 - Checks the collision of all the monster (based on subtracting and seeing if the cords are in a range)
 - If the player touches an exit and where they should be tp to / increment lvl
 - See if cheats are enabled 
   <sub>1. inf hp </sub>
   <sub>2. tp to a lvl</sub>
   <sub>3. tp to exit</sub>
   <sub>4. No collision </sub>

Now the collision stuff...
 1. Checks to see if the player has moved to the side of the room and if so does something to the player (see EXIT)
 2. if not moving rooms checks to see if the player has moved and if so what buttons (up/down and/or left/right this will be important later)

(lots of thens but thats just what hapens each clk cycle [bear](https://upload.wikimedia.org/wikipedia/commons/9/9e/Ours_brun_parcanimalierpyrenees_1.jpg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original) with then then's)


Then if the move was horizontal let the wires catch up (wait a clk cycle)
Then Was it a collision? On ONE side of the player (need to wait another clk cycle)
Then Wait a clock so wire can catch up
THEN was it a collision? On OTHER side of the player 
Then go apply BUT WAIT also is there a move verticaly? if so wait go do it! 

IF verticaly does the same thing as horizontal just more verticaly (besides going to check if horizontal movement)
ELSE apply the move

Then apply the movement

The movement like this allow the player to slide on walls and not get stuck when they still can move up/down/right/left

(This does horizontal first because it skips the other check (because the player moved horizontal first (if, else)))

Now the EXIT 

It works similar to the collision for movement but tp the player to the other side of the room and updates the muxes that the room has changed to display the new one. 

Goodness that was "filling" (the funny) 

### Dungeon and Room Design

The dungeon system includes data for 17 mapped rooms. The zeldaRoomGeometry.v module determines the layout of the currently selected room, including its walls, floor tiles, obstacles, and door locations. Instead of storing a completely separate graphical image for every room, the design uses reusable background elements and a compact room-layout memory. The zeldaLevel1Background.v module combines these graphical elements to produce the room background. This approach helps organize the dungeon into reusable components.

### Graphics and VGA Output

The vga_driver.v module generates the video timing signals and pixel coordinates required for VGA output.

Graphics information is stored in memory and retrieved using pixel addresses. These addresses identify which portion of a sprite or tile should be displayed. The project includes graphical assets for Link, multiple enemy types, a sword, and the dungeon environment. A Python script, sprite_sheet_to_mif.py, is included to support converting sprite-sheet graphics into memory data suitable for use with the Verilog design.

The zeldaHUD.v module provides a separate memory-based display for the game's heads-up display. But we ran out of time to be able to actually link it to Link and his health and position in the dungeon and what level he's on.

### Enemy Behavior and Combat
The enemy behavior (as seen in monsterAIAndMove.v): 
1. Collisions / update room: 
   - Checks to see if hit by sword 
   - Checks to see if the player has moved room/is in player spawn and updates the pos randomly if so
2. The monster movement AI (FSM)
   1. Idle
      - checks to see if the player is close: chase
      - else: move randomly
   2. Chase
      - Checks players pos and goes the direction player is in
      - If the player is to far: go to Idle state
Combat:
The player hits the assigned switch and player can't move any more. The sword base direction is off the screen and if you press the direction keys the sword is offset based on player location. The collision detection is in the monster's AI.

## A presentation of any results. This can include some metrics in terms of your design and how you improved it, results generated by your design, etc.

The game was developed incrementally, beginning with the core hardware structure and expanding to include additional gameplay features.

Graphics required particular attention because the FPGA must continuously generate correct pixel data for the VGA display.

Memory organization was another important consideration. Instead of hardcoding every pixel into large conditional statements, the design uses initialization files and reusable graphics modules.

Movement and collision detection required coordinating player position updates with memory reads. A movement FSM provides separate states for requesting collision information, checking the result, and applying movement.

Enemy behavior and combat added further complexity because multiple objects must interact with the player while the graphics system continues displaying the game.

A goal was added with lvls bringing something for the player to achieve. 

Then small additions such as the monsters haveing a glitchy effect, death screen, and cheats.

## A conclusion summarizing the project and what was presented in this document

This project demonstrates how an FPGA can be used to implement an interactive game through digital hardware design.

The system brings together concepts from ECE 287, including finite state machines, synchronous memory, combinational logic, arithmetic operations, and VGA output.

The project source includes player movement, enemy logic, dungeon rendering, collision detection, and memory-based graphics.

Future improvements could include more enemy behaviors, additional combat features, expanded gameplay, and integration of an original NES controller.

Overall, the project provided experience designing a larger digital system in which multiple hardware modules must work together.


## Pictures and/or movies of your system and design and how it works process - you should include a youtube video of your project demo

[![Click for video!](https://github.com/Miluigi66/Horror-Zelda/blob/main/TitleScreen.png)](https://youtu.be/2cKCvdgaGxI.be)
Click image for Video

**Features!!!:**
* [0:04 - Sword](https://youtu.be/2cKCvdgaGxI.be?t=4s)
  - This shows off how the sword is omnidirectional 
* [0:09 - Walk cycle](https://youtu.be/2cKCvdgaGxI.be?t=9s)
  - Shows off the animation of the walk cycle
* [0:14 - Death/Damage](https://youtu.be/2cKCvdgaGxI.be?t=14s)
  - Shows off that the player has a death screen / can die and turns read when he is invincible
* [0:26 - Static effect of monsters](https://youtu.be/2cKCvdgaGxI.be?t=26s)
  - Oooooo, spooky! the monsters has a "scary" static effect!
* [0:37 - Monster take damage!](https://youtu.be/2cKCvdgaGxI.be?t=37s)
  - Monsters freeze after taking damage, cool (pun intended)
* [0:45 - Monster case/lost](https://youtu.be/2cKCvdgaGxI.be?t=45s)
  - The monster follows you when to close and loses you when you get to far
* [1:01 - Exit](https://youtu.be/2cKCvdgaGxI.be?t=1m1s)
  - The player can win the lvl and go to the next one
* [1:25 - TP cheat](https://youtu.be/2cKCvdgaGxI.be?t=1m25s)
  - The player can cheat and tp to spawn OR the next lvl goal room
* [1:41 - Wall hacks!](https://youtu.be/2cKCvdgaGxI.be?t=1m41s)
  - Who needs walls anyways
* [2:00 - Pausing](https://youtu.be/2cKCvdgaGxI.be?t=2m)
  - The game can pa (pause)


## Citations for which design elements are borrowed from others in and out of the class. Includes links to these users and highlighted code.
- [Ripped Sprites from the original NES Zelda](https://www.spriters-resource.com/nes/legendofzelda/)
- [Peter Jamieson](https://projectf.io/posts/fpga-graphics/), For the edit of the VGA driver


- AI use by Milo (Miluigi66)
  1. Use for making the random_number_generator
     - Still understood how its made
  2. Ghost text suggestions (See below how was used)
     - Used in making better comments: "// Flag to t" then it fills "// Flag to trigger a jump scare when the player dies"
     - Used to make programing same tasks faster: when doing "else if" statement for monster I needed 3 more and it was faster having it auto fill 3 more same code segments only with some variable name changes EX: monster_ONE_X to monster_TWO_X
