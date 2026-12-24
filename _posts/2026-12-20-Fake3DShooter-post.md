---
layout: post
title: "Add Player Run Animation Into Script With AI (Gemini) | Fake 3D Shooter Diary #4"
date: 2026-12-20
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

## Tell AI What We Want

- **Think About The Features We Need**

  I want to play `run` animation when player moves and play the `idle` animaiton when the player stops. When moving left, the animtion needs to flip the sprite direction.

## Tell AI What Is In the Scene

- **Share the Scene Context**

  Add a `AnimatedSprite2D` under `Player`, and include `idle` and `run` animaitons in its `SpriteFrame`.

## Tell AI to Modify The Script

- **Give AI A Clear Goal**
  
  Ask the AI to update the `player.gd` script.

## Combin the Content Above

- **Provide All Key Sections**

  First, Tell AI what we want content. Second, describe what is in the scene. Third, specify the expected output. Fourth, paste the current `player.gd` script. Adding a tag at the top also makes it easier to  serach later.

  Example:
  ```text
  #Tag_Player_Animaiton_Run
  #Requirement
   (Tell AI what we want)
   (Tell AI What is in the scene)
   (Tell AI what output to return)
  #Player Script
   (player.gd content)
  ```