---
layout: post
title: "Create Player Shoot Animation With AI (Gemini) | Fake 3D Shooter Diary #5"
date: 2026-12-21
categories:
 - fake-3d-shooter
tags:
 - Godot
 - Gemini
---

![reference]({{'/assets/images/2026-12-21.png'|relative_url}})

## Analyze the Shooting Pose from the Player Idle Image 

- **Analyze the Idle Image with AI**
  
  ask the AI to analyze the idle image so it understands the core style.

- **Change the Pose base on the Analysis**

  Have the AI analyze the shooting pose base on the idle image.

## Create a Image Prompt From the Analysis

- **Ask AI Generate a Prompt Base On Analysis**

  Generated the prompt from the Analysis and save it as `.md` file.

## Generate the Image from the Prompt

- **Generate the Image from the Prompt**

  Using prompt to generated shooting image wasn't smooth. Explaning how to aim the gun straight forward is hard, so it usually generates two hands rised holding the gun. I realized that AI doesn't easily to understand what "forwatd" means, or my prompt wasn't clear enough to explain it(this is not easy). After many trials and errors ,I found that aiming/holding upward works, and finally got a suitable image.
