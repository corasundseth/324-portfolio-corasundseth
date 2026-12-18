+++
date = '2026-12-02T22:49:21-06:00'
draft = false
title = 'Basic Competencies'
+++

## Infrastructure:
The main tools we used in our project were Github and Godot. Github was mainly useful for sharing code between members of our group, but Godot was hugely helpful for programming this project. Unlike a normal IDE, the Godot game engine made a lot of things possible that we would've had a hard time doing otherwise, such as using tilemaps to create levels, and setting up collision.

One specific issue that I encountered while setting up procedural generation for rooms was that the collision of tiles in the procedurally generated room wasn't consistent. Godot has a helpful debug menu that assists in debugging games, by allowing developers to see useful properties of different components of a game while it's running that aren't ordinarily visible. Using the Visible Collision Shapes feature, I was able to tell easily what was going on with the collision while playtesting. This allowed me to figure out the bug and fix it easily.

## Self-learning:
Our tech tutorial was for the most part on the Godot game engine, which we used to develop our game. While I haven't used any other game engines besides godot, I found the game engine very useful in developing our game. The Godot game engine has a very robust set of features that make game development easy, without compromising on functionality at all. In our tech tutorial, I was in charge of talking about Godot's node system. This system allows games to be constructed by layering nodes together in logical ways. Combined with attached scripts, these nodes can be used to create practically everything, and when gathered into scenes, games can be expanded and iterated upon easily.

While I am a big fan of the Godot engine, we did run into an issue when using it that it's good to be aware of. Because of the way the engine loads files and scenes, doing a git pull while the engine is open can result in corrupted or overwritten files. This is because the engine loads the files when a project is loaded, and so if parts of the project are modified while the project is open, Godot will resist them being changed. Our group was able to resolve this issue simply by making sure to have the project closed every time we did a git pull.

## Process:
When working on this project, we did our best to keep track of what we had to do and what issues and features were higher priority compared to others, using Github's issue tracker. Despite this, we weren't always the most consistent at using the issue tracker. I think the main reason for this was because it's a bit of a hassle to use the issue tracker for everything and we preferred to just talk about what our priorities were. We definitely got better at using it over the course of the semester, however.

One practice we were able to do consistently was making sure everyone participated in code reviews. We made it so that pull requests could not be merged without approval of everyone in the group, and we were able to stick to a consistent schedule of addressing pull requests in meetings. This was useful because we were forced to look at each others' code and try to understand it regularly.

## Collaboration:
Instance 1: filing and/or resolving a bug

https://github.com/grinnell-csc324-fall-2026/game/commit/5a6672e337b38068c1782c39155047153a9676ca

In this instance, identified by the commit 'Change z axis of player instance in running game so it is rendered properly', I had to collaborate with my group to fix a bug caused by merging of multiple different features. I had been working on making rooms dynamic, so they could be loaded in and out of the running_game scene, in preparation for setting up procedural generation. Something we did when we merged our various branches made it so that when I merged my changes, the room started rendering in front of the player instead of behind it. As a group we were able to figure out what the issue was, but I don't think I would've been able to figure it out as easily by myself. We tried a couple ways of solving the problem, eventually deciding to change the z axis of the player in order to ensure it would render correctly.

Instance 2: filing a pull request

https://github.com/grinnell-csc324-fall-2026/game/commit/31293715b6c92f1d17333300d93683fe7505e4f3

In this instance, identified by the commit 'Move relevant files into player folder', I had to collaborate with my group to make a pull request to move some files around. This pull request ended up being tricky, because moving files meant that our branches couldn't be merged, and we couldn't even resolve the conflicts we were having from the github website like we were used to doing. We thus had to collaborate to figure out why we were getting conflicts all of a sudden, which was when we realized that moving around our files was what was giving us conflicts. We were then able file the pull request again and solve the issue without much trouble.

Instance 3: performing a code review of a pull request

https://github.com/grinnell-csc324-fall-2026/game/commit/f24b891c3f607d093eba2b491a21e8b31e846450

In this instance, identified by the commit 'Merge branch 'main' into attack-selection-2', I had to collaborate with my group to perform a complex code review of a pull request. The branch that we were merging had been being worked on for a while, and had number of conflicts with existing files that we had to resolve. Because of this, it was critical that we understood what each of the changes were doing in order to make sure we could handle our conflicts accurately. We ended up going through the code review together instead of independently in order to make sure we each understood what was happening. As a result, we were able to merge the branches without issue.

Instance 4:

https://github.com/grinnell-csc324-fall-2026/game/commit/dd504dbbfdc79fb82ea5a397cfe3fd8733cf1a90

In this instance, identified by the commit 'restore empty tile to tileset', I had to collaborate with my group to fix a bug in the tileset. One of my group members had updated the tileset, but it ended up causing a bug in my procedural generation algorithm. By working together, we were able to figure out that the issue was cause by an empty tile in the tileset being overwritten with a new tile. I had been using that tile in my procedural generation algorithm to make a tile empty, but it instead was setting tiles that should be empty to a specific new tile. By working together to figure out what was going on, we were able to fix the issue easily.

In each of these instances we didn't have much difficulty collaborating. Overall, our group had very little conflict and so collaboration went smoothly throughout the semester.

# Advanced Competency

## Quality

Our codebase exemplifies engineering excellence because it contains many complex systems that we've created and iterated on over the course of the semester. The procedural_generation code, for instance, was something I personally iterated on a decent bit in order to refine it into something I was happy with, by simplifying complex functions and tweaking the way different features were generated. Our turn management system was also something we improved consistently over time in order to give it increased functionality and to account for the ways that our combat system was improving. During the semester we also refined our room loading to be dynamic and our enemies to be easily modifiable from inside the inspector. All of these changes exemplify engineering excellence because we've made an effort to improve our code over time and keep making our project better.

In some ways, however, we haven't been able to exemplify engineering excellence as much as we could've. While we've improved the systems we've been using over the course of our project, there are still some bugs and other inefficiencies that could be improved. I think this is mostly because creating a game is such a complex process, and we've needed to prioritize functionality in a lot of cases still. If we had more time, we would've been able to make our code even better and eliminate these issues.
