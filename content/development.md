+++
date = '2026-12-02T22:48:18-06:00'
draft = false
title = 'Basic Competencies'
+++

## Medium-scale abstraction:
One part of the project that I contributed significantly to was the creation of a template scene for creating rooms. This scene, named room_template.tscn, is located in the Levels directory in our project directory. The accompanying script, room_template.gd, is located in the same place, and is responsible for basic logic that makes a room work properly. Specifically, I set up the node structure for the room template and almost all of the logic belonging to it. My group members were responsible for dividing the tileset into a foreground and background tileset and altering the logic to handle the combat system becoming more complex.

This code sample abstracts away how a room works because all of the logic and infrastructure required to make any room function is taken care of in the template scene. This means that any scene which inherits from the room template scene has everything it needs to work as a room without having to alter anything to accomodate special cases. Mechanically, because inherited scenes reuse the node structure and attached scripts of the scene they're inheriting from, the functionality of every room scene can be updated from the room template. When creating custom rooms, we only need to update the tilemap and place enemies, and we don't need to even look at the code to be assured that it will work correctly.  

Having rooms abstracted in this way is helpful because it makes it very easy to create new custom rooms, and in the rare case that we want a room to have special logic of some sort, we can add it easily by simply creating a new script that extends the base script from the template scene. For instance, when I needed to create a procedurally_generated_room scene for this project, I was able to easily add the procedural generation logic without having to change how the base room's logic worked.  


## Medium-scale architecture:
One component of the project that I designed the architecture of was the state machine belonging to the player scene. I set up and programmed this component myself initially, and the underlying logic is still all things I've wrote, although my group members have added certain things in the combat and out-of-combat state scripts like keeping track of attacks belonging to the player.

This component employs the architectural pattern of a state machine, which is a component of a system that switches between any number of different states in response to different events in the game world. In our program, the state machine involves a base statemachine node, as well as a combat and an out of combat child node that correspond to the two possible states. Each of these nodes is of type Node, which means they don't do anything special on their own, but they all have an attached script which is where the state machine logic is found. The state_machine_player.gd script has several simple functions in it, like _process and handle_input, which pass along their input to the currently loaded state. This means each of the states can handle inputs and events every frame in distinct ways, without having to check what the current state is every single time.  

Because the state machine is set up to handle a combat state and an out of combat state, we've been able to do things like making movement unrestricted only when the out-of-combat state is active, and handling logic for combat and the turn system only when the combat state is active. The state machine allows us to easily transition between states when the combat zone is entered and when all enemies have been defeated.

# Advanced Competency

## Domain-specific Architecture

https://github.com/grinnell-csc324-fall-2026/game/blob/main/hog_game/Levels/procedurally_generated_room.gd

My procedural generation algorithm's logic, located in the hog_game/Levels/procedurally_generated_room.gd file, arises out of the domain our game operates in as a roguelike game. As a roguelike game, our game needs to provide randomness to the player across runs, in order to make runs not feel overly similar. The procedural generation I wrote helps solve this issue by randomizing rooms within a run, making it so that rooms will always be different. It does this by generating haybales, tall grass, fences, stones, mud, etc. in order filling the room with various features. It then generates enemies within empty tiles of the room to set up for that room's combat encounter.

At a high level, the way my procedural generation algorithm works is described. When a room is created, it calls the generate_room function. The generate_room function gets a list of the tiles on the border of the room and a list of the tiles in the room as a whole. The exit direction & tile for the room is chosen and guaranteed to not be the tile the player entered the room on. Next every background tile in the room is set to grass. After that, 1-2 haybale clusters are generated by picking a tile on the border and creating a cluster of haybales next to it. The same process is repeated for tall grass, whose clusters are smaller. Then the rest of the border is set to be fence tiles, so that the borders of the room cannot be exited. Next, tiles with stones, signs, and clusters of mud are randomly generated inside the room. The room next ensures that the path to the exit is clear by getting a path from the entrance to the exit of the room, and setting the background of each tile on that path to cobblestones and the foreground to nothing. Next, the combat zone is set up in the middle of the room in a way which ensures that the player can never leave the room without entering combat. Finally, enemies are placed randomly within the room.
