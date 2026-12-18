+++
date = '2026-12-02T22:48:28-06:00'
draft = false
title = 'Basic Competencies'
+++

## Testing Strategies:
One component of my project that I was responsible for testing was my procedural generation algorithm. I chose to test this component using unit testing. While we weren't able to get code coverage working in Godot, I don't think my unit tests cover a whole lot of my procedural generation script. This is mainly because my procedural generation script is complex, and I didn't want to go overboard with testing it. I feel confident that my tests are enough that if there's a significant issue with my proc gen, I'll be able to tell that something went wrong.

## Testing Infrastructure:
The main infrastructure that we've been using for testing is GUT, which stands for Godot Unit Test. GUT is a unit testing framework that works in the Godot engine, and it allows unit tests to be run with the click of a button. Because of this, it's incredibly easy and convenient to see if a change has broken something.

My unit tests for procedural generation ended up saving me work. At one point, I was working on refactoring my procedural generation code to be more simple. My refactoring did end up simplifying the code, but while I was refactoring I accidentally made it so that the procedural generation would generate grass where it was meant to be generating tallgrass instead. Beause of my unit tests, I was able to quickly see that I had made a mistake, making it easy to fix. Note: it seems like I've lost access to my testing file where I tested if grass was present as I can't find it in the github

# Advanced Competency:

## Testing technology: User testing

https://github.com/grinnell-csc324-fall-2026/game/blob/main/User%20Testing%20Cora%20S.jpg

One portion of my test suite that uses an advanced testing technique is the user test that I ran, shown in the User Testing Cora S.jpg file in our main directory. For this test I made a list of components of our game to test, and carried out a user test with a friend. I asked my friend to perform specific actions, and recording if the game behaved as desired. For tests that didn't lead to expected behavior, I wrote down what the issues were. Using this test, I was able to identify bugs to do with transitioning between rooms, killing enemies in procedurally generated rooms, and exiting combat in a procedurally generated room. None of these tests failed exactly but they did lead to an unexpected outcome in some form or another. I would say this technique was reasonably effective, but not much more effective than if I had playtested the game myself. 

I can envision myself using this technique in the future if I want to be comprehensive with my testing. I think the strength of this type of test is that it can help identify issues that might be missed by someone who's spent a lot of time working on the project that they're testing already. For instance, I had previously noticed that it was possible to exit the bounds of the room right after entering it, but I had forgotten it was a problem because it wasn't something I had encountered in a while.
