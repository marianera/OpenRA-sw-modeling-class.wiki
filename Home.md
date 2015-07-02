# OpenRA-sw-modeling-class


This repository is final project in course jce-il/sw-modeling-class

Selected open source project: [OpenRA](https://github.com/OpenRA/OpenRA)

# Students

@marianera

@AABADELR

# What is OpenRA?

![](https://avatars3.githubusercontent.com/u/409046?v=3&s=200)

A Libre/Free Real Time Strategy game engine supporting early Westwood classics.

[trailer](https://www.youtube.com/watch?v=ueosN-JFqG0)

# Introduction

* OpenRA was created by fans for fans.
* The OpenRA team is a group of developers from all over the world, contributing their time to build the best open-source RTS games (Real-time strategy).
* updated to use the hardware acceleration of modern video cards using OpenGL and OpenAL.
* Supports cross platform (It runs on Windows, Linux and Mac OS X).

# Goal

* Recreating the original 2D Command & Conquer games with enhancements inspired by more modern RTS games.
* Create a flexible 2D RTS game engine that others can use to build their own games. 

# Challenge

* OpenRA is developed by volunteers in their spare time, and so they do not follow a traditional development process with strictly planned milestones and assigned features (although they do make use of these, especially when preparing a new release). 
* Instead, specific features are worked on by individual contributors as their time and interest allows; this can lead to what appears to be piecemeal and sporadic development to an outside observer.

# Some Gameplay features

* Properly handle game desynchronization events, displaying an ingame UI instead of throwing an exception.
* Add support for a global chat system that can be accessed from anywhere in the game.

# Modding / engine features 

* Add support for loading 'oramod' packages from the support directory for thirdparty mods.
* Moving file parsers for assets and asset containers into mod code to allow other projects to implement their own file types.
* Move the mod-specific asset installation code into our common mod chooser.
* Improve support for map scripting by exposing more useful gameplay features to the lua scripts.

# Diagram

![](https://gamyguru.files.wordpress.com/2012/07/game-engine.png?w=604)

# Statistics

* [Player Statistics](http://www.openra.net/players/)
* [Website Statistics](http://www.seethestats.com/site/openra.net)

# Latest Bug and Issues

* lastest bug: [link to latest bug](https://github.com/OpenRA/OpenRA/issues/8613)
* issues: [link to issues](https://github.com/OpenRA/OpenRA/issues?q=is%3Aopen+is%3Aissue)

# Purpose of the SW-Modeling class project

* Describe the main requirements/features of OpenRA 
* Describe the given documentation and/or source code
* Describe the major or important designs with UML diagrams and or other modeling means
* Describe a few challenges for OpenRA (e.g., a missing feature, known bugs)