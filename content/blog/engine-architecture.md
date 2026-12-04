---
title: 'Engine: The game engine architecture behind Frostfall'
date: 2026-12-03
draft: false
description: ''
---

> [Frostfall](https://github.com/marcusnessemadland/frostfall) is a custom engine written by me and released as open source. The code discussed in this post can be found on GitHub.

![Showcase](/images/editor.png) 

# 1. Purpose

## 1.1 Experience

For most of my career, I've worked closely with Unreal Engine. Unreal Engine is everything Frostfall is not. To me, it feels over-engineered, overly complex, and friendlier to designers than programmers. Circular dependencies can be frustrating, and I see compatibility with older projects as a constraint on deeper architectural changes. I've often found myself working with coding patterns I'd rather avoid, and compile times can be crazy.

This is not necessarily the fault of the developers at Epic Games. Unreal has to support a huge range of projects, and I don't have those same constraints with Frostfall. My colleagues and I complain and joke about the engine a lot, so I wanted to try out some ideas I had for an engine and see if it really could be as simple as I imagined.

I've made countless small hobby engines in my spare time since high school. Everything from raw OpenGL + Win32 to writing my own abstractions and experimenting with new tech and architectures. This time, I wanted to take it a bit more seriously.

## 1.2 Future

All of my experience has been in animation systems, working as an animation programmer on engine teams. Even at the beginning of my career, I specialized in animation, as characters and motion quickly piqued my interest. The previous company I worked for is sadly shutting down, and I find myself looking for a job again, only to find that everything is different now. AI tools are now part of the programming landscape. In my current job search, I'm finding fewer animation-specific opportunities.

Now, I want to show what else I know, broaden my scope, and open up more opportunities for technical director, engine programmer, and graphics programmer roles. Even though I've worked as an animation programmer, I've worked closely with people across both engine and gameplay teams. I know a bit about everything.

## 1.3 Creating a game

What is the purpose of a game engine? Well, engineering a game! Frostfall has a long way to go in its current state before it can do exactly that, but building a game while developing the engine will make it clear what an engine actually needs to provide.

# 2. Architecture 

Taking the time to plan the engine's overall architecture and design is very important. Something will always come up that requires the plan to change, but having a clear direction is what matters.

## 2.1 Everything is an Entity

ECS is the core of the engine. Cameras and mesh instances live in the ECS, with components holding data such as transforms. Systems work on that data, while shared engine state lives in resources.

## 2.2 Frostfall

Separating the engine framework (Memory, Allocators, Math, File, etc.) from the engine systems (Device, Graphics, Animation, Physics, etc.) is central to Frostfall's identity. It borrows ideas from the Rust engine [Bevy](https://bevy.org/), where engine systems become modular building blocks that can be replaced, removed, or added to the application. Want to reuse everything else the engine has to offer while building your own renderer? The engine should support that nicely. Want to replace the physics system with a middleware solution like Havok Physics? The engine should make it easy.

Dependencies should flow in one direction, without cycles between engine systems. The application itself should glue these things together only where needed. I don't want to sacrifice this design just to make it "easier" to get a project up and running super fast. That's friendly to designers, but a coder doesn't mind spending an hour or two getting everything set up correctly for their project's needs.

You should own main! The application's entry point should belong to the game developer. It should be clear exactly what happens from the moment the player launches your game.

## 2.3 Plugins

I mentioned separating engine systems from both each other and the engine framework itself.

![Drawio](/images/frostfall.drawio.png)

Plugins themselves expose public components and APIs, as well as assets and their compilers. I've found that there is no need to share assets between systems. Each engine system needs some asset data, and its assets should contain only what that system needs. The Graphics plugin might have Mesh, Material, and Texture assets; the Animation plugin might have Skeleton, Animation, and Graph assets; and so on. The graphics plugin would not build collision data from a mesh; that's the physics plugin's responsibility. The editor or custom tools can invoke these compilers where needed.

# 3. Editor

## 3.1 Authoring

## 3.2 Optimization and designer tools

## 3.2 Debugging

...

[THIS BLOGPOST IS CURRENTLY BEING WRITTEN]