---
layout: post
title: "Set Up Player Movement With AI (Gemini) | Fake 3D Shooter Diary #3"
date: 2026-12-18
categories: [Game Development]
tags: [Godot, AI]
---

## Create Area2D Node for the Player
- **Create a Sprite2D to Show Images**<br>
  `Sprite2D` displays the generated images, so we add player's sprite here.

- **Create CollisionShape2D for Detection**<br>
  `CollisionShape2D` detects other `Area2D` nodes-such as bullets or spikeRoller to handle damages.

## Tell AI What We Want
- **Thinking About The Features We Need**<br>
  First, we need to clarify what do we want and analize the required features.  Since we need to control the player, movement is the first priorty.    

- **Writing Clear Prompts in Nature Language**<br>
  We should write clear prompts or nature language so the AI understands our  intent. Describing the situation helps and precise detials matter. 

## Tell AI What Is In Scene
- **Share the Scene Context**<br>
  The more the AI knows about our scene hierarchy, the more accurate its response will be. Without context, the AI may suggest a differect approach that is confusing and hard to follow.

## Tell AI to Output a Script
- **Give AI A Clear Goal**<br>
  Finally, the AI needs to know the expected output format-an image or a script-so we must state the goal clearly.

## Test
- **Always Test**<br>
  AI isn't always right, so we need to verify its output every time. Testing  help us to understand the generated script better and make sure it works properly. 